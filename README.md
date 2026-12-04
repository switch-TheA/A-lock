# A Lock

**Made by THE A**

A small, battery-friendly app locker for Android, written in pure Java with no third-party libraries. It asks for your fingerprint (or your screen lock PIN, pattern or password) before a locked app opens. It is tuned for Samsung One UI 7 / Android 15, but should work on other Android 9+ phones.

> Status: v1 Beta. It has been tested only by its author on his own phone. Expect rough edges and please report bugs as issues.

## Features
- Locks any app you choose with the phone's fingerprint, or the screen lock as fallback.
- Lock screen styles: soft blur, dark dim, pure black.
- Re-lock modes: when removed from Recent Apps, screen off only, immediately, after 30 seconds, 1 minute or 5 minutes. Each app can have its own mode (long-press an app in the list).
- Quick Settings tile with the protection state and the number of locked apps.
- Samsung Good Lock (RegiStar) and Modes & Routines actions: "Lock all now" and "Toggle protection".
- Long-press an app icon on the home screen to lock or unlock it quickly.
- Failed attempts log, and a 30 second cooldown after 5 failed attempts.
- Optional protection for Settings and the package installer (off by default), for the Play Store, and an optional Device Admin switch that stops the app being uninstalled by accident.
- Built-in diagnostics screen with a health check and a "test lock screen" button.
- Arabic and English interface.

## Install
1. Download `ALock-v1-Beta.apk` from the Releases page.
2. Open it on the phone and allow "install from this source" if asked.
3. Open A Lock and follow the setup card. Grant these in order:
   - Accessibility service (required)
   - Display over other apps
   - Usage access
   - Battery: set to "Unrestricted"
4. Pick the apps you want locked.

After updating the app, turn the accessibility service off and on again.

## Permissions and why
| Permission | Why |
|---|---|
| Accessibility service | Detects which app has just come to the front, so the lock screen can be shown. It also detects the Recents screen and long-presses on app icons. A Lock does not read or store what is on your screen, and it has no internet permission, so nothing can leave the device. |
| Usage access (`PACKAGE_USAGE_STATS`) | Detects that an app was closed, for the "when removed from Recent Apps" mode. |
| Display over other apps (`SYSTEM_ALERT_WINDOW`) | Helps the lock screen start in front of apps on Android 15. |
| Biometric (`USE_BIOMETRIC`) | Fingerprint and screen lock prompt. |
| Ignore battery optimizations | Keeps the accessibility service from being stopped by the system. |
| Notifications (`POST_NOTIFICATIONS`) | Notice when a new app is installed, so you can lock it. |
| Device Admin (optional) | Only if you switch on the anti-uninstall protection. |

**No internet permission.** The app has no network code and no analytics. Backups are turned off.

## Build
Open the folder in Android Studio, or run `gradle assembleRelease` with Gradle 8.9+ and JDK 17. You need Android SDK 35. Sign the APK with your own key.

## Support the developer
A Lock is a free hobby project. Donations are optional and give no perks. The app shows one polite card once, after you have unlocked apps a few times, and a "Support me" entry in its settings. It only copies an address to the clipboard. The app has no internet permission and never contacts anything.

**Always check that the network matches the address before sending. Sending on the wrong network loses the funds.**

| Coin | Network | Address |
|---|---|---|
| USDT | TRON (TRC20) | `TY1Uizud9khyoBdc7eoL6cSjj8CquSYtP7` |
| USDT | BNB Smart Chain (BEP20) and Arbitrum One | `0x0187444E0b4FC881F68f345C94937043A5448CB1` |

> Note: this build is meant for GitHub / sideloading only. Google Play has its own rules for accessibility apps, device admin and in-app donation prompts, so a Play release would need changes first.

## License
No license has been chosen yet. Until one is added, all rights are reserved by the author.
