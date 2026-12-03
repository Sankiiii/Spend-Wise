# SpendWise — Project Blueprint

> **Living Document:** This blueprint stays flexible. Any new idea can be added to the Backlog anytime.

---

## 1. Tech Stack

- **Platform:** Android-first (Flutter 3.50+ · `material_ui`)
- **State Management:** Riverpod 3 (`flutter_riverpod`)
- **Database:** Cloud Firestore (with built-in offline cache)
- **Auth:** Firebase Anonymous Auth in Sprint 1 *(upgrade to Google Sign-In later without data loss)*
- **Auto-Capture (Sprint 2):** Android Kotlin `NotificationListenerService`

---

## 2. App Screens (4 Tabs)

| Tab | Name | What It Does | When |
| :--- | :--- | :--- | :--- |
| 1 | **Home** | Spent / Credited / Balance card, `Today · Week · Month` filters, transaction list & detail sheet | Sprint 1 |
| 2 | **Review** | Uncategorized auto-captured spends + 1-tap category & Merchant Memory | Sprint 2 |
| 3 | **Salary & Goals** | Salary cycle, fixed splits (Home/Rent), Safe-to-Spend-Today & daily saving goals | Sprint 3 |
| 4 | **Stats** | Daily/Weekly/Monthly charts, category breakdown, largest spends & location insights | Sprint 4 |

---

## 3. Core Design & Quality Rules

- **Responsive (Portrait + Landscape):**
  - Portrait (`< 600dp`): Bottom `NavigationBar` + single-column layout.
  - Landscape (`>= 600dp`): Left `NavigationRail` + 2-pane Dashboard (summary left, list right).
- **Dark & Light Theme:**
  - Follows phone system mode by default + built-in in-app toggle (`System` / `Light` / `Dark`).
- **Device-Adaptive Performance (Blinkit / Zepto style):**
  - **Good phones:** Smooth animations & subtle visual polish.
  - **Low-RAM phones:** Auto-detect low RAM (`ActivityManager.isLowRamDevice`) and switch to **Lite Mode** (flat surfaces, no heavy blur/shadows, minimal animations) + `const` widgets & `RepaintBoundary`.
- **Small App Size & Security:**
  - Lean packages, R8 code/resource shrinking, `--split-per-abi` / AAB builds, and `--analyze-size`.
  - Dart `--obfuscate --split-debug-info`, R8 ProGuard, `allowBackup="false"`, owner-only `firestore.rules`, and Firebase App Check (Play Integrity).
- **Indian Currency Formatting (`en_IN`):**
  - Shared `core/utils/currency_formatter.dart` using `intl` so amounts always format cleanly as `₹25,000` / `₹1,25,000`.

---

## 4. Firestore Database Structure

All data is private to the signed-in user under `users/{uid}`:

```text
users/{uid}/
├── transactions/{txnId}
│   └── id, amount, type (debit/credit), title, receiverName, receiverDetails,
│       category, dateTime, source (manual/autoNotification), needsReview,
│       dedupeKey, latitude, longitude, locationLabel, note, createdAt, updatedAt
│
├── merchant_rules/{ruleId}
│   └── id, matchKey, displayName, category, createdAt
│
├── config/salary
│   └── monthlyAmount, creditDay, fixedAllocations[], updatedAt
│
└── recurring_goals/{goalId}
    └── id, name, targetAmount, cycleDays, nextDueDate, dailySaveAmount
```

- **Categories:** `food`, `transport`, `shopping`, `entertainment`, `bills`, `homeTransfer`, `recharge`, `salary`, `other`
- **Security Rule:** Only `request.auth.uid == uid` can read/write their own data.
- **Offline Cache:** Enabled so the app works with no internet and syncs automatically when online.

---

## 5. Folder Structure

```text
lib/
├── main.dart
├── firebase_options.dart
├── core/
│   ├── constants/        # Spacing & layout constants
│   ├── firebase/         # Firebase Auth & Firestore providers
│   ├── theme/            # Light & Dark themes + themeModeProvider
│   ├── utils/            # Indian currency formatter (en_IN ₹) & helpers
│   └── widgets/          # AppShell, AppStateView, SummaryCard, TransactionTile
└── features/
    ├── auth/             # Silent Anonymous Auth (+ future Google Sign-In)
    ├── transactions/     # domain (model) · data (Firestore repo) · presentation (UI)
    ├── review/           # Sprint 2: Quick Review & Merchant Memory
    ├── budget/           # Sprint 3: Salary Cycle & Daily Goals
    ├── stats/            # Sprint 4: Charts & Insights
    └── auto_capture/     # Sprint 2: Android NotificationListenerService bridge
```

---

## 6. Sprint 1 Roadmap (Self-Paced Milestones)

- **Day 1 — Blueprint:** Lock screens, Firestore structure, quality rules, and folder structure.
- **Day 2 — Firebase & Model:** Connect Firebase, enable Anonymous Auth + offline cache, build `TransactionModel`.
- **Day 3 — Data & State:** Build Firestore repository, deploy `firestore.rules`, wire Riverpod providers & unit tests.
- **Day 4 — UI Shell & Dashboard:** Build 4-tab responsive shell (portrait + landscape), theme switcher, device performance tier, and live Dashboard.
- **Day 5 — CRUD, Hardening & Checkpoint:** Add/Edit/Delete with Undo, test offline sync + rotation + R8 obfuscated APK size, verify `dart analyze` & `flutter test`, write `PROGRESS.md`.

---

## 7. Ideas Backlog

- [ ] Responsive Portrait & Landscape UI *(Sprint 1 — Day 4–5)*
- [ ] System + In-App Light/Dark Theme Toggle *(Sprint 1 — Day 4)*
- [ ] Device-Adaptive Lite Mode for Low-RAM Phones *(Sprint 1 — Day 4–5)*
- [ ] Small APK + Dart Obfuscation & R8 Hardening *(Sprint 1 — Day 5)*
- [ ] Firebase App Check (Play Integrity) *(Sprint 2 / Pre-Release)*
- [ ] Link Anonymous Account to Google Sign-In *(Sprint 2 / 3)*
- [ ] Quick Search & CSV Export *(Sprint 2 / 3)*
- [ ] Optional Biometric / PIN App Lock *(Sprint 3 / 4)*
