# Morphe Reddit Phone Link Patches

[Български (Bulgarian)](docs/README.bg.md)

Custom [Morphe](https://morphe.software) patch bundle (`.mpp`) for Reddit (`com.reddit.frontpage`) that fixes Android notification flags so Microsoft Link to Windows forwards Reddit alerts to Windows 11 Phone Link.

Works alongside official Morphe Patches (such as `2.5.0+`) in Morphe Manager Expert Mode, and pairs directly with [win11-phonelink-open-in-browser](https://github.com/ilko-nikolov/win11-phonelink-open-in-browser) to open Reddit notification clicks in your default Windows browser.

> [!NOTE]
> AI-written codebase: this project (reverse engineering, Kotlin patch code, GitHub Actions workflows, and documentation) was written by AI, built and refined with Gemini 4 Neon (Extra High), under human direction and verified on a live Android and Windows 11 setup.

## Why Reddit notifications fail in Phone Link

Two separate behaviors block Reddit notifications from showing up as Windows 11 toast banners:

1. `FLAG_GROUP_SUMMARY` on every single notification:
   Reddit's Android push composer calls `setGroup(commentId)` and unconditionally sets `setGroupSummary(true)` even for a lone notification with no child items (`originalFlags=AUTO_CANCEL|GROUP_SUMMARY`). Android's Link to Windows `NotificationListenerService` ignores `GROUP_SUMMARY` notifications so grouped alerts are not duplicated on PC, which drops individual Reddit alerts on the phone before anything is sent to Windows.
2. Channel importance below Windows Phone Link's toast threshold:
   Reddit creates its default `notifications` channel with `IMPORTANCE_DEFAULT` (`3`). Windows Phone Link (`PhoneExperienceHost.dll`) requires `importance >= 4` (`IMPORTANCE_HIGH`) to show a Windows toast banner; notifications with `importance <= 3` only appear inside the Phone Link app feed and badge counter (`reason: "NotImportant"`).

## Included patches

1. `Fix Phone Link notifications` (enabled by default)
   - Forces `false` (`0`) into `android.app.Notification$Builder.setGroupSummary(boolean)` inside `NotificationCompatBuilder.build()`.
   - Removes `FLAG_GROUP_SUMMARY` so Link to Windows forwards individual Reddit notifications immediately.

2. `High-importance notifications channel` (enabled by default)
   - Changes the importance passed to `android.app.NotificationChannel.<init>` for the `"notifications"` channel from `3` (`IMPORTANCE_DEFAULT`) to `4` (`IMPORTANCE_HIGH`).
   - Takes effect on fresh installs. On existing installs, Android preserves your saved channel importance: enable "Banner" (or "Pop on screen" / High importance) under Android Settings -> Apps -> Reddit -> Notifications -> Notifications.

## Version compatibility

This bundle declares `AppTarget(version = null)` (any version of `com.reddit.frontpage`) and does not hardcode obfuscated class, method, or field names. Both fingerprints match stable Android framework APIs:

- `Landroid/app/Notification$Builder;->setGroupSummary(Z)Landroid/app/Notification$Builder;`
- `string("notifications")` followed by `Landroid/app/NotificationChannel;-><init>(Ljava/lang/String;Ljava/lang/CharSequence;I)V`

Because of this, new Reddit releases continue to patch without updating the bundle unless Reddit removes `NotificationCompatBuilder` or changes its channel setup.

## Installation in Morphe Manager

### Option 1: Remote GitHub patch source (recommended)

1. Open Morphe Manager on Android and enable Expert Mode in Settings (required to combine multiple patch sources).
2. Add this repository as a patch source:
   - Open `https://morphe.software/add-source?github=ilko-nikolov/morphe-reddit-phonelink-patches` on your phone, or
   - Manually add `https://github.com/ilko-nikolov/morphe-reddit-phonelink-patches` in Morphe Manager -> Patch sources.
3. Patch `com.reddit.frontpage` using your stock Reddit APK/APKM with your usual official Morphe Patches selections plus `Fix Phone Link notifications` from this source.
4. Install/update the patched APK (Morphe Manager signs with your existing keystore, preserving your Reddit login).

### Option 2: Local `.mpp` file

1. Download `patches-1.0.0.mpp` from [GitHub Releases](https://github.com/ilko-nikolov/morphe-reddit-phonelink-patches/releases).
2. In Morphe Manager (Expert Mode) -> Patch sources -> Add local file -> select the downloaded `.mpp`.
3. Combine it with official Morphe Patches when patching Reddit.

### Note for existing Reddit installs

Android locks a notification channel's importance the first time it is created. If Reddit was already installed before applying this patch, make sure the `Notifications` category in Android App Info -> Notifications -> `Notifications` has "Banner" / "Pop on screen" turned on (so `mImportance` is `4`).

## Building locally

Requires JDK 17 or JDK 21 (no Android SDK is needed because there is no Android extension module):

```powershell
.\gradlew.bat :patches:buildAndroid --no-daemon
```

On Linux/macOS:

```bash
./gradlew :patches:buildAndroid --no-daemon
```

The compiled bundle is written to `patches/build/libs/patches-1.0.0.mpp` (`Patcher-Version: 2.8.2`, compatible with Morphe Manager `2.10.2+` and `morphe-desktop`).

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
