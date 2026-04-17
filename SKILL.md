# Hotwire Native — Claude Code Skill

Expert-level knowledge for building iOS and Android apps with Hotwire Native. Covers the full stack: Swift/UIKit (iOS), Kotlin (Android), Bridge Components (JS ↔ Native), Path Configuration, and Rails integration.

## What is Hotwire Native

Hotwire Native is a **web-first framework** by 37signals for building native mobile apps. A WebView renders server-side HTML inside a native shell, with native navigation, transitions, and platform SDK access. Current versions: iOS 1.2.2, Android 1.2.5.

**Three levels of native integration:**
1. **Web screens** — pure server-rendered HTML (fastest to ship)
2. **Bridge Components** — web features that drive native UI elements via JS ↔ Native messaging
3. **Fully native screens** — complete Swift/Kotlin implementations

**How it works:**
1. WebView renders server HTML inside native shell
2. Link taps intercepted by Hotwire Native → delegated to native navigation
3. Screenshot captured before navigation for smooth back transitions
4. New screens pushed/presented using platform-native animations
5. External domain links open in SFSafariViewController (iOS) / Custom Tabs (Android)

## iOS — Complete Reference

### Package
`https://github.com/hotwired/hotwire-native-ios` (Swift Package Manager)

### Entry Point: `Hotwire`
```swift
public enum Hotwire {
    public static var config: HotwireConfig
    public static func registerBridgeComponents(_ componentTypes: [BridgeComponent.Type])
    public static func registerRouteDecisionHandlers(_ handlers: [any RouteDecisionHandler])
    public static func loadPathConfiguration(from sources: [PathConfiguration.Source])
}
```

### Configuration: `HotwireConfig`
```swift
public struct HotwireConfig {
    // User agent
    var applicationUserAgentPrefix: String?
    
    // UI behavior
    var showDoneButtonOnModals: Bool = false
    var backButtonDisplayMode: UINavigationItem.BackButtonDisplayMode = .default
    var hideTabBarWhenPushed: Bool = false
    var animateReplaceActions: Bool = false
    var debugLoggingEnabled: Bool = false
    
    // Path configuration
    var pathConfiguration: PathConfiguration
    
    // Factories (closures)
    var defaultViewController: (URL) -> VisitableViewController
    var defaultNavigationController: () -> UINavigationController
    var makeCustomWebView: (WKWebViewConfiguration) -> WKWebView
    var makeCustomErrorView: (Error, ErrorPresenter.Handler?) -> any ErrorPresentableView
    
    // JSON
    var jsonEncoder: JSONEncoder
    var jsonDecoder: JSONDecoder
}
```

### Navigator
```swift
public class Navigator {
    weak var delegate: NavigatorDelegate?
    var rootViewController: UINavigationController { get }
    var activeNavigationController: UINavigationController { get }
    var activeWebView: WKWebView { get }
    var session: Session
    var modalSession: Session
    
    convenience init(configuration: Navigator.Configuration, delegate: NavigatorDelegate? = nil)
    func start()
    func route(_ url: URL, options: VisitOptions? = nil, parameters: [String: Any]? = nil)
    func route(_ proposal: VisitProposal)
    func pop(animated: Bool = true)
    func clearAll(animated: Bool = false)
    func reload()
}

struct Navigator.Configuration {
    let name: String
    let startLocation: URL
}
```

### NavigatorDelegate
```swift
protocol NavigatorDelegate: AnyObject {
    func handle(proposal: VisitProposal, from navigator: Navigator) -> ProposalResult
    func visitableDidFailRequest(_ visitable: Visitable, error: Error, retryHandler: (() -> Void)?)
    func didReceiveAuthenticationChallenge(_ challenge: URLAuthenticationChallenge, 
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void)
    // Optional
    func formSubmissionDidStart(to url: URL)
    func formSubmissionDidFinish(at url: URL)
    func requestDidFinish(at url: URL)
}

enum ProposalResult: Equatable {
    case accept                          // Route standard VisitableViewController
    case acceptCustom(UIViewController)  // Route custom view controller
    case reject                          // Do not navigate
}
```

### Tab Bar Controller
```swift
struct HotwireTab: Identifiable, Hashable {
    let id: String
    let title: String
    let image: UIImage?
    let selectedImage: UIImage?
    let url: URL
    let isSearchTab: Bool
    
    init(id: String? = nil, title: String, image: UIImage?, 
         selectedImage: UIImage? = nil, url: URL, isSearchTab: Bool = false)
}

open class HotwireTabBarController: UITabBarController, NavigationHandler {
    init(navigatorDelegate: NavigatorDelegate? = nil)
    var activeNavigator: Navigator { get }
    func load(_ tabs: [HotwireTab])
    func navigator(for tab: HotwireTab) -> Navigator?
    func route(_ url: URL)
    func route(_ proposal: VisitProposal)
}
```

