# Changelog

All notable changes to **Sajilo Khata** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.1.0] - 2026-10-16

*(app last edited and updated 2026-10-16; published to GitHub on 2026-12-07)*

First release after `v1.0.0`. Supersedes the never-published `1.0.1+1 … 1.0.1+4`
builds, so every change below has landed on GitHub since the `v1.0.0` tag
(54 commits, PRs #7 – #30).

### Added

- **Complete Clean Architecture migration** – layered `domain` / `data` /
  `presentation` structure with BLoC state management, repository interfaces
  and use-case layers for auth, transactions and goals.
- **Full feature set** – dashboard, Google + email/password authentication,
  savings goals (contributions, progress, goal-achieved state) and manual
  transaction tracking (add / edit / soft-delete).
- **On-demand cloud sync** – manual "Sync now" action on the Profile screen
  with visible sync status.
- **Privacy Policy & Terms of Service** – linked from the app
  (`sajilokhata.gambhirpoudel.com.np`) and added to the repository.
- **Bundled fonts** – Plus Jakarta Sans (UI) and JetBrains Mono (numeric/data
  display) shipped in the app, so typography works fully offline
  (runtime Google Fonts fetching disabled).
- **New launcher icons & splash screen** – adaptive Android icons with native
  colour blending (`#F4F6F2`), refreshed iOS icon set and updated
  `flutter_launcher_icons` configuration.
- **Additional banks & wallets** – Laxmi Sunrise and other Nepali bank/SMS
  formats added to the SMS parser.
- **Tests** – `test/sms_parser_test.dart` (date extraction & parsing rules)
  and `test/fonts_bundled_test.dart` (font assets resolve at runtime).
- **Project screenshots & refreshed README** – full documentation with
  permission, auth, dashboard, transaction, goal and profile captures.

### Changed

- **New design system** – modern "Verdant Sol" + iOS Cupertino-inspired theme
  applied to every screen (login, signup, splash, dashboard, transactions,
  goals, profile, SMS settings), including light/dark Android system bars.
- **SMS pipeline replaced** – migrated from the discontinued `telephony`
  package to `android_sms_reader`; the `SEND_SMS` permission was removed, the
  app is now read-only on SMS.
- **Dependency upgrades** – Flutter 3.44 → 3.47 (Dart 3.13), `share_plus` 13,
  latest Kotlin/Gradle tooling; Codemagic configuration removed in favour of
  the GitHub Actions APK workflow.
- **Repository hygiene** – Gradle build caches and lock files removed and
  git-ignored; assets consolidated under `assets/` (`logo.svg`, app logo).

### Fixed

- **Offline / signed-out data loss** – Firestore streams now surface errors
  instead of emitting an empty list, so the UI falls back to the local Hive
  cache after sign-out or a permission-denied error instead of wiping
  transactions and goals.
- **Auth reliability** – session bootstrap, guest-mode handling and
  Firebase-init-safe SMS imports (no crash when Firebase fails to initialise).
- **SMS date parsing** – ISO `YYYY-MM-DD` dates are matched first, DD/MM/YY
  (Laxmi Sunrise) and US-style `MM/DD/YYYY` (eSewa) formats are normalised
  correctly, and invalid dates (month > 12, year < 2020) are rejected.
- **Dashboard polish** – month indicator and transaction popup centreing
  fixed; goal contribution edits now keep/adjust the contribution date
  correctly in both Hive and Firestore.
- **Profile build issue** and Hive `local_storage` open failure fixed.

---

## [1.0.0] - 2026-04-19

Initial public release.

### Added

- **SMS auto-tracking** – reads and parses SMS from major Nepali banks and
  digital wallets (NIMB, NIC, ADB, Nabil, …) with amount, direction, bank and
  timestamp extraction.
- **Manual transactions** – add, edit and delete income/expense entries with
  keyword-based auto-categorisation.
- **Savings goals** – targets, progress tracking and deadline alerts.
- **Dashboard** – monthly income/expense summary with `fl_chart` charts.
- **Auth & sync** – Google Sign-In and email/password login, Firebase
  Firestore cloud sync, offline-first Hive cache.
- **Extras** – Bikram Sambat + Gregorian dates, push notifications,
  CSV export.

[1.1.0]: https://github.com/ZaddyAI/Sajilo-Khata/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ZaddyAI/Sajilo-Khata/releases/tag/v1.0.0
