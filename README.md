# SpendWise

An Android-first personal expense tracker built with **Flutter**, **Riverpod**, and **Firebase**—designed to be fast on every device, lightweight, offline-ready, and easy to use.

---

## Features

- **Manual & Auto Expense Tracking:** Log debits and credits fast (Android UPI/bank auto-capture coming in Sprint 2).
- **Offline-First Cloud Sync:** Powered by Cloud Firestore with built-in offline cache.
- **Responsive UI:** Works cleanly in both Portrait and Landscape modes.
- **Light & Dark Themes:** Follows system theme with a built-in in-app switcher.
- **Device-Adaptive Performance:** Smooth polish on high-end devices and lightweight rendering on low-RAM phones.
- **Privacy & Security:** Owner-only Firestore rules, obfuscated release builds, and minimal APK size.

---

## Tech Stack

- **Flutter 3.50+** (`material_ui`)
- **Riverpod 3** (`flutter_riverpod`)
- **Firebase** (`firebase_core`, `firebase_auth`, `cloud_firestore`)
- **Linting:** `very_good_analysis`

---

## Getting Started

```bash
flutter pub get
flutter run
```

### Quality Checks

```bash
dart analyze
flutter test
```

---

## Documentation

- Architecture, database structure, and sprint milestones: [BLUEPRINT.md](BLUEPRINT.md)