### Session
```swift
public class Session: NSObject {
    weak var delegate: SessionDelegate?
    let webView: WKWebView
    var topmostVisitable: Visitable? { get }
    var activeVisitable: Visitable? { get }
    
    init(webView: WKWebView)
    convenience init(webViewConfiguration: WKWebViewConfiguration? = nil)
    func visit(_ visitable: Visitable, action: VisitAction)
    func visit(_ visitable: Visitable, options: VisitOptions? = nil, reload: Bool = false)
    func reload()
    func clearSnapshotCache()
}
```

### Visit Types
```swift
enum VisitAction: String, Codable {
    case advance   // Push new screen
    case replace   // Replace current screen
    case restore   // Restore from history
}

struct VisitOptions: Codable {
    let action: VisitAction
    let response: VisitResponse?
}

struct VisitProposal {
    let url: URL
    let options: VisitOptions
    let properties: PathProperties  // [String: AnyHashable]
    let parameters: [String: Any]?
}
```

### HotwireWebViewController
```swift
open class HotwireWebViewController: VisitableViewController, BridgeDestination {
    lazy var bridgeDelegate: BridgeDelegate
    // Inherits all lifecycle methods
    // Bridge lifecycle automatically wired
}
```

### Native Screens (iOS)
Conform to `PathConfigurationIdentifiable`:
```swift
class MyNativeViewController: UIViewController, PathConfigurationIdentifiable {
    static var pathConfigurationIdentifier: String { "my-screen" }
    init(url: URL) { ... }
}
```
In `NavigatorDelegate.handle(proposal:)` return `.acceptCustom(MyNativeViewController(url: proposal.url))`.

Path config rule:
```json
{ "patterns": ["/my-screen"], "properties": { "view_controller": "my-screen" } }
```

### Error Types
```swift
enum TurboError: LocalizedError, Equatable {
    case networkFailure
    case timeoutFailure
    case contentTypeMismatch
    case pageLoadFailure
    case http(statusCode: Int)
}
```

### Route Decision Handlers
Built-in order:
1. `AppNavigationRouteDecisionHandler` — same-domain → in-app
2. `SafariViewControllerRouteDecisionHandler` — external → SFSafariViewController
3. `SystemNavigationRouteDecisionHandler` — system URLs (mailto:, tel:, sms:)

Custom:
```swift
struct MyRouteHandler: RouteDecisionHandler {
    var name: String { "my-handler" }
    func matches(location: URL, configuration: Navigator.Configuration) -> Bool { ... }
    func handle(location: URL, configuration: Navigator.Configuration, navigator: Navigator) -> Router.Decision { ... }
}
Hotwire.registerRouteDecisionHandlers([MyRouteHandler()])
```

### iOS Typical App Structure
```
MyApp/
├── AppDelegate.swift          # Firebase, config, Hotwire setup
├── SceneController.swift      # UIWindowSceneDelegate, tab bar, navigation
├── CustomNavigationController.swift  # Modal sheet styling (optional)
├── Models/
│   └── Tab.swift              # Tab definitions
├── Components/                # Bridge components (native side)
│   └── ButtonComponent.swift
├── ViewControllers/           # Native screens
│   └── RefreshAppViewController.swift
├── Info.plist
├── GoogleService-Info.plist   # Firebase
└── Assets.xcassets
```

### iOS Setup Pattern
```swift
// SceneController.swift
class SceneController: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    private lazy var tabBarController = HotwireTabBarController(navigatorDelegate: self)
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        
        // Configure Hotwire
        Hotwire.config.debugLoggingEnabled = true
        Hotwire.config.makeCustomWebView = { config in
            config.allowsInlineMediaPlayback = true
            return WKWebView(frame: .zero, configuration: config)
        }
        Hotwire.loadPathConfiguration(from: [
            .server(URL(string: "https://myapp.com/configurations/ios_v1")!)
        ])
        Hotwire.registerBridgeComponents([ButtonComponent.self])
        
        // Setup tabs
        tabBarController.load([
            HotwireTab(title: "Home", image: UIImage(systemName: "house"), 
                       url: URL(string: "https://myapp.com/")!),
            HotwireTab(title: "Profile", image: UIImage(systemName: "person"),
                       url: URL(string: "https://myapp.com/profile")!)
        ])
        
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = tabBarController
        window?.makeKeyAndVisible()
    }
}

extension SceneController: NavigatorDelegate {
    func handle(proposal: VisitProposal, from navigator: Navigator) -> ProposalResult {
        .accept
    }
}
```

