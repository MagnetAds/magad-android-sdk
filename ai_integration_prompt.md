# MagnetAd — AI Integration Prompt

How to use: open your Android project in an AI coding tool (Claude Code, Cursor, Copilot Chat, …), copy everything below the line, and send it as one message. When the AI is done, follow the "What you must do" list it gives you.

---

You are a senior Android engineer. Integrate the **MagnetAd Android SDK** into this project. Do all the code work yourself. At the end, give the developer a short, clear list of what they must still do by hand.

Reference release: `1.11.2`. Publisher guides: [English](readme.md) and [Persian](readme_fa.md).

## 0. Rules

- Read the project first: identify the app module, Application class, Android/Kotlin/Java toolchain, existing ad layer, screen lifecycle, and inset handling. Match its language (Kotlin or Java), build script type (`build.gradle.kts` or `build.gradle`), version catalog (`libs.versions.toml`) if it has one, UI style (Views or Compose), package names, and code style.
- Use the public SDK API in section 3. Do not invent classes or methods. If the README of the latest release (step 1) shows a different API, the README wins.
- MagnetAd is **not** on Maven Central, JitPack, or any Maven repo. Never add `implementation("com.hasin:magnetad:…")` and never add a Maven repo for it. It is installed only as an AAR file.
- Do not break or remove existing code or other ad SDKs. If the project already has an ad abstraction (an `AdManager`, `AdsProvider`, mediation layer, etc.), add Magnet as one more implementation of **that** abstraction and skip creating a new one. Adapt the design below to it.
- Do not put real IDs in code. Use the placeholders from section 4.
- Create and use ad objects, read their state, and handle SDK callbacks on the main thread.
- Do not modify SDK code or add code comments. Use public integration contracts instead of recreating SDK behavior.
- Reply in the developer's language. Keep explanations focused on integration and app behavior.
- If `minSdk` is below 21, stop and tell the developer. The SDK needs API 21+.

## 1. Get the latest SDK

1. Find the latest release of the public repo **https://github.com/MagnetAds/magad-android-sdk**:
   - API: `https://api.github.com/repos/MagnetAds/magad-android-sdk/releases/latest`
   - Take `tag_name` and the asset named `magnetad-<version>.aar` (`browser_download_url`).
2. Read the root `readme.md` in that repo at that tag. It is the publisher guide and has the exact side-dependency list and API for that version. Use it to check this prompt.
3. Use the published Android AAR for the app. Download the AAR into `app/libs/` (create the folder if needed). If the app module has another name, use that module.
4. Find older MagnetAd AARs and their Gradle references first. Replace only the old SDK artifact and its reference; preserve unrelated libraries. Keep exactly one MagnetAd dependency, including any existing file-tree dependency.
5. If you cannot download (no network access), tell the developer to download it from the Releases page and put it in `app/libs/`, then continue with the rest of the work reporting the unresolved version and filename explicitly. Do not invent a release number or claim installation succeeded.

## 2. Gradle setup

In the app module's build file, add the AAR and its side dependencies. An AAR from a file has no POM, so these are **not** pulled in by themselves. Without them the app builds but crashes at runtime with `NoClassDefFoundError`.

The dependency baseline is below. Resolve the actual AAR filename from the selected release and replace `<version>`; never paste an unresolved placeholder into Gradle. If that release README lists other dependency versions, use it.

```kotlin
dependencies {
    implementation(files("libs/magnetad-<version>.aar"))
    implementation("org.jetbrains.kotlin:kotlin-stdlib:2.0.21")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1")
    implementation("com.google.android.gms:play-services-ads-identifier:18.1.0")
}
```

- If the project uses a version catalog, add these to the catalog instead of hard-coding them.
- If a library is already declared, update that declaration instead of adding a duplicate. Verify the resolved runtime versions when another SDK or dependency rule affects selection.
- The tested Serialization versions are JSON 1.8.1 and Core 1.8.1. Do not mix JSON 1.8.1 with an older Core. Inspect `force`, `strictly`, substitutions, and raw jar/aar copies if resolution differs. Use `./gradlew :app:dependencyInsight --dependency kotlinx-serialization --configuration releaseRuntimeClasspath`, adapting the module and configuration to the actual release variant; on Windows use `gradlew.bat`. If another SDK needs newer versions, verify a compatible pair instead of forcing an older one.
- Keep `play-services-ads-identifier` as a required runtime dependency, even if the app removes the `AD_ID` permission. Removing the library can cause `NoClassDefFoundError` when requesting an ad.
- Do not upgrade existing dependencies solely to use their latest versions. Resolve compatibility against the selected SDK release and the app's build toolchain.
- Requirements: compileSdk 34+, Kotlin 1.9+ (if the project uses Kotlin), JVM target 11. If the project is below these, tell the developer. Do not upgrade AGP/Kotlin yourself without saying so.
- Manifest and ProGuard/R8: nothing to add. The AAR merges `INTERNET`, `ACCESS_NETWORK_STATE`, `AD_ID`, required manifest entries and consumer R8 rules. Preserve the app's own manifest and shrinking configuration; do not add blanket keep rules.

