# SmartParent Hub (KMP)

[![Kotlin](https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Compose Multiplatform](https://img.shields.io/badge/UI-Compose%20Multiplatform-4285F4?logo=jetpackcompose&logoColor=white)](https://www.jetbrains.com/lp/compose-multiplatform/)
[![Firebase](https://img.shields.io/badge/Backend-Firebase%20Firestore%20%26%20FCM-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-3DDC84?logo=android&logoColor=white)]()

**SmartParent Hub** is an age-adaptive, offline-first parental control and digital wellbeing platform built with **Kotlin Multiplatform (KMP)** and **Compose Multiplatform**. It connects Parent devices (Android/iOS) and Child devices (Android) in real time to manage screen time, enforce app restrictions, track safety locations, and encourage positive habits across three developmental stages (ages 3–6, 7–12, and 13–18).

---

## Key Features

### 1. Real-Time Device Control & Offline Enforcement
* **App Blocking & Screen Time Limits:** Lock specific apps, set daily usage quotas, and schedule Downtime (study/sleep hours) remotely from the parent dashboard.
* **Offline-First Enforcement:** Rules synced from Firestore are persisted locally via **Room KMP**; an Android `ForegroundService` reads directly from the local database to enforce blocks via system `Overlay` even when the child's device is offline.
* **Instant Remote Lock & Anti-Tamper:** Push immediate lock commands via **FCM** and protect app removal/permission changes using PIN verification and basic `DeviceAdmin`.

### 2. Age-Adaptive Experience
* **Ages 3–6 (Shared Device / Kid-Safe Mode):** No separate account required; visual habit cards, sticker rewards, and locked 1–2 allowed apps using Android `startLockTask()`.
* **Ages 7–12 (Guided Autonomy):** QR/6-digit PIN device pairing, task completion approval, token-economy rewards, and Co-Focus study timer.
* **Ages 13–18 (Transparency & Agreements):** Transparent monitoring with access logs, bilateral parent-teen agreements, and self-managed schedules.

### 3. Safety, Analytics & Engagement
* **Usage Analytics:** Collects app usage via `UsageStatsManager` (batched every 5–15 minutes to optimize Firestore write quotas) and visualizes daily/weekly trends.
* **Location & Geofencing:** Real-time GPS tracking (`FusedLocationProviderClient`), Safe Zones (Home/School) alerts, and high-priority **SOS Emergency** triggers with coordinates.
* **Immutable Ledger Design:** Uses an append-only `PointLedger` and `TaskLog` architecture to prevent sync conflicts during concurrent offline/online updates.

---

## Architecture & Tech Stack

The project follows **Clean Architecture + MVVM** with shared business logic and UI in `commonMain`, and platform-specific system integrations via `expect/actual`:

| Layer / Module | Technologies |
| :--- | :--- |
| **Shared (`commonMain`)** | Kotlin Multiplatform, Compose Multiplatform, Coroutines & Flow, Room KMP, GitLive `firebase-kotlin-sdk`, Vico / KoalaPlot (Charts) |
| **Android Native (`androidMain`)** | `UsageStatsManager`, `ForegroundService`, System `Overlay`, `DevicePolicyManager`, `FusedLocation`, ML Kit (QR & Eye-Protection), FCM |
| **iOS Native (`iosMain`)** | Parent App support: APNs, Biometric Auth, MapKit (`expect/actual`) |
| **Backend & Security** | Firebase Authentication, Cloud Firestore (Role & Age-based Security Rules), Firebase Cloud Messaging (FCM) |

---

## Project Structure

```text
smartparent-hub-kmp/
├── composeApp/
│   └── src/
│       ├── commonMain/       # Shared Compose UI, ViewModels, Domain, Room KMP, Firestore Repos
│       ├── androidMain/      # ForegroundService, UsageStats, Overlay, DeviceAdmin, Location, FCM
│       └── iosMain/          # Parent-side iOS actual implementations (APNs, MapKit, Biometrics)
├── firestore.rules           # Role-based & Family-scoped Security Rules
└── docs/                     # Functional specs, ERD, and test cases
```
## Team & Contributions
Le Chau Anh (Team Lead & System Architect): KMP architecture, Firestore schema & Security Rules, Auth & QR/PIN pairing, Offline-first Room/Firestore sync, FCM remote lock, Privacy/Consent compliance.

Pham Ngoc Thuan (Android Native Core): UsageStatsManager, ForegroundService, System Overlay, Kid-Safe Mode, DeviceAdmin anti-tamper, Co-Focus Timer.

Nguyen Thi Chau Thy (UI/UX & Parent Dashboard): Compose Multiplatform UI, Parent Dashboard, Control Rules UI, Tasks & Token Economy Rewards, Usage & Progress Charts.

Nguyen Quang Vinh (Location, Safety & QA): Real-time GPS & Geofencing, Schedules, Time Requests & SOS Emergency, Two-device integration testing.
