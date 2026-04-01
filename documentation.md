# ASHA Health Mobile Application - Project Documentation

## 1. Introduction
ASHA Health is a mobile application built for community health workers to manage patient records, monitor health trends, and work reliably in low-connectivity environments. The application is developed using React Native with Expo and includes local SQLite storage, language support, and synchronization utilities.

### 1.1 Problem Definition
Community health workers often face these issues:
- Paper-based records are error-prone and hard to search.
- Rural/field settings have inconsistent internet access.
- Follow-up tracking and patient history become difficult across visits.
- Health reporting and analysis are delayed due to manual aggregation.

### 1.2 Need for the New System
The new system is needed to:
- Digitize patient data capture at the point of care.
- Enable offline-first operation with local persistence.
- Reduce data loss and duplication.
- Provide analysis and guidance support within the same app.
- Improve reporting readiness through structured records.

### 1.3 Project Scope
In-scope:
- User authentication flow (landing, login, register).
- Patient list, patient form, and patient details management.
- Local database storage using SQLite.
- Connectivity-aware synchronization attempts.
- Settings and language switching support.
- Analysis and guidance screens for health worker decision support.

Out-of-scope (current version):
- Full enterprise backend workflow orchestration.
- Advanced role-based multi-user administration.
- Telemedicine/video consultation capabilities.

## 2. Analysis
The system follows an offline-first mobile architecture where local operations continue without network dependency, and synchronization is triggered opportunistically. Context providers manage application-wide state (authentication and language), while stack navigation separates authentication flows from authenticated user workflows.

Functional understanding:
- On app startup, database initialization is executed.
- Best-effort data sync is attempted at startup and when app becomes active.
- Connectivity listeners trigger sync when network becomes available.
- Users can create and view patient records and access analytics/guidance modules.

## 3. Feasibility Study

### 3.1 Technical Feasibility
The project is technically feasible because:
- Expo + React Native provides cross-platform mobile development.
- SQLite supports reliable local storage for offline scenarios.
- Existing libraries support navigation, charts, networking, and localization.
- TypeScript improves maintainability and reduces runtime issues.

Technical stack already used in implementation:
- Frontend: React Native, Expo SDK 54
- Language: TypeScript and JavaScript
- Storage: expo-sqlite
- Networking: axios, netinfo-based sync triggers
- Navigation: React Navigation (native stack)
- Localization: i18n-js, expo-localization

### 3.2 Economical Feasibility
The project is economically feasible due to:
- Use of open-source technologies and frameworks.
- Single codebase for Android and iOS reducing development effort.
- Lower maintenance costs through modular architecture.
- Minimal infrastructure requirement in early phases because offline operation reduces always-on backend dependency.

### 3.3 Operational Feasibility
The project is operationally feasible because:
- The app workflow aligns with field data collection routines.
- Basic mobile interactions are suitable for non-technical users after short training.
- Offline support matches real-world network conditions in community settings.
- Language support improves accessibility across diverse user groups.

## 4. Hardware and Software Requirements

### 4.1 Hardware Requirements
Development machine:
- Processor: Intel i5 / AMD Ryzen 5 or higher
- RAM: 8 GB minimum (16 GB recommended)
- Storage: 10 GB free space minimum

Testing devices:
- Android smartphone (Android 8.0+ recommended)
- iOS device/simulator for iOS validation

### 4.2 Software Requirements
- Operating System: Linux / Windows / macOS
- Node.js: LTS version (18+ recommended)
- Package Manager: npm or yarn
- Expo CLI / npx expo
- Code Editor: Visual Studio Code
- Optional for builds: EAS CLI

Project dependencies (high level):
- expo, react-native, react
- @react-navigation/native, @react-navigation/native-stack
- expo-sqlite
- @react-native-community/netinfo
- i18n-js, expo-localization
- react-native-chart-kit

## 5. Design
System design is modular:
- Presentation layer: Screens and reusable UI components.
- State layer: Auth and Language contexts.
- Data layer: SQLite database helpers and sync services.
- Navigation layer: Stack navigator with auth and post-login routes.

