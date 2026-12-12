# Gate2Travel eSIM SDK troubleshooting

Turn on `consoleLevels: [.error, .info, .verbose]` and an `onLog` handler before working through this table. SDK console lines start with `[Gate2Travel] [LEVEL]` (OSLog subsystem `com.gate2travel.sdk`, category `Gate2Travel`); `onLog` receives the bare message and the level separately.

| Symptom | Likely cause | How to confirm | Fix |
|---------|--------------|----------------|-----|
| Package resolution fails for `ios-pashabank` | GitHub account in Xcode (or CI) lacks access to the private repo | Open the repo URL in a browser signed in as that account | Add an account with access in Xcode > Settings > Accounts; CI: SSH key or credential helper |
| `No such module 'Gate2TravelSDK'` | Product not linked to the target, or a framework missing | Target > General > Frameworks list | Add product `Gate2TravelSDK` (SPM) or all three XCFrameworks (manual) |
| Launch crash `Library not loaded: @rpath/Gate2Travel...` | Manual frameworks set to Do Not Embed | Frameworks list shows "Do Not Embed" | Set all three to Embed & Sign |
| Odd linker or runtime symbol errors after upgrade | Frameworks from different releases mixed | Compare versions of the three frameworks | Replace all three from one release |
| Crash "must be configured" when opening eSIM | Flow or SwiftUI view created before a successful `configure` | No "Gate2Travel configured" `.info` line before the crash | Configure first; gate on `ESimsAvailability.isAvailable` |
| `configure` throws ("Secure connection could not be set up") | Secure connection setup failed; nothing from that call is stored | `.error` line "Secure session setup failed" | Report to support with version and environment |
| Requests fail with 401 / 403, screens say unauthorized | API key does not match `environment` | `.error` "... failed (401)" or "(403)" | Use the key issued for that environment |
| Requests fail with a generic error on every screen | Connection, timeout or TLS failure before the server answers | `.info` "... started" lines with no matching "completed" or "failed" line | Check network and environment, then contact support |
| My eSIMs does not open | Blank `userId` | `.failed` with `USER_ID_REQUIRED` | Configure with the real user ID |
| No Top up button | eSIM is not Active | Status shown on eSIM Detail | Expected behaviour |
| Buy Now shows an alert and no `onProcessPayment` follows | Order creation rejected; the SDK shows that alert itself | `.error` "Order creation failed: ..." and the `Create Order` status line | Expected: the user can tap Buy Now again. Do not add an alert of your own |
| Build fails: extra arguments `onComplete` / `onFail`, or missing `onResult` | 1.x integration on 2.0 | Initializer calls with `onComplete:` and `onFail:` | Replace both with one `onResult:`, last, on every eSIM initializer; switch on the result, then call one close function for every case |
| Nothing happens after successful payment | The app's payment UI is still presented when `showOrderResult` is called, so the full-screen activation screen cannot appear. Less often, `showOrderResult` is never reached, or the `ESimsFlow` was released so `esimFlow?.showOrderResult` does nothing | Presented payment UI: `Screen: Order Result` is logged but no `Confirm Order started` follows, and `navigationController.presentedViewController` is non-nil at the call. Not reached or released: no `Screen: Order Result` line | Dismiss the payment UI and call `showOrderResult` in the dismissal completion; keep the flow in a property |
| Activation screen shows an error after payment | Payment not completed, or wrong order ID | `.error` "Order confirmation failed: ..." per failed attempt; `.failed` with `ORDER_CONFIRMATION_FAILED` only after Close | Call `showOrderResult` only after payment succeeds, with the ID from `onProcessPayment`; reconcile `error.orderId` |
| No `.completed` after Close | Since 2.0, Close after a failed confirmation reports `.failed` with `.orderConfirmationFailed`, once | `.info` "eSIM flow failed: the order could not be confirmed" | Close the flow for every result and reconcile `error.orderId` |
| eSIM screens stay on the stack after X or Close | `onResult` does not pop for every case | Stack count after the callback | Record depth before starting; in `onResult` call one close function for every case that pops back to it, guarded by `depth > 0 && count > depth` |
| Payment failed and the user is stuck | App expects an SDK call for failure | None exists | Show the app's own message; user stays on detail and can tap Buy Now again (new order ID) |
| Order link opens nothing; `.failed` with `USER_ID_REQUIRED` | Blank `userId` | `error.code` | Configure with the real user ID |
| Order link shows "Order not found" over My eSIMs | The order is not in the first five pages of the user's eSIM history, or a different `userId` | `.info` "Screen: My eSIMs List" with no "Screen: My eSIM Detail" after it | Check the order ID in the link and the configured `userId` |
| No `.cancelled` when the user or the app leaves the eSIM screens | Only the flow's first screen reports a cancel, while it is on top, and only until an order is handed over; nothing after `onProcessPayment`, `.completed` or `.failed` | No "eSIM flow cancelled" line | Expected |
| No `onProcessPayment` after Buy Now, and the user had left | The order was created after the user left the flow, so it is never handed over | `.info` "eSIM payment hand-off skipped: ..." | Expected |
| `ESimsFlowView` cannot be closed | Pushed or embedded, not presented | View hierarchy | Present it in a `.sheet` |
| eSIM entry hidden on Simulator | `isDeviceESimCapable` is false there | Runs on Simulator | Test on a real iPhone |
| Custom strings from `configure(localization:)` not shown | Entry point created with its own `localization:` argument, created before that `configure`, or a later `configure` omitted `localization` | Check the entry point's initializer and every `configure` call | Drop the per-entry argument, or pass `localization` on every `configure` call |
| Wrong language | No `language` closure on the last `configure` call (an earlier closure is not kept); app localizations decide | Check every `configure` call and the app's declared localizations | Pass `language:` returning `G2TLanguage` on every call |
| Language change not visible | Screen already open | Reopen the screen | Expected: screens opened after the change use it |
| Appearance change not visible | Applied after the screen opened | Reopen the screen | Call `setAppearance` before opening the flow |
| SDK text too large, or ignores the app's text size | No `setTextSizes` call (default is every size), or it was applied after the screen opened | Check the `setTextSizes` call; restart the flow | Call `setTextSizes` before opening the flow, with your range or one size such as `.xLarge ... .xLarge` |
| SDK buttons not in the app's accent color | No `setAccentColor` call, or applied after the flow started | Search the app for `setAccentColor` | Call `setAccentColor` with the app's color before opening the flow |
| System font on SDK screens | `InterVariable.ttf` missing | `UIFont(name: "InterVariable", size: 12)` returns nil | Add the font file and `UIAppFonts` entry |

## Notes

- `.failed` is not reported for browsing errors (lost connection and similar), which show a retry inside the SDK screens, nor for failed order creation or a failed confirmation attempt, which the SDK shows itself. Never add an error alert of your own.
- `error.orderId` is set when an order exists; reconcile that order.
- `httpStatusCode` on `ESimFlowError` is always nil; use the logs to see HTTP status codes.
- `ESimFlowError` has no public initializer; unit tests should cover the app's handler logic, not construct the error.
- For support, collect `Gate2Travel.version`, the environment, the log excerpt, and the `ESimErrorCode` raw value, `message` and `orderId`.