## Android — Complete Reference

### Dependencies
```kotlin
// build.gradle.kts
dependencies {
    implementation("dev.hotwire:core:1.2.4")
    implementation("dev.hotwire:navigation-fragments:1.2.4")
}
```

### Entry Point: `Hotwire`
```kotlin
object Hotwire {
    val config: HotwireConfig
    fun loadPathConfiguration(context: Context, location: PathConfiguration.Location, 
                              options: PathConfiguration.LoaderOptions = default)
}

// Extension functions on HotwireConfig
Hotwire.registerFragmentDestinations(WebFragment::class, ModalFragment::class)
Hotwire.registerBridgeComponents(BridgeComponentFactory("button", ::ButtonComponent))
Hotwire.registerRouteDecisionHandlers(MyRouteHandler())
```

### HotwireConfig
```kotlin
class HotwireConfig {
    var pathConfiguration: PathConfiguration
    var registeredBridgeComponentFactories: List<BridgeComponentFactory<*, BridgeComponent<*>>>
    var jsonConverter: BridgeComponentJsonConverter?
    var offlineRequestHandler: OfflineRequestHandler?
    var debugLoggingEnabled: Boolean = false
    var webViewDebuggingEnabled: Boolean = false
    var makeCustomWebView: (Context) -> HotwireWebView
    var applicationUserAgentPrefix: String?
    val userAgent: String
}
```

### HotwireActivity
```kotlin
abstract class HotwireActivity : AppCompatActivity() {
    abstract fun navigatorConfigurations(): List<NavigatorConfiguration>
    open fun onNavigatorReady(navigator: Navigator) {}
    val delegate: HotwireActivityDelegate
}

data class NavigatorConfiguration(
    val name: String,
    val startLocation: String,
    val navigatorHostId: Int  // R.id.xxx of FragmentContainerView
)
```

### Navigator (Android)
```kotlin
class Navigator {
    val host: NavigatorHost
    val configuration: NavigatorConfiguration
    val activity: HotwireActivity
    val currentDestination: HotwireDestination?
    val location: String?
    val session: Session
    
    fun isReady(): Boolean
    fun route(location: String, options: VisitOptions? = null, bundle: Bundle? = null)
    fun pop()
    fun clearAll(onCleared: () -> Unit)
    fun reset(onReset: () -> Unit)
}
```

### Fragments

**Web Fragment (standard):**
```kotlin
@HotwireDestinationDeepLink(uri = "hotwire://fragment/web")
class WebFragment : HotwireWebFragment() {
    // Layout with AppBarLayout + MaterialToolbar + WebView
}
```

**Modal Bottom Sheet:**
```kotlin
@HotwireDestinationDeepLink(uri = "hotwire://fragment/web/modal/sheet")
class WebModalSheetFragment : HotwireWebBottomSheetFragment() {
    // Bottom sheet modal for forms
}
```

**Native Fragment:**
```kotlin
@HotwireDestinationDeepLink(uri = "hotwire://fragment/numbers")
class NumbersFragment : HotwireFragment() {
    override fun onCreateView(...): View { ... }
    override fun onBeforeNavigation() { }
    override fun refresh(displayProgress: Boolean) { }
}
```

Register all: `Hotwire.registerFragmentDestinations(WebFragment::class, WebModalSheetFragment::class, NumbersFragment::class)`

### HotwireWebFragmentCallback
```kotlin
interface HotwireWebFragmentCallback {
    val hotwireView: HotwireView?
    fun createProgressView(location: String): View
    fun createErrorView(error: VisitError): View
    fun onWebViewAttached(webView: HotwireWebView)
    fun onWebViewDetached(webView: HotwireWebView)
    fun onColdBootPageStarted(location: String)
    fun onColdBootPageCompleted(location: String)
    fun onVisitStarted(location: String)
    fun onVisitCompleted(location: String, completedOffline: Boolean)
    fun onVisitErrorReceived(location: String, error: VisitError)
    fun onFormSubmissionStarted(location: String)
    fun onFormSubmissionFinished(location: String)
}
```

### Visit Types (Android)
```kotlin
enum class VisitAction { ADVANCE, REPLACE, RESTORE }

enum class Presentation {
    DEFAULT, PUSH, POP, REPLACE, CLEAR_ALL, REPLACE_ROOT, REFRESH, NONE
}

enum class PresentationContext { DEFAULT, MODAL }
```

### Error Types (Android)
```kotlin
sealed interface VisitError { fun description(): String }
sealed interface HttpError : VisitError { val statusCode: Int }
// HttpError.Unauthorized (401), HttpError.NotFound (404), HttpError.InternalServerError (500), etc.
sealed interface LoadError : VisitError // NotPresent, NotReady
sealed interface WebError : VisitError  // HostLookup, Timeout, Connect, IO, etc.
```

