# Gate2Travel eSIM SDK for iOS

Version 2.1.0

The Gate2Travel SDK adds a complete eSIM store to your iOS app: destination search, data plans, purchase, activation (QR code and direct install), the user's purchased eSIMs, and top-ups. The SDK owns every screen. Your app configures it, opens a flow on your navigation controller, takes the payment, and receives the result through callbacks.

## Contents

1. [Overview](#1-overview)
2. [Requirements](#2-requirements)
3. [Installation](#3-installation)
4. [Quick start](#4-quick-start)
5. [Configuration](#5-configuration)
6. [The eSIM flow](#6-the-esim-flow)
7. [Payment handoff](#7-payment-handoff)
8. [Appearance](#8-appearance)
9. [Localization](#9-localization)
10. [Logging and debugging](#10-logging-and-debugging)
11. [Troubleshooting](#11-troubleshooting)
12. [Upgrading from 1.x](#12-upgrading-from-1x)
13. [Support](#13-support)

Reference: [Callbacks and events](docs/callbacks-and-events.md), every callback and log event with what fires when.

---

## 1. Overview

| Module | What it contains |
|--------|------------------|
| `Gate2TravelSDK` | The module you import. Configuration, appearance, and re-exports of the two modules below. |
| `Gate2TravelCore` | Networking, theme, localization, shared UI. |
| `Gate2TravelESims` | The eSIM screens and their public entry points. |

Your code needs a single import:

```swift
import Gate2TravelSDK
```

The SDK never collects card details. It creates the order, hands your app the order ID, and waits for you to report that the payment succeeded.

---

## 2. Requirements

| Requirement | Value |
|-------------|-------|
| iOS | 15.0+ |
| Swift Package Manager | swift-tools-version 5.9+ |
| Network | Internet connection |
| Navigation | A `UINavigationController` owned by your app |

The frameworks are dynamic and support device (arm64) and Simulator (arm64, x86_64).

Apart from the font entry below, no Info.plist keys and no entitlements are required. Activation uses Apple's public eSIM setup link on iOS 17.4+ and opens Settings on earlier versions.

### Font

The SDK screens use the **Inter Variable** font (`InterVariable.ttf`, PostScript name `InterVariable`). The font file is not inside the frameworks. Add it to your app target and list it under **Fonts provided by application** (`UIAppFonts`) in your Info.plist. Inter is free under the SIL Open Font License; download it from https://rsms.me/inter/ (the variable font file in the download is `InterVariable.ttf`). Without it, the SDK falls back to the system font: nothing breaks, but the screens will not match the design.

---

## 3. Installation

The SDK is distributed from a private GitHub repository:

```
https://github.com/gate2-travel/ios-pashabank.git
```

Use one of the two paths below. Both give you the same three frameworks.

### 3.1 Swift Package Manager

1. Make sure Xcode can reach the private repository: **Xcode > Settings > Accounts**, add the GitHub account that was given access to `gate2-travel/ios-pashabank`. On CI, provide an SSH key or a Git credential helper for the same account.
2. **File > Add Package Dependencies...**
3. Enter `https://github.com/gate2-travel/ios-pashabank.git`.
4. Choose a version rule, for example **Up to Next Major Version** from `2.1.0`.
5. Add the product **Gate2TravelSDK** to your app target.

In a `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/gate2-travel/ios-pashabank.git", from: "2.1.0"),
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "Gate2TravelSDK", package: "ios-pashabank"),
        ],
    ),
]
```

Release tags are named `v<version>`, for example `v2.1.0`.

### 3.2 Manual XCFrameworks

1. Open the release page for the version you want, for example https://github.com/gate2-travel/ios-pashabank/releases/tag/v2.1.0, and download the three files under **Assets**. The same files are in the repository's `Frameworks` folder at that tag.
2. Unzip all three archives:
   - `Gate2TravelCore.xcframework.zip`
   - `Gate2TravelESims.xcframework.zip`
   - `Gate2TravelSDK.xcframework.zip`
3. Drag the three `.xcframework` folders into your Xcode project. In the dialog, tick **Copy items if needed** and select your app target.
4. Open your app target > **General** > **Frameworks, Libraries, and Embedded Content**. Set all three frameworks to **Embed & Sign**.
5. Add `import Gate2TravelSDK` in your code.

All three frameworks are required, and they must come from the same release. To upgrade, replace all three at once.

**Embed & Sign is required.** The frameworks are dynamic. With **Do Not Embed**, the app builds but crashes at launch with `dyld: Library not loaded: @rpath/Gate2Travel...`.

---

## 4. Quick start

```swift
import Gate2TravelSDK
import UIKit

// 1. Configure once, on the main thread, for example at app launch or after login.
do {
    try Gate2Travel.configure(
        apiKey: "your-api-key",
        environment: .production,
        sessionId: currentSessionId,
        userId: currentUserId,
    )
} catch {
    print("Gate2Travel configuration failed: \(error)")
}

// 2. Open the eSIM store from a screen inside your UINavigationController.
@MainActor
final class TravelViewController: UIViewController {
    private var esimFlow: ESimsFlow?
    private var returnDepth = 0

    @objc private func buyESimTapped() {
        guard ESimsAvailability.isAvailable, let navigationController else { return }
        returnDepth = navigationController.viewControllers.count

        let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
            self?.handle(result)
        }
        esimFlow = flow

        flow.start(onProcessPayment: { [weak self] orderId in
            self?.pay(orderId: orderId)
        })
    }

    private func pay(orderId: String) {
        Task { [weak self] in
            // Your own payment step. Dismiss your payment UI before it returns.
            let paid = await MyPayments.pay(orderId: orderId)
            if paid {
                self?.esimFlow?.showOrderResult(orderId: orderId)
            }
        }
    }

    private func handle(_ result: ESimFlowResult) {
        switch result {
        case .completed(let orderId):
            print("eSIM issued for order \(orderId)")
        case .failed(let error):
            // The user already saw the error on the SDK screen and tapped Close.
            if let orderId = error.orderId {
                MyOrders.reconcile(orderId: orderId) // The customer may have paid.
            }
        case .cancelled:
            break
        }
        closeESimFlow()
    }

    // One close for every result: back to the depth recorded before the flow started.
    private func closeESimFlow() {
        esimFlow = nil
        guard let navigationController else { return }
        let stack = navigationController.viewControllers
        guard returnDepth > 0, stack.count > returnDepth else { return }
        navigationController.popToViewController(stack[returnDepth - 1], animated: true)
    }
}
```

Four rules to keep in mind:

- **Configure first.** Creating any eSIM entry point before a successful `configure` stops the app with a precondition failure. Guard with `ESimsAvailability.isAvailable`.
- **Keep the `ESimsFlow`.** Call `showOrderResult(orderId:)` on the same instance that started the flow, after your payment UI is dismissed.
- **Call one close function for every result.** The SDK closes the activation screen, but leaves the eSIM screens it pushed on your stack. `closeESimFlow()` pops back to where the flow started, and pops nothing after `.cancelled`, when the user has already left the eSIM screens.
- **Show no error alerts of your own.** The SDK shows every error on its own screens. In `.failed`, reconcile `error.orderId` when it is set.

---

## 5. Configuration

```swift
public static func configure(
    apiKey: String,
    environment: G2TServerEnvironment,
    sessionId: String,
    userId: String,
    consoleLevels: [G2TLogLevel] = [],
    onLog: G2TLogHandler? = nil,
    localization: SDKLocalizationProvider = DefaultSDKLocalization(),
    language: (@Sendable () -> G2TLanguage)? = nil,
) throws
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `apiKey` | Yes | Your API key for the chosen environment. |
| `environment` | Yes | `.production` for live apps, `.staging` for testing. Each environment has its own API key. |
| `sessionId` | Yes | The current user session identifier. |
| `userId` | Yes | The current user identifier. A non-blank value is required for My eSIMs and top-up. |
| `consoleLevels` | No | Log levels printed to the Xcode console. Default `[]`. |
| `onLog` | No | Receives every SDK log message at every level, whatever `consoleLevels` says. |
| `localization` | No | Custom strings for every eSIM screen opened without its own `localization` argument ([Localization](#9-localization)). Default: the bundled strings. |
| `language` | No | Returns the language to show. `nil` follows the device and app language, also after an earlier call that passed a closure. |

Notes:

- Call `configure` from the main thread.
- Call it again when the user, session or language source changes, for example after login or logout. Each successful call replaces the whole previous configuration, so pass `language` and `localization` again on every call; a call without them returns to the defaults.
- It throws only when the secure connection cannot be set up. Catch a generic `Error` and log it. The error's description reads "Secure connection could not be set up", in the current language.
- A call that throws changes nothing: `isConfigured`, `ESimsAvailability.isAvailable` and any earlier configuration stay as they were.
- No secure-connection certificate needs to be bundled by your app.

Other members:

| Member | Meaning |
|--------|---------|
| `Gate2Travel.version` | The SDK version string. |
| `Gate2Travel.isConfigured` | `configure` has completed without throwing at least once. |

---

## 6. The eSIM flow

### 6.1 Entry points

```swift
@MainActor
public final class ESimsFlow {
    /// Uses the strings passed to `configure(localization:)`, or the bundled ones.
    public convenience init(
        navigationController: UINavigationController,
        onResult: @escaping (ESimFlowResult) -> Void,
    )

    /// Uses `localization` for this flow only.
    public init(
        navigationController: UINavigationController,
        localization: ESimsLocalization,
        onResult: @escaping (ESimFlowResult) -> Void,
    )

    public func start(onProcessPayment: @escaping (String) -> Void)
    public func showMyESims(onProcessPayment: @escaping (String) -> Void)
    public func showOrderResult(orderId: String)
    public func open(_ link: ESimDeepLink, onProcessPayment: @escaping (String) -> Void)
}

public typealias ESimFlowResult = G2TFlowResult<String, ESimFlowError>

@frozen
public enum G2TFlowResult<Success, Failure> {
    case completed(Success)
    case failed(Failure)
    case cancelled
}
```

| Entry point | Opens at | Use it for |
|-------------|----------|------------|
| `start(onProcessPayment:)` | Destination list | A "Buy an eSIM" button |
| `showMyESims(onProcessPayment:)` | My eSIMs list | An "eSIMs" row in your orders, wallet or profile |
| `showOrderResult(orderId:)` | Activation screen | Returning from payment, or reopening a paid order |
| `open(_:onProcessPayment:)` | The order under My eSIMs, or the activation screen | A link your app received ([Links](#67-links-into-the-esim-screens)) |

All callbacks run on the main thread. Use a new `ESimsFlow` for each entry: calling `start`, `showMyESims` or `open` with an order link again on the same instance abandons the flow it started before.

**One outcome per launch.** `onResult` is called at most once per launch, with one of these three cases:

| Result | Fires | What your app does |
|--------|-------|--------------------|
| `.completed(orderId)` | The activation screen confirmed the order and the user tapped **X**. | Track it. The eSIM is issued. |
| `.failed(error)` | The launch ended without a confirmed order: the user tapped **Close** on the activation screen's error state, or My eSIMs or an order link could not open without a `userId`. | When `error.orderId` is set, the customer may have paid: reconcile that order. Show no alert: the SDK already showed the error. |
| `.cancelled` | The user left before the order was handed to you: Back or the swipe-back gesture from the flow's first screen (the destination list or the My eSIMs list). | Nothing to reconcile. It carries no order ID. |

After the switch, call one close function for every case, as in [Quick start](#4-quick-start). It releases the `ESimsFlow` and pops back to the depth you recorded before the flow started, so after `.cancelled`, with the user already back on your screen, it pops nothing.

Once `onProcessPayment` has received an order, a top-up included, leaving the eSIM screens reports nothing. An order still being created when the user leaves is never handed to you. An order that could not be created is not an outcome either: the SDK says so in an alert on the plan detail screen, and the user can tap **Buy Now** again. The full rules are in [Callbacks and events](docs/callbacks-and-events.md).

### 6.2 Screens

```
start(onProcessPayment:)

  DESTINATION → PLANS → DETAIL ── Buy Now ──▶ onProcessPayment(orderId)
      │                                      │  your payment
      │                                      ▼
      │                            showOrderResult(orderId:)
      │                                      │
      │                                   RESULT ── X ─────▶ onResult(.completed(orderId))
      │                                      └───── Close ──▶ onResult(.failed(error))
      ├──▶ MY ESIMS → ESIM DETAIL
      └──▶ FAQ

showMyESims(onProcessPayment:)

  MY ESIMS → ESIM DETAIL ── Top up ──▶ PLANS → DETAIL ── Buy Now ──▶ onProcessPayment(orderId)
```

Back from the flow's first screen, before an order is handed to you, reports `.cancelled`.

| Screen | Purpose |
|--------|---------|
| **Destination** | Choose a country or region. Shows promotional banners and, for a user with an eSIM, their latest eSIM with a link to My eSIMs. |
| **Plans** | Data amount, validity and price, with filters and a device compatibility check. Discounted plans show the original price struck through. |
| **Detail** | Plan details and the **Buy Now** button. If the order cannot be created, an alert here says why. |
| **Result** | The activation screen: QR code and, on a compatible device, an install button. Direct install on iOS 17.4+, Settings on earlier versions. It closes with the **X** button at the top. If the order cannot be confirmed, it shows the error with **Try Again** and **Close**. |
| **My eSIMs** | Purchased eSIMs with data usage and status. |
| **eSIM Detail** | Activation details, install steps and top-up. |
| **FAQ** | Common questions about eSIMs. |

### 6.3 My eSIMs and top-up

```swift
guard let navigationController else { return }
returnDepth = navigationController.viewControllers.count
let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    self?.handle(result)
}
esimFlow = flow

flow.showMyESims(onProcessPayment: { [weak self] orderId in
    // Fires only when the user tops up an eSIM.
    self?.pay(orderId: orderId)
})
```

- **A `userId` is required.** With a missing or blank `userId`, nothing opens and `onResult` receives `.failed` with code `.userIdRequired`, with no `orderId`. The app does not crash.
- **Top-up needs an Active eSIM.** The Top up button appears only on eSIMs with Active status. It creates a new add-on order and goes through the same payment handoff as a first purchase.
- **Back from the list** reports `.cancelled`, until a top-up is handed to you. Back from an eSIM's details sends nothing.

### 6.4 Availability

```swift
if ESimsAvailability.isAvailable && ESimsAvailability.isDeviceESimCapable {
    showESimEntryPoint()
}
```

| Member | Meaning |
|--------|---------|
| `ESimsAvailability.isAvailable` | The SDK is configured and a flow can open. |
| `ESimsAvailability.isDeviceESimCapable` | The device hardware supports eSIM. Needs no configuration and makes no network call. Always `false` on the Simulator. |

### 6.5 Errors

`.failed` carries an `ESimFlowError`:

```swift
public struct ESimFlowError: Sendable {
    public let code: ESimErrorCode
    public let message: String
    public let isRetryable: Bool
    public let httpStatusCode: Int?
    public let orderId: String?
}
```

| `ESimErrorCode` | Raw value | When | `isRetryable` | `orderId` | `message` |
|-----------------|-----------|------|---------------|-----------|-----------|
| `.orderConfirmationFailed` | `ORDER_CONFIRMATION_FAILED` | The user tapped **Close** on the activation screen's error state, after any number of **Try Again**. | `true` | The order on the screen | User-facing text, from the SDK strings or the server |
| `.userIdRequired` | `USER_ID_REQUIRED` | `showMyESims` called, or an order link opened, without a `userId`. | `false` | The link's order; `nil` for `showMyESims` | English, for developers |

`.orderCreationFailed` (`ORDER_CREATION_FAILED`) is no longer sent: when **Buy Now** cannot create the order, the SDK says so in an alert on the plan detail screen, and the user can try again. The case is kept so code that names it still compiles. The other cases (`.networkError`, `.unauthorized`, `.forbidden`, `.notFound`, `.serverError`, `.parseError`, `.unknown`) are reserved and not sent in this release. `httpStatusCode` is currently always `nil`.

- `.failed` is terminal: nothing follows it. Your close function pops back as for `.completed`. After `start`, `showMyESims` or an order link, the SDK has already dismissed its full-screen activation screen.
- **`orderId` is set when an order exists.** The customer may have paid for it: reconcile that order on your backend.
- Problems while browsing (lost connection and similar) are shown inside the SDK screens with a retry and are never reported.
- A failed confirmation attempt reports nothing. The activation screen shows **Try Again** and **Close**; `.failed` arrives only when the user taps **Close**. Show no alert of your own: the user has already seen the error.
- `ESimFlowError` has no public initializer. To unit test your handling, test the code that receives the `code`, `message` and `orderId`.
- When you switch over `ESimErrorCode`, always include a `default` (or `@unknown default`) branch:

```swift
private func handle(_ result: ESimFlowResult) {
    switch result {
    case .completed, .cancelled:
        break
    case .failed(let error):
        switch error.code {
        case .orderConfirmationFailed:
            if let orderId = error.orderId {
                MyOrders.reconcile(orderId: orderId)
            }
        case .userIdRequired:
            assertionFailure(error.message)
        default:
            log(error.message)
        }
    }
    closeESimFlow()
}
```

(`default` covers both the reserved cases and any future ones.)

### 6.6 SwiftUI

```swift
public struct ESimsFlowView: UIViewControllerRepresentable {
    /// Uses the strings passed to `configure(localization:)`, or the bundled ones.
    public init(
        onProcessPayment: @escaping (String) -> Void,
        onResult: @escaping (ESimFlowResult) -> Void,
    )

    /// Uses `localization` for this view only.
    public init(
        localization: ESimsLocalization,
        onProcessPayment: @escaping (String) -> Void,
        onResult: @escaping (ESimFlowResult) -> Void,
    )
}

@MainActor
public struct ESimOrderDetailsView: UIViewControllerRepresentable {
    /// Uses the strings passed to `configure(localization:)`, or the bundled ones.
    public init(
        orderId: String,
        onResult: @escaping (ESimFlowResult) -> Void,
    )

    /// Uses `localization` for this view only.
    public init(
        orderId: String,
        localization: ESimsLocalization,
        onResult: @escaping (ESimFlowResult) -> Void,
    )
}
```

`ESimsFlowView` runs the browse-and-buy flow in its own navigation controller. It has no `showOrderResult` hook: after a successful payment, swap it for `ESimOrderDetailsView` with the same order ID. Present it as a sheet, because its first screen has no close button.

- **`ESimsFlowView`** reports `.cancelled` once when it is removed before an order is handed to you, for example when your sheet closes or the user swipes it down. It has no activation screen, so it never reports `.completed` or `.failed`. Swapping it for `ESimOrderDetailsView` after `onProcessPayment` sends nothing.
- **`ESimOrderDetailsView`** confirms the order when it appears. **X** on a confirmed order reports `.completed(orderId)`; **Close** after a failure reports `.failed` with code `.orderConfirmationFailed` and `orderId` set. It never reports `.cancelled`, and removing it before **X** or **Close** reports nothing.
- Close your sheet in every case, the same way for both views.

```swift
import Gate2TravelSDK
import SwiftUI

struct ESimEntryView: View {
    @State private var isPresented = false
    @State private var paidOrderId: String?

    var body: some View {
        Button("Buy an eSIM") { isPresented = true }
            .disabled(!ESimsAvailability.isAvailable)
            .sheet(isPresented: $isPresented, onDismiss: { paidOrderId = nil }) {
                if let orderId = paidOrderId {
                    ESimOrderDetailsView(orderId: orderId) { result in
                        switch result {
                        case .completed, .cancelled:
                            break
                        case .failed(let error):
                            if let orderId = error.orderId {
                                MyOrders.reconcile(orderId: orderId) // The customer may have paid.
                            }
                        }
                        isPresented = false
                    }
                } else {
                    ESimsFlowView(
                        onProcessPayment: { orderId in
                            Task { @MainActor in
                                if await MyPayments.pay(orderId: orderId) {
                                    paidOrderId = orderId
                                }
                            }
                        },
                        onResult: { _ in isPresented = false },
                    )
                }
            }
    }
}
```

My eSIMs has no SwiftUI view. From SwiftUI, wrap a `UINavigationController` in your own `UIViewControllerRepresentable` and call `ESimsFlow.showMyESims(onProcessPayment:)` on it.

### 6.7 Links into the eSIM screens

Read the link from a URL your app received (its own scheme, a universal link or a push notification) with `ESimDeepLink(url:)`, then open it on a new `ESimsFlow`:

```swift
guard let link = ESimDeepLink(url: url),
      ESimsAvailability.isAvailable,
      let navigationController else { return }
returnDepth = navigationController.viewControllers.count

let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    self?.handle(result)
}
esimFlow = flow

flow.open(link, onProcessPayment: { [weak self] orderId in
    // Fires only when the user tops up the opened eSIM.
    self?.pay(orderId: orderId)
})
```

| Link | `ESimDeepLink` case | Opens |
|------|---------------------|-------|
| `<scheme>://gate2travel/esim/orders/<orderId>` | `.orderDetail(orderId:)` | My eSIMs, then that order on top of it once it is found |
| `<scheme>://gate2travel/esim/orders/<orderId>/success` | `.orderResult(orderId:)` | The activation screen, as `showOrderResult(orderId:)` |
| `https://<your domain>/<any path>/gate2travel/esim/orders/<orderId>`, with an optional `/success` | As above | As above |

- Your app owns the scheme and the domain. The SDK reads only the part from `gate2travel` on. Route words match in any letter case, and the order ID is passed on exactly as it appears.
- `ESimDeepLink(url:)` returns `nil` for any URL that is not an eSIM link this SDK version knows.
- **Order link:** needs a non-blank `userId`, like `showMyESims`; without one, nothing opens and `onResult` receives `.failed` with code `.userIdRequired`, with `orderId` set to the link's order. Back leads to the user's other eSIMs, and Back from My eSIMs reports `.cancelled`. When the order is not in the first five pages of the user's eSIM history, the SDK shows an "Order not found" alert over the list, which stays on screen. The link only reads the order, so it is safe to open again, or long after the purchase.
- **Success link:** opening it confirms the order, which is what issues the eSIM. Send it only once the payment has gone through. On a new `ESimsFlow` the activation screen is pushed with the back button hidden; your close function pops it.

---

## 7. Payment handoff

1. The user taps **Buy Now** on the plan detail screen. The SDK creates the order and covers the plan detail screen with a full-screen progress overlay.
2. **Order created:** the overlay goes away and `onProcessPayment(orderId)` is called on the main thread. **Order failed:** the overlay goes away, the SDK shows an alert with the reason, and the user stays on the detail screen and can tap **Buy Now** again. No callback fires, so show nothing yourself.
3. Your app takes the payment for `orderId` with your own payment provider, presenting its own UI over the SDK screen if needed.
4. **Payment succeeded:** dismiss your payment UI, then, in the dismissal completion, call `flow.showOrderResult(orderId:)` on the same `ESimsFlow`, from the main thread. The activation screen opens full screen, confirms the order, and shows the QR code and, on a compatible device, the install button. While your payment UI is still presented, the activation screen does not appear and the order is not confirmed.
5. **Payment failed or cancelled:** there is no SDK call for this. Show your own message. The user stays on the detail screen; tapping **Buy Now** again creates a new order.
6. **X** on a confirmed order reports `.completed(orderId)`. If the order cannot be confirmed, the screen shows **Try Again** and **Close**, and **Close** reports `.failed` with code `.orderConfirmationFailed` and `orderId` set. Either way the SDK dismisses the activation screen; your close function pops the eSIM screens it pushed.

Top-ups follow the same steps with a new order ID.

**Backing out.** Before an order is handed to you, Back from the flow's first screen reports `.cancelled`. After `onProcessPayment`, leaving the eSIM screens, also after backing out of your payment, reports nothing: the order ID you stored is your record. An order still being created when the user leaves is never handed to you.

**After payment only.** Call `showOrderResult` only after the payment has completed, with the order ID from `onProcessPayment`. Until the order is confirmed, the activation screen shows an error with **Try Again** and **Close**.

**Reopening a paid order.** `showOrderResult(orderId:)` also works on a fresh `ESimsFlow` that has not called `start`, for example from your order history. In that case the activation screen is pushed onto your navigation controller with the back button hidden, and your close function pops it. It never reports `.cancelled`, and taking the screen off your stack before **X** or **Close** reports nothing.

---

## 8. Appearance

```swift
Gate2Travel.setAppearance(.dark)
```

| `ThemeAppearance` | Effect |
|-------------------|--------|
| `.adaptive` | Default. Follows the device light/dark setting. |
| `.light` | SDK screens are always light. |
| `.dark` | SDK screens are always dark. |

- Call it before or after `configure`. Your choice is kept across later `configure` calls.
- It applies to SDK flows started after the call; a flow already running keeps the sizes it started with.
- It changes only the SDK's own screens. Your window, navigation bar and status bar stay under your control.

The SDK screens use the Pashabank colors in both light and dark mode. The accent can be changed from the app, see below.

### Accent color

```swift
Gate2Travel.setAccentColor(UIColor(red: 0.91, green: 0.12, blue: 0.39, alpha: 1))
Gate2Travel.setAccentColor(nil)  // back to the Pashabank accent (the default)
```

Buttons, links, pills, selected options and focused fields use the Pashabank accent by default. `setAccentColor` replaces it on every SDK screen.

- A plain color is the same in light and dark mode. An asset catalog color with a dark variant, such as `UIColor(named: "Accent")`, is followed in each mode.
- The pressed state is a darker shade of your color and selected backgrounds a light tint of it.
- Text on accent-filled buttons stays white, so pick a color dark enough for white text.
- Call it before or after `configure`. Your choice is kept across later `configure` calls.
- It applies to SDK flows started after the call; a flow already running keeps the colors it started with.
- All other colors (backgrounds, text, borders) stay the Pashabank ones.

### Text size

```swift
Gate2Travel.setTextSizes(.xSmall ... .accessibility2)
```

SDK screens follow the device Text Size setting, kept inside the range you pass.

| Range | Effect |
|-------|--------|
| `Theme.allTextSizes` | Default. Every size, `.xSmall ... .accessibility5`. |
| `.xSmall ... .accessibility2` | Follows the device, up to the largest size you name. |
| `.xLarge ... .xLarge` | Always one size, whatever the device setting. Use it when your app has its own text size setting. |

- Call it before or after `configure`. Your choice is kept across later `configure` calls.
- It applies to SDK flows started after the call; a flow already running keeps the sizes it started with.
- It changes only the SDK's own screens. Navigation bars and alerts keep the device setting.
- Some SDK elements stop growing earlier inside the range. For example, some icons stop at `.accessibility1`.
- In a UIKit app, convert a `UIContentSizeCategory` with `DynamicTypeSize(_:)`, which is nil for `.unspecified`.

---

## 9. Localization

Bundled languages: English, Russian, Azerbaijani.

```swift
public enum G2TLanguage: String, Sendable, CaseIterable {
    case english = "en"
    case russian = "ru"
    case azerbaijani = "az"
}
```

### Language

Pass a `language` closure to `configure`. The SDK reads it on every string lookup and request, so to switch language at runtime, return a different value. Screens opened after the change use the new language.

```swift
try Gate2Travel.configure(
    apiKey: "your-api-key",
    environment: .production,
    sessionId: currentSessionId,
    userId: currentUserId,
    language: { AppSettings.current.language },
)
```

Without a closure, the SDK uses your app's preferred localization, then the device languages: `az` and `ru` select Azerbaijani and Russian, anything else selects English. The localizations your app declares affect this choice. A `configure` call without `language` always returns to this detection, even if an earlier call passed a closure.

### Custom strings

To replace the bundled wording, implement `ESimsLocalization`:

```swift
struct MyESimsLocalization: ESimsLocalization {
    var faqTitle: String { "FAQ" }
    // ... implement every required member of ESimsLocalization
}
```

Pass it once to `configure`. Every `ESimsFlow`, `ESimsFlowView` and `ESimOrderDetailsView` created without its own `localization` argument then uses it:

```swift
try Gate2Travel.configure(
    apiKey: "your-api-key",
    environment: .production,
    sessionId: currentSessionId,
    userId: currentUserId,
    localization: DefaultSDKLocalization(
        common: DefaultCommonLocalization(),
        esims: MyESimsLocalization(),
    ),
)
```

Or pass it to a single entry point. A `localization` argument there wins over the one given to `configure`:

```swift
let flow = ESimsFlow(
    navigationController: navigationController,
    localization: MyESimsLocalization(),
    onResult: { [weak self] result in self?.handle(result) },
)
```

- The eSIM screens take their text from the `esims` part. The `common` part covers only a few shared texts; keep `DefaultCommonLocalization()` unless you need to change those.
- Pass `localization` on every `configure` call. A call without it returns to the bundled strings for entry points created afterwards.

- Some members have English default implementations (for example the filter, top-up, discount and banner strings, and the "Order not found" alert of an order link). If you do not implement them, they show in English in every language. Check the release notes for new strings to translate.

---

## 10. Logging and debugging

```swift
try Gate2Travel.configure(
    apiKey: "your-api-key",
    environment: .staging,
    sessionId: currentSessionId,
    userId: currentUserId,
    consoleLevels: [.error, .info, .verbose],
    onLog: { level, message in
        MyLogger.log("[Gate2Travel] [\(level.label)] \(message)")
    },
)
```

| Level | What it logs |
|-------|--------------|
| `.error` | Failed requests with status code, decoding failures, secure connection setup failure, order creation failures and failed confirmation attempts. |
| `.info` | Configuration, request start and completion, screen changes, flow start, completion, failure and cancel, order confirmation. |
| `.verbose` | SDK version, secure connection ready, user actions such as the destination, plan, price and order ID. |

The `[Gate2Travel] [LEVEL]` prefix is added to console output only. `onLog` receives the bare message and the level separately.

A request that fails before the server answers (no connection, timeout) logs `... started` with no matching `completed` or `failed` line.

- `consoleLevels` controls what reaches the Xcode console and Console.app (subsystem `com.gate2travel.sdk`, category `Gate2Travel`, prefix `[Gate2Travel] [LEVEL]`).
- `onLog` receives every level, whatever `consoleLevels` says. Forward it to your own logger or crash reporter.
- In release builds, keep `consoleLevels` at `[]` or `[.error]`.

For every callback and log line that can be used as an event, with an analytics recipe, see [Callbacks and events](docs/callbacks-and-events.md).

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Xcode cannot resolve `ios-pashabank` (authentication or "repository not found") | The GitHub account in Xcode has no access to the private repository | Add the account with access in Xcode > Settings > Accounts; on CI, provide an SSH key or credential helper |
| App crashes at launch: `Library not loaded: @rpath/Gate2Travel...` | Manual install with frameworks not embedded | Set all three frameworks to **Embed & Sign** |
| `No such module 'Gate2TravelSDK'` | Product not added to the app target, or a framework missing | Add the `Gate2TravelSDK` product, or all three XCFrameworks |
| Crash with "must be configured" when opening eSIM | An eSIM entry point was created before any `configure` succeeded | Call `configure` first and check its `catch` block; guard with `ESimsAvailability.isAvailable` |
| `configure` throws ("Secure connection could not be set up") | The secure connection could not be set up. Nothing from that call is stored. | Log the error and contact support with the SDK version |
| Every request fails with "unauthorized" | API key is wrong or was issued for the other `environment` | Use the key issued for that environment |
| My eSIMs does not open; `onResult` gets `.failed` with `USER_ID_REQUIRED` | `userId` was empty or blank at `configure` | Configure with the signed-in user's ID |
| No Top up button | The eSIM is not Active | Expected: top-up is only offered for Active eSIMs |
| Activation screen shows an error after payment | `showOrderResult` called before the payment completed, or with the wrong order ID | Call it only after payment succeeds, with the ID from `onProcessPayment` |
| Nothing happens after payment | Your payment UI is still presented when `showOrderResult` is called, so the activation screen cannot appear and the order is not confirmed. Less often, the `ESimsFlow` was released, so `esimFlow?.showOrderResult` never ran | Dismiss your payment UI and call `showOrderResult` in the dismissal completion; keep a strong reference to the `ESimsFlow` that ran `start` |
| eSIM screens stay on the stack after X or Close | `onResult` does not pop for every case | Record the stack depth before starting, and call one close function for every result, as in [Quick start](#4-quick-start) |
| An alert appears after **Buy Now** and no `onProcessPayment` follows | The order could not be created. The SDK shows that alert itself | Expected: the user can tap **Buy Now** again. Do not show an alert of your own |
| Build fails after upgrading: extra arguments `onComplete` and `onFail`, or missing `onResult` | 2.0 replaces `onComplete` and `onFail` with one `onResult` on every eSIM initializer | Pass `onResult` last; see [Upgrading from 1.x](#12-upgrading-from-1x) |
| No `.completed` after **Close** | Since 2.0, **Close** after a failed confirmation reports `.failed` with code `.orderConfirmationFailed`, once | Close the flow for every result, and reconcile `error.orderId` |
| "Order not found" alert after opening an order link | The order is not in the first five pages of the user's eSIM history, or `userId` belongs to another user | Check the order ID in the link and the configured `userId` |
| eSIM entry hidden on the Simulator | `isDeviceESimCapable` is always `false` there | Test device gating on a real iPhone |
| Custom strings passed to `configure` do not appear | The entry point was created with its own `localization` argument, was created before that `configure` call, or a later `configure` call omitted `localization` | Drop the per-entry argument, or pass `localization` on every `configure` call |
| SDK screens show the system font | `InterVariable.ttf` not in the app | Add the font and list it under `UIAppFonts` |
| No `.cancelled` when the user or your app leaves the eSIM screens | Only the flow's first screen reports a cancel, while it is on top, and only until an order is handed to you. After `onProcessPayment`, `.completed` or `.failed`, nothing is reported | Expected |
| `ESimsFlowView` cannot be closed | Pushed or embedded without a close control | Present it as a sheet |

Turn on `consoleLevels: [.error, .info, .verbose]` while you investigate, and include the log, the SDK version (`Gate2Travel.version`) and the environment when you contact support.

---

## 12. Upgrading from 1.x

In 2.0 every eSIM entry point reports how the launch ended through one closure, `onResult`, in place of `onComplete` and `onFail`. Its argument is an `ESimFlowResult` you switch on: `.completed(orderId)`, `.failed(error)` or `.cancelled`. `onProcessPayment` and the `ESimsFlow` methods are unchanged.

| 1.x | 2.0 |
|:--|:--|
| `ESimsFlow(navigationController:onComplete:onFail:)` | `ESimsFlow(navigationController:onResult:)` |
| `ESimsFlow(navigationController:onComplete:onFail:localization:)` | `ESimsFlow(navigationController:localization:onResult:)` |
| `ESimsFlowView(onComplete:onProcessPayment:onFail:)` | `ESimsFlowView(onProcessPayment:onResult:)` |
| `ESimsFlowView(localization:onComplete:onProcessPayment:onFail:)` | `ESimsFlowView(localization:onProcessPayment:onResult:)` |
| `ESimOrderDetailsView(orderId:onComplete:onFail:)` | `ESimOrderDetailsView(orderId:onResult:)` |
| `ESimOrderDetailsView(orderId:localization:onComplete:onFail:)` | `ESimOrderDetailsView(orderId:localization:onResult:)` |

**Close in every case.** Record the stack depth before you start. In `onResult`, switch on the result for tracking and reconciling, then call one close function, as in [Quick start](#4-quick-start):

```swift
let flow = ESimsFlow(navigationController: navigationController) { [weak self] result in
    switch result {
    case .completed, .cancelled:
        break
    case .failed(let error):
        // The user already saw the error on the SDK screen and tapped Close.
        if let orderId = error.orderId {
            MyOrders.reconcile(orderId: orderId) // The customer may have paid.
        }
    }
    self?.closeESimFlow()
}
```

`closeESimFlow()` releases the flow and pops back to the recorded depth only when the stack is deeper than it. After `.cancelled` the user is already back, so it pops nothing. For `ESimsFlowView` and `ESimOrderDetailsView`, close your sheet in every case.

**Remove from a 1.x integration:**

- **Error alerts in `onFail`.** The SDK shows every error on its own screens: an alert on the plan detail screen when an order cannot be created, **Try Again** and **Close** when it cannot be confirmed. An alert of yours that does not close the flow leaves the user on the screens under it.
- **Code that waits for `onComplete` after a failed confirmation.** **Close** after a failed confirmation is now `.failed` with code `.orderConfirmationFailed`, once, with `error.orderId` set: reconcile that order. In 1.x it called `onComplete`.

The full upgrade notes are in [Callbacks and events](docs/callbacks-and-events.md#upgrading-from-1x).

---

## 13. Support

Contact your Gate2 Travel integration contact. Include:

- the SDK version (`Gate2Travel.version`)
- the environment (`.production` or `.staging`)
- the `[Gate2Travel]` log with `.error`, `.info` and `.verbose` enabled
- the `ESimErrorCode` raw value, `message` and `orderId`, if `onResult` reported `.failed`