Fullscreen HTML5 uses the existing interstitial API and does not award rewards. Volume and mute controls apply to video and HTML5 audio, including changes during display. Use only public APIs; do not inspect creative payloads or internal SDK classes.

## 3. SDK API (package `com.hasin.magnetad`)

```kotlin
object MagnetAdManager {
    @JvmStatic fun initialize(application: Application, config: AdConfig, onInitComplete: ((success: Boolean) -> Unit)? = null)
    @JvmStatic fun getInterstitialAd(placementId: String): InterstitialAd
    @JvmStatic fun isInitialized(): Boolean
    @JvmStatic fun getSDKVersion(): String
    @JvmStatic fun getConfig(): AdConfig?
    @JvmStatic fun setVideoVolume(volume: Float)
    @JvmStatic fun getVideoVolume(): Float
    @JvmStatic fun setVideoMuted(muted: Boolean)
    @JvmStatic fun isVideoMuted(): Boolean
    @JvmStatic fun clearCache()
    @JvmStatic fun onTrimMemory(level: Int)
    @JvmStatic fun shutdown()
}

class InterstitialAd {
    val state: AdState
    val placementType: PlacementType?
    fun setAdListener(listener: AdListener)
    fun isAdReady(): Boolean
    fun requestAd(context: Context, timeoutMs: Long = InterstitialAd.DEFAULT_REQUEST_TIMEOUT_MS, callback: AdLoadCallback)
    fun show(activity: Activity, adId: String)
    fun destroy()
}

data class AdConfig(val appId: String, var debugMode: Boolean = false, val cacheSizeMb: Int = 50, var videoVolume: Float = 1f)
data class AdError(val code: String, val message: String)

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
fun interface AdLoadCallback { fun onResult(result: AdLoadResult) }

enum class AdState { IDLE, LOADING, LOADED, SHOWING, DESTROYED }
enum class PlacementType { INTERSTITIAL, REWARDED, BANNER }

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
```

These are API signatures, not source files to paste. `AdErrorCode` exposes string constants; compare `error.code` with those constants, never error messages or hand-written SDK error strings. Relevant names include `NOT_INITIALIZED` (value `"SDK_NOT_INITIALIZED"`), `NO_FILL`, `NETWORK_ERROR`, `AD_NOT_READY`, `AD_EXPIRED`, `ACTIVITY_UNAVAILABLE`, `TIMEOUT`, `UNKNOWN_PLACEMENT`, `PLACEMENT_INACTIVE`, and `THROTTLED`.

### Integration behavior

- Initialize asynchronously from `Application.onCreate`, in the main process. Wait for `onInitComplete(true)` before loading ads. Track the callback result in your adapter; `isInitialized()` alone is not a substitute for successful completion.
- Native Android initialization can be retried after its callback reports failure. Keep one attempt in progress and use bounded backoff for transient failures; do not retry from every screen or load call. Complete all waiting callers once per attempt.
- Validate nonblank, non-placeholder IDs before calling the SDK. Keep one `InterstitialAd` per configured placement. Save each successful load's `adId` with the object that loaded it and pass it to that same object's `show(activity, adId)`.
- Full-screen flow: request, wait for `AdLoadResult.Success`, check `isAdReady()`, then show with the saved id. Consume the saved id when showing; request another after dismissal or failed show. Handle `AD_EXPIRED` by clearing the id and loading again; do not hard-code an expiry duration.
- Use separate interstitial, rewarded, and banner placement IDs from the publisher panel. Full-screen formats both use `InterstitialAd`. Before offering a reward, require a ready ad with `placementType == PlacementType.REWARDED`; report a mismatch instead of promising a reward.
- Attach an `AdListener` before showing. Grant a reward only through `onRewarded`, at most once per show. Dismissal can happen without a reward. A valid fullscreen click, including HTML5, opens the destination and closes the ad; `onAdClicked()` is followed by `onAdDismissed()`. Complete the show's terminal callback once on dismissal or failed show, and restore any app state paused for the ad in both paths. Do not complete the show or reload from the click callback. Banner clicks do not dismiss the banner.
- Guard against concurrent full-screen shows before calling `show`, including the interval before `onAdShown`. A rejected second caller must not replace the active show's listener.
- Show only with a resumed, non-finishing, non-destroyed Activity. Never retain an Activity, Fragment view, or UI callback indefinitely in an app-wide manager. Clear screen references on disposal and finish active show bookkeeping safely during owner destruction.
- `NO_FILL` is ordinary unavailability. Retry transient full-screen load failures with bounded backoff, one pending retry per placement. Cancel retries on success or teardown. Report invalid placement configuration instead of repeatedly requesting it.
- Use `setVideoVolume` (0..1) and `setVideoMuted` to follow the app's sound settings. Muting preserves the volume value. Cache controls are optional; do not clear cache as part of routine load/show. Do not call `shutdown()` on screen changes or promise SDK restart after shutdown.

