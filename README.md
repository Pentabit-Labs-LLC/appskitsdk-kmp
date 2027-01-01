# AppsKit SDK v10: Android integration guide

This guide covers everything an Android app needs to use AppsKit SDK v10: Gradle setup, manifest, start-up, every ad format, events, paywalls, revenue reporting, and debug tools.

The SDK is published as a Maven module with full dependency metadata. Add one dependency and one repository; Firebase, AdMob, AppLovin MAX, Ktor, SQLDelight and the other libraries it needs come along automatically.

- **Version:** `10.1.0.1`
- **Android:** minSdk 24, **compileSdk 37 or higher** (the Compose libraries the SDK uses require it; targetSdk can stay lower)
- **Ad networks:** Google AdMob (Next Gen SDK), AppLovin MAX, Pentabit Ads
- **Formats:** app open, interstitial, rewarded, banner, native, icon, paywall

**Analytics.** Ad, paywall and purchase events are reported to the Pentabit Analytics library, which the SDK starts and keys for you with `SETTINGS.ANALYTICS_KEY` from your config (no key, no reporting). Your own events: `PentabitActions.track(...)`. Nothing else to wire.

---

## 1. Gradle setup

### 1.1 Repositories (`settings.gradle.kts`)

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

### 1.2 The SDK (`app/build.gradle.kts`)

```kotlin
dependencies {
    implementation("com.pentabitlabs.appskit:ads-core:10.1.0.1")
    implementation("com.pentabit.billing:pentabit-billing:1.2.1")   // only for the SDK paywall
}
```

Showing a paywall designed in the dashboard (an `aks` paywall) also needs the billing library in the app (the SDK uses it but does not pass it on): `implementation("com.pentabit.billing:pentabit-billing:1.2.1")`. An app that never shows such a paywall can leave it out.

### 1.3 Plugins the app needs itself

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")          // or built-in Kotlin, depending on your AGP version
    id("org.jetbrains.kotlin.plugin.compose")   // the SDK contains compiled composables
    id("com.google.gms.google-services")        // with the app's own google-services.json
}
```

Add your own `google-services.json` (the SDK starts Firebase and fetches Remote Config itself, you do not call `FirebaseApp.initializeApp`).

### 1.4 Optional attribution libraries

The SDK reports revenue to the partners you enable in the config JSON. A partner's library is **not** bundled; add the ones you use, otherwise that entry is ignored with a warning in the log:

```kotlin
dependencies {
    implementation("com.adjust.sdk:adjust-android:5.8.1")
    implementation("com.android.installreferrer:installreferrer:2.2")
    implementation("com.appsflyer:af-android-sdk:6.18.3")                       // AppsFlyer (no separate adrevenue connector)
    implementation("com.reyun.solar.engine.oversea:solar-engine-core:1.3.4")    // Solar Engine, also add its Maven repo:
    // maven("https://maven-android.solar-engine.com/repository/se_sdk_for_android/")
}
```

---

## 2. AndroidManifest.xml

Add your AdMob app id and the `Application` class:

```xml
<application android:name=".MyApp">
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY" />
</application>
```

`INTERNET`, `ACCESS_NETWORK_STATE` and the other permissions the SDK needs merge in automatically.

---

## 3. Start the SDK

### 3.1 Host class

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
    // Optional last resort for a launch where Firebase gives nothing (no internet, key not published). Only the encrypted `config` value (the text of the `config` field of the Remote Config value).
    // Order: Firebase value, then these strings, then your remote_config_defaults.xml. It never replaces a saved config that is as new or newer.
    override val defaultAdsConfig: String? = DefaultConfigs.ADS
    override val defaultPaywallConfig: String? = DefaultConfigs.PAYWALL
}
```

