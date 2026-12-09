# Walkthrough - Multi-Trigger Automated Ad Strategy ("Ad Trigger Matrix")

Implemented high-frequency, automated AdMob ad triggers across the app to maximize impression volume and eCPM ad revenue.

## Changes

### 1. Tab Navigation Switch Ad Triggers (`index.html`)
- Added automatic Interstitial ad triggers inside `go(view)`. Switching tabs (Home ↔ Movies ↔ Series ↔ Sports ↔ Domain ↔ Library) now fires a full-screen ad.

### 2. Movie & TV Show Poster Tap Ad Triggers (`index.html`)
- Added Interstitial ad triggers inside `openTitle(id, type)`. Tapping any movie/series card to view details or play fires a full-screen ad.

### 3. Automated 2-Minute In-App Periodic Ad Trigger (`index.html`)
- Added a 2-minute recurring background interval timer (`setInterval`) that fires an Interstitial ad every 2 minutes of active browsing or usage, resuming seamlessly.

### 4. Native Bridge Interface (`WebAppInterface.java` & `MainActivity.java`)
- Exposed `@JavascriptInterface public void triggerInterstitialAd()` and `@JavascriptInterface public void triggerRewardedInterstitialAd()` in `WebAppInterface.java` linked directly to `MainActivity.java`'s eager ad queue.

## Verification Results

### Automated Tests
- Gradle build (`app:assembleDebug`) completed successfully with zero warnings or errors.