### Android Layout Pattern
```xml
<!-- activity_main.xml -->
<LinearLayout>
    <!-- One FragmentContainerView per tab -->
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/main_nav_host"
        android:name="dev.hotwire.navigation.navigator.NavigatorHost" />
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/tab2_nav_host"
        android:name="dev.hotwire.navigation.navigator.NavigatorHost" />
    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_nav" />
</LinearLayout>
```

### Android Setup Pattern
```kotlin
// HotwireApplication.kt
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Hotwire.config.debugLoggingEnabled = BuildConfig.DEBUG
        Hotwire.config.applicationUserAgentPrefix = "My App"
        Hotwire.registerFragmentDestinations(WebFragment::class, WebModalSheetFragment::class)
        Hotwire.registerBridgeComponents(BridgeComponentFactory("button", ::ButtonComponent))
        Hotwire.loadPathConfiguration(
            context = this,
            location = PathConfiguration.Location(
                assetFilePath = "json/configuration.json",
                remoteFileUrl = "${BASE_URL}/configurations/android_v1.json"
            )
        )
    }
}

// MainActivity.kt
class MainActivity : HotwireActivity() {
    override fun navigatorConfigurations() = listOf(
        NavigatorConfiguration(
            name = "main",
            startLocation = "${BASE_URL}/",
            navigatorHostId = R.id.main_nav_host
        )
    )
}
```

### Android Typical App Structure
```
app/src/main/java/com/example/
├── MyApplication.kt          # Hotwire init, fragment registration
├── MainActivity.kt           # HotwireActivity, navigator configs
├── fragments/
│   ├── WebFragment.kt         # Standard web fragment
│   ├── WebModalSheetFragment.kt  # Bottom sheet modal
│   └── RefreshAppFragment.kt  # App refresh trigger
├── components/                # Bridge components (native side)
│   └── ButtonComponent.kt
├── models/
│   └── Tab.kt                # Tab definitions
└── services/
    └── FirebaseMessagingService.kt  # FCM push notifications
```

## Bridge Components — Complete Reference

### JavaScript Side (Web)

**Package:** `@hotwired/hotwire-native-bridge`

Install: `npm install @hotwired/hotwire-native-bridge` or `importmap pin @hotwired/hotwire-native-bridge`

```javascript
import { BridgeComponent, BridgeElement } from "@hotwired/hotwire-native-bridge"

export default class extends BridgeComponent {
    static component = "form"  // REQUIRED: unique name

    connect() {
        super.connect()
        // Component connected to DOM
        this.send("connect", { title: "My Form" }, (response) => {
            // Native replied — execute callback (e.g., click the web element)
            this.element.click()
        })
    }

    disconnect() {
        super.disconnect()
        // Cleanup
    }
}
```

**BridgeComponent API (JS):**
- `static component` — unique identifier string (REQUIRED)
- `static get shouldLoad()` — checks if native supports this component
- `this.enabled` — boolean, true if native supports and not opted out
- `this.platformOptingOut` — checks `data-controller-optout-<platform>`
- `this.bridge` — the Bridge instance (`window.HotwireNative.web`)
- `this.bridgeElement` — BridgeElement wrapper for `this.element`
- `this.send(event, data, callback)` — send message to native
- `connect()` / `disconnect()` — Stimulus lifecycle
- `restore()` — called on `native:restore` event

**BridgeElement API (JS):**
- `title` — `data-bridge-title` || `aria-label` || `textContent`
- `enabled` / `disabled` — checks `data-bridge-disabled`
- `bridgeAttribute(name)` — gets `data-bridge-{name}`
- `setBridgeAttribute(name, value)` — sets `data-bridge-{name}`
- `click()` — clicks element

**Message Format (Wire):**
```json
{
    "id": "1",
    "component": "form",
    "event": "connect",
    "data": {
        "title": "Submit",
        "metadata": { "url": "https://example.com/page" }
    }
}
```

**HTML Data Attributes:**
```html
<html data-bridge-platform="ios|android" data-bridge-components="form button menu">

<!-- Bridge element -->
<button data-controller="bridge--form"
        data-bridge-title="Submit"
        data-bridge-disabled="false">
    Submit
</button>

<!-- Platform opt-out -->
<div data-controller="bridge--form"
     data-controller-optout-ios="bridge--form">
    <!-- Only active on Android -->
</div>
```

**CSS to hide web elements when native component active:**
```css
[data-bridge-components~="button"] [data-controller~="bridge--button"] {
    display: none;
}
```

