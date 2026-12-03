# CollabX & Finora — Android Apps

Lightweight Android apps (WebView wrappers) for my two web projects, so they can be installed and opened like native apps on any Android phone.

| App | Opens | Download |
|---|---|---|
| CollabX | https://khantameem29.github.io/collabxx/ | [`apk/CollabX.apk`](apk/CollabX.apk) |
| Finora | https://khantameem29.github.io/finora/ | [`apk/Finora.apk`](apk/Finora.apk) |

## Features

- Full-screen app experience; the status and navigation bars follow the app's day/night theme
- Hardware back button navigates inside the app
- File uploads supported (for CollabX file sharing)
- **Works offline** after the first start: the whole app, including its backend, runs on the phone
- Data is saved on the phone and survives restarts
- Minimum Android 7.0 (API 24)

## Install

Download the APK on an Android phone, open it, and allow "Install unknown apps" when prompted. The first start needs internet to download the app (about 1 MB); after that it works offline.

> **Updating from version 2.0?** Just install the new APK over it. **Updating from version 1.0?** Version 2.0 and later are signed with a new key, so Android will not install it over the old app. Uninstall the old app first, then install the new APK.

## Build from source

Plain Java + Android SDK command-line tools, no Gradle:

```bash
KS=release.keystore KS_PASS=yourpass KS_ALIAS=youralias ./build.sh
```

---
Tameem Khan · [Portfolio](https://khantameem29.github.io) · ktameem2004@gmail.com
