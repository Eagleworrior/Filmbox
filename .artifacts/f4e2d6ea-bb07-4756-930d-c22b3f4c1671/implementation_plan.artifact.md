# Implementation Plan - Continuous Background Ad Loading & Auto-Retry Engine

Overhaul AdMob ad loading across all 5 ad units (App Open, Banner, Interstitial, Rewarded Interstitial, and Rewarded Ad) with continuous background pre-buffering, automatic retry mechanics on failure/no-fill, and real-time AdListeners to guarantee maximum ad fill and revenue under heavy traffic.

## User Review Required

> [!IMPORTANT]
> - **Continuous Background Pre-buffering**: All ad units (Banner, Interstitial, Rewarded, Rewarded Interstitial, App Open) will load eagerly on app startup and continuously pre-buffer in the background.
> - **Auto-Retry Engine**: If AdMob returns "No Fill" or a transient network failure, the app will automatically retry loading in the background after a short delay (5-10s) instead of staying empty.
> - **Banner Ad Reliability**: Add an `AdListener` to `AdView` with automatic reload handlers so bottom banners stay visible and automatically refresh.

## Proposed Changes

### Application Level (`FilmBoxApplication.java`)
- Implement auto-retry delay on `onAdFailedToLoad` for `AppOpenAd` so an App Open Ad is always pre-buffered.

### Activity Level (`MainActivity.java`)
- **Banner Ad**: Attach `AdListener` to `AdView` in `loadBannerAd()`. Log fill status and schedule background retry on failure.
- **Interstitial & Rewarded Ads**: Add continuous background retry loops in `onAdFailedToLoad` and `onAdDismissedFullScreenContent` so fresh ads are immediately available at any second.
- **Eager Pre-buffering**: Initialize all ad loaders on `onCreate` and resume.

## Verification Plan

### Automated Tests
- Build project with Gradle (`app:assembleDebug`) to verify syntax, thread safety, and compilation.

### Manual Verification
- Deploy app to device/emulator, inspect Logcat logs for `ADMOB_BANNER`, `ADMOB_INTERSTITIAL`, `ADMOB_REWARDED`, and verify banner display, background retries, and smooth full-screen ad presentations.
