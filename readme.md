# MagnetAd Android SDK — Publisher Integration Guide

A step-by-step guide to using the **MagnetAd** advertising package in **Android (Kotlin/Java)** projects to display **fullscreen (Interstitial)**, **Rewarded**, and **adaptive banner** ads.

> 🇮🇷 نسخهٔ فارسی این راهنما: [readme_fa.md](readme_fa.md)

For AI-assisted integration, use the [AI integration prompt](ai_integration_prompt.md).

---

## Contents

1. [Overview](#1-overview)
2. [Requirements](#2-requirements)
3. [Step 1 — Adding the package (AAR file)](#step-1--adding-the-package-aar-file)
4. [Step 2 — Manifest and ProGuard](#step-2--manifest-and-proguard)
5. [Step 3 — Getting your IDs (App Id and Placement Id)](#step-3--getting-your-ids)
6. [Step 4 — Initializing the SDK](#step-4--initializing-the-sdk)
7. [Step 5 — Loading and showing an ad](#step-5--loading-and-showing-an-ad)
8. [Step 6 — Events (AdListener) and the load result (AdLoadResult)](#step-6--events-adlistener-and-the-load-result-adloadresult)
9. [Step 7 — Video and rewarded ads](#step-7--video-and-rewarded-ads)
10. [Controlling video volume](#controlling-video-volume)
11. [Using several placements at once](#using-several-placements-at-once)
12. [Adaptive banners](#adaptive-banners)
13. [Full API reference](#full-api-reference)
14. [Error codes](#error-codes)
15. [Troubleshooting](#troubleshooting)
16. [Limitations](#limitations)

---

## 1. Overview

- Ad type: **fullscreen (Interstitial)** and **Rewarded**, with image, video, or HTML5 creatives; adaptive banners are also supported. HTML5 is interstitial-only and does not award rewards.
- Platform: **Android** (minimum API 21 / Android 5.0).
- Usable from both **Kotlin** and **Java**.
- No dangerous permissions and no runtime permission dialog; only the normal `INTERNET`, `ACCESS_NETWORK_STATE` and `AD_ID` permissions are merged into your manifest.
- Every public method is **non-blocking**; network work happens in the background and results are delivered on the **main thread**: the load result through `requestAd`'s own callback (an `AdLoadResult`), and post-show events through `AdListener`.

> **Important about the creative type:** you do not choose whether an ad is an image or a video. The server decides per placement and the SDK selects the right renderer automatically. Your fullscreen loading and showing code is identical for image, video, and HTML5 ads.

---

## 2. Requirements

| Item | Value |
|------|-------|
| Minimum Android version | **API 21** (Android 5.0) |
| Your project's compileSdk | **34** or higher |
| Your project's Kotlin version | **1.9** or higher |
| Language | **Kotlin** (recommended) or Java |
| Java/JVM target | **11** |
| Build system | **Gradle** (Kotlin DSL or Groovy) |

> Your app's compileSdk does **not** have to be 36. The SDK's dependencies were chosen so it works from **compileSdk 34 upward**, so projects still on an older SDK are not forced to upgrade.

Permissions and settings the package merges into your app automatically (via Manifest Merger):

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```

> You do not need to add these manually; the package's manifest merges them into your app's final manifest. None of them is a **dangerous** permission, so no permission dialog is ever shown to the user.

### Advertising ID

Review the merged permissions and your app’s privacy disclosures before release. The SDK includes `AD_ID`; if your app requirements call for removing it, use the manifest merger with `tools:node="remove"` and declare `xmlns:tools="http://schemas.android.com/tools"` on the manifest root. Keep the runtime dependencies listed below.

## Step 1 — Adding the package (AAR file)

MagnetAd is currently **not** published to any public Maven repository (Maven Central, JitPack, …). The only official distribution point is the GitHub repository below, and installation is done via the **AAR file**:

```
https://github.com/MagnetAds/magad-android-sdk
```

> This means `implementation("com.hasin:magnetad:…")` will not work, and you should not add any Maven repository for MagnetAd to `settings.gradle.kts`. Follow the steps below instead.

### 1-1) Getting the AAR file

Download the AAR from the repository above (the **Releases** section, or wherever the repository's `README` points to) and copy it into your project's `app/libs/` folder. Create the `libs` folder if it does not exist:

```
<your-project>/
└── app/
    └── libs/
        └── magnetad-1.11.2.aar
```

> The filename carries the version number. When upgrading, **delete** the old file and update the filename in `build.gradle.kts`; if both files stay in `libs`, the build fails with a duplicate class error.

### 1-2) Adding the dependency and its side dependencies

Because the AAR does not come from a Maven repository, there is no POM file alongside it — so **its side dependencies are not resolved automatically and must be added manually**. In your **app module's** `build.gradle.kts`:

```kotlin
dependencies {
    implementation(files("libs/magnetad-1.11.2.aar"))

    implementation("org.jetbrains.kotlin:kotlin-stdlib:2.0.21")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1")
    implementation("com.google.android.gms:play-services-ads-identifier:18.1.0")
}
```

The Groovy equivalent (if you use `build.gradle`):

```groovy
dependencies {
    implementation files('libs/magnetad-1.11.2.aar')

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
}
```

Important notes about these versions:

- The dependency versions above match this SDK release. Check compatibility before changing them.
- If your project already declares one of these libraries, update that declaration instead of adding a duplicate. Check the resolved runtime versions when other SDKs or dependency rules affect version selection.
- `play-services-ads-identifier` is required at runtime. Keep it even if your app removes the `AD_ID` permission. Removing the library can cause `NoClassDefFoundError` on an ad request.

### Checking Serialization versions

The tested dependency set uses **1.8.1 for both JSON and Core**. Mixing JSON 1.8.1 with Core older than 1.8.1 can cause `AbstractMethodError` when processing an ad response.

From your Android project's root, check the selected runtime versions:

```shell
./gradlew :app:dependencyInsight --dependency kotlinx-serialization --configuration releaseRuntimeClasspath
```

On Windows, use `gradlew.bat`. Replace `app` with your app module's name. If the app has flavors, use the configuration for the affected build, such as `productionReleaseRuntimeClasspath`.

Check the selected versions of `kotlinx-serialization-json-jvm` and `kotlinx-serialization-core-jvm`. Review `force`, `strictly`, dependency substitution, and any raw copies of these libraries included in the app. Align Core and JSON with the tested versions above. If another SDK requires newer versions, verify a compatible pair rather than forcing an older version.

### 1-3) Repositories for the side dependencies

The dependencies above come from public repositories, so your `settings.gradle.kts` needs them (they are usually already in your project):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

> If `dl.google.com` is not reachable (regional blocking), add the `maven { url = uri("https://maven.myket.ir/") }` mirror **before** `google()`. Note this is only a mirror for public dependencies — MagnetAd itself is not published there.

---

## Step 2 — Manifest and ProGuard

### 2-1) Manifest (automatic)

The package merges the following into your app's final manifest automatically, and **you do not need to configure anything**:

- The `INTERNET`, `ACCESS_NETWORK_STATE` and `com.google.android.gms.permission.AD_ID` permissions (none of them dangerous — see [About the `AD_ID` permission](#advertising-id)).
- A `<queries>` element so installed stores (Cafe Bazaar / Myket / Google Play) can be detected on Android 11 and above.

That is all. The package's manifest has **no `<application>` tag**, so it overrides none of your app's settings.

### 2-2) ProGuard / R8 (automatic)

The necessary rules are applied automatically through `consumer-rules.pro`, which is bundled inside the AAR itself; **you do not need to add any rules manually**.

---

## Step 3 — Getting your IDs

You receive two identifiers from the Magnet publisher panel:

- **App Id** — used in `AdConfig` when calling `initialize`.
- **Placement Id** — the placement identifier; used in `getInterstitialAd`.

> The placement type (regular or rewarded) is set when you create it in the panel, not in your code. Get a separate Placement Id for each type.

> Use the same IDs from the panel throughout development and release.

---

## Step 4 — Initializing the SDK

Initialize the SDK **once**, in your `Application` class. The call returns immediately; wait for `onInitComplete(true)` before requesting ads.

```kotlin
import android.app.Application
import android.util.Log
import com.hasin.magnetad.AdConfig
import com.hasin.magnetad.MagnetAdManager

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        MagnetAdManager.initialize(
            application = this,
            config = AdConfig(
                appId = "YOUR-APP-ID",
                debugMode = BuildConfig.DEBUG
            ),
            onInitComplete = { success ->

                Log.d("MagnetAd", "init success = $success")
            }
        )
    }

    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        MagnetAdManager.onTrimMemory(level)
    }
}
```

Then register your Application class in the manifest:

```xml
<application
    android:name=".MyApplication"
    ... >
```

> Creating an `InterstitialAd` object does not replace waiting for successful initialization.

> If `onInitComplete` reports `false`, you can retry `initialize` later with the same parameters. Keep one initialization attempt in progress and use a bounded delay between retries.

---

## Step 5 — Loading and showing an ad

Start loading only after `onInitComplete(true)`. The snippets below assume initialization has succeeded.

Loading and showing are completely separate and explicit: you load with `requestAd`, receive a single-use `adId` on success, and pass that same ID to `show` whenever you want. The SDK never loads an ad on its own without an explicit call from you. Golden rule: **load early, keep the `adId`, and show at a natural break in your game or app.**

```kotlin
import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import com.hasin.magnetad.*

class MainActivity : ComponentActivity() {

    private var interstitialAd: InterstitialAd? = null
    private var cachedAdId: String? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        interstitialAd = MagnetAdManager.getInterstitialAd(placementId = "YOUR-PLACEMENT-ID")

        interstitialAd?.setAdListener(object : AdListener() {
            override fun onAdShown() {  }
            override fun onAdClicked() {  }
            override fun onAdDismissed() {  }

            override fun onAdFailedToShow(error: AdError) {
                Log.w("MagnetAd", "show failed: ${error.code}")
            }
        })

        interstitialAd?.requestAd(this) { result ->
            when (result) {
                is AdLoadResult.Success -> {

                    cachedAdId = result.adId
                    cachedAdId?.let { interstitialAd?.show(this@MainActivity, it) }
                }
                is AdLoadResult.Failure -> {
                    Log.w("MagnetAd", "load failed: ${result.error.code} — ${result.error.message}")
                }
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()

        interstitialAd?.destroy()
        interstitialAd = null
    }
}
```

> **Hold on to the `InterstitialAd` instance.** Every `getInterstitialAd` call builds a **brand new** instance with an empty cache. If you call it again at show time, `show` fails with `AD_NOT_READY`, because the `adId` belongs to the instance that loaded it, not to the placement.

> To show another ad, call `requestAd` again and get a fresh `adId`. Each `adId` is valid for exactly one `show` — it is retired as soon as the ad is shown (or expires), so every `InterstitialAd` instance needs a new load after each show.

### The same code in Java

The SDK's public API is ready for Java consumption: `MagnetAdManager`'s methods are available as `static` (no `.INSTANCE` needed), default parameters have Java overloads, `AdListener` is an **abstract class** with empty implementations (so you override only the events you care about), and `AdLoadCallback` is a **functional interface**, so it works with a Java lambda.

```java
import android.app.Activity;
import android.os.Bundle;
import android.util.Log;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;
import com.hasin.magnetad.AdError;
import com.hasin.magnetad.AdListener;
import com.hasin.magnetad.AdLoadResult;
import com.hasin.magnetad.InterstitialAd;
import com.hasin.magnetad.MagnetAdManager;

public class MainActivity extends AppCompatActivity {

    private InterstitialAd interstitialAd;
    private String cachedAdId;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        interstitialAd = MagnetAdManager.getInterstitialAd("YOUR-PLACEMENT-ID");

        interstitialAd.setAdListener(new AdListener() {
            @Override
            public void onAdShown() {  }

            @Override
            public void onAdDismissed() {  }

            @Override
            public void onAdFailedToShow(AdError error) {
                Log.w("MagnetAd", "show failed: " + error.getCode());

            }
        });

        interstitialAd.requestAd(this, result -> {
            if (result instanceof AdLoadResult.Success) {
                cachedAdId = ((AdLoadResult.Success) result).getAdId();
                interstitialAd.show(MainActivity.this, cachedAdId);
            } else {
                AdError error = ((AdLoadResult.Failure) result).getError();
                Log.w("MagnetAd", "load failed: " + error.getCode());
            }
        });
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if (interstitialAd != null) {
            interstitialAd.destroy();
            interstitialAd = null;
        }
    }
}
```

And initialization in the `Application` class:

```java
MagnetAdManager.initialize(this, new AdConfig("YOUR-APP-ID", BuildConfig.DEBUG));

MagnetAdManager.initialize(this, new AdConfig("YOUR-APP-ID", BuildConfig.DEBUG), success -> {
    Log.d("MagnetAd", "init success = " + success);
    return kotlin.Unit.INSTANCE;
});
```

> Using lambdas in Java requires `compileOptions` set to `JavaVersion.VERSION_11` (or at least 8) — the same as listed in [Requirements](#2-requirements).

---

## Step 6 — Events (AdListener) and the load result (AdLoadResult)

The load result no longer arrives through `AdListener`; the callback you pass to `requestAd` receives an `AdLoadResult`:

| `AdLoadResult` value | Meaning |
|---|---|
| `AdLoadResult.Success(adId)` | The ad and its creative are ready; keep the `adId` and pass it to `show`. |
| `AdLoadResult.Failure(error)` | The load failed (network, server, no fill, …). |

`AdListener` reports only what happens **after `show`**:

| Event | When it fires |
|---|---|
| `onAdShown()` | The ad appeared on screen. |
| `onAdClicked()` | A valid click was accepted. Fullscreen ads, including HTML5, close after opening the click destination, and `onAdDismissed()` follows. Resume your app from the dismissal callback rather than the click callback. |
| `onAdDismissed()` | The ad was closed — via the ✕ button, following a user click, or because its Activity was recreated while the ad was showing (the ad is not shown again). |
| `onAdFailedToShow(error)` | Showing was not possible (invalid/consumed `adId`, expiry, no available Activity, a render failure, or a video playback error). |
| `onRewarded()` | Rewarded placements only: the user watched the video far enough and the reward is due. Not called if the user closes the ad before that. |

> **Important for games:** if you resume your game or app from `onAdDismissed()`, make sure you do the same in `onAdFailedToShow(error)`. On a show failure the ad closes automatically but **only** `onAdFailedToShow` is called — `onAdDismissed` does not follow — and without this your app stays stuck in that case.

> All callbacks — both the `requestAd` callback and the `AdListener` events — are invoked on the **main thread**, so you can update the UI directly.

---

## Step 7 — Video and rewarded ads

### What changes in your code

Use the same fullscreen API. You call the same `getInterstitialAd`, `requestAd` and `show`. The only thing a rewarded placement needs from you is an `onRewarded()` override:

```kotlin
private lateinit var rewardedAd: InterstitialAd
private var rewardedAdId: String? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    rewardedAd = MagnetAdManager.getInterstitialAd("YOUR-REWARDED-PLACEMENT-ID")

    rewardedAd.setAdListener(object : AdListener() {
        override fun onRewarded() {

            showCoinAnimation()
        }

        override fun onAdDismissed() {
            rewardedAdId = null
            preloadRewarded()
        }

        override fun onAdFailedToShow(error: AdError) {
            rewardedAdId = null
        }
    })

    preloadRewarded()
}

private fun preloadRewarded() {
    rewardedAd.requestAd(this) { result ->
        rewardedAdId = (result as? AdLoadResult.Success)?.adId
    }
}

private fun onWatchForCoinsClicked() {
    rewardedAdId?.let { rewardedAd.show(this, it) }
}
```

### Telling the placement type apart in code

After a successful load, `placementType` distinguishes rewarded from regular fullscreen ads; it does not identify image, video, or HTML5 content:

```kotlin
when (rewardedAd.placementType) {
    PlacementType.REWARDED     -> {  }
    PlacementType.INTERSTITIAL -> {  }
    null                       -> {  }
}
```

---

## Controlling video volume

These controls apply to video and HTML5 audio. You set the starting volume in `AdConfig` and can change it at any time, including mid-playback:

```kotlin
MagnetAdManager.setVideoVolume(0.5f)
MagnetAdManager.getVideoVolume()

MagnetAdManager.setVideoMuted(true)
MagnetAdManager.isVideoMuted()
```

> `setVideoMuted(false)` restores the volume that was set before muting. These methods are callable from any thread.

> If your game has a sound toggle, pass its state through `AdConfig.videoVolume` at `initialize` and keep it in sync with these methods afterwards. Changing the `AdConfig` field directly after `initialize` has no effect.

---

## Using several placements at once

If you have both a regular and a rewarded placement, create a separate instance for each and keep both as fields. The instances are fully independent: each has its own cache, callbacks and lifecycle, and loading them at the same time causes no interference.

```kotlin
private lateinit var interstitialAd: InterstitialAd
private lateinit var rewardedAd: InterstitialAd

interstitialAd = MagnetAdManager.getInterstitialAd("PLACEMENT-INTERSTITIAL")
rewardedAd     = MagnetAdManager.getInterstitialAd("PLACEMENT-REWARDED")
```

> Show only **one** ad at a time. The SDK does not stop you from showing two at once, and the result is two stacked dialogs.

> Call `destroy()` on both instances in `onDestroy`.

---

## Adaptive banners

Use a separate banner Placement Id from the publisher panel. Initialize successfully before loading. Create and operate the view on the main thread with the screen’s context.

```kotlin
import com.hasin.magnetad.AdError
import com.hasin.magnetad.BannerAdListener
import com.hasin.magnetad.BannerAdView

private var banner: BannerAdView? = null

private fun attachBanner(container: android.widget.FrameLayout) {
    val view = BannerAdView(this)
    view.setBannerAdListener(object : BannerAdListener() {
        override fun onAdFailedToLoad(error: AdError) {
            android.util.Log.w("MagnetAd", error.code)
        }
    })
    container.addView(view, android.widget.FrameLayout.LayoutParams(
        android.view.ViewGroup.LayoutParams.MATCH_PARENT,
        android.view.ViewGroup.LayoutParams.WRAP_CONTENT
    ))
    banner = view
    view.loadAd("YOUR-BANNER-PLACEMENT-ID")
}
```

Call `banner?.destroy()` and clear the reference in the owning Activity’s `onDestroy` or Fragment’s `onDestroyView`. A destroyed view cannot be reused.

The banner manages refresh; do not add polling timers or reload from failure, measurement, or recomposition callbacks. Use `pauseAutoRefresh()` and `resumeAutoRefresh()` when your screen needs explicit refresh control. Keep the banner clear of app controls and system insets.

Before its first successful render, the banner stays `GONE` and occupies no layout space. A failed refresh keeps the current ad visible. Hiding the banner or its parent suspends loading and refresh; showing it again allows pending work to resume. Do not force a fixed empty placeholder around the banner unless your app needs one.

`BannerAdListener` provides `onAdLoaded()`, `onAdFailedToLoad(error)`, `onAdImpression()`, `onAdClicked()`, and `onAdHeightChanged(heightPx)`. Loaded and failure callbacks may occur more than once over the view’s lifetime. A banner click does not dismiss the view.

Use full available width and `WRAP_CONTENT` height. `getAdHeightPx()` returns `-1` before measurement; `BannerAdView.computeHeightPx(context, widthPx)` estimates height for a known width. Height values are pixels. In Compose, create the view in `AndroidView.factory`, load once, and destroy it when leaving composition; do not load in `update`.

In Java, use `new BannerAdView(activity)` and `new BannerAdListener()`, then call the same methods.

Additional banner error codes: `UNKNOWN_PLACEMENT` and `PLACEMENT_INACTIVE` require checking the placement configuration. For `THROTTLED`, `NO_ELIGIBLE_CAMPAIGN`, `FREQUENCY_CAPPED`, or `REJECTED_DEVICE`, allow normal banner refresh handling rather than immediately retrying.

## Full API reference

```kotlin
object MagnetAdManager {
    fun initialize(
        application: Application,
        config: AdConfig,
        onInitComplete: ((success: Boolean) -> Unit)? = null
    )
    fun getInterstitialAd(placementId: String): InterstitialAd
    fun isInitialized(): Boolean
    fun getSDKVersion(): String
    fun getConfig(): AdConfig?

    fun setVideoVolume(volume: Float)
    fun getVideoVolume(): Float
    fun setVideoMuted(muted: Boolean)
    fun isVideoMuted(): Boolean

    fun clearCache()
    fun shutdown()
    fun onTrimMemory(level: Int)
}

class InterstitialAd {
    val state: AdState
    val placementType: PlacementType?

    fun setAdListener(listener: AdListener)
    fun isAdReady(): Boolean
    fun requestAd(
        context: Context,
        timeoutMs: Long = DEFAULT_REQUEST_TIMEOUT_MS,
        callback: AdLoadCallback
    )
    fun show(activity: Activity, adId: String)
    fun destroy()
}

fun interface AdLoadCallback {
    fun onResult(result: AdLoadResult)
}

class BannerAdView(context: Context, attrs: AttributeSet? = null, defStyleAttr: Int = 0) : FrameLayout {
    fun loadAd(placementId: String)
    fun setBannerAdListener(listener: BannerAdListener)
    fun pauseAutoRefresh()
    fun resumeAutoRefresh()
    fun getAdHeightPx(): Int
    fun destroy()

    companion object {
        @JvmStatic fun computeHeightPx(context: Context, widthPx: Int): Int
    }
}

abstract class BannerAdListener {
    open fun onAdLoaded()
    open fun onAdFailedToLoad(error: AdError)
    open fun onAdImpression()
    open fun onAdClicked()
    open fun onAdHeightChanged(heightPx: Int)
}

abstract class AdListener {
    open fun onAdShown()
    open fun onAdDismissed()
    open fun onAdClicked()
    open fun onAdFailedToShow(error: AdError)
    open fun onRewarded()
}

sealed class AdLoadResult {
    data class Success(val adId: String) : AdLoadResult()
    data class Failure(val error: AdError) : AdLoadResult()
}

enum class PlacementType { INTERSTITIAL, REWARDED, BANNER }

enum class AdState { IDLE, LOADING, LOADED, SHOWING, DESTROYED }

data class AdConfig(
    val appId: String,
    var debugMode: Boolean = false,
    val cacheSizeMb: Int = 50,
    var videoVolume: Float = 1f
)

data class AdError(val code: String, val message: String)
```

| Method | Description |
|---|---|
| `initialize(app, config, onInitComplete?)` | Call once in `Application`. Non-blocking. |
| `getInterstitialAd(placementId)` | Creates a **new** ad object for the given placement. Throws if called before `initialize`, or with a blank ID. Hold on to the instance instead of rebuilding it for every show. |
| `state` | A live read of what the instance is holding, for detecting "the ad I thought was showing is gone" without waiting on a callback. |
| `placementType` | Whether the loaded fullscreen ad is `INTERSTITIAL` or `REWARDED`; `null` before a successful load. This does not identify image, video, or HTML5 content. |
| `isAdReady()` | Whether a valid, unexpired ad is ready to show. You must still retain its `adId` for `show`. |
| `requestAd(context, timeoutMs?, callback)` | Explicitly loads an ad in the background, under an overall time cap (30 seconds by default); past that the `callback` fires with `AdErrorCode.TIMEOUT`. The result (`AdLoadResult`) arrives only through this `callback`. Callable from any thread. The SDK never loads automatically. If a valid ad is already cached, the same `adId` is returned without starting another load. If a load is already in flight (for example a double-tapped button), each caller receives that load's result. |
| `show(activity, adId)` | Shows the ad matching `adId`. Requires an active **Activity**. The `adId` must come from the most recent `AdLoadResult.Success` and must not have been consumed yet. |
| `destroy()` | Call in `onDestroy` to release resources. |
| `setVideoVolume(v)` / `setVideoMuted(b)` | Control video and HTML5 audio volume, even during display. |
| `shutdown()` | Fully shuts the SDK down (rarely needed). |

---

## Error codes

These are the values that appear in `AdError.code`:

| Code | Meaning |
|---|---|
| `SDK_NOT_INITIALIZED` | Called before `initialize`. |
| `NETWORK_ERROR` | The server was unreachable, or a connection error occurred. |
| `SERVER_ERROR` | Server-side error (unsuccessful HTTP status). |
| `INVALID_RESPONSE` | The server response could not be parsed. |
| `ASSET_LOAD_FAILED` | Preparing the ad creative failed. Handle the load failure and try again later. |
| `UNEXPECTED_AD_TYPE` | The server returned a creative type this SDK version does not support. |
| `NO_FILL` | No suitable ad was available at that moment. This is not an error and happens in normal operation; skip it silently and call `requestAd` again later. Do not retry in a tight loop. |
| `TIMEOUT` | The whole load (network request + creative download) exceeded `timeoutMs`, 30 seconds by default. |
| `AD_NOT_READY` | `show` was called with an `adId` that does not match the loaded ad — for example you have not called `requestAd` yet, or that same `adId` was already shown once. |
| `AD_EXPIRED` | The loaded ad has expired; call `requestAd` again. |
| `ACTIVITY_UNAVAILABLE` | The Activity was finishing or being destroyed. |
| `SHOW_FAILED` | Showing the ad failed. |
| `VIDEO_PLAYBACK_ERROR` | The video player reported an error. |
| `VIDEO_SERVER_DIED` | The system media playback service died. |
| `VIDEO_TIMEOUT` | Video playback exceeded the allowed time. |
| `UNKNOWN` | Unspecified error. |

> Branch on `error.code` rather than parsing the message text — these code values are stable.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `SDK_NOT_INITIALIZED`, or an exception from `getInterstitialAd` | You did not call `MagnetAdManager.initialize(...)` in `Application.onCreate`, or your Application class is not registered in the manifest. |
| Loading always fails with `NETWORK_ERROR` | Check internet/server access. The SDK communicates over `https`, so if you have a custom `networkSecurityConfig`, make sure it does not block the service domain or restrict it with pinning. |
| `AD_NOT_READY` on `show` | Either the `adId` is invalid/wrong, or you called `show` before receiving `AdLoadResult.Success`, or that same `adId` was already consumed. Call `requestAd` first, then call `show` with the received `adId` inside its callback. |
| `AD_EXPIRED` on `show` | Too much time passed between loading and showing; call `requestAd` again in the error callback. |
| Loading returns `NO_FILL` | Not an integration error; the server simply had no suitable ad at that moment. Do not show the user an error, and retry later (at the next natural break, not in a loop). If you **always** get `NO_FILL`, verify the App Id and Placement Id are correct and the placement is enabled in the panel. |
| Loading returns `TIMEOUT` | The whole load (ad request + creative download) did not finish within `timeoutMs`, 30 seconds by default, usually because the user's network is slow. Treat it like `NO_FILL`: skip the ad this time and try again later. |
| Loading returns `ASSET_LOAD_FAILED` | The ad creative could not be prepared. Try again later; if it repeats for a specific campaign, report it to the Magnet team. |
| `onRewarded` never fires | Either the placement is not a rewarded one (check the Placement Id), or the user did not watch the video far enough. Set `debugMode = true` and read the logs. |
| Video takes a long time to start | The video is downloaded in full before it is shown, so the delay is in `requestAd`, not in `show`. Load the ad earlier. |
| Showing fails with `VIDEO_TIMEOUT` | The player stalled. If it repeats, report the device model and the video format to the Magnet team. |
| The ad appeared but closed immediately | Image rendering failed and the SDK deliberately closed the dialog; `onAdFailedToShow` is called with code `ASSET_LOAD_FAILED`. |
| The game/app does not resume after an ad | You tied resuming only to `onAdDismissed`; put the same logic in `onAdFailedToShow` as well (see [Step 6](#step-6--events-adlistener-and-the-load-result-adloadresult)). |
| Gradle error: `requires compileSdk 34 or later` | Your project's compileSdk is below 34; raise it to `34` or higher. |
| The `AD_ID` permission must not be in my app | Remove it with `tools:node="remove"` — see [About the `AD_ID` permission](#advertising-id). |
| The `com.hasin:magnetad` artifact cannot be found | MagnetAd is not published to any Maven repository; remove the `implementation("com.hasin:magnetad:…")` line and use the AAR file method — see [Step 1](#step-1--adding-the-package-aar-file). |
| `NoClassDefFoundError` or `ClassNotFoundException` at runtime (the build was fine) | One of the side dependencies from step 1-2 is missing. Because the AAR has no POM file, none of them are resolved automatically; complete the list. |
| `AbstractMethodError` when processing an ad response | Check the resolved Serialization Core and JSON versions and any rules forcing older versions; see [Checking Serialization versions](#checking-serialization-versions). |
| `Duplicate class com.hasin.magnetad...` error | More than one MagnetAd AAR is left in `app/libs/`; delete the older versions. |
| Old behavior persists after upgrading the SDK | You replaced the AAR file but the filename in `build.gradle.kts` still points at the previous version. |
| Gradle cannot download the dependencies | `dl.google.com` is unreachable; put the `maven { url = uri("https://maven.myket.ir/") }` mirror before `google()`. |
| `module was compiled with an incompatible version of Kotlin` error | Your project's Kotlin version is older than 1.9; update it. |
| Release build fails with an R8 error on `okhttp3`/`okio`/`org.conscrypt` | The required `-dontwarn` rules are inside the AAR; make sure you picked up an up-to-date version of the package. If it still happens, add those same `-dontwarn` rules temporarily to your own `proguard-rules.pro` and let us know. |
| In release builds every request returns `INVALID_RESPONSE` (debug is fine) | The `kotlinx.serialization` rules are not being applied — a sign that the package's `consumer-rules.pro` did not reach your build; check your AAR/artifact version. |
| The installed store does not open and the browser is used instead | The `<queries>` element was dropped during the merge; inspect your build's merged manifest (it must contain the three store packages). |

For easier debugging, set `debugMode = true` in `AdConfig` so the SDK's logs are printed to **logcat** under the `MagnetAd` tag.

---

## Limitations

- Fullscreen image/video/HTML5 interstitials, rewarded video, and adaptive banners are supported. HTML5 does not provide rewards. A public native-ad API is not provided.
- Only one ad can be shown at a time.
- **Android** only (API 21 and above).

---

*SDK version: `1.11.2` — matching the value from `MagnetAdManager.getSDKVersion()`.*

*Package downloads and latest release: [github.com/MagnetAds/magad-android-sdk](https://github.com/MagnetAds/magad-android-sdk)*