### Banner integration

- `BannerAdView` is an Android View hosted by a screen, not an app-wide overlay. Create it with that screen's themed context, attach it to a full-width container, and let it measure its adaptive height. Use `WRAP_CONTENT` for height in Views; do not force a fixed banner height.
- Set `BannerAdListener` before calling `loadAd(bannerPlacementId)` once after initialization succeeds. The banner manages later loads. Do not add refresh timers, call load from failure callbacks, or reload during measurement, rotation, or Compose recomposition. Load and failure callbacks can repeat over the view's lifetime.
- Views/XML: host `com.hasin.magnetad.BannerAdView` in the existing layout or a reusable host component. Destroy it when its Activity is destroyed or in the Fragment's `onDestroyView`, then clear references. Temporary detachment does not replace explicit cleanup when the owner is finished.
- Compose: provide a reusable `AndroidView` wrapper. Create and configure the view in `factory`; arrange a single initial load when both the view and successful initialization are available. Keep `update` idempotent. Destroy in `onRelease` where supported, or equivalent composition-disposal cleanup for the project's Compose version. Never keep the View in a ViewModel or retain an obsolete Activity across configuration changes. A replacement view gets its own one-time load.
- Show/hide using Android View visibility (`View.VISIBLE` / `View.GONE`). Preserve the screen's requested visibility when initialization completes. `pauseAutoRefresh()`/`resumeAutoRefresh()` control refresh, not visibility. Do not pause gameplay/audio for banner callbacks.
- Let ordinary Views/Compose layout reserve space for the banner. Place it within the app's existing system-bar/cutout inset handling and avoid covering navigation, buttons, or content. Do not add insets twice.
- Only when custom positioning needs a height, use `getAdHeightPx()` (`-1` before measurement) and `onAdHeightChanged(heightPx)`. `BannerAdView.computeHeightPx(context, widthPx)` can supply a height before measurement for a known available width. All values are device pixels; convert to dp with density for Compose dimensions. Update spacing on size changes and remove extra spacing when hidden or destroyed. Do not trigger a load from height callbacks.
- Before the first successful render, the banner stays `GONE` and occupies no layout space. A failed refresh keeps the current ad. Do not add a fixed empty placeholder unless the app design requires one.
- Forward all five banner callbacks to the host. `onAdLoaded` is a load notification; use `onAdImpression` for impression notifications. Do not calculate impressions yourself or assume visibility means an impression occurred.
- Preserve error codes. For `UNKNOWN_PLACEMENT` or `PLACEMENT_INACTIVE`, ask the developer to check the banner ID and panel configuration. For `THROTTLED`, stop repeated manual loads. Do not classify these as generic `NO_FILL` or implement your own banner retry loop.

### Java interop (only if the project is Java)

- `MagnetAdManager.initialize(app, new AdConfig("id"), success -> { ...; return kotlin.Unit.INSTANCE; });` — `onInitComplete` is a Kotlin `Function1<Boolean, Unit>`.
- `new AdConfig(appId, debugMode, cacheSizeMb, videoVolume)` or `new AdConfig(appId)`.
- `ad.requestAd(context, result -> { if (result instanceof AdLoadResult.Success) { String id = ((AdLoadResult.Success) result).getAdId(); } });`
- `ad.getState()`, `ad.getPlacementType()`, `error.getCode()`, `error.getMessage()`, `InterstitialAd.DEFAULT_REQUEST_TIMEOUT_MS`.
- `AdListener` is an abstract class: `new AdListener() { @Override public void onRewarded() { } }`.
- `BannerAdListener` is also an abstract class. Use `new BannerAdView(activity)`, `setBannerAdListener(new BannerAdListener() { ... })`, and `loadAd(bannerPlacementId)`. Read height with `getAdHeightPx()` or `BannerAdView.computeHeightPx(context, widthPx)`.

