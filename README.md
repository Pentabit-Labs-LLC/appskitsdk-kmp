# AppsKit SDK v10

One SDK for ads, paywalls and revenue reporting in **Kotlin / Compose Multiplatform apps (Android + iOS)** and in **Android apps**. Ad placements, networks, limits and paywalls are decided by a JSON config you publish in Firebase Remote Config, so you change them without a new app release. Native iOS apps (Swift) and Unity games use the same SDK through their own packages, listed below.

- **Version:** `10.1.0.2`
- **Android:** minSdk 24, **compileSdk 37 or higher** (the Compose libraries the SDK uses require it; targetSdk can stay lower)
- **iOS (multiplatform apps):** iOS 15.0 or higher, arm64 devices and Apple-silicon simulators
- **Kotlin:** 2.2 or newer, Compose Multiplatform plugin for shared UI
- **Ad networks:** Google AdMob (Next Gen SDK), AppLovin MAX, Pentabit Ads
- **Formats:** app open, interstitial, rewarded, banner, native, icon, paywall
- **Attribution partners (optional):** Adjust, AppsFlyer, Solar Engine

---

## Choose your setup

| Your app | Artifact | Guide |
|---|---|---|
| **Kotlin / Compose Multiplatform** (Android + iOS) | `ads-kit-cmp` (brings `ads-core`) | Quick start below, then [README-kmm.md](README-kmm.md) |
| **Android only** (Kotlin or Java, Compose or Views) | `ads-core` | Quick start below, then [README-android.md](README-android.md) |
| Both in one guide (every Gradle, Android and iOS step side by side) | `ads-core` or `ads-kit-cmp` | [README-kmp.md](README-kmp.md) |
| Native iOS (Swift, no Kotlin) | CocoaPods | [appskitsdk-ios-pods](https://github.com/Pentabit-Labs-LLC/appskitsdk-ios-pods) |
| Unity game | `.unitypackage` | the `appskitsdk-unity` repository |

---

## Quick start: Kotlin / Compose Multiplatform

### 1. Repositories (`settings.gradle.kts`)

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

### 2. Dependency (`shared/build.gradle.kts`)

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

An app that shows a paywall designed in the dashboard also adds `implementation("com.pentabit.billing:pentabit-billing:1.2.1")` to its Android module (the SDK uses it but does not pass it on).

### 3. Android side

The Android app module needs the Compose compiler plugin, `com.google.gms.google-services` with your `google-services.json`, your AdMob app id in the manifest, an `AdsHost` class and two start-up calls:

```xml
<application android:name=".MyApp">
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY" />
</application>
```

```kotlin
// Application.onCreate (local only, no network)
AdsKit.init(MyAdsHost(this), if (BuildConfig.DEBUG) AdsMode.TEST else AdsMode.LIVE)

// launcher activity onCreate
AdsKit.gatherConsent(this)      // Google UMP, then AdMob and MAX start
```

The host class (`MyAdsHost`) is listed in the [Android guide](README-android.md#31-host-class) (section 3.1).

### 4. iOS side

```ruby
platform :ios, '15.0'
use_frameworks!            # static is fine

target 'iosApp' do
  pod 'Shared', :path => '../shared'     # your Kotlin framework
  pod 'AdsKitBridge', :git => 'https://github.com/Pentabit-Labs-LLC/appskitsdk-ios-pods.git', :tag => '10.1.0.2',
      :subspecs => ['CmpBridge', 'Pentabit', 'AppsFlyer', 'Adjust', 'Solar']   # keep only the partners you use
  pod 'PentabitAds', :git => 'https://github.com/Pentabit-Labs-LLC/pentabitads.git', :tag => '0.2.0.2'
  pod 'PentabitAnalytics', :git => 'https://github.com/Pentabit-Labs-LLC/pentabitads.git', :tag => 'analytics-0.3.0.1'
end
```

Xcode: add `ADSKIT_IN_SHARED_FRAMEWORK` to *Active Compilation Conditions*; add `GADApplicationIdentifier`, `NSUserTrackingUsageDescription`, `SKAdNetworkItems` and `CADisableMinimumFrameDurationOnPhone = YES` to `Info.plist`; add `GoogleService-Info.plist`.

```swift
import AdsKitBridge
import FirebaseCore

FirebaseApp.configure()
AdsKitSDK.start(host: AdsKitDefaultHost(isDebug: isDebugBuild, firstScreenKey: "1_SPLASH"))
// when the first screen is visible: tracking permission first, then the consent form
AdvertisingIdProvider.requestTrackingAuthorization { AdsKitSDK.gatherConsent() }
```

### 5. Show ads from `commonMain`

```kotlin
AdsKitCmp.preload("4_HOME")                                       // warm up a screen
AdsKitCmp.loadInterstitial("4_HOME_BTN_BACK")
AdsKitCmp.showInterstitial("4_HOME_BTN_BACK") { navigateBack() }  // onDone always runs
AdsKitCmp.loadRewarded("5_REWARD") { ready ->                      // a show never starts a request: load first
    if (ready) AdsKitCmp.showRewarded("5_REWARD", onReward = { giveCoins() }, onFailed = { })
}
AdsKitCmp.preloadAppOpen(); AdsKitCmp.showAppOpen { }

@Composable fun Home() {
    Column {
        NativeAdSlot("4_HOME")             // collapses to zero height when there is no ad
        BannerAdSlot("4_HOME_BANNER")
    }
}
```

Placement keys are a number, an underscore and a name (`4_HOME`). They must exist in your AppsKit JSON, which decides whether a placement is enabled, how often it shows and which networks serve it. Events and purchases (`AdsKitCmp.logScreen`, `logClick`, `reportPurchase`) are described in the [CMP guide](README-kmm.md#4-use-it-from-commonmain).

---

## Quick start: Android only

Use the same repositories as above, then:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.pentabitlabs.appskit:ads-core:10.1.0.2")
    implementation("com.pentabit.billing:pentabit-billing:1.2.1")   // only for the SDK paywall
}
```

Add the Compose compiler plugin and `com.google.gms.google-services`, put your AdMob app id in the manifest, write the `AdsHost` class, then start the SDK exactly as in step 3 of the multiplatform quick start. Every ad format, events, paywalls and release builds are in the [Android guide](README-android.md).

---

## What the SDK does for you

| Area | What you get |
|---|---|
| **Ads** | App open, interstitial, rewarded, banner, native and Pentabit icon ads from AdMob, AppLovin MAX and Pentabit Ads, with preload and refill handled by the SDK |
| **Remote config** | One encrypted JSON in Firebase Remote Config (`AKS_V2_AND_DEV` / `AKS_V2_AND_LIVE`, and `AKS_V2_IOS_DEV` / `AKS_V2_IOS_LIVE` on iOS) controls placements, limits, networks and paywalls. The decryption key is derived from the app's package name (bundle id on iOS) |
| **Paywalls** | Paywalls designed in the dashboard (`aks`) or your own screens (`local`). The SDK decides when one shows and reports the events |
| **Native designs** | Built-in native templates, your own layouts, or designs served from the backend |
| **Consent** | Google UMP consent gathered once and passed on to the ad networks and to analytics |
| **Analytics** | Ad, paywall, purchase and subscription events go to the Pentabit Analytics library, which the SDK starts and keys with `SETTINGS.ANALYTICS_KEY` from your config (no key, no reporting). Your own events: `PentabitActions.track(...)` |
| **Revenue** | Ad revenue and purchases are reported to Adjust, AppsFlyer and Solar Engine, for the partners you enable in the config |
| **Debug tools** | Test mode with Google test ads, a debug panel, and logs under the `AKS_INIT`, `AKS_ADS` and `AKS_CONFIG` tags |

### Dev mode

A debug build runs in `dev` mode: on every launch the SDK asks the SDK server for the app's subscription status and sends the mediation adapters it finds (with their versions), the versions of the Pentabit SDKs and your placeholders, so the dashboard can show what the app contains. Live builds ask only when their saved answer has expired. The `setPlaceholders` call is described in the guides.

---

## Common problems

| Symptom | Cause |
|---|---|
| Android build fails in `checkAarMetadata`, "requires ... Android APIs 37" | Set `compileSdk = 37` or higher |
| Android `NoClassDefFoundError` | A partner library enabled in the JSON (Adjust, AppsFlyer, Solar Engine) is missing from the app |
| The log says the UMP SDK needs a valid application ID | The `com.google.android.gms.ads.APPLICATION_ID` meta-data is missing from the Android manifest |
| iOS link error about duplicate Kotlin symbols | The pod was added without the `CmpBridge` subspec; use `CmpBridge` in a multiplatform app |
| iOS launch crash `Library not loaded: @rpath/...` | A dynamic pod (`AppLovinSDK`, `AdjustSignature`) must also be listed in the app target |
| Swift cannot see `IosAdsHost` or `AdsMode` | `export("com.pentabitlabs.appskit:ads-core:10.1.0.2")` is missing from the framework block |
| Nothing shows on iOS | The `AKS_V2_IOS_*` Remote Config key is not published, or the JSON was encrypted for another bundle id |

More causes are listed at the end of each guide.

---

## Guides in this repository

- [README-kmm.md](README-kmm.md): Kotlin / Compose Multiplatform guide (shared module, Android side, iOS side, `commonMain` calls)
- [README-android.md](README-android.md): Android guide (Gradle, manifest, start-up, every ad format, events, paywalls, release builds)
- [README-kmp.md](README-kmp.md): one combined guide for Android-only and multiplatform apps, including the iOS host class and the Swift calls

The Maven repository is served from this repository's `maven-repo` folder: `https://pentabit-labs-llc.github.io/appskitsdk-kmp/maven-repo`. Older versions stay in it, so an app that pins a version keeps working.