### iOS Bridge Component (Native Side)
```swift
final class FormComponent: BridgeComponent {
    override class var name: String { "form" }
    
    // REQUIRED: handle incoming messages from web
    override func onReceive(message: Message) {
        guard let data: FormData = message.data() else { return }
        switch message.event {
        case "connect":
            configureNativeUI(with: data)
        case "submitEnabled":
            enableSubmitButton()
        default:
            break
        }
    }
    
    private func configureNativeUI(with data: FormData) {
        guard let viewController = delegate?.destination as? UIViewController else { return }
        let action = UIAction { [unowned self] _ in
            self.reply(to: "connect")  // Triggers web callback
        }
        let item = UIBarButtonItem(title: data.title, primaryAction: action)
        viewController.navigationItem.rightBarButtonItem = item
    }
    
    // Lifecycle hooks (optional)
    override func onViewDidLoad() { }
    override func onViewWillAppear() { }
    override func onViewDidAppear() { }
    override func onViewWillDisappear() { }
    override func onViewDidDisappear() { }
}

struct FormData: Decodable {
    let title: String
}

// Register
Hotwire.registerBridgeComponents([FormComponent.self])
```

**Reply methods (iOS):**
```swift
reply(with: message)                    // Reply with full message
reply(to: "event")                      // Reply to event with original data
reply(to: "event", with: jsonString)    // Reply with JSON string
reply(to: "event", with: encodableObj)  // Reply with Encodable
receivedMessage(for: "event")           // Get last message for event
```

### Android Bridge Component (Native Side)
```kotlin
class FormComponent(
    name: String,
    private val delegate: BridgeDelegate<HotwireDestination>
) : BridgeComponent<HotwireDestination>(name, delegate) {

    override fun onReceive(message: Message) {
        when (message.event) {
            "connect" -> handleConnect(message)
            "submitEnabled" -> handleSubmitEnabled()
        }
    }

    private fun handleConnect(message: Message) {
        val data = message.data<FormData>() ?: return
        // Setup native UI
    }
    
    private fun onButtonTapped() {
        replyTo("connect")  // Triggers web callback
    }
    
    // Lifecycle hooks (optional)
    override fun onStart() { }
    override fun onStop() { }
}

@Serializable
data class FormData(val title: String)

// Register
Hotwire.registerBridgeComponents(
    BridgeComponentFactory("form", ::FormComponent)
)
```

**Reply methods (Android):**
```kotlin
replyWith(message)                  // Reply with full message
replyTo("event")                    // Reply to event with original data
replyTo("event", jsonString)        // Reply with JSON string
replyTo("event", encodableObj)      // Reply with serializable object
receivedMessageFor("event")         // Get last message for event
```

## Path Configuration

JSON file controlling navigation behavior. Two top-level objects: `settings` and `rules`.

### Structure
```json
{
    "settings": {
        "feature_flags": [
            { "name": "new_onboarding", "enabled": true }
        ],
        "tabs": [
            { "id": "home", "title": "Home", "url": "/", "icon": "house" }
        ]
    },
    "rules": [
        {
            "patterns": [".*"],
            "properties": {
                "context": "default",
                "pull_to_refresh_enabled": true
            }
        },
        {
            "patterns": ["/new$", "/edit$"],
            "properties": {
                "context": "modal",
                "pull_to_refresh_enabled": false
            }
        },
        {
            "patterns": ["/native-screen"],
            "properties": {
                "view_controller": "native-screen",
                "uri": "hotwire://fragment/native-screen"
            }
        }
    ]
}
```

### Rules Processing
- Rules are matched **sequentially** — later rules override earlier ones
- `patterns` are **regular expressions** matched against URL path
- First rule usually matches `.*` as default

### Cross-Platform Properties
| Property | Values | Description |
|----------|--------|-------------|
| `context` | `default`, `modal` | Navigation context |
| `presentation` | `default`, `push`, `pop`, `replace`, `replace_root`, `clear_all`, `refresh`, `none` | How to present |
| `pull_to_refresh_enabled` | `true`/`false` | Enable pull-to-refresh |
| `animated` | `true`/`false` | Animate transition |

### iOS-Only Properties
| Property | Values | Description |
|----------|--------|-------------|
| `view_controller` | string identifier | Maps to `PathConfigurationIdentifiable` |
| `modal_style` | `large`, `medium`, `full`, `pageSheet`, `formSheet` | Modal presentation style |

### Android-Only Properties
| Property | Values | Description |
|----------|--------|-------------|
| `uri` | `hotwire://fragment/xxx` | Maps to `@HotwireDestinationDeepLink` |
| `fallback_uri` | URI string | Fallback fragment if URI not found |
| `title` | string | Page title |

