# Gate2Travel eSIM SDK public API

All types are available through `import Gate2TravelSDK`.

## Gate2Travel

```swift
public final class Gate2Travel
```

| Member | Meaning |
|--------|---------|
| `static func configure(apiKey: String, environment: G2TServerEnvironment, sessionId: String, userId: String, consoleLevels: [G2TLogLevel] = [], onLog: G2TLogHandler? = nil, localization: SDKLocalizationProvider = DefaultSDKLocalization(), language: (@Sendable () -> G2TLanguage)? = nil) throws` | Configures the SDK. Call on the main thread. Throws only if the secure connection cannot be set up (description "Secure connection could not be set up", localized); a throwing call stores nothing. Each successful call replaces the whole configuration: omitting `language` returns to system-locale detection, omitting `localization` returns to the bundled strings. |
| `static func setAppearance(_ appearance: ThemeAppearance)` | Light, dark or adaptive SDK screens. Before or after configure; kept across configures; affects screens opened afterwards. |
| `static var version: String` | SDK version string. |
| `static var isConfigured: Bool` | A `configure` call has completed without throwing. |
| `static func getLocalization() -> SDKLocalizationProvider?` | The provider passed to the last successful `configure`. |

## Configuration types

| Type | Meaning |
|------|---------|
| `enum G2TServerEnvironment: Sendable { case production, staging }` | Backend to use. Each has its own API key. |
| `enum G2TLogLevel: Sendable { case error, info, verbose }` | Log levels. `var label: String` is "ERROR" / "INFO" / "VERBOSE". |
| `typealias G2TLogHandler = @Sendable (G2TLogLevel, String) -> Void` | Receives every log message at every level. |
| `enum G2TLanguage: String, Sendable, CaseIterable { case english = "en", russian = "ru", azerbaijani = "az" }` | Bundled languages. `var locale: Locale`. |
| `enum ThemeAppearance: Sendable { case adaptive, light, dark }` | Argument of `setAppearance`. `.adaptive` follows the device. |
| `enum SDKError: Error, Sendable { case notConfigured }` | Public type; no public API throws it in this release. |

## ESimsFlow

```swift
@MainActor public final class ESimsFlow
```

| Member | Meaning |
|--------|---------|
| `convenience init(navigationController: UINavigationController, onComplete: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void)` | Creates the flow on the app's navigation controller with the strings from `configure(localization:)`, or the bundled ones. Precondition failure if the SDK is not configured. |
| `init(navigationController: UINavigationController, onComplete: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void, localization: ESimsLocalization)` | Same, with strings for this flow only. |
| `func start(onProcessPayment: @escaping (String) -> Void)` | Pushes the browse-and-buy flow, starting at destinations. `onProcessPayment(orderId)` fires after an order is created. |
| `func showMyESims(onProcessPayment: @escaping (String) -> Void)` | Pushes the user's purchased eSIMs. Requires a non-blank `userId`, else `onFail(.userIdRequired)` and nothing opens. `onProcessPayment` fires for top-ups. |
| `func showOrderResult(orderId: String)` | Activation screen for a paid order. After `start` / `showMyESims`: presented full screen. On a fresh instance: pushed with the back button hidden. |

Callback behaviour:
- `onComplete(orderId)`: Done or Close on the activation screen. The SDK dismisses the activation screen; the app pops the pushed eSIM screens.
- `onFail(ESimFlowError)`: only for the codes listed below.
- All callbacks run on the main thread. Use a new instance per entry; a second `start` / `showMyESims` on the same instance abandons the earlier flow.

## SwiftUI views

| Signature | Meaning |
|-----------|---------|
| `struct ESimsFlowView: UIViewControllerRepresentable` `init(onComplete: @escaping (String) -> Void, onProcessPayment: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void)` and `init(localization: ESimsLocalization, onComplete: @escaping (String) -> Void, onProcessPayment: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void)` | Browse-and-buy flow in its own navigation controller. Without `localization`, uses the strings from `configure(localization:)`. No `showOrderResult` hook. Present as a sheet. Precondition failure if not configured. |
| `@MainActor struct ESimOrderDetailsView: UIViewControllerRepresentable` `init(orderId: String, onComplete: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void)` and `init(orderId: String, localization: ESimsLocalization, onComplete: @escaping (String) -> Void, onFail: @escaping (ESimFlowError) -> Void)` | Activation screen for a paid order. Without `localization`, uses the strings from `configure(localization:)`. Use after payment instead of `showOrderResult`. Precondition failure if not configured. |

## ESimsAvailability

| Member | Meaning |
|--------|---------|
| `static var isAvailable: Bool` | SDK configured successfully; a flow can be created. |
| `static var isDeviceESimCapable: Bool` | Device hardware supports eSIM. No configure needed, no network. Always false on the Simulator. |

## Errors

```swift
public struct ESimFlowError: Sendable {
    public let code: ESimErrorCode
    public let message: String
    public let isRetryable: Bool
    public let httpStatusCode: Int?
}
```

No public initializer. `httpStatusCode` is currently always nil.

`public enum ESimErrorCode: String, Sendable`

| Case | Raw value | Sent | Meaning |
|------|-----------|------|---------|
| `orderCreationFailed` | `ORDER_CREATION_FAILED` | Yes | Creating the order after Buy failed. Retryable. Localized message. |
| `orderConfirmationFailed` | `ORDER_CONFIRMATION_FAILED` | Yes | Activation screen could not load or confirm the order; every failed attempt. Retryable. Localized message. |
| `userIdRequired` | `USER_ID_REQUIRED` | Yes | `showMyESims` without a `userId`. Not retryable. English developer message. |
| `networkError`, `unauthorized`, `forbidden`, `notFound`, `serverError`, `parseError`, `unknown` | `NETWORK_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `SERVER_ERROR`, `PARSE_ERROR`, `UNKNOWN` | No | Reserved. |

Always switch with a `default` branch.

## Localization

| Type | Meaning |
|------|---------|
| `protocol ESimsLocalization: Sendable` | All eSIM strings. Some members (filter, top-up, discount, banner strings) have English default implementations that show English in every language unless implemented. |
| `struct DefaultESimsLocalization: ESimsLocalization` `init()` | Bundled strings in en/ru/az. |
| `protocol SDKLocalizationProvider: Sendable` | Argument of `configure(localization:)`. Its `esims` part is used by every eSIM entry point created without its own `localization`. |
| `struct DefaultSDKLocalization` `init()`, `init(common: CommonLocalization, esims: ESimsLocalization)` | Provider for `configure`. `init()` uses the bundled strings. |
| `protocol CommonLocalization` / `struct DefaultCommonLocalization` `init()` | A few shared texts. Keep `DefaultCommonLocalization()` unless you need to change them. |

Custom eSIM strings: pass them once via `configure(localization: DefaultSDKLocalization(common: DefaultCommonLocalization(), esims: MyESimsLocalization()))`, or per entry point via `ESimsFlow(..., localization:)`, `ESimsFlowView(localization:...)` or `ESimOrderDetailsView(orderId:localization:...)`. A per-entry argument wins.
