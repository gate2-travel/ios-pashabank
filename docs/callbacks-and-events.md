# Callbacks and events

[README](../README.md) · [The eSIM flow](../README.md#6-the-esim-flow) · [Payment handoff](../README.md#7-payment-handoff) · [Logging and debugging](../README.md#10-logging-and-debugging)

This page covers every signal the eSIM SDK sends to your app: what triggers it, which thread it arrives on, how many times it can fire, and what your code should do with it. Use it to drive your navigation, analytics and monitoring.

- [eSIM callbacks at a glance](#esim-callbacks-at-a-glance)
- [Rules for every eSIM callback](#rules-for-every-esim-callback)
- [What fires when in the eSIM flow](#what-fires-when-in-the-esim-flow)
- [eSIM `onProcessPayment`](#esim-onprocesspayment)
- [eSIM `onResult`](#esim-onresult): [`.completed`](#esim-completed), [`.failed`](#esim-failed), [`.cancelled`](#esim-cancelled)
- [`onLog`](#onlog)
- [eSIM analytics recipe](#esim-analytics-recipe)
- [Personal data](#personal-data)
- [Upgrading from 1.x](#upgrading-from-1x)

---

## eSIM callbacks at a glance

An eSIM entry point has two closures of its own: `onProcessPayment`, the hand-off to your payment in the middle of the flow, and `onResult`, how the launch ended. `onLog` is set once, in `configure`, for the whole SDK.

| Callback | Set on | Fires when | Thread | Per launch | Closes the SDK screen |
|:--|:--|:--|:--|:--|:--|
| `onProcessPayment(String)` | `start` / `showMyESims` / `open` / `ESimsFlowView` | The user tapped **Buy Now** and the SDK created the order, for a purchase or a top-up | Main | Once per **Buy Now**, no limit | No. The user stays on the plan detail screen |
| `onResult(ESimFlowResult)` | `ESimsFlow` init / `ESimsFlowView` / `ESimOrderDetailsView` | The launch ended, in one of the three cases below | Main | At most once | See the cases below |
| `onLog(G2TLogLevel, String)` | `Gate2Travel.configure` | Every SDK log line, at every level | The thread that logged | Many | No |

`ESimFlowResult` is `G2TFlowResult<String, ESimFlowError>`, an enum with three cases:

| Case | Fires when | Closes the SDK screen |
|:--|:--|:--|
| `.completed(orderId)` | The activation screen confirmed the order and the user tapped **X** | Only the full-screen activation screen. Never the screens pushed on your stack |
| `.failed(error)` | The order failed to confirm and the user tapped **Close** on the error screen, or My eSIMs or an order link could not open without a `userId` | Only the full-screen activation screen |
| `.cancelled` | The user left before the order was handed to you: Back or the swipe-back gesture from the flow's first screen, or your app removing `ESimsFlowView` | Nothing is left to close. The user is already off the SDK screens |

**One outcome per launch.** `onResult` is called at most once per launch, with one case. A launch is one call to `start`, `showMyESims`, `open`, or `showOrderResult` on a fresh `ESimsFlow`, or one SwiftUI view.

**Close in every case.** The SDK never pops the screens it pushed onto your navigation controller. Record the stack depth before you start, switch on the result for your own tracking and reconciling, then call one close function for every case:

```swift
returnDepth = navigationController.viewControllers.count
let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    switch result {
    case .completed(let orderId):
        self?.track(confirmedOrderId: orderId)
    case .failed(let error):
        // The user already saw the error on the SDK screen.
        if let orderId = error.orderId {
            self?.reconcile(orderId: orderId) // The customer may have paid.
        }
    case .cancelled:
        break
    }
    self?.closeESimFlow()
}
esimFlow = flow

private func closeESimFlow() {
    esimFlow = nil
    let stack = navigationController.viewControllers
    guard returnDepth > 0, stack.count > returnDepth else { return }
    navigationController.popToViewController(stack[returnDepth - 1], animated: true)
}
```

The guard makes the one function right for every case. After `.cancelled`, and after a `.failed` that opened nothing, the stack is already at the recorded depth, so it pops nothing. After `.completed` or any other `.failed`, it pops the eSIM screens, or the activation screen a fresh `ESimsFlow` pushed. Show no error alert of your own: the SDK shows every error on its own screens.

There is no per-request response callback. To follow HTTP requests, read the network lines in [`onLog`](#onlog).

The initializers:

```swift
// ESimsFlow, with the strings from configure(localization:) or the bundled ones
public convenience init(
    navigationController: UINavigationController,
    onResult: @escaping (ESimFlowResult) -> Void,
)

// ESimsFlow, with strings for this flow only
public init(
    navigationController: UINavigationController,
    localization: ESimsLocalization,
    onResult: @escaping (ESimFlowResult) -> Void,
)

// ESimsFlowView, each also with a leading localization: ESimsLocalization
public init(
    onProcessPayment: @escaping (String) -> Void,
    onResult: @escaping (ESimFlowResult) -> Void,
)

// ESimOrderDetailsView, each also with localization: ESimsLocalization after orderId
public init(
    orderId: String,
    onResult: @escaping (ESimFlowResult) -> Void,
)
```

`onResult` comes last, so it can be a trailing closure.

---

## Rules for every eSIM callback

**1. Callbacks run on the main thread.** `onProcessPayment` and `onResult` are always called on the main actor. You can update UI in them directly. `onLog` is the exception: see [`onLog`](#onlog).

**2. `.completed` means confirmed.** It is reported only when the activation screen got a confirmed order, on the first try or after **Try Again**. A user who gives up on an order that failed to confirm ends in `.failed` with code `.orderConfirmationFailed`, with the order's ID in `error.orderId`.

**3. Keep one `ESimsFlow` per entry, and keep it alive.** Hold a strong reference to the `ESimsFlow` until the user has left the eSIM screens. Call `showOrderResult(orderId:)` on the instance that ran `start`, `showMyESims` or `open`. Calling `start`, `showMyESims` or `open` with an order link again on the same instance abandons the flow it started before:

- The old screens stay on your stack, but they report nothing. Backing out of them sends no `.cancelled`.
- An activation screen from the old flow that is still on screen gets stuck: its **X** and **Close** do nothing.
- A `showMyESims` call or an order link that is rejected for a missing `userId` also stops a `start` flow running on the same instance.

**4. The hand-off ends `.cancelled`.** Once `onProcessPayment` has received an order, a top-up included, or the activation screen shows, leaving the eSIM screens reports nothing. Between `onProcessPayment` and `showOrderResult(orderId:)` the order is yours: if you never show its result, the launch reports nothing more.

**5. An order still being created when the user leaves is never handed to you.** If the user leaves the flow while **Buy Now** is still creating the order, `onResult(.cancelled)` fires and `onProcessPayment` does not, even when the order is created afterwards.

**6. Many exits report nothing.** None of these calls a closure:

- Back from any SDK screen other than the flow's first one
- Any way out after the hand-off, except **X** and **Close** on the activation screen
- The Install and copy buttons on the activation screen
- The app being killed

Callbacks live in memory only. Never wait for a callback to clean up your own state.

**7. Keep callbacks short and non-throwing.** The closures cannot throw. A crash inside one crashes your app. A slow `onLog` handler blocks the thread that logged, which can be the main thread.

**8. Branch on `code`, never on `message`.** `ESimFlowError.message` is user-facing text in the current language, taken from the SDK strings or from the server. It can change at any time.

---

## What fires when in the eSIM flow

### `start(onProcessPayment:)`: the purchase flow

| What happens | Callback |
|:--|:--|
| The `ESimsFlow` is created before any `configure` succeeded | None. The app stops with a precondition failure. Guard with `ESimsAvailability.isAvailable` |
| The user goes back, or swipes back, from the destination list | `onResult(.cancelled)`. The user is back on your screen |
| The user goes back from any deeper screen | None |
| Loading destinations, plans or details fails | None. The screen shows the error with a retry |
| The user taps **Buy Now** and the order is created | `onProcessPayment(orderId)` |
| The user taps **Buy Now** and creating the order fails | None. The SDK shows an alert with the error over the plan detail screen, titled with the common "Error" text and closed with its "OK" button. The user stays there and can tap **Buy Now** again. The log shows `Order creation failed: <message>` |
| The user goes back from the plan detail screen while the order is being created, and stays in the flow | `onProcessPayment` still fires once the order is created. A failure then shows no alert, only the log line |
| The user leaves the flow while the order is being created | `onResult(.cancelled)`. The order is never handed to you. The log shows `eSIM payment hand-off skipped: the user left the flow while the order was created` |
| After `onProcessPayment`, the user backs out of your payment, then all the way out of the flow | None. The hand-off ended `.cancelled`. The order from `onProcessPayment` stays unpaid |

While the order is being created, a full-screen progress overlay covers the plan detail screen and takes no taps. The **Buy Now** button itself shows no spinner. The system back button and the swipe-back gesture still work.

The destination list shows a My eSIMs section only while it loads, or when the user has at least one eSIM. With a blank `userId` the section never appears, and nothing reports `.failed`. A top-up started from that section behaves as in the next table.

A swipe-back the user lets go of halfway sends nothing. Your app popping the eSIM screens sends `.cancelled` only when the flow's first screen is the one on top, and only before the hand-off. Popping while a deeper screen is on top, after the hand-off, or after an outcome, sends nothing.

### `showMyESims(onProcessPayment:)`: the purchased-eSIMs list

| What happens | Callback |
|:--|:--|
| `userId` was empty or blank at `configure` | `onResult(.failed)` with code `.userIdRequired` and `orderId` `nil`. Nothing opens, and nothing follows |
| The user goes back, or swipes back, from the list | `onResult(.cancelled)` |
| The user goes back from an eSIM's details | None. The list shows again |
| The user taps **Top up** (Active eSIMs only), picks a plan and taps **Buy Now** | `onProcessPayment(orderId)` with a new add-on order ID. A failure shows the SDK's alert, as above |
| After a top-up was handed to you, the user backs out of the list | None |

### `open(_:onProcessPayment:)`: a link into the eSIM screens

Read the link from the URL your app received, from its own scheme, a universal link or a push notification, with `ESimDeepLink(url:)`. It returns `nil` for any URL that is not an eSIM link this SDK version knows. Your app owns the scheme and the domain. The SDK reads only the part from `gate2travel` on, so the same route works under any scheme and behind any path prefix:

| Link | `ESimDeepLink` case | Opens |
|:--|:--|:--|
| `<scheme>://gate2travel/esim/orders/<orderId>` | `.orderDetail(orderId:)` | The order under My eSIMs |
| `<scheme>://gate2travel/esim/orders/<orderId>/success` | `.orderResult(orderId:)` | The activation screen, which confirms the order |
| `https://<your domain>/<any path>/gate2travel/esim/orders/<orderId>` with an optional `/success` | As above | As above |

The route words match in any letter case. The order ID is passed on exactly as it appears in the link.

Open the link on a new `ESimsFlow`, set up like any other entry point. It reports the same way:

| What happens | Callback |
|:--|:--|
| `ESimDeepLink(url:)` returns `nil` | None. There is nothing to open |
| An order link, and `userId` was empty or blank at `configure` | `onResult(.failed)` with code `.userIdRequired` and `orderId` set to the link's order. Nothing opens |
| An order link | None. My eSIMs is pushed, then the order is pushed on top of it once it is found. Back leads to the user's other eSIMs |
| An order link, and the user goes back from the order, then from My eSIMs | `onResult(.cancelled)`, once My eSIMs leaves. Back from the order alone sends nothing |
| An order link, and the order is not in the first five pages of the user's eSIM history, or a page fails to load while the SDK looks for it | None. The SDK shows an alert over the list: "Order not found", "This order couldn't be found among your eSIMs." and **OK**. The list stays on screen, and leaving it is a cancel as above |
| An order link, and the list fails to load | None. The list shows the error with a retry. The order still opens after a retry that succeeds |
| The user taps **Top up** on the opened order, picks a plan and taps **Buy Now** | `onProcessPayment(orderId)` with a new add-on order ID |
| A success link | As for `showOrderResult(orderId:)` on the same instance. On a new `ESimsFlow`, see [`showOrderResult(orderId:)` on a fresh `ESimsFlow`](#showorderresultorderid-on-a-fresh-esimsflow) |

- **Send the success link only once the payment has gone through.** Opening it confirms the order, which is what issues the eSIM.
- **The order link only reads the order**, so it is safe to open again, or long after the purchase.
- No log line marks a link. An order link logs the same lines as `showMyESims`.
- The alert texts are the English ones. They follow the SDK language and your custom `ESimsLocalization`.

### `showOrderResult(orderId:)` after `start`, `showMyESims` or an order link

The activation screen opens full screen, over your navigation controller. It confirms the order as soon as it appears.

| What happens | Callback |
|:--|:--|
| Your payment UI is still presented on the navigation controller | None. The activation screen does not appear and the order is not confirmed. Dismiss your payment UI first, then call `showOrderResult` in the dismissal completion |
| `showOrderResult` is called again while an activation screen is up | None. The second call does nothing |
| The confirmation is loading | None. The screen shows no **X** and no **Close** |
| The order is confirmed | None yet. The screen shows the QR code and, on a compatible device, an **Install** button |
| The user taps **X** | `onResult(.completed(orderId))`, then the activation screen is dismissed without animation |
| A confirmation attempt fails | None. The screen shows **Try Again** and **Close** |
| The user taps **Try Again** | None. The order is confirmed again. There is no limit |
| The user taps **Close** after a failure | `onResult(.failed)` with code `.orderConfirmationFailed` and `orderId` set, then the activation screen is dismissed without animation |

The full-screen activation screen has no Back, so it never reports `.cancelled`. Its only ways out are **X** and **Close**.

The SDK does not check `orderId` before it sends it. Pass the exact ID you received in `onProcessPayment`.

### `showOrderResult(orderId:)` on a fresh `ESimsFlow`

This is the path for reopening a paid order, for example from your order history, on an `ESimsFlow` that never ran `start`, `showMyESims` or an order link. A success link opened on a new `ESimsFlow` takes the same path.

- The activation screen is **pushed** onto your navigation controller, with the back button hidden.
- **X** on a confirmed order reports `.completed(orderId)`. **Close** after a failure reports `.failed` with code `.orderConfirmationFailed` and `orderId` set. The SDK pops nothing: your close function pops the screen in both.
- It never reports `.cancelled` and never calls `onProcessPayment`. If your app takes the screen off its stack before **X** or **Close**, nothing is reported.
- Of the flow log lines, only `eSIM order confirmed`, `Order confirmation failed: <message>` and `eSIM flow failed: the order could not be confirmed` are written for this path. The network lines appear as usual.

### `ESimsFlowView` (SwiftUI)

| Callback | Fires |
|:--|:--|
| `onProcessPayment` | As for `start` |
| `onResult(.completed)` | Never. The view has no activation screen |
| `onResult(.failed)` | Never in this release, for the same reason. An order that could not be created shows the SDK's alert |
| `onResult(.cancelled)` | Once, when the view is removed before an order is handed to you: your sheet closes, the user swipes it down, or your app shows something else in its place |

The view's first screen is the root of its own navigation controller, so it has no Back and no close item. Present it as a sheet the user can swipe down, or give it your own close control.

**Swapping it for `ESimOrderDetailsView` after `onProcessPayment` sends nothing.** The hand-off has already ended its `.cancelled`.

### `ESimOrderDetailsView` (SwiftUI)

The activation screen is the view's first screen. It confirms the order when it appears.

- **X** on a confirmed order reports `.completed(orderId)`. **Close** after a failure reports `.failed` with code `.orderConfirmationFailed` and `orderId` set. The SDK dismisses nothing: close the sheet yourself in both.
- It never reports `.cancelled`: it shows an order already handed to you.
- Removing the view before **X** or **Close**, for example when the user swipes the sheet down, reports nothing.
- Of the flow log lines, only `eSIM order confirmed`, `Order confirmation failed: <message>` and `eSIM flow failed: the order could not be confirmed` are written. The network lines are `Confirm Order` and `eSIM Device Compatibility`.

---

## eSIM `onProcessPayment`

```swift
public func start(onProcessPayment: @escaping (String) -> Void)
public func showMyESims(onProcessPayment: @escaping (String) -> Void)
public func open(_ link: ESimDeepLink, onProcessPayment: @escaping (String) -> Void)
```

Fires on the main thread once the SDK has created the order. The only argument is the order ID. It carries no amount, currency or plan. It is a hand-off in the middle of the flow, not an outcome, so it stays a closure of its own.

- **It fires once per Buy Now tap.** Each **Buy Now** creates a new order. A user who backs out of your payment and taps **Buy Now** again gives you a new order ID. The earlier unpaid order is abandoned.
- **Top-ups use it too.** A top-up creates a new add-on order and arrives here with its own order ID. That includes a top-up started from an order a link opened.
- **The user stays on the plan detail screen.** The progress overlay goes away just before the call. Present your payment UI over the SDK screen.
- **It ends `.cancelled` for the launch.** From here on, only the activation screen reports an outcome.
- **It does not fire for an order created after the user left the flow.**
- **It is not called from `ESimOrderDetailsView`**, from a `showOrderResult` on a fresh `ESimsFlow`, or from a success link.

What to do in it:

1. Store the `orderId` durably.
2. Present your payment UI and take the payment.
3. **Payment succeeded:** dismiss your payment UI. In the dismissal completion, call `showOrderResult(orderId:)` on the same `ESimsFlow`.
4. **Payment failed or cancelled:** there is no SDK call for this. Show your own message. The user is still on the plan detail screen.

No log line marks this moment. The nearest lines are `Purchase initiated: …` (verbose) and `Create Order completed (<status>)` (info).

---

## eSIM `onResult`

```swift
public typealias ESimFlowResult = G2TFlowResult<String, ESimFlowError>

@frozen
public enum G2TFlowResult<Success, Failure> {
    case completed(Success)
    case failed(Failure)
    case cancelled
}
```

Called on the main thread, at most once per launch. Switch on it for tracking and reconciling, then call your one close function for every case, as in [eSIM callbacks at a glance](#esim-callbacks-at-a-glance).

| Entry | What your close function does |
|:--|:--|
| `start` / `showMyESims` / an order link | Pops back to the stack depth you recorded before the flow started. Nothing to pop after `.cancelled` |
| `showOrderResult` or a success link on a fresh `ESimsFlow` | Pops the activation screen |
| `ESimOrderDetailsView` | Closes your sheet |
| `ESimsFlowView` | Closes your sheet. Only `.cancelled` arrives, and the sheet is usually closed already |

In every case, release the `ESimsFlow` and the state you kept for the launch.

### eSIM `.completed`

Reported when the activation screen has confirmed the order and the user taps **X**.

- **The payload is the order ID you passed to `showOrderResult`**, or the one in the success link. It is not a new ID from the server.
- **The order is confirmed.** The eSIM is issued. It does not mean the eSIM is installed: the **Install** button fires nothing, and the user can install later from My eSIMs.
- **Nothing follows it.** Popping the eSIM screens in your close function sends no `.cancelled`.
- **Order of events after `start`, `showMyESims` or an order link:** the `eSIM flow completed` log line, then `onResult(.completed(orderId))`, then the SDK dismisses the activation screen without animation. The destination, plans and detail screens stay on your stack.
- **Never from `ESimsFlowView`**, which has no activation screen.

### eSIM `.failed`

```swift
public struct ESimFlowError: Sendable {
    public let code: ESimErrorCode
    public let message: String
    public let isRetryable: Bool
    public let httpStatusCode: Int?
    public let orderId: String?
}
```

| `code` | Raw value | Reported when | `isRetryable` | `orderId` | What the SDK does |
|:--|:--|:--|:--|:--|:--|
| `.orderConfirmationFailed` | `ORDER_CONFIRMATION_FAILED` | The user tapped **Close** on the activation screen's error state, after any number of **Try Again** | `true` | The order on the screen | Dismisses the full-screen activation screen, as for `.completed`. A pushed one stays for you to pop |
| `.userIdRequired` | `USER_ID_REQUIRED` | `showMyESims` or an order link with an empty or blank `userId` | `false` | The link's order, or `nil` for `showMyESims` | Nothing opens |

- **It is terminal.** Nothing follows it. Your close function pops back exactly as for `.completed`.
- **`orderId` is set when an order exists.** The customer may have paid for it: reconcile that order on your backend. It is `nil` when the failure came before any order existed.
- **Show no alert of your own.** The user already saw the error on the SDK screen and tapped **Close**.
- **`.orderCreationFailed` is no longer sent.** An order that could not be created is told to the user by the SDK, in an alert on the plan detail screen, and ends nothing. The case stays so code that names it still compiles.
- The other `ESimErrorCode` cases are not sent. Always add a `default` branch when you switch over `code`.
- `httpStatusCode` is always `nil` in this release.
- `ESimFlowError` has no public initializer.
- For `.orderConfirmationFailed`, `message` is the error of the last attempt. `.userIdRequired` has an English message meant for developers.

**Never reaches `onResult`:** errors while browsing destinations and plans, device compatibility errors, a failed **Try Again**, and an order that could not be created.

**Where `message` comes from.** The same rules apply to the order-creation alert and to a failed confirmation:

| The server answered | `message` |
|:--|:--|
| Success status, but the result says the call failed | The server's message. With no server message: "Failed to create order" |
| An error status other than 401, 403 or 404 | The server's message, or the SDK's generic error text |
| 401 or 403 | The SDK's "unauthorized" text |
| 404, or the response could not be read | "Failed to create order" |
| No connection | The SDK's "no connection" text |
| Timeout | The SDK's "timeout" text |

So a failed confirmation can also read "Failed to create order". This is one more reason to branch on `code`.

### eSIM `.cancelled`

Reported when the user leaves the eSIM screens before the order was handed to you. These exits count:

- Back, or the swipe-back gesture, from the flow's first screen: the destination list after `start`, the My eSIMs list after `showMyESims` or an order link
- Your app popping the flow's first screen while it is on top
- Your app removing `ESimsFlowView`

Rules:

- **Only before the hand-off.** Once `onProcessPayment` has received an order, or the activation screen shows, nothing is a cancel.
- **Never after `.completed` or `.failed`.**
- **It carries no order ID.** An order created by **Buy Now** and never paid is not reported here. Use the `orderId` you stored in `onProcessPayment`.
- **An order still being created when the user left is never handed to you.** `onProcessPayment` does not follow.
- **The SDK screens are already gone.** The user is back on your screen, so your close function pops nothing. It still releases your `ESimsFlow` and the state you kept for this flow.
- **It never fires** for a `showOrderResult` on a fresh `ESimsFlow`, a success link, or `ESimOrderDetailsView`: those show an order already handed to you.
- **Back from a deeper screen sends nothing.** Neither does your app popping the stack while a deeper screen is on top, or a swipe-back the user lets go of halfway.
- The `eSIM flow cancelled` log line is written just before it.

---

## `onLog`

```swift
public typealias G2TLogHandler = @Sendable (G2TLogLevel, String) -> Void
```

Set it once, in `Gate2Travel.configure(onLog:)`. It receives log lines from the whole SDK.

```swift
try Gate2Travel.configure(
    apiKey: "YOUR_API_KEY",
    environment: G2TServerEnvironment.production,
    sessionId: sessionId,
    userId: userId,
    onLog: { level, message in
        AppLogger.log("[Gate2Travel] [\(level.label)] \(message)")
    },
)
```

**Delivery**
- Levels are `.error`, `.info` and `.verbose`. There is no other level. `level.label` returns `ERROR`, `INFO` or `VERBOSE`.
- `onLog` receives every level, whatever `consoleLevels` says. `consoleLevels` controls only what reaches the Xcode console and Console.app.
- The message has no `[Gate2Travel] [LEVEL]` prefix. Only the console adds it. Add your own, as in the example.
- The payload is the level and the message. There is no tag, timestamp or structured data.
- Nothing is logged before a `configure` call succeeds. A `configure` that throws still sends `Secure session setup failed` (error) to the `onLog` you passed in that call, even though nothing else from that call is stored.

**Thread**
- `onLog` runs synchronously, on the thread that wrote the line.
- Flow and screen lines come from the main thread. Network lines come from background threads.
- Lines can arrive from several threads at once. Make your handler thread-safe, and switch to the main thread before you touch UI.
- A slow handler blocks the thread that logged, which can be the main thread. A crash inside it crashes your app.

**Configuring again.** Each flow and screen keeps the handler that was current when it was created. After a second `configure` call with a new `onLog`, screens that were already open can keep sending lines to the previous handler.

**The message text is diagnostics.** It can change in any release without notice. Do not parse it for app logic. Use the callbacks to drive your app, and use `onLog` for logs, breadcrumbs and health metrics.

### SDK lines

All lines in the tables below are `INFO` unless the level column says otherwise. `<...>` marks a value.

| Level | Message | Meaning |
|:--|:--|:--|
| VERBOSE | `Secure session configured` | `configure` set up the secure connection |
| ERROR | `Secure session setup failed` | `configure` is about to throw |
| INFO | `Gate2Travel configured` | `configure` succeeded |
| VERBOSE | `SDK version: <version>` | Right after the line above |

A successful `configure` logs, in this order: `Secure session configured`, `Gate2Travel configured`, `SDK version: <version>`.

**Configure before you create the `ESimsFlow`.** Each part of a flow keeps the handler that was current when that part was created. After a `configure` in the middle of a flow, some lines can go to the old handler and some to the new one.

### eSIM lines that are useful as events

Flow lines, all on the main thread:

| Level | Message | Meaning |
|:--|:--|:--|
| INFO | `eSIM flow started` | `start` was called |
| INFO | `eSIM My eSIMs entry point started` | `showMyESims` or an order link passed its `userId` check |
| INFO | `Screen: Destination Selection` | The destination list opened |
| INFO | `Screen: Plans List` | The plans list opened |
| VERBOSE | `Destination: <name>` | The destination the user chose |
| INFO | `Screen: Top-up Plans` | The top-up plans list opened |
| VERBOSE | `Top-up for order: <orderId>` | The eSIM being topped up |
| INFO | `Screen: Plan Detail` | The plan detail screen opened |
| VERBOSE | `Plan selected: <plan>, <price>, <data>` | The plan the user opened |
| VERBOSE | `Purchase initiated: <plan>, <price>` | The user tapped **Buy Now** |
| ERROR | `Order creation failed: <message>` | The order could not be created. The SDK shows its alert when the plan detail screen is still open. No callback follows |
| INFO | `eSIM payment hand-off skipped: the user left the flow while the order was created` | The order was created after `.cancelled`, so `onProcessPayment` does not fire |
| INFO | `Screen: Order Result` | The full-screen activation screen opened |
| VERBOSE | `Order completed: <orderId>` | Logged when the full-screen activation screen opens, **before** the confirmation runs. It does not mean the order is confirmed |
| INFO | `eSIM order confirmed` | The activation screen confirmed the order, on every entry point that shows one |
| ERROR | `Order confirmation failed: <message>` | One confirmation attempt failed, on every entry point that shows the activation screen. Nothing is reported until the user taps **Close** |
| INFO | `eSIM flow failed: the order could not be confirmed` | The user tapped **Close** after a failure. Logged just before `onResult(.failed)` with code `.orderConfirmationFailed` |
| INFO | `eSIM flow completed` | Logged just before `onResult(.completed)`, after `start`, `showMyESims` or an order link |
| INFO | `eSIM flow cancelled` | The user left before the hand-off, as listed under [eSIM `.cancelled`](#esim-cancelled). Logged just before `onResult(.cancelled)` |
| INFO | `Screen: My eSIMs List` / `Screen: My eSIM Detail` | My eSIMs screens. An order link logs both when its order opens |
| VERBOSE | `Order: <orderId>` | The eSIM the user, or a link, opened in My eSIMs |
| INFO | `Screen: FAQ Categories` / `Screen: FAQ Category Detail` / `Screen: Info (Welcome read-only)` | FAQ screens |
| VERBOSE | `FAQ category: <name>` | The FAQ category the user opened |

**These have no log line:** the `userIdRequired` rejection, the order-not-found alert of an order link, back navigation from any screen other than the flow's first one, the Install and copy buttons, reading a link with `ESimDeepLink(url:)`, and the screen of a `showOrderResult` or success link on a fresh `ESimsFlow`. That path, like `ESimOrderDetailsView`, logs only `eSIM order confirmed`, `Order confirmation failed: <message>` and `eSIM flow failed: the order could not be confirmed`.

### eSIM request names

Each HTTP request has a name, used in the network lines below: `eSIM Countries`, `eSIM Regions`, `eSIM Product Search`, `eSIM Filters`, `eSIM Product Detail`, `eSIM Order History`, `eSIM Order Detail`, `eSIM Terms`, `eSIM Accept Terms`, `eSIM FAQ`, `eSIM Device Compatibility`, `Create Order`, `Confirm Order`, and `Merchant Settings` for the destination list banners.

### Network lines

Each HTTP request the SDK sends logs these lines, on a background thread:

| Level | Message | Meaning |
|:--|:--|:--|
| INFO | `<name> started` | The request is being sent |
| INFO | `<name> completed (<status>)` | The server answered with a 2xx status |
| ERROR | `<name> failed (<status>)` | The server answered with another status. `0` means the response could not be read as HTTP |
| ERROR | `<name> decoding failed` | The response body could not be read. Logged after a `completed` line |

Read the network lines with care:

- **`completed (200)` is not success.** The server can answer 2xx with an error in the result. The SDK treats that as a failure, but the line still reads `completed`, and no failure line follows. `Confirm Order completed (200)` does not prove the order was confirmed.
- **No answer, no closing line.** A request that fails before the server answers (no connection, timeout, cancelled) logs only `<name> started`.
- **No line at all** when the request cannot be built.
- **No pairing.** Lines carry no request ID, URL or duration. Two requests with the same name at the same time cannot be told apart.
- **No automatic retries.** Each line set is one HTTP attempt. A **Try Again** tap is a new request with its own `started` line.

---

## eSIM analytics recipe

Map each result case to an event, then close the flow the same way for every case. Your own payment step adds the events the SDK cannot send.

```swift
import Gate2TravelSDK
import UIKit

protocol Analytics {
    func track(_ event: String, _ properties: [String: String])
}

@MainActor
final class ESimPurchaseCoordinator {
    private let analytics: Analytics
    private let navigationController: UINavigationController
    private var flow: ESimsFlow?
    private var returnDepth = 0

    init(analytics: Analytics, navigationController: UINavigationController) {
        self.analytics = analytics
        self.navigationController = navigationController
    }

    func startPurchase() {
        guard ESimsAvailability.isAvailable else { return }
        returnDepth = navigationController.viewControllers.count

        let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
            self?.handle(result)
        }
        self.flow = flow

        analytics.track("esim_flow_opened", ["entry": "purchase"])
        flow.start(onProcessPayment: { [weak self] orderId in
            self?.handlePaymentRequested(orderId: orderId)
        })
    }

    private func handlePaymentRequested(orderId: String) {
        analytics.track("esim_payment_requested", ["order_id": orderId])
        Task { [weak self] in
            // Your payment step: store orderId, take the payment,
            // and dismiss your payment UI before it returns.
            let paid = await MyPayments.pay(orderId: orderId)
            self?.handlePaymentResult(orderId: orderId, paid: paid)
        }
    }

    private func handlePaymentResult(orderId: String, paid: Bool) {
        guard paid else {
            analytics.track("esim_payment_failed", ["order_id": orderId])
            return
        }
        analytics.track("esim_payment_succeeded", ["order_id": orderId])
        flow?.showOrderResult(orderId: orderId)
    }

    private func handle(_ result: ESimFlowResult) {
        switch result {
        case .completed(let orderId):
            analytics.track("esim_order_confirmed", ["order_id": orderId])
        case .failed(let error):
            track(error)
        case .cancelled:
            analytics.track("esim_flow_cancelled", ["entry": "purchase"])
        }
        close()
    }

    private func track(_ error: ESimFlowError) {
        var properties = [
            "code": error.code.rawValue,
            "retryable": String(error.isRetryable),
        ]
        if let orderId = error.orderId {
            // An order exists and may be paid for: reconcile it on your backend.
            properties["order_id"] = orderId
        }
        switch error.code {
        case .orderConfirmationFailed:
            analytics.track("esim_order_unconfirmed", properties)
        default:
            analytics.track("esim_flow_failed", properties)
        }
    }

    private func close() {
        // One close for every case. After .cancelled the stack is already back, so it pops nothing.
        let stack = navigationController.viewControllers
        if returnDepth > 0, stack.count > returnDepth {
            navigationController.popToViewController(stack[returnDepth - 1], animated: true)
        }
        flow = nil
    }
}
```

Keep a strong reference to the coordinator while the eSIM screens are open.

| Event | Source | Meaning |
|:--|:--|:--|
| `esim_flow_opened` | Your call to `start` | The user opened the eSIM store |
| `esim_payment_requested` | `onProcessPayment` | Order created. Your payment step begins |
| `esim_payment_succeeded` / `esim_payment_failed` | Your payment step | The SDK does not know about payment outcomes |
| `esim_order_confirmed` | `.completed` | The order is confirmed and the eSIM is issued, and the user left the activation screen |
| `esim_order_unconfirmed` | `.failed`, code `.orderConfirmationFailed` | The order failed to confirm and the user gave up. `order_id` is set: reconcile this order on your backend |
| `esim_flow_cancelled` | `.cancelled` | The user left the store before an order was handed to you |
| `esim_flow_failed` | `.failed`, other codes | For example `USER_ID_REQUIRED` from `showMyESims` or an order link |

What these events cannot tell you:

- **Whether the user installed the eSIM.** The **Install** button fires nothing. Users can also install later from My eSIMs.
- **Which unpaid order was abandoned.** No result reports an order that was handed to you and never paid. Pair the last `esim_payment_requested` with no `esim_payment_succeeded`.
- **Orders that failed to be created.** The SDK tells the user itself and reports nothing. The `Order creation failed: …` log line is the only trace.
- **Exits that report nothing:** the app being killed, the user leaving after the hand-off, or your own app taking the eSIM screens off the stack while a deeper screen is on top. A launch with `esim_flow_opened` and none of `esim_order_confirmed`, `esim_order_unconfirmed` or `esim_flow_cancelled` ended one of these ways.

---

## Personal data

The callbacks carry only the order ID, in `onProcessPayment`, `.completed(orderId)` and `ESimFlowError.orderId`.

`onLog` does contain:

- order IDs, at verbose level (`Top-up for order`, `Order completed`, `Order`)
- the destination, plan name, data amount and price
- the FAQ category name
- server error messages, passed through unchanged

`onLog` never contains:

- the API key, `sessionId` or `userId`;
- request headers, URLs or bodies;
- card data.

Console output from `consoleLevels` is written unredacted. In release builds, keep `consoleLevels` at `[]` or `[.error]`.

Check these against your own logging and analytics policies before you forward `onLog` to a third party. Keep `userId` and `sessionId` out of your analytics events.

---

## Upgrading from 1.x

Version 2.0 gives every launch exactly one outcome, reported through one closure, `onResult`. Its argument is a `G2TFlowResult` you switch on: `.completed`, `.failed` or `.cancelled`. Handle it the same way for every product:

1. Record `navigationController.viewControllers.count` before you start the flow.
2. In `onResult`, switch on the result for your tracking and reconciling. In `.failed`, reconcile `error.orderId` when it is set: the customer may have paid.
3. Then call one close function for every case. It pops back to the recorded depth only when the depth is above zero and the stack is deeper than it. After Back the stack is already there, so it pops nothing. Where a call pops back on its own before it reports, the steps below say so, and you pop nothing there.
4. Show no error alerts of your own. The SDK shows every error on its own screens.

`onProcessPayment` is a hand-off in the middle of the flow, not an outcome, so it stays a closure of its own. The steps below are what your code has to change.

### eSIM: `ESimsFlow`, `ESimsFlowView` and `ESimOrderDetailsView`

**1. Replace `onComplete` and `onFail` with one `onResult`.** It comes last, so it can be a trailing closure. The 1.x initializers are gone, so code that calls them no longer compiles.

| 1.x | 2.0 |
|:--|:--|
| `ESimsFlow(navigationController:onComplete:onFail:)` | `ESimsFlow(navigationController:onResult:)` |
| `ESimsFlow(navigationController:onComplete:onFail:localization:)` | `ESimsFlow(navigationController:localization:onResult:)` |
| `ESimsFlowView(onComplete:onProcessPayment:onFail:)` | `ESimsFlowView(onProcessPayment:onResult:)` |
| `ESimsFlowView(localization:onComplete:onProcessPayment:onFail:)` | `ESimsFlowView(localization:onProcessPayment:onResult:)` |
| `ESimOrderDetailsView(orderId:onComplete:onFail:)` | `ESimOrderDetailsView(orderId:onResult:)` |
| `ESimOrderDetailsView(orderId:localization:onComplete:onFail:)` | `ESimOrderDetailsView(orderId:localization:onResult:)` |

`onComplete(orderId)` becomes `.completed(orderId)` and `onFail(error)` becomes `.failed(error)`. `.cancelled` is new: the user went back from the flow's first screen before the order was handed to you. `ESimFlowResult` is `G2TFlowResult<String, ESimFlowError>`. `start`, `showMyESims`, `open` and `showOrderResult` are unchanged.

**2. Close the flow in every case.** One switch, then one close function:

```swift
returnDepth = navigationController.viewControllers.count
let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    switch result {
    case .completed(let orderId):
        self?.track(confirmedOrderId: orderId)
    case .failed(let error):
        if let orderId = error.orderId {
            self?.reconcile(orderId: orderId) // The customer may have paid.
        }
    case .cancelled:
        break
    }
    self?.closeESimFlow()
}
```

`closeESimFlow()` releases the flow and pops back to `returnDepth` when the stack is deeper than it. After `.cancelled` the user is already back, so it pops nothing. For `ESimOrderDetailsView` and `ESimsFlowView`, close your sheet in every case. `ESimOrderDetailsView` never reports `.cancelled`.

**3. Remove your error alerts.** The SDK shows every error on its own screens: an alert on the plan detail screen when an order cannot be created, **Try Again** and **Close** when it cannot be confirmed. An alert of yours that does not close the flow leaves the user on the screens under it. `.orderCreationFailed` is no longer sent; the case stays in `ESimErrorCode`, so a `switch` that names it still compiles.

**4. Close after a failed confirmation is now `.failed`, once.** In 1.x, **Close** on a failed activation screen called `onComplete`, and `onFail` fired on every failed attempt while **Try Again** was still on offer. In 2.0 a failed attempt reports nothing, and **Close** reports `.failed` with code `.orderConfirmationFailed` once, with `error.orderId` set: reconcile that order.

**New in 2.0:** the `.cancelled` case, order links, read with `ESimDeepLink(url:)` and opened with `open(_:onProcessPayment:)`, and the "Order not found" alert for an order link whose order is missing. A custom `ESimsLocalization` keeps compiling: the alert's three strings, `myEsimsLinkedOrderNotFoundTitle`, `myEsimsLinkedOrderNotFoundMessage` and `myEsimsLinkedOrderNotFoundDismiss`, have English defaults. Implement them to translate the alert.