### 3.2 Application

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        AdsKit.init(MyAdsHost(this), if (BuildConfig.DEBUG) AdsMode.TEST else AdsMode.LIVE)   // local only, no network
    }
}
```

`AdsMode.TEST` shows Google test ads. Which Remote Config key is read depends on `isDebug` (`AKS_V2_AND_DEV` for debug, `AKS_V2_AND_LIVE` for release). Publish the encrypted JSON from the AppsKit portal under that key; the decryption key is derived from the app's package name.

### AKS mode and placeholders (optional)

The SDK checks the app's subscription with the SDK server. In a **live** build it asks only when its saved answer has expired; in a **dev** build it asks on every launch and also sends the mediation adapters it finds in the app (with their versions) and your placeholders, so the dashboard can show them. By default a debug build is `dev` and a release build is `live`; override `aksMode` in the host to decide yourself. Placeholders are your placement names in the format the backend expects, sent exactly as you give them:

```kotlin
// in the host:   override val aksMode: AksMode = if (BuildConfig.DEBUG) AksMode.DEV else AksMode.LIVE
AdsKit.setPlaceholders(Placeholder.entries.map { "${it.ordinal}_${it.key}" })   // before AdsKit.init
```

### 3.3 Consent (launcher activity)

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    AdsKit.gatherConsent(this)      // Google UMP; when it allows requests, AdMob then MAX start and warm-up begins
}
```

You can watch the state at any time: `AdsKit.status` is a `StateFlow<AdsStatus>` (initialised, config ready, consent, AdMob ready, MAX ready, ...). On a splash screen wait for `remoteConfigDelivered`, with a cap of about 10 seconds.

---

## 4. Ads

Every call takes a **placement key**: a number, an underscore and a name (`"4_HOME"`, `"4_HOME_BTN_BACK"`). The key must exist in your AppsKit JSON; the JSON decides whether it is enabled, how often it may show and which networks serve it. You never use an ad unit id in code.

### Interstitial

```kotlin
AdsKit.preload("4_HOME")                                   // native + interstitial for this screen and its _BTN_ placements
AdsKit.loadInterstitial("4_HOME_BTN_BACK") { result -> }   // optional: load one placement
AdsKit.showInterstitial("4_HOME_BTN_BACK") { goBack() }    // always runs onDone, ad or not
AdsKit.showInterstitialForResult("4_HOME_BTN_BACK") { result -> }
```

### Rewarded

A show never starts a request: it plays a ready ad, or waits only for a request that is already running. So load the rewarded ad first, and load it again after every show.

```kotlin
// 1. Load ahead of time (for example when the screen opens, or when the user taps "Watch ad")
AdsKit.loadRewarded("5_REWARD") { result ->
    when (result.status) {
        PreloadStatus.LOADED, PreloadStatus.ALREADY_CACHED -> {
            // 2. An ad is ready: show it from this callback (or later, from your own button)
            AdsKit.showRewarded("5_REWARD",
                onReward = { giveCoins() },                  // the user earned the reward
                onFailed = { toast("No reward") })           // closed early, or no ad
            AdsKit.loadRewarded("5_REWARD")                  // 3. load the next one
        }
        PreloadStatus.ALREADY_LOADING -> { /* a load is in flight; ask again in a moment */ }
        else -> toast("No ad right now")                     // NO_AD or SKIPPED (result.detail says why)
    }
}
```

`loadRewarded` is also safe to call without a callback (`AdsKit.loadRewarded("5_REWARD")`), for example early on the screen; a later `showRewarded` then plays the cached ad. `onFailed` also covers ads-free users and an ad that was not loaded in time, so the game always continues.

### App open (off unless you ask)

```kotlin
AdsKit.enableAutoAppOpen(AppOpenPolicy())     // cold start + return from the background
AdsKit.suppressNextAppOpenOnResume()          // call before a permission, billing or share flow
AdsKit.preloadAppOpen(); AdsKit.showAppOpen { result -> }   // or drive it manually
```

### Native and banner (Compose)

```kotlin
NativeAdSlot(AdsKit.engine, "4_HOME", /* colors, shimmerColor, modifier, reloadKey */)
BannerAdSlot(AdsKit.engine, "4_HOME_BANNER", /* ... */)
```

