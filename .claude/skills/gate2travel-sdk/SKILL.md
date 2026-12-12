---
name: gate2travel-sdk
description: Use when installing, configuring, integrating the eSIM flows of, handling payment callbacks for, or debugging the Gate2Travel SDK in this app.
---

# Gate2Travel eSIM SDK

The SDK ships three frameworks (`Gate2TravelCore`, `Gate2TravelESims`, `Gate2TravelSDK`) from the private repo `https://github.com/gate2-travel/ios-pashabank.git`. App code imports only `Gate2TravelSDK`. The SDK owns all eSIM screens; the app configures it, opens a flow on its own `UINavigationController`, takes payment, and reports success.

References:
- [references/api.md](references/api.md): every public signature.
- [references/troubleshooting.md](references/troubleshooting.md): symptom, cause, confirmation, fix.
- The integration guide `README.md` in the SDK repository.

Code style for every snippet you write: full type names (never `.init(`), trailing commas in multi-line argument lists, `let` unless mutation is needed.

## (a) Install

Check first: search the project for `ios-pashabank` in `Package.resolved` / `project.pbxproj`, or for `Gate2Travel*.xcframework`. If found, skip to (b).

Swift Package Manager:
1. Add package `https://github.com/gate2-travel/ios-pashabank.git`, rule "Up to Next Major" from the version the team gives you.
2. Add product `Gate2TravelSDK` to the app target. In `Package.swift`: `.product(name: "Gate2TravelSDK", package: "ios-pashabank")`.
3. If resolution fails with authentication errors, tell the user to add a GitHub account with repo access in Xcode > Settings > Accounts (CI: SSH key or credential helper). You cannot fix this in code.

Manual XCFrameworks:
1. Get the three `.xcframework.zip` files from the release page `https://github.com/gate2-travel/ios-pashabank/releases/tag/v<version>` (under **Assets**) or the repo's `Frameworks/` folder at tag `v<version>`, and unzip them.
2. Add all three to the app target; set each to **Embed & Sign** under Frameworks, Libraries, and Embedded Content. All three must come from the same release.

