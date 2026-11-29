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
| My eSIMs does not open | Blank `userId` | `onFail` with `USER_ID_REQUIRED` | Configure with the real user ID |
| No Top up button | eSIM is not Active | Status shown on eSIM Detail | Expected behaviour |
| Buy spins then nothing; `onFail` `ORDER_CREATION_FAILED` | Order creation rejected | `.error` "Order creation failed: ..." | Show `error.message`; user can retry Buy |
| Nothing happens after successful payment | `showOrderResult` not called, called on a different or released `ESimsFlow`, or off the main actor | Breakpoint on the call; check the instance | Keep the flow in a property; call on the same instance on the main actor |
| Activation screen shows an error after payment | Payment not completed, or wrong order ID | `.error` "Order confirmation failed: ..." and `onFail` `ORDER_CONFIRMATION_FAILED` | Call `showOrderResult` only after payment succeeds, with the ID from `onProcessPayment` |
| Try again disappears on the activation screen | App dismisses or pops inside `onFail` | Read the `onFail` handler | Only log `ORDER_CONFIRMATION_FAILED` |
| eSIM screens stay on the stack after Done | `onComplete` does not pop | Stack count after Done | Record depth before starting; pop to it in `onComplete` |
| Payment failed and the user is stuck | App expects an SDK call for failure | None exists | Show the app's own message; user stays on detail and can Buy again (new order ID) |
| `ESimsFlowView` cannot be closed | Pushed or embedded, not presented | View hierarchy | Present it in a `.sheet` |
| eSIM entry hidden on Simulator | `isDeviceESimCapable` is false there | Runs on Simulator | Test on a real iPhone |
| Custom strings from `configure(localization:)` not shown | Entry point created with its own `localization:` argument, created before that `configure`, or a later `configure` omitted `localization` | Check the entry point's initializer and every `configure` call | Drop the per-entry argument, or pass `localization` on every `configure` call |
| Wrong language | No `language` closure on the last `configure` call (an earlier closure is not kept); app localizations decide | Check every `configure` call and the app's declared localizations | Pass `language:` returning `G2TLanguage` on every call |
| Language change not visible | Screen already open | Reopen the screen | Expected: screens opened after the change use it |
| Appearance change not visible | Applied after the screen opened | Reopen the screen | Call `setAppearance` before opening the flow |
| System font on SDK screens | `InterVariable.ttf` missing | `UIFont(name: "InterVariable", size: 12)` returns nil | Add the font file and `UIAppFonts` entry |

## Notes

- `onFail` is not called for browsing errors (lost connection and similar); those show a retry inside the SDK screens.
- `httpStatusCode` on `ESimFlowError` is always nil; use the logs to see HTTP status codes.
- `ESimFlowError` has no public initializer; unit tests should cover the app's handler logic, not construct the error.
- For support, collect `Gate2Travel.version`, the environment, the log excerpt, and the `ESimErrorCode` raw value and `message`.