View-based apps register their own native layouts with `AdsKit.registerNativeLayout(id, R.layout.my_native)` and `registerDefaultNativeLayout(...)`.

### Internet and ad-blocker gate

`AdsGateBannerHost(AdsKit.gate, …)` shows a red banner and blocks touches while there is no internet or an ad blocker is active. `AdsGateHost(...)` lets you draw your own full-screen block screens.

---

## 5. Events, clicks and revenue

```kotlin
AdsKit.logScreen(4, "Home")                          // event e_4_SCR_Home
AdsKit.logClick(4, "SaveButton")                     // also counts the tap
AdsKit.logEvent(4, AksEventType.ITEM, "Sticker")
AdsKit.recordClick()                                 // count a tap without an event (call BEFORE asking for that tap's interstitial)

AdsKit.reportIapRevenue(productId, transactionId, value, currency)
// transactionId = the store ORDER id (Play "GPA.1234-...", the "orderId" in purchase.originalJson); purchaseToken = the Play purchase token (the server row's purchase_token). With both given, the row also carries the order id as order_id.
AdsKit.reportPurchase(productId, transactionId, price, currency, isSubscription = true, /* ... */ purchaseToken = purchaseToken)
```

Call `recordClick()` (or `logClick`) on every intentional tap from the very first screen on: the interstitial skip rules count taps. Do not call both for the same tap.

Revenue goes to Adjust, AppsFlyer, Solar Engine and Firebase according to the `MMP_CONFIGURATIONS` of your JSON. Do not report the same revenue yourself and do not initialise those SDKs yourself.

---

## 6. Paywalls

Register how each paywall screen is launched, then load and show by placement key:

```kotlin
AdsKit.registerPaywall("2_PAYWALL") { session -> /* open your own paywall screen */ }
AdsKit.loadPaywall("2_PAYWALL") { result -> }
AdsKit.showPaywall("2_PAYWALL") { reason -> /* failed to show */ }
AdsKit.showPaywallWithoutDelay("2_PAYWALL")        // skips the minimum gap between paywalls
```

Paywalls designed in the portal (`type: "aks"`) are drawn by the SDK itself; use `AdsKit.setPaywallLanguage(code)` and `setPaywallFont(...)` to localise and style them. After a purchase, report it with `AdsKit.reportPurchase(...)` and set your own ads-free flag.

---

## 7. Remove ads / subscribers

Make `AdsHost.isAdsFree()` return `true` after a purchase or restore. Every load and show call checks it, so nothing else needs gating.

---

## 8. Debug and logs

- Logcat filter `AKS`. Tags: `AKS_INIT`, `AKS_CONFIG`, `AKS_ADS`, `AKS_NETWORK`, `AKS_API`, `AKS_SESSION`, `AKS_MMP`, `AKS_ERROR`.
- `AdsKit.showDebugPanel(activity)` opens a full-screen panel with the config, ad states, consent, the log and the mediation adapters in the app with their versions (hide it behind a debug gesture).
- Tokens and credentials are never logged.

```bash
adb logcat -s AKS_INIT AKS_ADS AKS_NETWORK AKS_ERROR
```

---

## 9. Release builds

The ad SDKs ship their own consumer ProGuard/R8 rules. The SDK adds no extra rules you need to copy.

## 10. Common problems

| Symptom | Cause |
|---|---|
| `NoClassDefFoundError` at start | A partner library you enabled in the JSON is missing (see 1.4), or the Pentabit repository line is missing (1.1) |
| Build fails in `checkAarMetadata`: a dependency "requires ... Android APIs 37 or later" | Set `compileSdk = 37` (or higher) in the app module. `targetSdk` and `minSdk` do not change. |
| No ads, log says no config | Remote Config key not published, or the JSON was encrypted for another package name |
| Every show returns "no ad" | Placement not enabled in the JSON, nothing loaded yet (call `preload`/`loadInterstitial` earlier), or consent not given |