## 4. What to build

Put new files in a package like `<app package>.ads` (and `.ads.magnet` for Magnet code). Write them in the project's language. The Kotlin below is the reference design; translate it to Java if needed.

### 4.1 IDs file (the only place the developer edits)

Create `MagnetAdIds`:

```kotlin
object MagnetAdIds {
    const val APP_ID = "PASTE_MAGNET_APP_ID_HERE"
    const val INTERSTITIAL_PLACEMENT_ID = "PASTE_INTERSTITIAL_PLACEMENT_ID_HERE"
    const val REWARDED_PLACEMENT_ID = "PASTE_REWARDED_PLACEMENT_ID_HERE"
    const val BANNER_PLACEMENT_ID = "PASTE_BANNER_PLACEMENT_ID_HERE"

    fun isPlaceholder(id: String): Boolean = id.isBlank() || id.startsWith("PASTE_")
    fun isConfigured(): Boolean = !isPlaceholder(APP_ID)
}
```

If the project already keeps keys in `BuildConfig` fields, `local.properties`, or `gradle.properties`, follow that pattern instead and tell the developer exactly where the values go. If the app ID is blank or a placeholder, log one warning naming its exact config location and skip initialization. Skip only the affected ad format when its placement ID is missing. Unused formats may retain placeholders.

### 4.2 Generic ad layer (no SDK imports here)

```kotlin
enum class AdPlacement { INTERSTITIAL, REWARDED }

interface AdLoadListener {
    fun onLoaded(placement: AdPlacement)
    fun onFailed(placement: AdPlacement, code: String, message: String)
}

interface AdShowListener {
    fun onShown(placement: AdPlacement) {}
    fun onClicked(placement: AdPlacement) {}
    fun onRewarded(placement: AdPlacement) {}
    fun onDismissed(placement: AdPlacement) {}
    fun onFailedToShow(placement: AdPlacement, code: String, message: String) {}
}

interface AdNetwork {
    val name: String
    fun initialize(application: Application, onComplete: (Boolean) -> Unit)
    fun isInitialized(): Boolean
    fun supports(placement: AdPlacement): Boolean
    fun load(context: Context, placement: AdPlacement, listener: AdLoadListener)
    fun isReady(placement: AdPlacement): Boolean
    fun show(activity: Activity, placement: AdPlacement, listener: AdShowListener)
    fun setVolume(volume: Float)
    fun setMuted(muted: Boolean)
    fun onTrimMemory(level: Int)
    fun clearCache()
    fun destroy()
}
```

`AdManager` — a single app-wide facade that the rest of the app uses. It must not import any Magnet class.

- `register(network: AdNetwork)` — keeps a list, in priority order (Magnet is first for now).
- `initialize(application, onComplete: (Boolean) -> Unit)` — inits every registered network; `onComplete(true)` if at least one succeeded.
- `load(context, placement, listener)` — loads from the first successfully initialized network supporting that configured placement. Add a `supports(placement)` capability to the contract so optional placements and future networks can be skipped.
- `isReady(placement)` — true if any network is ready.
- `show(activity, placement, listener)` — if an ad is already showing, fail with code `"ALREADY_SHOWING"`. Otherwise show from the first ready network; if none is ready, fail with `"NOT_READY"`. Set the show guard before invoking the network and clear it on dismiss or failed show. A second caller gets its own failure without changing the active session.
- `setVolume`, `setMuted`, `onTrimMemory`, `clearCache`, `destroy` — forward to all networks.
- Optional `autoReload` flag (default `true`): after dismiss or failed show, load again using application context. Guard teardown so destruction callbacks cannot schedule loads. Bound transient failure retries; do not poll on a fixed timer.

### 4.3 Magnet implementation

`MagnetAdNetwork : AdNetwork`. Key points, all required:

Implement the adapter against the public API above, rather than copying SDK internals:

- Accept the app ID, placement map, and debug flag. Validate IDs before constructing ads. Keep application context for loading, one ad object and saved loaded id per placement, and explicit initialization success/in-progress state.
- Coalesce initialization callers. Use the callback result to enable loads, handle failure and bounded retries centrally, and avoid duplicate load or initialization completion notifications.
- Keep a stable `AdListener` per ad object and route callbacks to the current show session. Clear terminal session callbacks and saved ids safely; guard duplicate reward and terminal notifications. Ignore stale load callbacks after destruction or replacement.
- `isReady` requires both a saved id and `isAdReady()`; rewarded readiness also requires `PlacementType.REWARDED`. Distinguish missing placement configuration from initialization failure.
- Load with application context and keep the id from `AdLoadResult.Success`; clear it on failure. Do not keep an Activity in load/retry closures. Serialize per-placement loads or coalesce waiting listeners so they receive a single result each.
- `show` consumes that placement's id and uses the caller's current Activity. Route all five `AdListener` callbacks to the generic layer. If readiness is lost between checking and showing, finish through the failure path and load again.
- Forward volume/mute and memory notifications. Guard optional cache clearing before initialization. `destroy` cancels retries, prevents new loads, destroys owned interstitial objects, clears ids and callbacks, and safely completes active app-level show bookkeeping without awarding a reward.
- Keep SDK imports inside the Magnet adapter and banner host. Generic app APIs carry network-neutral errors with the original code and message.

Provide a separate reusable screen-owned banner host, with placement configuration from `MagnetAdIds`, load/failure/impression/click/height callbacks, visibility and refresh controls, and explicit cleanup. Do not store `BannerAdView` in the app-wide network adapter or add it to the full-screen `AdPlacement` enum. Match the project's Views or Compose approach described above.

### 4.4 Application class

- If the project has an `Application` subclass, edit it. If not, create one and set `android:name` in `AndroidManifest.xml` (keep any existing attributes).
- In `onCreate`: if `MagnetAdIds.isConfigured()`, register `MagnetAdNetwork(MagnetAdIds.APP_ID, mapOf(INTERSTITIAL to ..., REWARDED to ...), debugMode = <is debug build>)` with `AdManager`, then call `AdManager.initialize(this) { ... }` and log the result.
- For "is debug build" use `BuildConfig.DEBUG` only if `buildFeatures { buildConfig = true }` is on (AGP 8+ turns it off by default). Otherwise use `(applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE) != 0`.
- Override `onTrimMemory(level)` and forward it to `AdManager.onTrimMemory(level)`.
- If the app uses multiple processes, init only in the main process.
- Do not load ads in `Application.onCreate`. Loading starts from a screen.

Do not add a sample or test screen or wire ads into real screens without the developer's instruction. Deliver the reusable integration and short ready-to-paste usage snippets in the final report, naming appropriate existing screens and methods.

## 5. Verify

- Build the project (`./gradlew :app:assembleDebug`, or the module name you used). Fix any errors you caused.
- Also run `assembleRelease` if the project allows it without signing keys, to check R8.
- Check that the merged manifest still has the app's own entries.
- Check full-screen reward and terminal callbacks fire once, concurrent show rejection preserves the active session, and no Activity is retained by retries.
- Check banner load runs once per view, all five callbacks are wired, recomposition does not reload, disposal destroys the view, and layout handles insets and size changes.
- You cannot test real ads without real IDs. Do not claim ads were shown.

## 6. Final report to the developer

End with a short report in plain language, in this order:

1. **Files changed / added** — one line each, with path.
2. **What you must do** — a numbered checklist with exact file paths:
   1. In the Magnet publisher panel, create your app and get the **App ID**.
   2. Create placements and get their **Placement IDs**. Interstitial, rewarded, and banner use separate placement IDs. Configure each required type in the panel; leave unused placement placeholders to disable those formats.
   3. Paste the App ID and Placement IDs into `<exact path of MagnetAdIds or chosen config>` (say which constant gets which value).
   4. If you created a new `Application` class, say so and show the manifest line.
   5. Call `AdManager.load(...)` early and `AdManager.show(...)` at natural break points in your real screens. Give rewards only in `onRewarded`. Include short snippets in the project's language for loading, readiness, showing, handling dismissal/failure, and giving a reward. Also show how to use the banner host, control visibility, and release it with the screen lifecycle.
   6. Test on a **real device** with `debugMode` on and watch logcat for the `MagnetAd` tag. Handle `NO_FILL` without immediate retry loops.
   7. `debugMode` must be off in release builds (confirm how it is set).
   8. If you publish on Google Play, flag the included `AD_ID` permission for the developer to review against the app's audience and current Play Console declarations. If the app's requirements call for removing it, use `tools:node="remove"` in the app manifest and keep the SDK's runtime dependencies.
   9. To update the SDK later: download the new AAR from the Releases page, delete the old one from `libs`, update the filename in Gradle, and check the new README for dependency changes.
3. **Anything you could not do** (for example no network to download the AAR, or build failed for a reason outside your change) — be clear and honest.