Design characteristics:
- Separation of concerns between UI, state, and data utilities.
- Offline-first persistence strategy.
- Event-driven sync using app lifecycle and connectivity changes.

## 6. UML Diagrams

### 6.1 Use Case Diagram
```mermaid
flowchart LR
    ASHA[ASHA Worker] --> UC1[Register / Login]
    ASHA --> UC2[View Patient List]
    ASHA --> UC3[Add / Edit Patient Details]
    ASHA --> UC4[View Patient Details]
    ASHA --> UC5[View Analysis]
    ASHA --> UC6[Access Guidance]
    ASHA --> UC7[Change Language / Settings]

    SYNC[Sync Service] --> UC8[Sync Local Data with Server]
    ASHA --> UC8
```

### 6.2 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant DB as SQLite DB
    participant N as Network/Server

    U->>A: Open app
    A->>DB: initDatabase()
    A->>N: attemptSync() (best effort)
    U->>A: Login/Register
    A->>DB: Read/Write auth/session data
    U->>A: Add patient record
    A->>DB: Save patient data locally
    A->>N: Sync when online
    N-->>A: Sync response
    A-->>U: Updated patient list/status
```

### 6.3 Class Diagram
```mermaid
classDiagram
    class App {
      +AppNavigator()
    }

    class AuthContext {
      +user
      +loading
      +login()
      +logout()
      +register()
    }

    class LanguageContext {
      +language
      +setLanguage()
    }

    class SQLiteService {
      +initDatabase()
      +insertPatient()
      +getPatients()
      +updatePatient()
    }

    class SyncService {
      +attemptSync()
      +startConnectivitySync()
      +stopConnectivitySync()
    }

    class PatientScreens {
      +PatientListScreen
      +PatientFormScreen
      +PatientDetailsScreen
    }

    App --> AuthContext
    App --> LanguageContext
    App --> SQLiteService
    App --> SyncService
    App --> PatientScreens
    SyncService --> SQLiteService
```

### 6.4 Deployment / Collaboration Diagram
```mermaid
flowchart TB
    DEV[Developer Machine\nVS Code + Node + Expo]
    EMU[Android Emulator / iOS Simulator]
    DEVICE[Mobile Device]
    APP[ASHA Health App]
    DB[(Local SQLite DB)]
    API[(Remote API/Server)]

    DEV --> EMU
    DEV --> DEVICE
    EMU --> APP
    DEVICE --> APP
    APP --> DB
    APP <-->|Sync When Online| API
```

## 7. Screenshots
Suggested screenshots to include in this section:
- Landing Screen
- Login Screen
- Register Screen
- Patient List Screen
- Patient Form Screen
- Patient Details Screen
- Analysis Screen
- Guidance Screen
- Settings Screen

Note: Add image files in a dedicated folder (for example: assets/screenshots/) and reference them here with markdown image links.

## 8. Limitations
Current known limitations:
- Sync logic is best-effort and may require stronger conflict resolution rules.
- Authentication flow is app-level and may need hardened production security layers.
- Limited automated test coverage in current codebase.
- Analytics/guidance modules can be extended with richer domain models.
- Full backend integration assumptions may vary by deployment environment.

## 9. Future Enhancement
Planned or recommended enhancements:
- Implement robust two-way sync with conflict detection/resolution.
- Add role-based access control and secure token lifecycle handling.
- Introduce push notifications for follow-up reminders.
- Add report export features (PDF/CSV) and dashboard improvements.
- Add comprehensive unit, integration, and end-to-end testing.
- Improve accessibility (screen reader labels, larger text scaling, localization expansion).
- Add audit logs and encrypted local data for stronger compliance.

## 10. References and Bibliography
1. Expo Documentation. https://docs.expo.dev/
2. React Native Documentation. https://reactnative.dev/docs/getting-started
3. React Navigation Documentation. https://reactnavigation.org/docs/getting-started
4. SQLite Documentation. https://www.sqlite.org/docs.html
5. Axios Documentation. https://axios-http.com/docs/intro
6. i18n-js Package Documentation. https://www.npmjs.com/package/i18n-js

---
Prepared for: ASHA Health Mobile Application
Date: March 31, 2026