### Loading Strategy
**Always bundle locally AND host remotely.** Loading order: local file → cached server copy → fresh server download.

```swift
// iOS
Hotwire.loadPathConfiguration(from: [
    .file(Bundle.main.url(forResource: "path-configuration", withExtension: "json")!),
    .server(URL(string: "https://myapp.com/configurations/ios_v1.json")!)
])
```

```kotlin
// Android
Hotwire.loadPathConfiguration(
    context = this,
    location = PathConfiguration.Location(
        assetFilePath = "json/configuration.json",
        remoteFileUrl = "https://myapp.com/configurations/android_v1.json"
    )
)
```

### Versioning Convention
- iOS: `/configurations/ios_v1.json`
- Android: `/configurations/android_v1.json`

Bump version number when breaking changes are made that require app update.

## Rails Integration

### Navigation Helpers (`turbo-rails` gem)
```ruby
# In controllers — handle modal dismiss + navigation
recede_or_redirect_to(url)   # Pop modal → pop visible screen
refresh_or_redirect_to(url)  # Pop modal → reload visible screen
resume_or_redirect_to(url)   # Pop modal only
```

### Server Path Configuration Endpoint
```ruby
# config/routes.rb
get "configurations/ios_v1", to: "configurations#ios"
get "configurations/android_v1", to: "configurations#android"

# app/controllers/configurations_controller.rb
class ConfigurationsController < ApplicationController
    def ios
        render json: {
            settings: { tabs: current_tabs },
            rules: path_rules
        }
    end
end
```

### Turbo Native User Agent Detection
```ruby
# Check if request is from native app
request.user_agent.include?("Hotwire Native")

# Platform-specific
request.user_agent.include?("Hotwire Native iOS")
request.user_agent.include?("Hotwire Native Android")

# Helper
def native_app?
    request.user_agent.to_s.include?("Hotwire Native")
end
```

### Bridge Component Stimulus Controller Registration
```ruby
# config/importmap.rb
pin "@hotwired/hotwire-native-bridge", to: "hotwire-native-bridge.js"

# app/javascript/controllers/bridge/form_controller.js
import { BridgeComponent } from "@hotwired/hotwire-native-bridge"
export default class extends BridgeComponent {
    static component = "form"
    // ...
}
```

## Push Notifications (FCM)

### iOS Pattern
```swift
// AppDelegate.swift
import FirebaseMessaging

class AppDelegate: UIResponder, UIApplicationDelegate, MessagingDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions...) -> Bool {
        FirebaseApp.configure()
        Messaging.messaging().delegate = self
        return true
    }
    
    func messaging(_ messaging: Messaging, didReceiveRegistrationToken fcmToken: String?) {
        // Store as pending until user authenticated
        UserDefaults.standard.set(fcmToken, forKey: "pending_fcm_token")
        registerTokenWithBackend(token: fcmToken)
    }
    
    func registerTokenWithBackend(token: String?) {
        // Copy cookies from WKWebsiteDataStore for auth
        WKWebsiteDataStore.default().httpCookieStore.getAllCookies { cookies in
            // POST to /api/device_tokens with { token, platform: "ios", device_id }
        }
    }
}
```

### Android Pattern
```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {
    override fun onNewToken(token: String) {
        // Store pending, register when authenticated
        getSharedPreferences("app", MODE_PRIVATE)
            .edit().putString("pending_fcm_token", token).apply()
        registerTokenWithBackend(token)
    }
    
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        val title = remoteMessage.notification?.title ?: remoteMessage.data["title"]
        val body = remoteMessage.notification?.body ?: remoteMessage.data["body"]
        val deepLink = remoteMessage.data["deep_link"]
        // Create notification with PendingIntent
    }
    
    private fun registerTokenWithBackend(token: String) {
        // Copy cookies from CookieManager for auth
        val cookies = CookieManager.getInstance().getCookie(BASE_URL)
        // POST to /api/device_tokens with { token, platform: "android", device_id }
    }
}
```

### Deferred Token Registration Pattern
1. FCM token arrives (may be before user auth)
2. Store as `pending_fcm_token` in UserDefaults/SharedPreferences
3. After user authenticates (cookies available), register with backend
4. On app resume, check for pending tokens and retry
5. Clear pending token after successful registration

## Common Patterns

### Server-Driven Tab Labels
Fetch tab labels from server configuration to allow updates without app releases:
```json
{
    "user_preferences": {
        "tab_labels": {
            "home": "Dashboard",
            "profile": "My Account"
        }
    }
}
```

