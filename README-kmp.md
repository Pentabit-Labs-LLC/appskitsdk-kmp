# AppsKit SDK v10: Android and Kotlin Multiplatform guide

One guide for every app that gets AppsKit from Maven: **Android-only apps**, **Kotlin / Compose Multiplatform apps (Android + iOS)**, and the **iOS side of a multiplatform app**. Pick your setup in section 1, follow only the sections that name it, then use the ad calls in section 6.

- **Version:** `10.1.0.2`
- **Android:** minSdk 24, **compileSdk 37 or higher** (the Compose libraries the SDK uses require it; targetSdk can stay lower)
- **iOS (multiplatform apps):** iOS 15.0 or higher, arm64 devices and Apple-silicon simulators
- **Ad networks:** Google AdMob (Next Gen SDK), AppLovin MAX, Pentabit Ads
- **Formats:** app open, interstitial, rewarded, banner, native, icon, paywall

Native iOS apps without Kotlin use the CocoaPods guide in the `appskitsdk-ios-pods` repository. Unity games use the package in `appskitsdk-unity`.

**Analytics.** Ad, paywall and purchase events are reported to the Pentabit Analytics library, which the SDK starts and keys for you with `SETTINGS.ANALYTICS_KEY` from your config (no key, no reporting). Your own events: `PentabitActions.track(...)`. Nothing else to wire.

---

## 1. Which setup are you?

| Your app | Dependency | Follow sections |
|---|---|---|
| Android only (Kotlin or Java, Compose or Views) | `ads-core` | 2, 3, 4 (Android), 6 (Android calls), 7 to 11 |
| Kotlin / Compose Multiplatform (Android + iOS) | `ads-kit-cmp` (brings `ads-core`) | 2, 3, 4 (Android), 5 (iOS), 6 (common calls), 7 to 11 |

---

## 2. Repositories (both setups)

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://pentabit-labs-llc.github.io/appskitsdk-kmp/maven-repo")   // AppsKit SDK
        maven("https://pentabit-labs-llc.github.io/pentabitads/maven-repo")      // Pentabit ads network
        maven("https://pentabit-labs-llc.github.io/pentabit-billing/maven-repo") { content { includeGroup("com.pentabit.billing") } }   // billing library, only for the SDK paywall
    }
}
```

Firebase, AdMob, AppLovin MAX, Ktor, SQLDelight and the other libraries the SDK needs come along automatically.

---

## 3. Dependency

### 3.1 Android only

`app/build.gradle.kts`:

```kotlin
android { compileSdk = 37 }

dependencies {
    implementation("com.pentabitlabs.appskit:ads-core:10.1.0.2")
    implementation("com.pentabit.billing:pentabit-billing:1.2.1")   // only for the SDK paywall
}
```

Showing a paywall designed in the dashboard (an `aks` paywall) also needs the billing library in the app (the SDK uses it but does not pass it on): `implementation("com.pentabit.billing:pentabit-billing:1.2.1")`. An app that never shows such a paywall can leave it out.

### 3.2 Kotlin / Compose Multiplatform

`shared/build.gradle.kts`:

```kotlin
kotlin {
    listOf(iosArm64(), iosSimulatorArm64()).forEach { target ->
        target.binaries.framework {
            baseName = "Shared"
            isStatic = true
            export("com.pentabitlabs.appskit:ads-core:10.1.0.2")   // Swift must see the SDK's Kotlin interfaces
        }
    }
    sourceSets {
        commonMain.dependencies {
            api("com.pentabitlabs.appskit:ads-kit-cmp:10.1.0.2")    // brings ads-core with it
        }
    }
}
```

Kotlin 2.2 or newer and the Compose Multiplatform plugin are required. The Android application module sets `compileSdk = 37` as in 3.1.

### 3.3 Plugins the Android app module needs itself (both setups)

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")   // the SDK contains compiled composables
    id("com.google.gms.google-services")        // with the app's own google-services.json
}
```

Add your own `google-services.json`. The SDK starts Firebase and fetches Remote Config itself; you do not call `FirebaseApp.initializeApp`.

### 3.4 Optional attribution libraries (Android)

The SDK reports revenue to the partners you enable in the config JSON. A partner library is **not** bundled; add only the ones you use, otherwise that entry is ignored with a warning in the log:

