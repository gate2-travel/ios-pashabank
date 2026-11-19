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
7. Custom strings, if needed: pass them once with `localization: DefaultSDKLocalization(common: DefaultCommonLocalization(), esims: MyESimsLocalization())`, on every `configure` call (a call without it returns to the bundled strings).

## (c) Integrate the flows

Always:
- Gate every entry point on `ESimsAvailability.isAvailable` (crash otherwise). Optionally also `ESimsAvailability.isDeviceESimCapable` (false on Simulator).
- Store the `ESimsFlow` in a property of a `@MainActor` owner (view controller or coordinator).
- Record `navigationController.viewControllers.count` before starting; pop back to it in `onComplete`. The SDK does not pop its pushed screens.

Buy flow (UIKit):

```swift
returnDepth = navigationController.viewControllers.count
let flow = ESimsFlow(
    navigationController: navigationController,
    onComplete: { [weak self] _ in self?.popESimScreens() },
    onFail: { [weak self] error in self?.handleESimError(error) },
)
esimFlow = flow
flow.start(onProcessPayment: { [weak self] orderId in
    self?.pay(orderId: orderId)
})
```

```swift
private func popESimScreens() {
    guard let navigationController else { return }
    let stack = navigationController.viewControllers
    guard returnDepth > 0, stack.count > returnDepth else { return }
    navigationController.popToViewController(stack[returnDepth - 1], animated: true)
}
```

My eSIMs (orders / profile entry): same setup, then `flow.showMyESims(onProcessPayment:)`. Its payment callback fires for top-ups; wire it to the same payment function. Only offer the entry when `userId` is non-blank.

Reopen a paid order (order history): create a fresh `ESimsFlow` and call `flow.showOrderResult(orderId:)`. It pushes the activation screen with the back button hidden; pop in `onComplete`.

SwiftUI:
- Present `ESimsFlowView(onComplete:onProcessPayment:onFail:)` in a `.sheet` (its first screen has no close button).
- After payment succeeds, switch the sheet content to `ESimOrderDetailsView(orderId:onComplete:onFail:)` for that order ID.
- There is no SwiftUI My eSIMs view; wrap a `UINavigationController` in a `UIViewControllerRepresentable` and call `showMyESims` on an `ESimsFlow`.

Error handling in `onFail`:
- `.orderCreationFailed`: show `error.message` (localized). User stays on plan detail and can retry.
- `.orderConfirmationFailed`: log only. Do not dismiss or pop; the screen offers Try again / Close.
- `.userIdRequired`: developer error; fix configuration.
- Always add a `default` branch. `httpStatusCode` is always nil. `ESimFlowError` has no public init, so unit tests should target the app's own handler logic.

Custom strings: implement `ESimsLocalization`. Prefer passing it once through `configure(localization:)`; every `ESimsFlow`, `ESimsFlowView` and `ESimOrderDetailsView` created without a `localization` argument uses it. A `localization:` argument on one entry point wins for that entry point. The `common` part covers only a few shared texts; keep `DefaultCommonLocalization()`.

## (d) Payment handoff

1. `onProcessPayment(orderId)` arrives on the main thread after the SDK created the order.
2. Run the app's payment provider for that `orderId`.
3. Success: on the main actor, call `showOrderResult(orderId:)` on the same `ESimsFlow` instance that ran `start` / `showMyESims`.
4. Failure or cancel: show the app's own message; do nothing in the SDK (no API exists). The user stays on plan detail; Buy again creates a new order ID.
5. `onComplete(orderId)` fires on Done or Close of the activation screen. Pop the eSIM screens; record the purchase if the app tracks it.

```swift
private func pay(orderId: String) {
    Task { [weak self] in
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

Never call `showOrderResult` before payment completes. When the order cannot be confirmed, the activation screen shows Try again / Close and `onFail` receives `.orderConfirmationFailed`.

## (e) Debug

Follow in order:

1. **Turn on full logs.** Temporarily set `consoleLevels: [.error, .info, .verbose]` and make sure `onLog` forwards to something you can read. Ask the user to reproduce and paste the `[Gate2Travel]` lines (Xcode console, or Console.app filtered by subsystem `com.gate2travel.sdk`).
2. **Classify the failure:**
   - Crash before any SDK log → install issue (dyld / embed) or flow created before configure.
   - No "Gate2Travel configured" line → `configure` not reached or threw.
   - `[ERROR] ... failed (401)` / `(403)` → API key vs environment mismatch.
   - `[ERROR] ... decoding failed` or 5xx → backend side; collect log, version, environment for support.
   - `... started` with no matching `completed` / `failed` → the request failed before the server answered (connection, timeout, TLS).
   - `Order creation failed` / `Order confirmation failed` → see the payment steps in (d).
   - `onFail` with `USER_ID_REQUIRED` → blank `userId`.
   - Navigation leftovers or missing screens → owner lifetime and `onComplete` popping, see (c).
3. **Map symptom → cause → fix** with [references/troubleshooting.md](references/troubleshooting.md). Confirm the cause in code or logs before changing anything.
4. **Fix, then reduce logging** back to `[]` or `[.error]` for release.
5. If the cause is outside the app (backend errors, configure throwing), stop and give the user a support summary: `Gate2Travel.version`, environment, the log excerpt, and the `ESimErrorCode` raw value and `message`.
