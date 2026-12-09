# Implementation Plan - Multi-Trigger Automated Ad Strategy ("Ad Trigger Matrix")

Implement high-frequency, automated AdMob ad triggers throughout Film Box to maximize impression volume and eCPM revenue across all user interactions (tab switching, card taps, play buttons, downloads, and periodic in-app triggers).

## User Review Required

> [!IMPORTANT]
> - **Tab Navigation Ad Triggers**: Switching tabs (Home ↔ Movies ↔ Series ↔ Sports ↔ Domain ↔ Library) automatically triggers an Interstitial/Rewarded Interstitial ad.
> - **Card & Detail Click Triggers**: Tapping any movie or TV show card immediately triggers an Interstitial ad before opening details or starting playback.
> - **Periodic Automated Ad Trigger**: Every 2 minutes of active app usage or browsing automatically presents a full-screen ad and resumes seamlessly.
> - **Download & Play Triggers**: Retains the 2-Rewarded-Ad sequence for download unlocking and full-screen Interstitial ads before player launch.

## Proposed Changes

### Web Application Bridge & Triggers (`index.html`, `WebAppInterface.java`)
- **`index.html`**:
  - Add `AndroidApp.triggerInterstitialAd()` inside `go(view)` tab switching function.
  - Add `AndroidApp.triggerInterstitialAd()` inside `quickPlay()` and movie card click listeners.
  - Add a 2-minute recurring interval timer to automatically fire `triggerInterstitialAd()` during active app browsing.
- **`WebAppInterface.java`**:
  - Expose `@JavascriptInterface public void triggerInterstitialAd()` and `@JavascriptInterface public void triggerRewardedInterstitialAd()`.

### Native Activity Ad Handlers (`MainActivity.java`)
- Implement `showInterstitialAd()` and `showRewardedInterstitialAd()` in `MainActivity.java` with immediate background pre-buffering upon dismissal.
- Ensure all full-screen ads load and display with 0ms latency from the pre-buffered ad queue.

## Verification Plan

### Automated Tests
- Build project with Gradle (`app:assembleDebug`) to verify compilation, syntax, and thread safety.

### Manual Verification
- Deploy app to device/emulator:
  1. Switch tabs (Home -> Movies -> Series) and confirm Interstitial ad presents.
  2. Tap any movie card and confirm Interstitial ad presents before modal/player launches.
  3. Wait 2 minutes and confirm automated periodic ad trigger presents smoothly.