```kotlin
dependencies {
    implementation("com.adjust.sdk:adjust-android:5.8.1")
    implementation("com.android.installreferrer:installreferrer:2.2")
    implementation("com.appsflyer:af-android-sdk:6.18.3")                       // AppsFlyer
    implementation("com.reyun.solar.engine.oversea:solar-engine-core:1.3.4")    // Solar Engine, also add its Maven repo:
    // maven("https://maven-android.solar-engine.com/repository/se_sdk_for_android/")
}
```

---

## 4. Android start-up (both setups)

### 4.1 AndroidManifest.xml

```xml
<application android:name=".MyApp">
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY" />
</application>
```

`INTERNET`, `ACCESS_NETWORK_STATE` and the other permissions the SDK needs merge in automatically.

### 4.2 Host class

The SDK asks the app a few small questions through `AdsHost`:

```kotlin
class MyAdsHost(override val application: Application) : AdsHost {
    private val prefs = application.getSharedPreferences("ads", Context.MODE_PRIVATE)

    override val isDebug = BuildConfig.DEBUG
    override fun isAdsFree(): Boolean = prefs.getBoolean("pro", false)      // "remove ads" purchase
    override fun readConfig(): String? = prefs.getString("cfg", null)       // last good config, stored by the SDK
    override fun writeConfig(json: String) { prefs.edit().putString("cfg", json).apply() }
    override val remoteConfigMinFetchIntervalSec: Long = if (BuildConfig.DEBUG) 0 else 3600
    override val loadingMessage: String = "Loading ad…"
    override val appVersion: String = BuildConfig.VERSION_NAME              // up to four numbers, e.g. 1.0.0.0
    override val firstScreenKey: String? = "0_SPLASH"                       // optional: the first screen is warmed up first
}
```

`AdsHost` is an interface the app implements (the SDK has no ready-made Android host). Besides the members above, these have defaults and are overridden only when needed:

| Member | Default | Use |
|---|---|---|
| `isEnabled` | `true` | `false` switches the SDK off for a build or flavour |
| `isAmazon` | `false` | `true` for an Amazon Appstore build (reads the `AKS_V2_AMZN_*` key) |
| `remoteConfigRefreshAfterBackgroundSec` | `0` | fetch the config again after this many seconds in the background |
| `remoteConfigDefaultsResId` | `0` | `R.xml.remote_config_defaults`, so a first launch without internet has a config |
| `defaultAdsConfig` | `null` | the default ads config as text: only the encrypted `config` value (the text of the `config` field of the Remote Config value). Used when Firebase has no value of its own, before the XML default |
| `defaultPaywallConfig` | `null` | the same for the paywall config |
| `revenueSinks(application, logger)` | empty | your own revenue sinks (AppsFlyer, Adjust, Solar, ...) |
| `logSink` | `null` | receives every SDK log line, for an in-app log screen |

### 4.3 Application

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        AdsKit.init(MyAdsHost(this), if (BuildConfig.DEBUG) AdsMode.TEST else AdsMode.LIVE)   // local only, no network
    }
}
```

`AdsMode.TEST` shows Google test ads. The Remote Config key depends on `isDebug`: `AKS_V2_AND_DEV` for debug, `AKS_V2_AND_LIVE` for release. Publish the encrypted JSON from the AppsKit portal under that key; the decryption key is derived from the app's package name.

### AKS mode and placeholders (optional)

The SDK checks the app's subscription with the SDK server. In a **live** build it asks only when its saved answer has expired; in a **dev** build it asks on every launch and also sends the mediation adapters it finds in the app (with their versions) and your placeholders, so the dashboard can show them. By default a debug build is `dev` and a release build is `live`; override `aksMode` in the host to decide yourself. Placeholders are your placement names in the format the backend expects, sent exactly as you give them:

```kotlin
// in the host:   override val aksMode: AksMode = if (BuildConfig.DEBUG) AksMode.DEV else AksMode.LIVE
AdsKit.setPlaceholders(Placeholder.entries.map { "${it.ordinal}_${it.key}" })   // before AdsKit.init
```

### 4.4 Consent (launcher activity)

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    AdsKit.gatherConsent(this)      // Google UMP; when it allows requests, AdMob then MAX start and warm-up begins
}
```

`AdsKit.status` is a `StateFlow<AdsStatus>` you can watch. On a splash screen wait for `remoteConfigDelivered`, with a cap of about 10 seconds.

In a multiplatform app, nothing else is needed on the Android side: `AdsKitCmp` and the slots forward to `AdsKit`.

