# MagnetAd Android SDK

MagnetAd `1.10.0` supports fullscreen image, video, and HTML5 interstitials, rewarded video, and adaptive banners for Android apps written in Kotlin or Java.

## Integration guides

- [English publisher guide](docs/readme.md)
- [راهنمای فارسی ناشران](docs/readme_fa.md)
- [AI integration prompt](docs/ai_integration_prompt.md)

Use the release AAR supplied for your integration and add its runtime dependencies as described in the guides. Replace older AARs when upgrading; include only one SDK version in your app.

Minimum Android version: API 21. Integration requirements and dependency versions are listed in the publisher guides. Obtain an App Id and separate Placement Ids for interstitial, rewarded, and banner placements from the publisher panel.

Initialize in your Application, load fullscreen ads explicitly, and show them with the returned single-use ad Id. Award rewards only from `onRewarded()`. HTML5 interstitials use the same fullscreen API and do not award rewards. Banners use `BannerAdView` and must be destroyed with their owning screen.

Fullscreen ads, including HTML5, close after a valid click opens the destination. Handle `onAdClicked()` as a click notification and resume your app from `onAdDismissed()` or `onAdFailedToShow()`. Banner clicks do not dismiss the banner.

