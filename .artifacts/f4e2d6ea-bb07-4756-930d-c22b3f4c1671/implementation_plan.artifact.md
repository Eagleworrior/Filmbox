# Implementation Plan - "More Apps" Tab & Showcase Gallery

Add a new **"More Apps"** tab (`apps`) to the floating navigation dock and top header in `index.html`. The tab presents a vibrant, high-conversion showcase gallery for all 7 official apps and games (Woodslide Puzzle, Shelf Sort, GapShot, MOVIE ONE APP, Mega Mart Sort, Film Box TV, and Film Box) with full descriptions and direct Google Drive download links, triggering full-screen AdMob/Unity ads on every download click.

## User Review Required

> [!IMPORTANT]
> - **New Navigation Dock Tab**: Added **🎮 More Apps** tab to the bottom floating dock in `index.html`.
> - **7 Official Featured Apps & Direct Download Links**:
>   1. **Woodslide Puzzle**: `https://drive.google.com/file/d/1hAD42WUxKGa-JFKp7xVw95GiL3m5oNDw/view?usp=sharing`
>   2. **Shelf Sort**: `https://drive.google.com/file/d/1nM02IkAQLLxzpiWlxg-qqOFhQrFsbIrq/view?usp=sharing`
>   3. **GapShot**: `https://drive.google.com/file/d/1WIEQK3BtNQLUCQESC6xGO7wMSLDy3vzf/view?usp=sharing`
>   4. **MOVIE ONE APP**: `https://drive.google.com/file/d/1xb7cPkyD5LM76vZ_bIiR8kssZOECgw50/view?usp=sharing`
>   5. **Mega Mart Sort**: `https://drive.google.com/file/d/1kGV2DVJi9TqSXQ6TaficLgYUXZGTUh1i/view?usp=sharing`
>   6. **Film Box TV**: `https://drive.google.com/file/d/15YuI39ccXY4lznuBBGoi5NS_hPfBcvPQ/view?usp=sharing`
>   7. **Film Box**: `https://drive.google.com/file/d/1eNO6ClWqPI0ePXBOdURvJ8j4WHaPb9TN/view?usp=sharing`
> - **Ad Monetization**: Every app download click automatically fires an AdMob/Unity full-screen ad trigger before initiating the APK download.

## Proposed Changes

### Web Application & Navigation (`index.html`)
- Add **🎮 More Apps** button to `.floating-dock`.
- Add `moreAppsView()` renderer displaying a responsive 2-column grid of all 7 apps with glowing borders, badges, descriptions, and download buttons.
- Attach `triggerInterstitialAd()` ad trigger to every app card download click.

### Build Pipeline & APK Deployment
- Run `gradle_build` (`app:assembleDebug`) and copy output APK to `C:\Users\EAGLE\Downloads\FILM BOX MOVIES.apk`.
- Commit and push changes to GitHub repository.

## Verification Plan

### Automated Tests
- Build project with Gradle (`app:assembleDebug`) to verify syntax, HTML rendering, and clean compilation.

### Manual Verification
- Deploy app to device/emulator:
  1. Open app and tap **🎮 More Apps** on bottom floating dock.
  2. Confirm all 7 apps display with rich descriptions and download buttons.
  3. Tap any download button, verify full-screen ad triggers, and Google Drive download link opens.
  4. Verify single primary APK is updated in `C:\Users\EAGLE\Downloads\FILM BOX MOVIES.apk`.