---

## 5. iOS start-up (Kotlin / Compose Multiplatform only)

On iOS the Kotlin engine already lives inside your `Shared` framework. A small Swift pod adds the vendor SDKs (AdMob, UMP, AppLovin MAX, Firebase) and the start-up helpers.

### 5.1 Podfile

```ruby
platform :ios, '15.0'
use_frameworks!            # static is fine

target 'iosApp' do
  pod 'Shared', :path => '../shared'     # your Kotlin framework (Gradle cocoapods plugin or the embedAndSign task)
  pod 'AdsKitBridge', :git => 'https://github.com/Pentabit-Labs-LLC/appskitsdk-ios-pods.git', :tag => '10.1.0.2',
      :subspecs => ['CmpBridge', 'Pentabit', 'AppsFlyer', 'Adjust', 'Solar']   # keep only the partners you use
  pod 'PentabitAds', :git => 'https://github.com/Pentabit-Labs-LLC/pentabitads.git', :tag => '0.2.0.2'
  pod 'PentabitAnalytics', :git => 'https://github.com/Pentabit-Labs-LLC/pentabitads.git', :tag => 'analytics-0.3.0.1'
end
```

`CmpBridge` is the Swift bridge alone, because the Kotlin engine already comes with your `Shared` framework. Then run `pod install` and open the `.xcworkspace`.

### 5.2 Xcode settings

