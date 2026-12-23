<p align="center">
  <img src="https://github.com/onknight/Onknight_TVAndroidLauncher-/blob/main/Gemini_Generated_Image_3ysiyi3ysiyi3ysi.jpg?raw=true" alt="Onknight Launcher Logo" width="250">
</p>

# Onknight Launcher
AI Artist, Hobbyist Coder & Disability Advocate 🎨💻 | Offline-first apps, home servers & digital art 🏠 | ☕ buymeacoffee.com/onknightstudios

A lightweight custom home screen for Android TV, built for a Sony Bravia but written to run on any Android TV, and now running on a Chromecast with Google TV 4K too. Weather with icons, system stats, clock, a favourites row, an all-apps grid and voice, over your own wallpaper.

## Features
- **Your wallpaper:** use the built-in artwork or pick your own with the built-in folder browser (internal storage, USB drives, SD cards).
- **Weather:** location detected automatically (or set your city), Celsius or Fahrenheit by country, 5-day forecast with drawn icons.
- **Your own favourites:** on first run you tick the apps you want, and they become Row 1. Change them any time from Menu > Choose my favourites (up to 9).
- **Voice:** the Voice tile in Row 1 (also in the Menu) listens for an app name. Say "open Play Store", "YouTube" or "Amazon Prime" and that app opens. "Settings" and "All apps" work too. Nicknames can be added in `VOICE_NICKNAMES` at the top of the voice section in MainActivity.java.
- **One Menu button:** All apps, Voice, Settings, TV settings, and Add/Remove an app row.
- **Up to 3 app rows:** Row 1 holds your favourites and the Menu button. Extra rows sit beneath it and fill with the apps you use most.
- **Smart ordering:** favourites sort by how often you launch them, re-sorted only when you come back to the launcher. Can be turned off or reset.
- **Tile size:** Auto-fit, Compact, Standard or Large. Tiles also scale with the number of rows and your screen width.
- **Remembers where you were:** focus is restored to your last selected item.

## Download
Grab the latest APK from the [Releases](../../releases) page and sideload it onto your Android TV.

## Setting it as your default home screen
Android does not let an app make itself the default launcher. If the Home button keeps opening the stock screen, use a tool such as TVBoxTools to set this launcher as the default and disable the others.

## Voice setup
The first time you use the Voice tile, the TV asks for microphone permission; choose Allow. If it keeps saying "Didn't catch that", grant the permission over ADB:
```
adb shell pm grant studio.onknight.launcher android.permission.RECORD_AUDIO
```
Voice uses the TV's own speech service (Google's on Google TV), so it needs an internet connection.

## Chromecast with Google TV 4K (Google TV 14)
Tested on the 4K Chromecast, build UTTC.250917.004. On this stick the usual "set default home" tools report success but Google's home stays in charge, so the stock home has to be disabled over ADB:
1. Turn on Developer options, then Wireless debugging (on Wi-Fi; the toggle turns itself off on Ethernet). Pair once with `adb pair <ip:pairport>` and the code, then `adb connect <ip:port>`. Needs a recent adb (1.0.41 or newer).
2. Check no saved Wi-Fi network belongs to the setup wizard: `adb shell "dumpsys wifi | grep -o 'cname=[^ ]*'"` should list only `android.uid.system:1000`.
3. Install the launcher: `adb install -r OnknightLauncherv1.3.apk`, then `adb shell cmd package set-home-activity studio.onknight.launcher/.MainActivity`.
4. Disable the setup wizard **first**, then Google's home. In the other order the wizard takes over and the remote stops responding:
```
adb shell pm disable-user --user 0 com.google.android.tungsten.setupwraith
adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
```
5. Wait a couple of minutes before rebooting, so the change is saved.

What you give up: casting from a phone stops working after a reboot, and the remote's YouTube button does nothing. The remote's own mic button hands off to Google Assistant, which doesn't hear you with Google's home off; use the launcher's Voice tile instead. To undo, `adb shell pm enable` the same two packages.

The rest of the debloat used the keep-cast list from [cleanyourtv](https://github.com/Gathin23/cleanyourtv/tree/main/examples/google-chromecast-gtv-4k).

## Choosing a wallpaper
Menu > Settings > Wallpaper: choose my own. The first time, allow the storage permission. Pick internal storage or a USB drive, browse to a picture (jpg, png, webp, bmp) and select it. Back goes up one folder. The image is scaled down and saved inside the launcher, so the original can be removed afterwards.

## Location and units
On first run the launcher asks an IP lookup service (ipapi.co) for your rough city and country, then fetches weather from Open-Meteo. If it is wrong (a VPN, for example), open Settings and choose "Set my city". The clock follows the TV's own time zone.

## Version history
- **1.3** - Voice: a Voice tile in Row 1 and a Voice entry in the Menu listen for an app name and open it, with nicknames such as "Amazon Prime" for Prime Video. The remote's search and voice keys open it when Android passes them on. New "TV settings" entry in the Menu. Tested on a Chromecast with Google TV 4K.
- **1.2** - Choose your own favourite apps for Row 1 (first-run picker, plus Menu and Settings entries). The built-in preset list is now only a fallback until you choose.
- **1.0** - First full release. Extra rows now go beneath Row 1, and Row 1 holds only your favourites plus Menu. Tile size setting (Auto-fit, Compact, Standard, Large) and automatic scaling by row count and screen width.
- **0.7** - One Menu button replaces All apps and Settings; Add/Remove an app row from the Menu.
- **0.6** - 1 to 3 favourite rows and usage-based ordering.
- **0.5.1** - Focus memory and Home button handling.
- **0.5** - Custom app icon and Android TV banner.
- **0.4** - Weather icons and built-in folder browser.
- **0.3** - Automatic location and units, manual city override.
- **0.2** - Wallpaper picker and first-run prompt.
- **0.1** - Original launcher.

## Editing
The preset favourites list at the top of MainActivity.java is only used until you choose your own on the TV. Build with Android Studio (Build > Build APK).