### Cookie-Based API Authentication
Both platforms share WebView cookies with native HTTP requests for authenticated API calls (push token registration, config fetching).

### Refresh App Pattern
A special "refresh_app" path that triggers:
1. Navigator reset (clear navigation stack)
2. Path configuration reload
3. Tab label refresh
4. Notification permission request

### Progressive Enhancement Strategy
1. **Start with web** — render everything server-side
2. **Add bridge components** — enhance buttons, forms, menus with native UI
3. **Go native selectively** — only for features requiring full platform access (camera, sensors, etc.)
4. **Server controls rollout** — remove `view_controller`/`uri` from path config to fall back to web

## When to Go Native vs Stay Web

**Go native:**
- Home screens / dashboards requiring fast, cached access
- Maps, camera, sensors, HealthKit — anything requiring platform APIs
- Screens needing offline support

**Stay web:**
- CRUD operations (forms, lists, detail views)
- Screens that change frequently (settings, preferences)
- Dynamic heterogeneous content (news feeds, timelines)
- Any screen where server-side logic is complex

**Rule of thumb:** Each native screen requires API changes with backward compatibility across all app versions. Bridge components are the sweet spot — native UI without native screens.

## Gotchas & Common Mistakes

### Authentication

**Session cookies expire on app close.** Rails `cookies.encrypted[:user_id]` creates session cookies that expire when the "browser" (app) closes. Fix: use `cookies.permanent.encrypted[:user_id]` for persistent login (20-year cookie).

**iOS cookies are automatic.** Hotwire Native iOS copies cookies from WKWebView to `HTTPCookieStorage.shared` after every web request. No manual cookie handling needed for native HTTP requests.

**Android cookies are manual.** You must explicitly copy cookies for native HTTP requests:
```kotlin
CookieManager.getInstance().getCookie(baseURL)?.let {
    connection.setRequestProperty("Cookie", it)
}
```

**Skip CSRF for native JSON endpoints.** Native HTTP requests don't include CSRF tokens:
```ruby
skip_before_action :verify_authenticity_token  # For JSON-only native endpoints
```

### Bridge Component Cleanup (Critical)

**Always implement disconnect().** When navigating away, native UI elements (toolbar buttons) persist because only web content reloads:
```javascript
// JS side — ALWAYS do this
disconnect() {
    super.disconnect()
    this.send("disconnect")
}
```
```swift
// iOS — remove native UI on disconnect
if message.event == "disconnect" {
    viewController?.navigationItem.rightBarButtonItem = nil
}
```

**Android duplicate button bug.** `toolbar?.addView()` adds new views each time without removing old ones. Always remove before adding:
```kotlin
private val buttonId = 1
override fun onReceive(message: Message) {
    if (message.event == "connect") { removeButton(); addButton(message) }
    else if (message.event == "disconnect") { removeButton() }
}
```

### Android Setup Gotchas

**Emulator uses 10.0.2.2 for localhost.** The Android emulator runs behind a virtual firewall. Use `10.0.2.2` instead of `localhost` to reach the host machine's Rails server. iOS simulator uses `localhost` directly.

**SDK 35+ edge-to-edge rendering.** Apps render behind the status bar. Must call:
```kotlin
enableEdgeToEdge()
setContentView(R.layout.activity_main)
findViewById<View>(R.id.main).applyDefaultImeWindowInsets()
```

**Cleartext traffic for dev.** Add to AndroidManifest.xml:
```xml
android:usesCleartextTraffic="true"
```

**JSON serialization for bridge components.** Required setup:
1. Add `org.jetbrains.kotlin.plugin.serialization` plugin
2. Add `org.jetbrains.kotlinx:kotlinx-serialization-json` dependency
3. Set `Hotwire.config.jsonConverter = KotlinXJsonConverter()`

**Android path config requires wildcard rule.** Must include a `".*"` catch-all rule. iOS works without it.

### iOS Setup Gotchas

**SPM version pinning.** Hotwire Native introduces breaking changes in minor versions. Use "Up to Next Minor Version" in Swift Package Manager.

**Encryption compliance.** Add to Info.plist to skip the dialog on every upload:
```xml
<key>ITSAppUsesNonExemptEncryption</key>
<false/>
```

**Camera requires Info.plist keys.** `NSCameraUsageDescription` and `NSMicrophoneUsageDescription`.

## Tailwind CSS Integration

Custom variants to style differently in native vs web:

**Tailwind v4:**
```css
@custom-variant hotwire-native {
    html[data-hotwire-native] & { @slot }
}
@custom-variant not-hotwire-native {
    html:not([data-hotwire-native]) & { @slot }
}
```