- The Kotlin framework must be named `Shared` and be a pod (`kotlin { cocoapods { name = "Shared" } }` generates `Shared.podspec`); the `CmpBridge` subspec compiles against it and sets the build flag itself.
- `Info.plist`: `GADApplicationIdentifier` (AdMob iOS app id), `NSUserTrackingUsageDescription`, `SKAdNetworkItems` (Google's and AppLovin's lists), and `CADisableMinimumFrameDurationOnPhone` set to `YES` (Compose requires it on iPhone; without it the app aborts when the first Compose view is created).
- Add `GoogleService-Info.plist` (the iOS app of the same Firebase project; its bundle id must equal the app's bundle id).
- Dynamic frameworks that a pod ships (`AppLovinSDK`, and `AdjustSignature` when Adjust is used) must also be listed in the app target of a hand-written Podfile, or the app closes right after launch with `Library not loaded`:

```ruby
target 'iosApp' do
  # ... the lines above, then:
  pod 'AppLovinSDK'
  pod 'AdjustSignature'     # only when the Adjust subspec is used
end
```

### 5.3 Start it (app delegate or `@main`)

```swift
import AdsKitBridge
import FirebaseCore

@main
struct IosApp: App {
    init() {
        FirebaseApp.configure()
        AdsKitSDK.start(host: AdsKitDefaultHost(isDebug: isDebugBuild, firstScreenKey: "1_SPLASH"))
    }
    var body: some Scene { WindowGroup { ContentView() } }
}

// when the first screen is visible: tracking permission first, then the consent form
AdvertisingIdProvider.requestTrackingAuthorization { AdsKitSDK.gatherConsent() }
```

Remote Config keys on iOS: `AKS_V2_IOS_DEV` (debug) and `AKS_V2_IOS_LIVE` (release). Publish the same kind of encrypted JSON under them; the key is derived from the app's **bundle id**. Start is local: no network call blocks launch.

### 5.4 The host class on iOS: SDK base host or your own

The iOS engine asks the app the same kind of questions as Android's `AdsHost`, through `IosAdsHost`. You have three ways to provide it.

**A. The SDK's base host, `AdsKitDefaultHost` (recommended).** It already wires AdMob, AppLovin MAX, Pentabit Ads, Google UMP consent, Firebase Remote Config and Analytics, the connection monitor, the IDFA, the loading overlay and the partner revenue sinks. Use it as is:

```swift
let host = AdsKitDefaultHost(
    isDebug: isDebugBuild,                    // DEV remote config key, console logging
    isAdsFree: { Purchases.isPro },           // true for subscribers: no ad is loaded or shown
    firstScreenKey: "1_SPLASH",               // preloaded first
    loadingMessage: "Loading ad…",
    revenueSinks: [],                         // only your own extra sinks; AppsFlyer, Adjust and Solar are built in and switched on by the JSON
    includeMax: true,                         // false = AdMob only
    includePentabit: true
)
AdsKitSDK.start(host: host)                   // AdsKitSDK.start(host:mode:) takes .live (default) or .test
```

**B. Subclass the base host** to change a switch or add behaviour; everything you do not override stays as it was:

```swift
final class MyHost: AdsKitDefaultHost {
    override var appVersion: String { "1.4.0.0" }                       // up to four numbers, sent to the SDK server
    override var remoteConfigRefreshAfterBackgroundSec: Int64 { 1800 }  // fetch again after 30 minutes in the background
    override var logSink: ((String) -> Void)? { { line in MyLog.append(line) } }
}
AdsKitSDK.start(host: MyHost(isDebug: isDebugBuild, isAdsFree: { Purchases.isPro }, firstScreenKey: "1_SPLASH"))
```

**C. Your own host**, by subclassing `IosAdsHost` and supplying each part yourself. Use this only when you need to replace a part (your own consent flow, another analytics sink). Every override is optional and has a safe default, but ads need at least `networks`, `consent` and `remoteConfig`:

```swift
final class OwnHost: IosAdsHost {
    override var isDebug: Bool { isDebugBuild }
    override func isAdsFree() -> Bool { Purchases.isPro }
    override var firstScreenKey: String? { "1_SPLASH" }
    override var remoteConfigMinFetchIntervalSec: Int64 { isDebugBuild ? 0 : 3600 }

    override var networks: [IosAdNetwork] { [AdMobNetwork(), MaxNetwork(), PentabitNetwork()] }
    override var consent: IosConsentSource? { UmpConsent() }                      // or your own IosConsentSource
    override var remoteConfig: IosRemoteConfigSource? { FirebaseRemoteConfigSource() }
    override var connectivity: IosConnectivitySource? { ConnectivityMonitor() }
    override var analyticsSink: AnalyticsSink? { FirebaseAnalyticsSink() }
    override var advertisingId: IosAdvertisingIdSource? { AdvertisingIdProvider() }
    override var loadingIndicator: LoadingIndicator { LoadingOverlay(message: "Loading ad…") }
    override var revenueSinks: [RevenueSink] { [MyAppsFlyerSink()] }               // you supply the partner sinks yourself here
}
AdsKitSDK.start(host: OwnHost())
```

The parts shown (`AdMobNetwork`, `MaxNetwork`, `PentabitNetwork`, `UmpConsent`, `FirebaseRemoteConfigSource`, `ConnectivityMonitor`, `FirebaseAnalyticsSink`, `AdvertisingIdProvider`, `LoadingOverlay`) are the ones the base host uses; each can be swapped for your own implementation of its protocol. With an own host the built-in partner revenue sinks are not added for you: either write the sinks or pick A or B.

Optional members on every iOS host: `isEnabled` (`false` switches the SDK off), `appVersion`, `remoteConfigRefreshAfterBackgroundSec`, `logSink`, and the native-ad hooks `nativeView(...)` / `nativeDesignView(...)` (the base host serves your layouts registered with `AdsKitNativeLayouts`).

In a multiplatform app, Android uses your `AdsHost` (4.2) and iOS uses one of these hosts. The calls in `commonMain` are the same on both.

---

## 6. Showing ads

Every call takes a **placement key**: a number, an underscore and a name (`"4_HOME"`, `"4_HOME_BTN_BACK"`). The key must exist in your AppsKit JSON; the JSON decides whether it is enabled, how often it shows and which networks serve it. You never use an ad unit id in code.

A show never starts a request: it plays a ready ad, or waits only for a request that is already running. So **load first, then show**, and load again after every show.

### 6.1 Multiplatform apps (`commonMain`, Android + iOS)

```kotlin
AdsKitCmp.preload("4_HOME")                                       // warm up a screen
AdsKitCmp.loadInterstitial("4_HOME_BTN_BACK")
AdsKitCmp.showInterstitial("4_HOME_BTN_BACK") { navigateBack() }  // onDone always runs, ad or not

AdsKitCmp.loadRewarded("5_REWARD") { ready ->
    if (ready) {
        AdsKitCmp.showRewarded("5_REWARD", onReward = { giveCoins() }, onFailed = { })
        AdsKitCmp.loadRewarded("5_REWARD")                         // load the next one
    }
}

AdsKitCmp.preloadAppOpen()
AdsKitCmp.showAppOpen { }

@Composable fun Home() {
    Column {
        // ...
        NativeAdSlot("4_HOME")             // collapses to zero height when there is no ad
        BannerAdSlot("4_HOME_BANNER")
    }
}
```

Events and purchases:

```kotlin
AdsKitCmp.logScreen(4, "Home")
AdsKitCmp.logClick(4, "SaveButton")          // also counts the tap; recordClick() counts a tap without an event
// transactionId = the store order id (Play "GPA.1234-..."); purchaseToken = the Play purchase token. The server row carries both (purchase_token and order_id).
AdsKitCmp.reportPurchase(/* productId, transactionId, price, currency, isSubscription, ..., purchaseToken */)
AdsKitCmp.canShowNative("4_HOME"); AdsKitCmp.canShowBanner("4_HOME_BANNER")
AdsKitCmp.privacyPolicyUrl(); AdsKitCmp.termsOfUseUrl()
```

`AdsGateBannerHost(...)` shows a banner and blocks touches while there is no internet.

### 6.2 Android-only apps (`AdsKit`)

```kotlin
AdsKit.preload("4_HOME")                                   // native + interstitial for this screen and its _BTN_ placements
AdsKit.loadInterstitial("4_HOME_BTN_BACK") { result -> }   // optional: load one placement
AdsKit.showInterstitial("4_HOME_BTN_BACK") { goBack() }    // always runs onDone, ad or not
AdsKit.showInterstitialForResult("4_HOME_BTN_BACK") { result -> }

AdsKit.loadRewarded("5_REWARD") { result ->
    when (result.status) {
        PreloadStatus.LOADED, PreloadStatus.ALREADY_CACHED -> {
            AdsKit.showRewarded("5_REWARD",
                onReward = { giveCoins() },                  // the user earned the reward
                onFailed = { toast("No reward") })           // closed early, or no ad
            AdsKit.loadRewarded("5_REWARD")                  // load the next one
        }
        PreloadStatus.ALREADY_LOADING -> { /* a load is in flight; ask again in a moment */ }
        else -> toast("No ad right now")                     // NO_AD or SKIPPED (result.detail says why)
    }
}
```

`loadRewarded` is also safe without a callback, for example early on the screen; a later `showRewarded` then plays the cached ad. `onFailed` also covers ads-free users, so the game always continues.

App open (off unless you ask):

```kotlin
AdsKit.enableAutoAppOpen(AppOpenPolicy())     // cold start + return from the background
AdsKit.suppressNextAppOpenOnResume()          // call before a permission, billing or share flow
AdsKit.preloadAppOpen(); AdsKit.showAppOpen { result -> }   // or drive it manually
```

Native and banner (Compose):

```kotlin
NativeAdSlot(AdsKit.engine, "4_HOME", /* colors, shimmerColor, modifier, reloadKey */)
BannerAdSlot(AdsKit.engine, "4_HOME_BANNER", /* ... */)
```

View-based apps register their own native layouts with `AdsKit.registerNativeLayout(id, R.layout.my_native)` and `registerDefaultNativeLayout(...)`. `AdsGateBannerHost(AdsKit.gate, …)` shows a banner and blocks touches while there is no internet or an ad blocker is active; `AdsGateHost(...)` lets you draw your own block screens.

Events and revenue:

```kotlin
AdsKit.logScreen(4, "Home")                          // event e_4_SCR_Home
AdsKit.logClick(4, "SaveButton")                     // also counts the tap
AdsKit.logEvent(4, AksEventType.ITEM, "Sticker")
AdsKit.recordClick()                                 // count a tap without an event (call BEFORE asking for that tap's interstitial)
AdsKit.reportPurchase(productId, transactionId, price, currency, isSubscription = true, /* ... */ purchaseToken = purchaseToken)
AdsKit.reportIapRevenue(productId, transactionId, value, currency)
```

### 6.3 The iOS side in Swift (multiplatform apps)

Ads are normally called from `commonMain` (6.1). Swift code, for example a native screen inside the iOS app, can call the same engine through `AdsKitSDK`:

```swift
AdsKitSDK.preload("4_HOME")
AdsKitSDK.showInterstitial("4_HOME_BTN_BACK") { navigateBack() }      // the closure always runs

AdsKitSDK.loadRewarded("5_REWARD") { ready in
    guard ready else { return }                                         // false: no ad yet
    AdsKitSDK.showRewarded("5_REWARD", onReward: { giveCoins() }, onFailed: { })
    AdsKitSDK.loadRewarded("5_REWARD")
}
// or: if await AdsKitSDK.loadRewardedReady("5_REWARD") { ... }

AdsKitSDK.logScreen(4, name: "Home")
AdsKitSDK.logClick(4, name: "SaveButton")
AdsKitSDK.reportPurchase(productId: ..., transactionId: ..., price: ..., currency: ..., isSubscription: true,
                         environment: "production", paywallId: "own_paywall")  // on iOS the transaction id is also the row token; purchaseToken is for Google Play
```

SwiftUI and UIKit slots: `NativeAdSlot("4_HOME")`, `BannerAdSlot("4_HOME_BANNER")`, `AdSlotView(kind: .native, placementKey: "4_HOME")`.

### 6.4 Tap counting

Call `recordClick()` (or `logClick`) on every intentional tap from the very first screen on: the interstitial skip rules count taps. Do not call both for the same tap.

---

## 7. Paywalls (Android)

Register how each paywall screen is launched, then load and show by placement key:

```kotlin
AdsKit.registerPaywall("2_PAYWALL") { session -> /* open your own paywall screen */ }
AdsKit.loadPaywall("2_PAYWALL") { result -> }
AdsKit.showPaywall("2_PAYWALL") { reason -> /* failed to show */ }
AdsKit.showPaywallWithoutDelay("2_PAYWALL")        // skips the minimum gap between paywalls
```

Paywalls designed in the portal (`type: "aks"`) are drawn by the SDK itself; use `AdsKit.setPaywallLanguage(code)` and `setPaywallFont(...)` to localise and style them. After a purchase, call `reportPurchase(...)` and set your own ads-free flag.

---

## 8. Remove ads / subscribers

Android: make `AdsHost.isAdsFree()` return `true` after a purchase or restore. iOS: pass an `isAdsFree` closure to `AdsKitDefaultHost` (or override `isAdsFree()` in your own host) that returns `true` for subscribers. Every load and show call checks it, so nothing else needs gating.

## 9. Revenue reporting

Revenue goes to Adjust, AppsFlyer, Solar Engine and Firebase according to the `MMP_CONFIGURATIONS` of your JSON. Do not report the same revenue yourself and do not initialise those SDKs yourself.

## 10. Platform differences and debugging

- iOS has no ad-blocker check; the gate is the internet check only.
- Test ads: AdMob uses Google's demo units; on iOS, MAX uses the device IDFA as a test device, so tracking must be allowed.
- IDFA is sent only when tracking is authorised. The region comes from the device locale on iOS (network and SIM country on Android).
- Android log filter `AKS` (tags `AKS_INIT`, `AKS_CONFIG`, `AKS_ADS`, `AKS_NETWORK`, `AKS_API`, `AKS_SESSION`, `AKS_MMP`, `AKS_ERROR`); Xcode console filter `AKS`. `AdsKit.showDebugPanel(activity)` opens a full-screen debug panel on Android (iOS: `AdsKitSDK.showDebugPanel()`); its Adapters tab lists the mediation adapters in the app with their versions. Tokens and credentials are never logged.
- Release builds: the ad SDKs ship their own consumer ProGuard/R8 rules; you need to copy none.

## 11. Common problems

| Symptom | Cause |
|---|---|
| Android build fails in `checkAarMetadata`, "requires ... Android APIs 37" | Set `compileSdk = 37` or higher in the app module |
| Android `NoClassDefFoundError` at start | A partner library enabled in the JSON is missing (3.4), or the Pentabit repository line is missing (section 2) |
| No ads, log says no config | Remote Config key not published (`AKS_V2_AND_*` / `AKS_V2_IOS_*`), or the JSON was encrypted for another package name or bundle id |
| Every show returns "no ad" | Placement not enabled in the JSON, nothing loaded yet (call `preload` / `load...` first), or consent not given |
| iOS link error about duplicate Kotlin symbols | The pod was added without the `CmpBridge` subspec; use `CmpBridge` in a multiplatform app |
| iOS launch crash `Library not loaded: @rpath/...` | A dynamic pod must also be added to the app target (5.2) |
| Swift cannot see `IosAdsHost` or `AdsMode` | `export("com.pentabitlabs.appskit:ads-core:10.1.0.2")` is missing from the framework block (3.2) |
| iOS link error about the vendor SDKs | Opened the `.xcodeproj` instead of the `.xcworkspace` |
| Rewarded shows nothing | It was not loaded before showing (section 6) |