Both paths:
- Ensure `InterVariable.ttf` (Inter, free from https://rsms.me/inter/) is in the app target and listed under `UIAppFonts`. Missing font is not fatal (system font fallback) but mismatches the design.
- Apart from `UIAppFonts`, no Info.plist keys or entitlements are needed. Minimum iOS 15.0.

## (b) Configure

1. Find where the app knows the signed-in user (launch, login, session refresh). Call configure there, on the main thread:

```swift
import Gate2TravelSDK

do {
    try Gate2Travel.configure(
        apiKey: apiKey,
        environment: .production,
        sessionId: sessionId,
        userId: userId,
        consoleLevels: [.error],
        onLog: { level, message in
            AppLogger.log("[Gate2Travel] [\(level.label)] \(message)")
        },
    )
} catch {
    AppLogger.log("Gate2Travel configure failed: \(error)")
}
```

2. Use the API key that matches `environment` (`.staging` for test builds, `.production` for release). Never hardcode a key in source control if the project has a secrets mechanism; use it.
3. Pass a real non-blank `userId`. My eSIMs and top-up require it.
4. Re-call `configure` on login, logout or user change. A call that throws stores nothing, so the previous configuration and `isConfigured` stay as they were; log the error in the `catch` block.
5. For in-app language switching, pass `language: { currentLanguage }` returning a `G2TLanguage` (`.english`, `.russian`, `.azerbaijani`). Pass it on every `configure` call: a call without it returns to system-locale detection (az/ru, otherwise English).
6. Optional: `Gate2Travel.setAppearance(.light | .dark | .adaptive)` before or after configure.
7. Optional: `Gate2Travel.setTextSizes(.xSmall ... .accessibility2)` before or after configure, to cap the device text size on SDK screens. One size (`.xLarge ... .xLarge`) pins it, for an app with its own text size setting. Default: every size.
8. Optional: `Gate2Travel.setAccentColor(UIColor)` before or after configure, to draw buttons, links and selected states in the app's accent; `nil` returns to the build's accent.
9. Custom strings, if needed: pass them once with `localization: DefaultSDKLocalization(common: DefaultCommonLocalization(), esims: MyESimsLocalization())`, on every `configure` call (a call without it returns to the bundled strings).

## (c) Integrate the flows

Always:
- Gate every entry point on `ESimsAvailability.isAvailable` (crash otherwise). Optionally also `ESimsAvailability.isDeviceESimCapable` (false on Simulator).
- Store the `ESimsFlow` in a property of a `@MainActor` owner (view controller or coordinator).
- Record `navigationController.viewControllers.count` before starting. The SDK does not pop its pushed screens.
- Every initializer takes one outcome closure, last so it can trail: `ESimsFlow(navigationController:onResult:)` (a variant takes `localization:` before `onResult:`). `onResult(ESimFlowResult)` is called at most once per launch; `ESimFlowResult` is `G2TFlowResult<String, ESimFlowError>`.
  - `.completed(orderId)`: the activation screen confirmed the order and the user tapped X. The eSIM is issued.
  - `.failed(error)`: terminal. Close on the activation screen's error state (`.orderConfirmationFailed`), or My eSIMs / an order link without a `userId` (`.userIdRequired`). `error.orderId` is set when an order exists: reconcile it. Never add an alert: the SDK already showed the error.
  - `.cancelled`: the user left before the order was handed over, by Back or swipe-back from the first screen (the destination list or the My eSIMs list). The SDK screens are already gone. It carries no order ID.
- In `onResult`, switch on the result for tracking and reconciling, then call ONE close function for every case. It releases the flow and pops back to the recorded depth, guarded by `returnDepth > 0 && stack.count > returnDepth`, so after `.cancelled` it pops nothing.
- After `onProcessPayment` has an order (a top-up included), leaving the eSIM screens reports nothing. `onProcessPayment` is a mid-flow hand-off, not an outcome. An order still being created when the user leaves is never handed over.

Buy flow (UIKit):

```swift
guard let navigationController else { return }
returnDepth = navigationController.viewControllers.count
let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    switch result {
    case .completed(let orderId):
        self?.trackESimIssued(orderId: orderId)
    case .failed(let error):
        self?.handleESimError(error) // reconcile error.orderId when set; no alert
    case .cancelled:
        break
    }
    self?.closeESimFlow()
}
esimFlow = flow
flow.start(onProcessPayment: { [weak self] orderId in
    self?.pay(orderId: orderId)
})
```

```swift
// One close for every result.
private func closeESimFlow() {
    esimFlow = nil
    guard let navigationController else { return }
    let stack = navigationController.viewControllers
    guard returnDepth > 0, stack.count > returnDepth else { return }
    navigationController.popToViewController(stack[returnDepth - 1], animated: true)
}
```

My eSIMs (orders / profile entry): same setup, then `flow.showMyESims(onProcessPayment:)`. Its payment callback fires for top-ups; wire it to the same payment function. Only offer the entry when `userId` is non-blank.

Reopen a paid order (order history): create a fresh `ESimsFlow` and call `flow.showOrderResult(orderId:)`. It pushes the activation screen with the back button hidden; the same close function pops it. It never reports `.cancelled`.

Links (own scheme, universal link, push): `guard let link = ESimDeepLink(url: url) else { return }` (nil for any URL that is not an eSIM link), then `flow.open(link, onProcessPayment:)` on a fresh `ESimsFlow` set up as above. `.orderDetail(orderId:)` (`.../gate2travel/esim/orders/<orderId>`) pushes My eSIMs and that order, needs a non-blank `userId` (else `.failed` with `.userIdRequired` and the link's `orderId`), and its payment callback fires for top-ups. When the order is not found, the SDK shows an "Order not found" alert over the list and reports nothing. `.orderResult(orderId:)` (`.../success`) behaves as `showOrderResult` and confirms the order, so send it only after payment.

SwiftUI:
- Present `ESimsFlowView(onProcessPayment:onResult:)` in a `.sheet` (its first screen has no close button). It reports `.cancelled` once when removed before an order is handed over, and never `.completed` or `.failed` (it has no activation screen).
- After payment succeeds, switch the sheet content to `ESimOrderDetailsView(orderId:onResult:)` for that order ID. The swap sends nothing. It never reports `.cancelled`.
- For both views, close the sheet in `onResult` for every case.
- Both views also take `localization:` (first argument for `ESimsFlowView`, after `orderId` for `ESimOrderDetailsView`).
- There is no SwiftUI My eSIMs view; wrap a `UINavigationController` in a `UIViewControllerRepresentable` and call `showMyESims` on an `ESimsFlow`.

Error handling in `.failed`:
- `.orderConfirmationFailed`: the user gave up on an order that failed to confirm. Reconcile `error.orderId` on the app's backend; the close function then pops the eSIM screens.
- `.userIdRequired`: developer error (`showMyESims` or an order link with a blank `userId`); fix configuration.
- Never add an error alert: `.orderCreationFailed` is no longer sent, the SDK shows its own alert on plan detail, and it shows confirmation errors on the activation screen.
- Always add a `default` branch. `httpStatusCode` is always nil. `ESimFlowError` has no public init, so unit tests should target the app's own handler logic.

Custom strings: implement `ESimsLocalization`. Prefer passing it once through `configure(localization:)`; every `ESimsFlow`, `ESimsFlowView` and `ESimOrderDetailsView` created without a `localization` argument uses it. A `localization:` argument on one entry point wins for that entry point. The `common` part covers only a few shared texts (it also titles the SDK's order-creation alert); keep `DefaultCommonLocalization()`.

## (d) Payment handoff

1. `onProcessPayment(orderId)` arrives on the main thread after the SDK created the order. If the order cannot be created, the SDK shows an alert on plan detail and no callback fires.
2. Run the app's payment provider for that `orderId`.
3. Success: dismiss the app's payment UI, then in the dismissal completion, on the main actor, call `showOrderResult(orderId:)` on the same `ESimsFlow` instance that ran `start` / `showMyESims`. While the payment UI is still presented, the activation screen does not appear and the order is not confirmed.
4. Failure or cancel: show the app's own message; do nothing in the SDK (no API exists). The user stays on plan detail; **Buy Now** again creates a new order ID.
5. X on a confirmed order reports `.completed(orderId)`. When confirming fails, the screen offers **Try Again** / **Close**; Close reports `.failed` with `.orderConfirmationFailed` and `orderId`. In both, the SDK dismisses the activation screen; the close function pops the eSIM screens.

```swift
private func pay(orderId: String) {
    Task { [weak self] in
        // Must dismiss the payment UI before it returns.
        let paid = await PaymentService.shared.pay(orderId: orderId)
        guard let self else { return }
        if paid {
            self.esimFlow?.showOrderResult(orderId: orderId)
        } else {
            self.showPaymentFailedAlert()
        }
    }
}
```

Never call `showOrderResult` before payment completes: the activation screen then shows the error with **Try Again** / **Close**.

## (e) Debug

Follow in order:

1. **Turn on full logs.** Temporarily set `consoleLevels: [.error, .info, .verbose]` and make sure `onLog` forwards to something you can read. Ask the user to reproduce and paste the `[Gate2Travel]` lines (Xcode console, or Console.app filtered by subsystem `com.gate2travel.sdk`).
2. **Classify the failure:**
   - Crash before any SDK log → install issue (dyld / embed) or flow created before configure.
   - Build error "extra arguments 'onComplete', 'onFail'" or "missing argument for parameter 'onResult'" → 1.x integration; see "Upgrading from 1.x" below.
   - No "Gate2Travel configured" line → `configure` not reached or threw.
   - `[ERROR] ... failed (401)` / `(403)` → API key vs environment mismatch.
   - `[ERROR] ... decoding failed` or 5xx → backend side; collect log, version, environment for support.
   - `... started` with no matching `completed` / `failed` → the request failed before the server answered (connection, timeout, TLS).
   - `Order creation failed` → the SDK already showed its alert; check the `Create Order` status line.
   - `Order confirmation failed` → payment not settled or wrong order ID; see (d).
   - `Screen: Order Result` with no `Confirm Order started` after it → the payment UI was still presented when `showOrderResult` ran; see (d) step 3.
   - `.failed` with `USER_ID_REQUIRED` → blank `userId`.
   - `eSIM payment hand-off skipped` → the user left the flow while the order was being created; expected.
   - Navigation leftovers or missing screens → owner lifetime and the one close function in `onResult`, see (c).
3. **Map symptom → cause → fix** with [references/troubleshooting.md](references/troubleshooting.md). Confirm the cause in code or logs before changing anything.
4. **Fix, then reduce logging** back to `[]` or `[.error]` for release.
5. If the cause is outside the app (backend errors, configure throwing), stop and give the user a support summary: `Gate2Travel.version`, environment, the log excerpt, and the `ESimErrorCode` raw value, `message` and `orderId`.

## Upgrading from 1.x

When the project still uses a 1.x integration, move it to this pattern:

1. Replace `onComplete:` and `onFail:` with one `onResult:`, last, on every initializer: `ESimsFlow(navigationController:onComplete:onFail:)` → `ESimsFlow(navigationController:onResult:)`; with strings, `ESimsFlow(navigationController:onComplete:onFail:localization:)` → `ESimsFlow(navigationController:localization:onResult:)`; `ESimsFlowView(onComplete:onProcessPayment:onFail:)` → `ESimsFlowView(onProcessPayment:onResult:)` (also with a leading `localization:`); `ESimOrderDetailsView(orderId:onComplete:onFail:)` → `ESimOrderDetailsView(orderId:onResult:)` (also with `localization:` after `orderId`). `onProcessPayment` and the `ESimsFlow` methods are unchanged.
2. In `onResult`, switch: `.completed(orderId)` for what `onComplete` did, `.failed(error)` for what `onFail` did (reconcile `error.orderId` when set), `.cancelled` (new) needs nothing of its own. Then call one close function for every case that pops back to the depth recorded before `start`, guarded by `returnDepth > 0 && stack.count > returnDepth` (see the README's Quick start). For the SwiftUI views, close the sheet in every case.
3. Delete error alerts shown from `onFail`: the SDK already showed the error on its own screen.
4. Delete code that waits for `onComplete` after a failed confirmation: **Close** there is now `.failed` with `.orderConfirmationFailed`, once, with `error.orderId` set.

## Callbacks and events

For what fires when, per entry point and user action, with every log line and an analytics recipe, read [docs/callbacks-and-events.md](../../../docs/callbacks-and-events.md) in the SDK repository.

**`ESimsFlow` and the eSIM SwiftUI views.** Two closures per entry point, both on the main thread: `onProcessPayment` (the hand-off to your payment, mid-flow) and `onResult(ESimFlowResult)` (how the launch ended). `ESimFlowResult` is `G2TFlowResult<String, ESimFlowError>`: `.completed(orderId)`, `.failed(error)` or `.cancelled`. `onResult` is called at most once per launch. The SDK never pops the screens it pushed onto your stack.

| Callback | Set on | Fires when | Per launch |
|:--|:--|:--|:--|
| `onProcessPayment(String)` | `start` / `showMyESims` / `open` / `ESimsFlowView` | **Buy Now** created an order, for a purchase or a top-up. Not for an order created after the user left | Once per **Buy Now**, no limit. Each one is a new order ID |
| `onResult(.completed(orderId))` | `ESimsFlow` init / `ESimOrderDetailsView` | The activation screen confirmed the order and the user tapped **X**. Never from `ESimsFlowView` | At most once |
| `onResult(.failed(error))` | `ESimsFlow` init / `ESimOrderDetailsView` | `.orderConfirmationFailed`: **Close** on the activation screen's error state, after any number of **Try Again**. `.userIdRequired`: My eSIMs or an order link with a blank `userId` | At most once, terminal |
| `onResult(.cancelled)` | `ESimsFlow` init / `ESimsFlowView` | The user left before the order was handed over: Back or swipe-back from the flow's first screen (the destination list or the My eSIMs list), or the host removing `ESimsFlowView`. Never from `ESimOrderDetailsView` or a fresh `showOrderResult` | At most once, only before the hand-off |

Initializers, `onResult` last so it can trail: `ESimsFlow(navigationController:onResult:)` and `ESimsFlow(navigationController:localization:onResult:)`, `ESimsFlowView(onProcessPayment:onResult:)` (also with a leading `localization:`), `ESimOrderDetailsView(orderId:onResult:)` (also with `localization:` after `orderId`).

Rules:
- Record `navigationController.viewControllers.count` before starting. In `onResult`, switch on the result for tracking and reconciling, then call ONE close function for every case. It releases the flow and pops back to the recorded depth, guarded by `depth > 0 && count > depth`. After `.cancelled` (and a `.userIdRequired` that opened nothing) it pops nothing; after `.completed` or `.failed` it pops the eSIM screens, or the activation screen a fresh `ESimsFlow` pushed. For `ESimOrderDetailsView` and `ESimsFlowView`, the close function closes the sheet.
- Store the `orderId` from `onProcessPayment` durably before you charge. After a successful payment, dismiss your payment UI, then call `showOrderResult(orderId:)` with that exact ID on the same `ESimsFlow`, in the dismissal completion.
- Payment failed or cancelled: show your own message. There is no SDK call. **Buy Now** again creates a new order ID.
- The hand-off ends `.cancelled`: after `onProcessPayment` (or once the activation screen shows), leaving reports nothing. An order still being created when the user leaves is never handed over.
- `.failed`: `error.orderId` is set when an order exists (a failed confirmation, an order link): the customer may have paid, so reconcile it. `.userIdRequired` → fix the configuration. Branch on `code`, never on `message`, and always add a `default` branch. Show no alert: the SDK already showed the error.
- Order creation failures never reach the app: the SDK shows an alert on the plan detail screen and the user can buy again. `.orderCreationFailed` is no longer sent.
- An order link whose order is not found shows the SDK's "Order not found" alert over My eSIMs and reports nothing.
- `.cancelled` carries no order ID. The SDK screens are already gone.
- Nothing is reported for Back from a deeper screen, the Install and copy buttons, or the app being killed. Never wait for a callback to clean up.
- Links: `ESimDeepLink(url:)` returns `nil` for other URLs. Open the link on a new `ESimsFlow` with `open(_:onProcessPayment:)`. Send the `/success` link only after the payment went through: opening it confirms the order.

Event-like log lines (diagnostics only): `eSIM flow started`, `eSIM My eSIMs entry point started`, `Screen: <name>`, `Purchase initiated: …` (verbose, **Buy Now**), `Order creation failed: …` (error, the SDK's alert), `eSIM payment hand-off skipped: …` (an order created after the user left), `Order completed: <orderId>` (verbose, when the full-screen activation screen opens, before it confirms), `eSIM order confirmed`, `Order confirmation failed: …` (error, per failed attempt), `eSIM flow failed: the order could not be confirmed` (just before `.failed`), `eSIM flow completed` (just before `.completed`), `eSIM flow cancelled` (just before `.cancelled`).

`onLog(G2TLogLevel, String)`, set once in `Gate2Travel.configure(onLog:)`: receives every level whatever `consoleLevels` says, synchronously on the thread that logged (network lines on background threads), as a bare message with no structured data. Make it thread-safe and fast. Never parse the message text for app logic: it can change in any release.

Network lines: `<name> started`, `<name> completed (<status>)` (2xx), `<name> failed (<status>)`, `<name> decoding failed`. `completed (200)` is not success, and a request with no answer logs only `started`.
