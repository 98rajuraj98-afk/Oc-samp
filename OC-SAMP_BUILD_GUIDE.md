# OC-SAMP — phone-only build guide

This is the first OCRP-branded source fork of the supplied SA-MP Mobile repository.

## What has been changed in this first pass

- Android application label and launcher title changed to **OC-SAMP**.
- Android application ID changed to `net.oldcityroleplay.ocsamp` so it can be installed alongside the original launcher.
- A GitHub Actions workflow was added at `.github/workflows/android-debug.yml`.
- Original Java/C++ package names and native JNI names were deliberately preserved to avoid breaking the existing engine.
- Original upstream `LICENSE` and `NOTICE` are retained. This project is GPL-3.0; distribute the corresponding source when distributing a modified binary.

## Build an APK using only your Android phone

1. Extract this ZIP on your phone.
2. Create a **new GitHub repository** for the fork. Because this source has a GPL-3.0 licence, keep the licence and NOTICE files.
3. Upload the extracted project contents to the repository root (not the enclosing folder).
4. Open the repository in Chrome. Switch on **Desktop site** if the Actions tab is hidden.
5. Open **Actions** → **OC-SAMP Android build (compile test)** → **Run workflow**.
6. Wait for the workflow to finish. Open the successful run and download the artifact named `OC-SAMP-compile-test-APK`.
7. Extract the downloaded artifact ZIP; it contains `samp.apk`. Install it on your Android phone.

## Critical: compile-test APK versus playable APK

The workflow deliberately uses `-PskipGtasaCheck=true`. It checks whether the Android/Java/C++ project can compile, but it does **not** add Rockstar GTA:SA runtime files. The repository does not include `libGTASA.so` or the proprietary game data. Therefore this compile-test APK is **not a playable client** and may not launch into the game.

A playable build requires the compatible GTA:SA Android **2.10** runtime extracted from the user's own legally obtained game installation, plus the game data and PC SA-MP 0.3.7 resource files described in the upstream README. Do not upload or redistribute copyrighted game files publicly. The project's upstream README states that Google Play GTA:SA 2.11+ has an incompatible low-level memory layout for this source.

## What is not implemented yet

- OCRP-specific asset manifest/download/install integration.
- OCRP admin upload panel and secure server-side authentication.
- OCRP-specific first-run game-data verification flow.
- Automatic addition of the OCRP server to the server list.
- Full OCRP visual redesign beyond the app name.

The source still includes its existing mod-management capabilities, but that does not by itself prove that all requested DFF/TXD/COL replacement types work on every Android/game version. These need device testing before being advertised as supported.

## Important licensing/security notes

- The retained upstream GPL-3.0 licence requires compliance when distributing modified binaries, including providing the corresponding source under GPL-3.0.
- Never put the OCRP admin master password or private storage credentials inside the APK or this repository. Use a backend password hash and short-lived sessions.
- Do not distribute Rockstar game files or other proprietary assets unless you have the rights to do so.
