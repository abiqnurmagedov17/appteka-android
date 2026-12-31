## <img src="app/src/main/ic_launcher-web.png" alt="" width="48" height="48" align="absmiddle"> Appteka

A manga-styled fork of the Android client for [Appteka](https://appteka.store), an open marketplace for Android apps from indie developers and the community. The interface is adapted from the Manga personality of [Komi Store](https://github.com/komi-store/komi-store), with paper-and-ink panels, stamps, and screentone patterns. This fork is maintained by **Abiqnurmagedov17**; the app itself is simply called **Appteka**.

<p>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPLv3" height="20"></a>
</p>

<table><tr><td align="center"><img src="art/manga-home-crimson.jpg" alt="Appteka manga home screen, Crimson accent" width="280"><br><em>Crimson accent</em></td><td align="center"><img src="art/manga-home-green.jpg" alt="Appteka manga home screen, Appteka green accent" width="280"><br><em>Appteka green accent</em></td></tr></table>

### Download

Fork releases are published on this repository's [Releases](https://github.com/abiqnurmagedov17/appteka-android/releases) page, versioned as `24.0-manga.x`. The fork uses the package name `com.abiqdev.appteka.manga`, so it can be installed alongside the original Appteka app. Requires Android 6.0+ (API 23).

The original Appteka app is available on [appteka.store](https://appteka.store), [IzzyOnDroid](https://apt.izzysoft.de/packages/com.tomclaw.appsend), and the [upstream GitHub Releases](https://github.com/solkin/appteka-android/releases).

### Features

- Browse, search, and install Android apps from the Appteka catalog.
- Upload and publish your own APKs directly from the device.
- Extract and back up APKs from installed apps, including system apps.
- Rate apps, write reviews, follow publishers, and discuss apps in real-time chat.
- Manage favorites, downloads, and installed apps.
- Manga interface adapted from Komi Store: paper panels, ink borders, stamps, and screentone patterns.
- Look & Feel settings with three papers — Day, Night, and Nord — and five accents: Crimson, Cobalt, Sun, Frost, and Mono.

### Security & Legal

Uploaded APKs go through automated signature and static security checks along with content moderation. Appteka is an open user-generated platform, so automated checks cannot guarantee every file is safe. Review the publisher, ratings, and feedback before installing.

[Terms of Service](https://appteka.store/legal) · [DMCA](https://appteka.store/dmca) · [Contacts & Donations](https://appteka.store/contacts)

### Building

Requires JDK 17 and Android SDK 37.

```bash
./gradlew assembleDebug
```

For a signed release build, provide `storeFile` (relative to the repo root), `storePassword`, `keyAlias`, and `keyPassword` via `gradle.properties` or `-P` flags:

```bash
./gradlew assembleRelease
```

Fork releases are signed with this fork's own keystore, so they install over earlier fork builds but not over the original Appteka app. Built APKs are placed in `app/build/outputs/apk/<buildType>/appteka-<versionName>-<versionCode>.apk`.

### Codebase

- **Stack:** Kotlin, AndroidX, Material 3, Dagger 2 (KSP), RxJava 3, Retrofit 3, OkHttp 5, [Simple Image Loader](https://github.com/solkin/simple-image-loader).
- **Modules:** `:app` (main application) and `:krop` (image cropper).
- **Layout:** screens live under `app/src/main/java/com/tomclaw/appsend/screen/` with an MVP split (Activity/Fragment, Presenter, View, Interactor, Converter). Shared layers live alongside in `core/`, `di/`, `download/`, `install/`, `upload/`, and `util/`.

### Contributing

Report bugs in this fork's manga interface in this repository's [Issues](https://github.com/abiqnurmagedov17/appteka-android/issues). Bugs in the original Appteka app or the Appteka service belong in the [upstream Issues](https://github.com/solkin/appteka-android/issues). Translations live in `app/src/main/res/values-*/strings.xml`.

### Credits & License

This fork is maintained by **Abiqnurmagedov17** and is licensed under [GNU GPL v3.0 or later](LICENSE.txt).

- **Appteka** — original application by Igor Solkin / TomClaw Software
  (https://github.com/solkin/appteka-android), licensed under GPL-3.0.
  This fork remains under GPL-3.0; see `LICENSE.txt`.
- **Komi Store** — the manga visual language (paper/ink palette, panel,
  stamp and screentone patterns) is adapted from the Manga personality of
  Komi Store (https://github.com/komi-store/komi-store), licensed under
  Apache-2.0. Design tokens and component patterns were adapted to Android
  Views; the UI design is credited to Komi Store and is not claimed as
  original work of this fork.
  Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- **Anton font** — Copyright 2020 The Anton Project Authors, SIL Open
  Font License 1.1.
