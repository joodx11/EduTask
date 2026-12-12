# EduTask ✅

A cross-platform Flutter app for students to manage their academic tasks, backed by Firebase.

## Features

- Onboarding screens with Lottie animations
- Sign up and log in with email and password, or with **Google Sign-In** (Firebase Authentication)
- Add, view and manage study tasks, stored per user in **Cloud Firestore**
- Student home page with the task list
- Settings and a contact-us page
- Session state handled with GetX; local preferences with SharedPreferences

## Tech stack

- **Flutter** (Dart 3)
- **Firebase**: Authentication, Cloud Firestore
- **GetX** for state management and navigation
- Lottie, Fluttertoast, Intl

## Getting started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Create a Firebase project and enable **Email/Password** and **Google** sign-in, plus **Cloud Firestore**.
3. Connect the app to your Firebase project (the config files are not included in this repo):
   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```
   This creates `google-services.json` and the other platform config files.
4. Install packages and run:
   ```bash
   flutter pub get
   flutter run
   ```

## Project structure

```
lib/
├── controllers/   # Auth, task and user controllers (GetX)
├── models/        # Task and user models
├── screens/       # auth/, student/, contact_us
└── main.dart      # App entry and auth wrapper
```

## Context

Built as a university mobile development project (2025).
