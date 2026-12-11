# Implementation Plan - Hybrid Dual Ad Network (AdMob + Unity Ads) & Dual-Banner Sequential Cascade

Integrate Unity Ads SDK alongside Google AdMob, establish a Dual-Banner layout (Top Unity Banner + Bottom AdMob Banner), implement Chained Sequential Ad Cascades (AdMob -> Unity Ads), and attach global tap triggers across all app interactions.

## User Review Required

> [!IMPORTANT]
> - **Unity Ads Placement IDs**:
>   - Game/Banner ID: `1a9xj8ert0y9w519`
>   - Interstitial ID: `2svugxa2knixy9g1`
>   - Native ID: `vlz9eohav7kl0ajk`
>   - Rewarded ID: `sy18fu2kqu7zzzqr`
> - **Dual-Banner Layout (`activity_main.xml`)**:
>   - Top Banner: Unity Ads Banner (`1a9xj8ert0y9w519`) displayed at the top of the app.
>   - Bottom Banner: AdMob Banner (`ca-app-pub-3715923077671486/9860840778`) displayed at the bottom of the app.
> - **Chained Sequential Ad Cascade**:
>   - When an AdMob Interstitial finishes/dismisses, the Unity Ads Interstitial (`2svugxa2knixy9g1`) immediately presents next for double revenue generation.
> - **Global Tap Ad Trigger**: Every single tap anywhere on the screen (buttons, movie cards, tabs, inputs) triggers the ad engine.

## Proposed Changes

### Build Dependencies (`app/build.gradle.kts`)
- Add Unity Ads SDK dependency (`com.unity3d.ads:unity-ads:4.12.0`).

### Layout & Dual Banner (`activity_main.xml`)
- Add a top banner layout container for Unity Banner (`1a9xj8ert0y9w519`) above `webViewApp`.
- Maintain bottom AdMob Banner (`adView`) below `webViewApp`.

### Activity & Bridge Integration (`MainActivity.java`, `WebAppInterface.java`, `index.html`)
- **`MainActivity.java`**:
  - Initialize Unity Ads SDK on startup (`UnityAds.initialize`).
  - Implement Unity Banner loading and top container attachment.
  - Implement chained sequential ad presentation in `triggerInterstitialAd()` (AdMob -> Unity Interstitial `2svugxa2knixy9g1`).
- **`index.html`**:
  - Add a global root capturing click listener on `document` so every user tap fires the ad trigger.

## Verification Plan

### Automated Tests
- Build project with Gradle (`app:assembleDebug`) to verify SDK linking, layout positioning, and compilation.

### Manual Verification
- Deploy app to device/emulator:
  1. Confirm Top Unity Banner and Bottom AdMob Banner are both visible simultaneously.
  2. Tap any element and verify the sequential AdMob -> Unity Interstitial cascade plays seamlessly.
  3. Verify fresh APK is updated in `C:\Users\EAGLE\Downloads\FILM BOX MOVIES.apk`.
