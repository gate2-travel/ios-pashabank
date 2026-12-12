# Gate2Travel eSIM SDK public API

All types are available through `import Gate2TravelSDK`.

## Gate2Travel

```swift
public final class Gate2Travel
```

| Member | Meaning |
|--------|---------|
| `static func configure(apiKey: String, environment: G2TServerEnvironment, sessionId: String, userId: String, consoleLevels: [G2TLogLevel] = [], onLog: G2TLogHandler? = nil, localization: SDKLocalizationProvider = DefaultSDKLocalization(), language: (@Sendable () -> G2TLanguage)? = nil) throws` | Configures the SDK. Call on the main thread. Throws only if the secure connection cannot be set up (description "Secure connection could not be set up", localized); a throwing call stores nothing. Each successful call replaces the whole configuration: omitting `language` returns to system-locale detection, omitting `localization` returns to the bundled strings. |
| `static func setAppearance(_ appearance: ThemeAppearance)` | Light, dark or adaptive SDK screens. Before or after configure; kept across configures; affects flows started afterwards. |
| `static func setTextSizes(_ textSizes: ClosedRange<DynamicTypeSize>)` | Clamps the device text size into the range on SDK screens; one size pins it. Default `Theme.allTextSizes`. Before or after configure; kept across configures; affects flows started afterwards. Navigation bars and alerts keep the device setting. UIKit: convert `UIContentSizeCategory` with `DynamicTypeSize(_:)`, which is nil for `.unspecified`. |
| `static func setAccentColor(_ color: UIColor?)` | Accent of SDK screens (buttons, links, pills, selected options, focused fields). Nil returns to the build's accent (default). A plain color is the same in light and dark; a dynamic color is followed in each mode. Pressed state darker, selected backgrounds a tint; text on accent buttons stays white. Before or after configure; kept across configures; affects flows started afterwards. |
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
| `static let Theme.allTextSizes: ClosedRange<DynamicTypeSize>` | Every size, `.xSmall ... .accessibility5`. Default of `setTextSizes`. |
| `enum SDKError: Error, Sendable { case notConfigured }` | Public type; no public API throws it in this release. |

## ESimsFlow

```swift
@MainActor public final class ESimsFlow
```

| Member | Meaning |
|--------|---------|
| `convenience init(navigationController: UINavigationController, onResult: @escaping (ESimFlowResult) -> Void)` | Creates the flow on the app's navigation controller with the strings from `configure(localization:)`, or the bundled ones. Precondition failure if the SDK is not configured. |
| `init(navigationController: UINavigationController, localization: ESimsLocalization, onResult: @escaping (ESimFlowResult) -> Void)` | Same, with strings for this flow only. |
| `func start(onProcessPayment: @escaping (String) -> Void)` | Pushes the browse-and-buy flow, starting at destinations. `onProcessPayment(orderId)` fires after an order is created. |
| `func showMyESims(onProcessPayment: @escaping (String) -> Void)` | Pushes the user's purchased eSIMs. Requires a non-blank `userId`, else `.failed` with `.userIdRequired` (no `orderId`) and nothing opens. `onProcessPayment` fires for top-ups. |
| `func showOrderResult(orderId: String)` | Activation screen for a paid order; it confirms the order when it appears. After `start` / `showMyESims` / an order link: presented full screen; it does not appear (and the order is not confirmed) while the app's payment UI is still presented, so call it in the payment UI's dismissal completion. On a fresh instance: pushed with the back button hidden. |
| `func open(_ link: ESimDeepLink, onProcessPayment: @escaping (String) -> Void)` | Opens a link. `.orderDetail`: pushes My eSIMs, then that order on top once it is found in the first five pages of history, else an "Order not found" alert over the list; needs a non-blank `userId`, else `.failed` with `.userIdRequired` and the link's `orderId`, and nothing opens; `onProcessPayment` fires for top-ups. `.orderResult`: same as `showOrderResult(orderId:)` on this instance. |

## ESimFlowResult

```swift
public typealias ESimFlowResult = G2TFlowResult<String, ESimFlowError>

@frozen
public enum G2TFlowResult<Success, Failure> {
    case completed(Success)
    case failed(Failure)
    case cancelled
}
```

`onResult` behaviour (one outcome per launch: called at most once, with one case). Switch on it for tracking and reconciling, then call one close function for every case that pops back to the depth recorded before the flow started, guarded by `depth > 0 && count > depth`:
- `.completed(orderId)`: the activation screen confirmed the order and the user tapped X. After `start` / `showMyESims` / an order link, the SDK dismisses the activation screen and the close function pops the pushed eSIM screens; on a fresh instance it pops the activation screen.
- `.failed(ESimFlowError)`: terminal, for the codes listed below. `orderId` is set when an order exists: reconcile it. No alert: the SDK already showed the error.
- `.cancelled`: the user left before the order was handed over, by Back or swipe-back from the flow's first screen (the destination list or the My eSIMs list). Never after `onProcessPayment` received an order or the activation screen showed, never after `.completed` / `.failed`, never for Back from a deeper screen, never for a fresh instance's `showOrderResult`. No payload; the SDK screens are already gone, so the close function pops nothing.
- An order still being created when the user leaves is never handed to `onProcessPayment`. An order that could not be created shows the SDK's alert on plan detail and reports nothing. `onProcessPayment` is a mid-flow hand-off, not an outcome.
- All callbacks run on the main thread. Use a new instance per entry; a second `start` / `showMyESims` / order-link `open` on the same instance abandons the earlier flow.

