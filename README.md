# TV ADB Remote

Controls an Android TV or Google TV over ADB, from an Android phone or an iPhone.

**Android: [download TV-ADB-Remote.apk](https://github.com/sameylock/tv-adb-remote/raw/main/TV-ADB-Remote.apk)** (version 1.2). The same APK runs on the phone and on the TV.

**iPhone: [download TV-ADB-Remote.ipa](https://github.com/sameylock/tv-adb-remote/raw/main/TV-ADB-Remote.ipa)** (version 1.0, iOS 17 or newer). It can't be opened directly on the phone; see [Install on iPhone](#install-on-iphone).

## Features

- Pairs over Wireless debugging with a 6-digit code and finds TVs on the same Wi-Fi
- Switches the TV's ADB to TCP port 5555
- Opens, closes, disables and enables apps, and closes all apps at once
- Disables Google's setup wizard with one tap (Apps tab), and enables it again. It first checks that the TV won't lose its Wi-Fi or its home screen
- Turns on Close All with one tap (Home button tab): installs it on the TV if needed and switches it on in Accessibility. Works on Android TV, Google TV and Fire TV, including ones whose settings don't show the switch
- Installs itself on the TV and turns on an accessibility service for the Home button: open an app you choose, and hold Home to close all apps
- Works as a remote: arrows, volume, playback, power and typing

## Setup

1. On the TV, go to Settings > System > About and select "Android TV OS build" 7 times.
2. In Settings > System > Developer options, turn on USB debugging and Wireless debugging.
3. Install the app on your phone (Android 6 or later, or iOS 17 or later).
4. On the TV, choose Wireless debugging > Pair device with pairing code, and enter the details in the app.
5. Choose Connect.

On a TV without Wireless debugging, connect to port 5555 and accept the prompt on the TV.

## Install on iPhone

The IPA isn't signed, so it needs your own Apple ID.

1. On a computer, install Sideloadly or AltStore.
2. Connect the iPhone, open the IPA in that tool, and sign in with your Apple ID.
3. On the iPhone, trust your Apple ID in Settings > General > VPN & Device Management. Turn on Developer Mode if it asks.
4. Open the app and allow it to find devices on your local network.

With a free Apple ID, the app has to be refreshed every 7 days.

## Good to know

- Port 5555 usually resets when the TV restarts.
- While port 5555 is open, other devices on the network can ask to connect. Only approve requests you started.
- If the setup wizard saved the TV's Wi-Fi, disabling it would delete that network. The app stops and tells you to forget the Wi-Fi and join it again first.
- Tested on Android 16 phone and TV emulators and the iPhone simulator, not yet on physical devices. The setup wizard button was tested with a stand-in wizard app.

## Build

The Android app's full source is in [TV-ADB-Remote-source.zip](TV-ADB-Remote-source.zip). Unzip it first. Building needs JDK 17 and the Android SDK (platform 34).

```
./gradlew assembleRelease
```

The release build is signed with the local debug key, so an APK built on another computer can't update one installed from here.

## Credits

Includes [libadb-android](https://github.com/MuntashirAkon/libadb-android) 3.1.1 by Muntashir Al-Islam, with two changes in `AdbConnection` and `AdbStream`. Its licenses are in `third_party/libadb-android` inside the source ZIP.

Includes [Close All](https://github.com/yinon-mitin/close-all) 1.1 by yinon-mitin, under the MIT licence (`third_party/close-all`).
