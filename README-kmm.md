# AppsKit SDK v10: Kotlin / Compose Multiplatform integration guide

Use AppsKit from `commonMain` of a Compose Multiplatform app. One API (`AdsKitCmp`, `NativeAdSlot`, `BannerAdSlot`) works on Android and iOS. On Android it forwards to the Android engine; on iOS it forwards to the iOS engine, and the vendor SDKs (AdMob, AppLovin MAX, UMP, Firebase) are provided by a small Swift pod.

- **Version:** `10.0.5.3`
- **Targets:** Android (minSdk 24, **compileSdk 37+**), iOS arm64 and simulator arm64
- **Kotlin:** 2.2 or newer. Compose Multiplatform plugin required.

---

## 1. Shared module (`commonMain`)

### 1.1 Repositories (`settings.gradle.kts`)

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://pentabit-labs-llc.github.io/appskitsdk-kmp/maven-repo")   // AppsKit SDK
        maven("https://pentabit-labs-llc.github.io/pentabitads/maven-repo")      // Pentabit ads network
    }
}
```

### 1.2 Dependency (`shared/build.gradle.kts`)

```kotlin
kotlin {
    listOf(iosArm64(), iosSimulatorArm64()).forEach { target ->
        target.binaries.framework {
            baseName = "Shared"
            isStatic = true
            export("com.pentabitlabs.appskit:ads-core:10.0.5.3")   // Swift must see the SDK's Kotlin interfaces
        }
    }
    sourceSets {
        commonMain.dependencies {
            api("com.pentabitlabs.appskit:ads-kit-cmp:10.0.5.3")    // brings ads-core with it
        }
    }
}
```

`ads-kit-cmp` exposes `ads-core` through `api`, so it is on the classpath of the Android and iOS parts as well.

---

## 2. Android side

The Android app module follows the Android guide for everything except the calls in `commonMain`:

1. Plugins: Compose compiler, `com.google.gms.google-services` with your `google-services.json`.
2. `AndroidManifest.xml`: your `Application` class and the `com.google.android.gms.ads.APPLICATION_ID` meta-data.
3. Optional attribution libraries (Adjust, AppsFlyer, Solar Engine): add the ones you use.
4. `Application.onCreate`: `AdsKit.init(MyAdsHost(this), mode)`; launcher activity: `AdsKit.gatherConsent(this)`.

The host class (`AdsHost`) and the start-up code are exactly those of the Android guide (`README-android.md`, section 3). Nothing else is needed on Android: `AdsKitCmp` and the slots forward to `AdsKit`.

---

## 3. iOS side

### 3.1 Podfile

```ruby
platform :ios, '15.0'
use_frameworks!            # static is fine

target 'iosApp' do
  pod 'Shared', :path => '../shared'     # your Kotlin framework (Gradle cocoapods plugin or the embedAndSign task)
  pod 'AdsKitBridge', :git => 'https://github.com/Pentabit-Labs-LLC/appskitsdk-ios.git', :tag => '10.0.5.3',
      :subspecs => ['CmpBridge', 'Pentabit', 'AppsFlyer', 'Adjust', 'Solar']   # keep only the partners you use
  pod 'PentabitAds', :git => 'https://github.com/Pentabit-Labs-LLC/pentabitads.git', :tag => '0.1.0.5'
end
```

`CmpBridge` is the Swift bridge alone: the Kotlin engine already comes inside your `Shared` framework through the Maven dependency, so it is not added a second time.

### 3.2 Xcode settings

- *Active Compilation Conditions*: add `ADSKIT_IN_SHARED_FRAMEWORK`. If your Kotlin framework is not called `Shared`, set the name the bridge imports to yours.
- `Info.plist`: `GADApplicationIdentifier` (AdMob app id), `NSUserTrackingUsageDescription`, `SKAdNetworkItems` (Google's and AppLovin's lists), and `CADisableMinimumFrameDurationOnPhone` set to `YES` (Compose requires it on iPhone; without it the app aborts when the first Compose view is created).
- Add `GoogleService-Info.plist` (the iOS app of the same Firebase project).
- Dynamic frameworks that a pod ships (`AppLovinSDK`, and `AdjustSignature` when Adjust is used) must also be listed in the app target of a hand-written Podfile, or the app closes right after launch with `Library not loaded`.

### 3.3 Start it (app delegate / `@main`)

```swift
import AdsKitBridge
import FirebaseCore

FirebaseApp.configure()
AdsKitSDK.start(host: AdsKitDefaultHost(isDebug: isDebugBuild, firstScreenKey: "1_SPLASH"))
// when the first screen is visible: tracking permission first, then the consent form
AdvertisingIdProvider.requestTrackingAuthorization { AdsKitSDK.gatherConsent() }
```

Remote Config key on iOS: `AKS_V2_IOS_DEV` / `AKS_V2_IOS_LIVE`. Publish the same encrypted JSON as for Android under it; the key is derived from the app's **bundle id**.

---

## 4. Use it from `commonMain`

```kotlin
AdsKitCmp.preload("4_HOME")                                       // warm up a screen
AdsKitCmp.loadInterstitial("4_HOME_BTN_BACK")
AdsKitCmp.showInterstitial("4_HOME_BTN_BACK") { navigateBack() }  // onDone always runs
AdsKitCmp.loadRewarded("5_REWARD") { ready ->                      // a show never starts a request: load first
    if (ready) AdsKitCmp.showRewarded("5_REWARD", onReward = { giveCoins() }, onFailed = { })
}                                                                  // load again after each show
AdsKitCmp.preloadAppOpen(); AdsKitCmp.showAppOpen { }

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
AdsKitCmp.logClick(4, "SaveButton")         // also counts the tap; use recordClick() for a tap without an event
AdsKitCmp.reportPurchase(/* productId, transactionId, price, currency, isSubscription, ... */)
AdsKitCmp.canShowNative("4_HOME"); AdsKitCmp.canShowBanner("4_HOME_BANNER")
AdsKitCmp.privacyPolicyUrl(); AdsKitCmp.termsOfUseUrl()
```

Placement keys are a number, an underscore and a name. They must exist in your AppsKit JSON, which decides whether a placement is enabled, how often it shows and which networks serve it.

`AdsGateBannerHost(...)` (common) shows a banner and blocks touches while there is no internet.

---

## 5. Differences between the platforms

- iOS has no ad-blocker check; the gate is the internet check only.
- Test ads: AdMob uses Google's demo units; MAX uses the device IDFA as a test device, so tracking must be allowed.
- IDFA is sent only when tracking is authorised.
- The region comes from the device locale on iOS (network and SIM country on Android).
- Pentabit native and icon ads are drawn with Compose on both platforms.

## 6. Common problems

| Symptom | Cause |
|---|---|
| iOS link error about duplicate Kotlin symbols | The pod was added without the `CmpBridge` subspec; use `CmpBridge` in a CMP app |
| iOS launch crash `Library not loaded: @rpath/...` | A dynamic pod must be added to the app target too (3.2) |
| Swift cannot see `IosAdsHost` or `AdsMode` | `export("com.pentabitlabs.appskit:ads-core:10.0.5.3")` missing from the framework block |
| Android build fails in `checkAarMetadata`, "requires ... Android APIs 37" | Set `compileSdk = 37` or higher |
| Android: `NoClassDefFoundError` | A partner library enabled in the JSON is missing from the app |
| Nothing shows on iOS | Remote Config key `AKS_V2_IOS_*` not published, or the JSON was encrypted for another bundle id |