## ESimDeepLink

```swift
public enum ESimDeepLink: Sendable, Hashable {
    case orderDetail(orderId: String)
    case orderResult(orderId: String)
    public init?(url: URL)
}
```

`init?(url:)` returns nil for any URL that is not an eSIM link. It reads only the part from `gate2travel` on, so any scheme or path prefix works: `<scheme>://gate2travel/esim/orders/<orderId>` is `.orderDetail`, the same with `/success` appended is `.orderResult`, and `https://<domain>/<any path>/gate2travel/esim/orders/<orderId>[/success]` works too. Route words match in any letter case; the order ID is kept as written.

## SwiftUI views

| Signature | Meaning |
|-----------|---------|
| `struct ESimsFlowView: UIViewControllerRepresentable` `init(onProcessPayment: @escaping (String) -> Void, onResult: @escaping (ESimFlowResult) -> Void)` and `init(localization: ESimsLocalization, onProcessPayment:onResult:)` | Browse-and-buy flow in its own navigation controller. Without `localization`, uses the strings from `configure(localization:)`. No `showOrderResult` hook. Present as a sheet; close it in `onResult` for every case. Reports `.cancelled` once when removed before an order is handed over; never `.completed` or `.failed` (no activation screen). Precondition failure if not configured. |
| `@MainActor struct ESimOrderDetailsView: UIViewControllerRepresentable` `init(orderId: String, onResult: @escaping (ESimFlowResult) -> Void)` and `init(orderId: String, localization: ESimsLocalization, onResult:)` | Activation screen for a paid order; use after payment instead of `showOrderResult`. X on a confirmed order: `.completed(orderId)`; Close after a failure: `.failed` with `.orderConfirmationFailed` and `orderId`. Never reports `.cancelled`; removal before X / Close reports nothing. Close the sheet in `onResult` for every case. Precondition failure if not configured. |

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
    public let orderId: String?   // set when an order exists; reconcile it
}
```

No public initializer. `httpStatusCode` is currently always nil.

`public enum ESimErrorCode: String, Sendable`

| Case | Raw value | Sent | Meaning |
|------|-----------|------|---------|
| `orderConfirmationFailed` | `ORDER_CONFIRMATION_FAILED` | Yes | Close on the activation screen's error state, after any number of Try Again. Retryable. Localized message. `orderId` is the order shown. |
| `userIdRequired` | `USER_ID_REQUIRED` | Yes | `showMyESims` or an order link without a `userId`. Not retryable. English developer message. `orderId` is the link's order, nil for `showMyESims`. |
| `orderCreationFailed` | `ORDER_CREATION_FAILED` | No | No longer sent: the SDK shows its own alert on plan detail. Kept so code that names it compiles. |
| `networkError`, `unauthorized`, `forbidden`, `notFound`, `serverError`, `parseError`, `unknown` | `NETWORK_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `SERVER_ERROR`, `PARSE_ERROR`, `UNKNOWN` | No | Reserved. |

Always switch with a `default` branch.

## Localization

| Type | Meaning |
|------|---------|
| `protocol ESimsLocalization: Sendable` | All eSIM strings. Some members (filter, top-up, discount, banner strings, and `myEsimsLinkedOrderNotFoundTitle` / `Message` / `Dismiss` for the order link's "Order not found" alert) have English default implementations that show English in every language unless implemented. |
| `struct DefaultESimsLocalization: ESimsLocalization` `init()` | Bundled strings in en/ru/az. |
| `protocol SDKLocalizationProvider: Sendable` | Argument of `configure(localization:)`. Its `esims` part is used by every eSIM entry point created without its own `localization`. |
| `struct DefaultSDKLocalization` `init()`, `init(common: CommonLocalization, esims: ESimsLocalization)` | Provider for `configure`. `init()` uses the bundled strings. |
| `protocol CommonLocalization` / `struct DefaultCommonLocalization` `init()` | A few shared texts. Keep `DefaultCommonLocalization()` unless you need to change them. |

Custom eSIM strings: pass them once via `configure(localization: DefaultSDKLocalization(common: DefaultCommonLocalization(), esims: MyESimsLocalization()))`, or per entry point via `ESimsFlow(navigationController:localization:onResult:)`, `ESimsFlowView(localization:onProcessPayment:onResult:)` or `ESimOrderDetailsView(orderId:localization:onResult:)`. A per-entry argument wins.
