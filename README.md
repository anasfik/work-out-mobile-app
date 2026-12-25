# Work Out
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/anasfik/work-out-mobile-app)

> **Legacy learning project (2022).** This is an incomplete Flutter fitness-app example, not a production-ready or currently supported release. Use only a separate development project and synthetic test accounts. Do not put real user data or passwords into this app while its security and dependencies remain unaudited.

<p align="center">
<img src="imgs/logo.png" alt="logo" width="150"/>

## Overview
It's a mobile application for both android and ios made for work out and fitness purpose with many features you can read about here, but it can be used under all subject you want, well architected code and organized !

</p>
<p align="center">
<img src="imgs/githubSrc/1.png" alt="app banner"  height="150"/>

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 1.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 2.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 3.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 4.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 5.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 6.png" alt="screenshots" />

</p>
<p align="center">
<img src="imgs/screenshots/screenshot 7.png" alt="screenshots" />

</p>




## Development Features 

- Firebase integration ( Login, Sign Up, Connecting with database, Exchange of data from database to users, Connecting with cloud storage....)
- Flutter project with Android, iOS and web platform files. Current builds and web feature parity are not verified; desktop Firebase configuration is not provided. 
- Developed with MVC (Model - View - Controller) Architecture, so it gives you more freedom and organization for folders, assets, files... 
- Well commented and organized
- Easy change to colors (from AppColors class) 
- All texts that has nothing with app data cn be modified from one file( AppTexts class ) 
- Divising app by components so it can be reusable
- In app local data with pre-processing it for user experience( so it's no need to load from server, because the idea here that there no need to globally load to data, you can manage it however you want by making a new Model for anything you need to move and linking it to the app ) 
- randomize the shown Image on genral screens (Login, SignUp, GetStarted, Homepage...)
</p>
<p align="center">
<img src="imgs/githubSrc/2.png" alt="app banner"  height="150"/>

</p>

## App features

- Clean UI design
- 60-30-10 color theory
- fade in show animations
- Native splash screen
- Covering most necessary pages for user ( Login, Sign Up, Email Verification, Forgetting Password( Reset Password ),  Firebase Auth account deletion (database/storage cleanup is incomplete), profile settings)
- The app will remember user sign in even the app is restarted, until you sign out

## Project status

The example is intentionally incomplete. Workout content, media, payment flows,
third-party sign-in and complete account-data deletion still need implementation.
The checked-in application targets an older Flutter/Dart and Firebase stack.
It has no checked-in automated test suite or CI build workflow. The following is
a reconstruction guide, not a claim that a current build has been tested.

## Development setup

### 1. Match the historical SDK

The source and `pubspec.lock` require Dart `>=2.17.5 <3.0.0`; the lockfile
also specifies Flutter `>=3.0.0`. Use the
[Flutter SDK archive](https://docs.flutter.dev/install/archive) to choose a
historical Flutter release with a matching bundled Dart SDK. This is not
a verified SDK pin. Current Dart 3 releases fall outside this constraint
and require a migration. Do not simply widen the SDK range or upgrade all
dependencies to make resolution errors disappear.

```sh
git clone https://github.com/anasfik/work-out-mobile-app.git
cd work-out-mobile-app
flutter --version
flutter doctor -v
flutter pub get
```

Android uses the older Gradle 7.4 wrapper, Android Gradle Plugin 7.1.2,
Kotlin 1.6.10 and legacy Flutter Gradle integration. Use a compatible Android
toolchain/JDK; see the [Android Gradle Plugin release notes](https://developer.android.com/build/releases/past-releases/agp-7-1-0-release-notes).
The historical release build uses debug signing; it is not suitable for store
publication. iOS requires macOS/Xcode and compatible CocoaPods tooling;
current iOS tooling and deployment targets have not been verified.

### 2. Configure your own Firebase project before running

Do not use the Firebase configuration inherited from this repository or test
against another person's backend. Create a separate Firebase development project
under your control. Register the app for the platform you are testing.
The historical application IDs are `com.workout.work_out` (Android)
and `com.workout.workOut` (iOS); if you change them, register the new IDs.

Follow the [Firebase setup for Flutter](https://firebase.google.com/docs/flutter/setup).
Install the Firebase CLI and a FlutterFire CLI version compatible with your
toolchain. The current CLI may require a newer Dart SDK, so you may need separate
toolchains for configuration generation and the legacy app.

```sh
firebase login
# Run FlutterFire with a version compatible with its Dart SDK.
dart pub global activate flutterfire_cli
# Replace YOUR_DEV_PROJECT_ID with the project ID you own.
flutterfire configure --project=YOUR_DEV_PROJECT_ID
```

Select only the platforms that you actually intend to test. Confirm that
`lib/firebase_options.dart` was generated for your development project;
`MainMethods.init()` imports its `DefaultFirebaseOptions.currentPlatform`.
Replace the Android `android/app/google-services.json` and any applicable Apple
Firebase configuration with the generated/downloaded configuration belonging
to that same project. Follow the official platform setup if additional native
integration is needed; do not mix native and Dart configs from different projects.

No real configuration values or credentials are supplied here. Firebase
client identifiers are normally not secrets, but they are project-specific.
Never commit service-account private keys or administrative credentials.
See [Firebase project configuration](https://firebase.google.com/docs/projects/learn-more)
and [Firebase key guidance](https://firebase.google.com/docs/projects/api-keys).

Enable Email/Password authentication in your project, create Cloud Firestore,
and configure Cloud Storage if testing profile images. Check both service
availability and billing in your project rather than assuming a free quota.

The app expects per-user profile documents under `aboutUsers/{uid}` and
profile images under `usersProfileImgs/{uid}`. Use deny-by-default
[Firebase Security Rules](https://firebase.google.com/docs/rules/) and grant only
the permissions required by authenticated owners of the corresponding records.
Do not trust a client-writable verification flag for authorization; use
Firebase Auth's verified identity in server-side rules. The repository does not
ship validated security rules. Before any production reuse, review account and
credential handling, prohibit password storage outside Firebase Auth, validate
access to profile data, and add security-rule tests.

### 3. Attempt a development run

After reviewing all generated configuration and confirming that you are pointing
at your own isolated test project:

```sh
flutter analyze
flutter devices
flutter run -d YOUR_DEVICE_ID
```

Replace `YOUR_DEVICE_ID` with the appropriate identifier shown by
`flutter devices`. Android is a sensible first target. These are verification
steps; no successful current compile, emulator run, or Firebase connection is
asserted. A modern SDK/dependency migration, native build updates, test coverage,
security review and release signing are required before production use.

## Firebase email verification troubleshooting

If email verification does not arrive (see [issue #2](https://github.com/anasfik/work-out-mobile-app/issues/2)):

- Confirm the app targets your own project, Email/Password sign-in is enabled,
  the address is correct and the message has not been filtered as spam.
- The legacy controller sends a verification message on initialization and has
  a separate resend action. Avoid repeatedly entering that screen or requesting
  messages in quick succession.
- `firebase_auth/too-many-requests` can indicate Firebase throttling or abuse
  prevention. Stop retries, review the Firebase console and
  [current Authentication limits](https://firebase.google.com/docs/auth/limits),
  and try later. The duration and quota are not universal and no automatic fix
  is guaranteed. Contact Firebase Support if the condition persists.
- Do not disable verification, relax security rules, or rotate identities to
  evade limits. For repeated development tests consider the
  [Authentication Emulator](https://firebase.google.com/docs/emulator-suite/connect_auth);
  it requires explicit local integration (not configured here). Emulate the
  other Firebase services used by the app or use an isolated demo project, so
  testing cannot affect live data.

## Issues and contribution

[Open an issue](https://github.com/anasfik/work-out-mobile-app/issues) with
the Flutter/Dart versions, platform, sanitized error message and reproducible
steps. Never include real passwords, tokens, user records or private keys in
an issue. Security-sensitive findings should be reported privately.

Forks and contributions are welcome for review, but there is no guarantee of
maintainer response or merge. No standalone software license is currently
included. Public visibility and the historical README's invitation to reuse
are not a substitute for an explicit license covering code and assets;
confirm reuse/redistribution rights and third-party asset terms before use.
See [GitHub's licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
