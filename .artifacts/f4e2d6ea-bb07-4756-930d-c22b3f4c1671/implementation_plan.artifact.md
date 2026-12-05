# Implementation Plan - Instant Pre-Buffered Ad Queue & Immediate Presentation Engine

Implement an eager Ad Cache & Queue Manager across all AdMob formats (App Open, Banner, Interstitial, Rewarded Interstitial, and Rewarded Ads) so that pre-buffered ads are queued in background memory immediately on app startup and displayed instantly (0ms delay) when requested.

## User Review Required

> [!IMPORTANT]
> - **Eager Parallel Startup Pre-buffering**: Initialize and load all AdMob ad units simultaneously in parallel on app launch (`FilmBoxApplication.onCreate()`).
> - **Ad Queue & Instant Presentation Engine**:
>   - Pre-buffer active ad instances in a queue so whenever an ad is requested (App Open on launch/resume, Interstitial on play, Rewarded on download unlock), it shows **instantly without waiting**.
>   - Automatically queue a fresh replacement ad in the background the moment an ad is shown or dismissed.
> - **Instant Retry Loop**: Shortened retry interval (5s) to guarantee the ad queue is never empty.

## Proposed Changes

### Application Level (`FilmBoxApplication.java`)
- Initialize `MobileAds` eagerly and start pre-buffering the `AppOpenAd` queue immediately on launch.
- Ensure App Open Ads trigger on cold start and app resumes seamlessly.

### Activity Level (`MainActivity.java`)
- Upgrade `loadBannerAd()`, `loadInterstitial()`, `loadRewardedInterstitialAd()`, and `loadRewardedAdDownload()` to pre-buffer eagerly on `onCreate`.
- Implement immediate 0ms ad presentation from the pre-buffered queue when triggered by user actions (Play button, Download button).
- Automatically re-fill the ad queue in the background immediately upon ad consumption or dismissal.

## Verification Plan

### Automated Tests
- Build project with Gradle (`app:assembleDebug`) to verify compilation, syntax, and thread safety.

### Manual Verification
- Deploy app to device/emulator, launch app, and verify App Open Ad presents on launch.
- Tap Play and Download buttons to verify Interstitial and Rewarded Ads present instantly from the pre-buffered queue without delay.