**Tailwind v3:**
```javascript
plugins: [
    ({ addVariant }) => {
        addVariant("hotwire-native", "html[data-hotwire-native-app] &")
        addVariant("not-hotwire-native", "html:not([data-hotwire-native-app]) &")
    }
]
```

Usage: `class="bg-white hotwire-native:bg-black"`

**Show/hide elements per platform:**
```erb
<%# Only visible in native app %>
<%= link_to "Sign out", session_path,
    class: "d-none d-hotwire-native-block",
    data: { turbo_method: "delete" } %>
```

## Native Screens (Detailed Patterns)

### iOS with SwiftUI
```swift
// 1. ViewModel
@Observable class HikeViewModel {
    var hike: Hike?
    private let url: URL
    init(url: URL) { self.url = url.appendingPathExtension("json") }
    func fetch() async {
        let (data, _) = try await URLSession.shared.data(from: url)
        hike = try JSONDecoder().decode(Hike.self, from: data)
    }
}

// 2. SwiftUI View
struct MapView: View {
    var viewModel: HikeViewModel
    var body: some View {
        Map { if let hike = viewModel.hike { Marker(hike.name, coordinate: hike.coordinate) } }
        .task { await viewModel.fetch() }
    }
}

// 3. Hosting Controller
class MapController: UIHostingController<MapView>, PathConfigurationIdentifiable {
    static var pathConfigurationIdentifier: String { "map" }
    convenience init(url: URL) {
        self.init(rootView: MapView(viewModel: HikeViewModel(url: url)))
    }
}

// 4. NavigatorDelegate
func handle(proposal: VisitProposal, from navigator: Navigator) -> ProposalResult {
    switch proposal.properties["view_controller"] as? String {
    case "map": return .acceptCustom(MapController(url: proposal.url))
    default: return .accept
    }
}
```

### Android with Jetpack Compose
```kotlin
// 1. Fragment
@HotwireDestinationDeepLink(uri = "hotwire://fragment/map")
class MapFragment : HotwireFragment() {
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        val viewModel = HikeViewModel(url = "${navigator.location}.json")
        val view = inflater.inflate(R.layout.fragment_map, container, false)
        view.findViewById<ComposeView>(R.id.compose_view).setContent { MapView(viewModel) }
        return view
    }
}

// 2. ViewModel
class HikeViewModel(private val url: String) : ViewModel() {
    var hike = mutableStateOf<Hike?>(null)
    suspend fun fetch() {
        val data = withContext(Dispatchers.IO) { URL(url).readText() }
        hike.value = /* parse JSON */
    }
}
```

### JSON Endpoint Convention
Append `.json` to existing routes. The ViewModel appends it automatically:
```ruby
# app/views/hikes/show.json.jbuilder
json.extract! @hike, :name, :latitude, :longitude
```

## Deep Linking

### iOS — NavigationHandler
```swift
class NotificationRouter: NSObject, UNUserNotificationCenterDelegate {
    private unowned let navigationHandler: NavigationHandler
    init(navigationHandler: NavigationHandler) { self.navigationHandler = navigationHandler }
    
    @MainActor
    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse) async {
        if let path = response.notification.request.content.userInfo["path"] as? String {
            navigationHandler.route(baseURL.appending(path: path))
        }
    }
}
// HotwireTabBarController conforms to NavigationHandler — pass it directly
UNUserNotificationCenter.current().delegate = NotificationRouter(navigationHandler: tabBarController)
```

### Android — Intent Extras
```kotlin
override fun onStart() {
    super.onStart()
    intent?.getStringExtra("path")?.let {
        delegate.currentNavigator?.route("$baseURL$it")
    }
    this.intent = null  // Prevent re-routing on next launch
}
```

## Snapshot Cache

- Screenshot captured before every navigation for smooth back transitions
- Single WebView moved between view controllers (not multiple WebViews)
- Every non-GET request (form submission) automatically clears the snapshot cache
- Ensures fresh content on back navigation after mutations

## Key Conventions

1. **Single shared WebView** per Navigator — all screens share one WKWebView (iOS) / WebView (Android)
2. **Screenshot caching** — captured before navigation for smooth back transitions
3. **URL-driven architecture** — every screen (including native) should correspond to a URL
4. **Path config bundled + remote** — always include local fallback for offline
5. **Sequential rule matching** — later rules override earlier ones
6. **Spanish naming OK** — medical/domain terms in Spanish are standard (Paciente, Consultum)
7. **Stimulus controllers** — bridge components extend Stimulus, use standard lifecycle
8. **Cookie auth preferred** — Devise/session cookies shared between WebView and API calls
9. **Minimal native code** — most logic lives in Rails backend
10. **Server-driven config** — tabs, labels, features controlled from backend JSON
