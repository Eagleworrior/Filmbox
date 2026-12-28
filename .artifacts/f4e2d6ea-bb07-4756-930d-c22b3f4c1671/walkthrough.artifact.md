# Walkthrough - Hybrid Dual Ad Network (AdMob + Unity Ads) & Chained Sequential Cascade

Integrated the Unity Ads SDK alongside Google AdMob, established a Dual-Banner layout (Top Unity Banner + Bottom AdMob Banner), implemented a Chained Sequential Ad Cascade (AdMob Interstitial -> Unity Interstitial `2svugxa2knixy9g1`), and attached global root capturing tap listeners across all user interactions.

## Changes

### 1. Unity Ads SDK Integration (`app/build.gradle.kts`, `MainActivity.java`)
- Added `com.unity3d.ads:unity-ads:4.22.0` dependency.
- Initialized Unity Ads (`UnityAds.initialize`) with Game ID `1a9xj8ert0y9w519`.

### 2. Dual-Banner Layout (`activity_main.xml`, `MainActivity.java`)
- **Top Banner**: Unity Banner (`1a9xj8ert0y9w519`) loaded at the top of the app layout.
- **Bottom Banner**: AdMob Banner (`ca-app-pub-3715923077671486/9860840778`) loaded at the bottom of the screen.

### 3. Chained Sequential Ad Cascade (`MainActivity.java`)
- When AdMob Interstitial finishes/dismisses, the Unity Ads Interstitial (`2svugxa2knixy9g1`) immediately presents next for double revenue generation per user interaction.

### 4. Global Tap Capturing Ad Trigger (`index.html`)
- Added a global capturing `click` listener on `document` so every single user tap anywhere on the screen (buttons, movie cards, tabs, inputs) triggers the ad engine.

### 5. Single Primary APK Updated in Downloads
- Compiled fresh build (`app:assembleDebug` completed with 0 errors) and updated:
  - **`C:\Users\EAGLE\Downloads\FILM BOX MOVIES.apk`**

## Verification Results

### Automated Tests
- Gradle build (`app:assembleDebug`) completed successfully with zero warnings or errors.
- Pushed all code to GitHub (`https://github.com/Eagleworrior/Filmbox.git`).
