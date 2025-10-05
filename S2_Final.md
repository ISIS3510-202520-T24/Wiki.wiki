<details>
<summary><h1> Business Questions (BQs) </h1></summary>
<be>

The following are the BQs we decided to implement in our analytics pipeline for this sprint.

## Type 1
*Original author*: Ángel Farfán Arcila
*Implemented by*: Sebastián Contreras Salazar
### BQ 1.1
**Question:** What is the average app loading time across iOS and Android devices, and is it within the target performance threshold of under 1 second?

**Rationale:** Measuring the loading time helps ensure a smooth user experience, as delays in starting the app can negatively affect engagement and retention. This question focuses on performance metrics that are internally monitored by the development team to detect bottlenecks and maintain optimal performance.


## Type 2

### BQ 2.1
*Author: Fabrizio Corzo*

**Question:** For a student, what is the next assignment or exam in their calendar that carries the highest weight toward their final grade and is still marked as "Pending"?

**Rationale:** This question identifies the single most impactful pending academic event for a user based on their own data (deadlines and grade weights). Its purpose is to provide the necessary input for the application to generate proactive, highly personalised, and context-aware reminders, directly addressing the user's need for guided prioritisation and stress reduction.


### BQ 2.2
*Author: Ana M. Sánchez*

**Question:** How many of today’s tasks and exams has the student completed, and how many remain pending?

**Rationale:** The purpose of this question is to provide the student with a direct answer during their daily interaction with the app. Instead of only showing a generic list of pending tasks, the app can deliver a status notification of their improvement during the day. This motivates the student to finish remaining activities, creates a sense of progress, and strengthens the feedback loop. 


### BQ 2.3
*Author: Laura Arias*

**Question:** Which changes to a user’s schedule with shared calendars affect their time-slot availability?

**Rationale:** With the information gathered by this question, the system can notify the people with whom the user has shared their calendar that shared availability has changed. This ensures collaborators are made aware of changes as soon as possible, improving coordination and the overall user experience.


### BQ 2.4
*Author: Julian Parra*

**Question:** How many days have passed since the student last updated their grades or marked an assignment as completed?

**Rationale:** With the information gathered by this question, the system can remind the student to keep their grades and tasks up to date if too many days have passed without an update. It improves user experience by presenting direct and personalised feedback that encourages the student to maintain consistent tracking of their academic progress, avoiding the risk of forgetting pending tasks or grades.

</details>

<details>
<summary><h1> Analytics Pipeline (AP) </h1></summary>
<be>

![APipeline](https://github.com/user-attachments/assets/f8d8e618-4016-4703-b889-4a08ba401186)

### Source layer.
Data originates from the AceUP iOS app (events like assignment_completed, grade_recorded, login_success, and timing markers such as *_started/*_completed), the operational Firestore database (users, courses, assignments, grades), external APIs used for enrichment (e.g., calendars/holidays), and periodic backfills via CSV. For the web login page, Supabase captures front-end performance signals such as Time to First Paint. All user identifiers are pseudonymized into a userKey before leaving the client so that personally identifiable information is not propagated into the analytics store.

### Ingestion layer.
Events from the app are sent over HTTPS to a lightweight collector (Cloud Functions or Cloud Run). The collector performs basic schema checks, attaches metadata (app version, platform, timezone), and writes raw payloads. Changes in Firestore are mirrored through change triggers so that relevant deltas (e.g., an updated grade) reach analytics without coupling the OLTP path to reporting. Batch files arrive via SFTP or Cloud Storage and are queued for processing. Supabase data is exposed over its SDK/PostgREST and pulled through the same HTTPS path to keep a uniform contract.

### Storage layer.
The pipeline stores unmodified records in a “bronze” area as JSON/Parquet to preserve full fidelity and enable reprocessing. Curated “silver” tables model the domain in SQL: event facts, grade facts, and dimensions for users, courses, assignments, and calendars. Tables are partitioned by event date and clustered by keys like event and userKey for cost-efficient querying. Retention policies keep raw data for auditability while curated data is retained longer for trend analysis, and access is scoped by least privilege.

### Processing layer.
A streaming job (Dataflow/Apache Beam) cleans and types incoming events, enriches them with dimensions, and loads the curated tables with near-real-time freshness. Batch transformations run in SQL (and can be managed with dbt) to produce analytics marts and KPIs: weighted GPA by term, feature co-adoption (e.g., Grade Tracking vs. Task/Subtask), syllabus-import latency versus the ≤12-second target, and counts of tasks/exams completed versus pending for a given day. Small operational calculations are exposed as Cloud Function endpoints—for example, daysSinceLastProgress?userKey=… reads the per-user summary and returns the number of days since the last assignment_completed or grade_recorded.

### Presentation layer.
Insights are delivered where they matter. Product and academic stakeholders use dashboards (Looker Studio or Supabase Studio) for time-series trends and cohort comparisons. Students see in-app cards (SwiftUI) such as “Days since last progress,” color-coded with actionable tips. When thresholds are breached (e.g., ≥7 days of inactivity or workload spikes), notifications are sent via FCM or email. For broader distribution, simple web reports can be generated from the same curated tables, ensuring a single source of truth.

</details>

<details>
<summary><h1> Architectural Design (AD) </h1></summary>
<be>

## Overview
This document presents the architectural design for the AceUp mobile application, implementing a cross-platform solution using Flutter. The architecture follows clean architecture principles with platform-specific adaptations for Android and iOS, ensuring optimal performance and native integration while maintaining code reusability.

---

## Android Architecture Design

### 1. Android Component Architecture

**Diagram**  
![componentsfinal](https://github.com/user-attachments/assets/78a47b8e-fde4-4853-a441-64f54e8bb8d2)

#### Rationale
The Android component architecture implements the MVVM (Model-View-ViewModel) pattern with the following design decisions:

- **Presentation Layer Separation**: UI components are isolated from business logic, enabling easy testing and maintenance. Each screen has a dedicated widget that handles only UI rendering and user interactions.  
- **ViewModel Pattern**: ViewModels act as intermediaries between UI and services, managing state and business logic. This approach follows Android's recommended architecture patterns and ensures lifecycle-aware data handling.  
- **Service Layer Abstraction**: Services encapsulate external dependencies and platform-specific implementations. The `BiometricService` specifically uses Android's `BiometricManager` API for native fingerprint and face recognition.  
- **Android-Specific Integrations**: Direct integration with Android Keystore for secure credential storage and Android Notification system for push notifications, ensuring optimal security and user experience.  

---

### 2. Android Deployment Architecture

**Diagram**
![deploymentfinal](https://github.com/user-attachments/assets/11ec9642-eadc-4340-ba06-dc85aee4276b)

#### Rationale
The Android deployment architecture emphasizes:

- **Google Play Distribution**: Uses Android App Bundle (AAB) format for optimized app delivery, reducing download size through dynamic delivery and asset optimization.  
- **Native Android Integration**: Leverages Android's hardware security module through Keystore for cryptographic operations and `BiometricManager` for secure authentication, ensuring enterprise-grade security.  
- **Flutter Runtime Optimization**: The Flutter engine provides high-performance rendering through Skia while maintaining native Android integration via JNI (Java Native Interface) calls.  
- **Multi-Cloud Strategy**: Firebase handles core app functionality while Supabase specifically manages performance analytics, allowing specialized optimization for different concerns.  
- **Security-First Approach**: All external communications use HTTPS, local data is encrypted through Android Keystore, and biometric authentication provides additional security layers.

## IOS Architecture Design

### 1. IOS Component Architecture

**Diagram**  
![componentes ios _ Mermaid Chart-2025-10-05-025827](https://github.com/user-attachments/assets/18a14f79-74c8-4c96-9d65-3d2e6aa700ea)


#### Rationale
The iOS component architecture implements the MVVM (Model–View–ViewModel) pattern with the following design decisions:

- **Presentation Layer Separation (SwiftUI):**
The UI layer is built entirely with SwiftUI, where each screen (HolidaysView, LoginView, SignUpView, etc.) focuses solely on rendering and user interactions. Views bind to their corresponding ViewModel instances using @StateObject or @ObservedObject, ensuring a clean separation between presentation and logic.

- **ViewModel Layer (Logic and State Management):**
ViewModels (LoginViewModel, SignUpViewModel, HolidayViewModel, etc.) serve as the bridge between the UI and business logic. They manage state, handle asynchronous operations, and communicate with services through structured, lifecycle-safe methods using async/await or Combine publishers.

- **Service Layer Abstraction:**
The Service layer provides isolated access to external systems and platform APIs. Components such as AuthService, KeychainService, BiometricService, HolidayService, and SharedCalendarService act as facades, encapsulating Firebase operations, REST calls, or secure storage logic. This ensures the app remains modular, testable, and independent of specific SDK implementations.

- **Data Models (Domain Layer):**
Entities like AppUser, SharedCalendar, Holiday, and Country are defined as lightweight Swift data models that represent Firestore documents or REST responses. They are decoupled from framework types, enabling clear data transformations and serialization without tight coupling to Firebase or iOS APIs.

- **iOS-Specific Integrations:**

-Biometric Authentication: Managed via BiometricService, which uses LAContext from the LocalAuthentication framework to support Face ID and Touch ID securely.

-Secure Storage: Handled by KeychainService using Apple’s Keychain and Secure Enclave to protect credentials and session tokens.

-Networking: Conducted through URLSession with full App Transport Security (ATS) compliance, ensuring encrypted HTTPS communication.

-Cloud Connectivity: Firebase modules (Auth, Firestore, Storage) handle authentication, data persistence, and media storage, while external APIs like Nager.Date provide complementary holiday data.

- **Dependency Injection and Testability:**
ViewModels receive service instances via dependency injection, promoting loose coupling and simplifying unit testing. Mock implementations can easily replace Firebase or network services for offline and CI testing.

- **Consistency and Error Handling:**
All services translate SDK and network errors into unified domain-level error types, which ViewModels convert into user-friendly states (loading, success, error). This guarantees predictable and consistent behavior across all screens.

- **Maintainability and Scalability:**
The modular structure enables new features (e.g., new screens, APIs, or services) to be added without altering existing components. The architecture supports continuous growth, higher test coverage, and long-term maintainability of the codebase.

---

### 2. IOS Deployment Architecture

**Diagram**
![despliegue ios _ Mermaid Chart-2025-10-05-025832](https://github.com/user-attachments/assets/2760b31f-a337-49f5-a6d5-21d8b23aa7f1)


#### Rationale
The iOS deployment architecture emphasizes:

- **App Store Distribution:**
The app is deployed via App Store Connect using the iOS Distribution certificate and provisioning profiles. Apple’s App Thinning (slicing and on-demand resources) ensures optimized delivery for each device configuration, reducing download size and improving installation performance.

- **Native iOS Integration:**
The app leverages Apple’s Secure Enclave and Keychain Services for sensitive data storage, and LocalAuthentication for biometric verification (Face ID and Touch ID). These hardware-backed security mechanisms guarantee that credentials and biometric data never leave the device, aligning with Apple’s privacy-first standards.

- **SwiftUI Runtime Optimization:**
Built natively with SwiftUI and accelerated by Metal, the runtime delivers high frame-rate rendering and energy efficiency. The use of reactive state management (@StateObject, @Published, Combine) minimizes unnecessary re-renders, ensuring smooth user experiences and predictable UI updates.

- **Cloud and External Integrations:**
Core backend operations are powered by Google Firebase Cloud, including:

-Firestore Database for real-time data synchronization.

-Firebase Auth for secure user authentication.

-Cloud Functions for backend automation.

-Firebase Storage for managing files and media.
External APIs such as Nager.Date provide supplemental data (holiday information) via HTTPS/REST requests, ensuring modular and scalable integrations.

- **Security-First Architecture:**
All communications between the iOS app, Firebase, and external APIs use ATS-enforced HTTPS/TLS. Tokens and keys are securely stored in the Keychain with restricted accessibility (kSecAttrAccessibleWhenUnlockedThisDeviceOnly). Face/Touch ID provides an extra authentication layer for protected areas of the app.

- **Performance and Reliability:**
Real-time updates use WebSockets for efficient data flow with Firebase. Background synchronization and caching mechanisms reduce redundant network calls, ensuring consistent performance even under limited connectivity.

- **Privacy and Compliance:**
The design adheres to Apple’s App Store Privacy Guidelines. Sensitive data remains encrypted at rest and in transit, with minimal personal data collection. All analytics and crash reporting respect user consent and transparency requirements.

- **Continuous Delivery and Maintenance:**
Deployment pipelines through Xcode Cloud or CI/CD workflows ensure signed, validated builds are automatically distributed to TestFlight for QA testing before release. This streamlines version control, code signing, and production rollout, maintaining a stable deployment lifecycle.

</details>

<details>
<summary><h1> Implemented Features (IF) </h1></summary>
<be>


The following features are implemented in our app, organised by screen.

Firebase Authentication: Email/password login and signup integrated with Flutter. 
Biometric Authentication: Fingerprint/FaceID verification for faster re-login. 


## Login/Sign Up
>*Answers to: 1 functionality that uses at least one sensor in the phone - 1 functionality that allows user authentication*
***Scope***: This view covers the parts we changed/implemented in this sprint: Authentication: email/password login & signup, optional biometric quick login with replace-prompt when switching accounts. Startup performance telemetry (TTFP): measure “time-to-first-paint of the Login screen” and persist it to Supabase. Out of scope: business features unrelated to sign-in or metrics.
### Android

Here in Android includes new features to answer the BQ 1.1:
- Startup Metrics Tracking: Automatic measurement of app load time until login screen paint. 
- Supabase Integration: Storage of all startup metrics (startup_events table). 
- Analytics Visualization: Report showing average startup time per day (not auto-updated with reports). 
<img width="405" height="784" alt="image" src="https://github.com/user-attachments/assets/6ca65259-3e40-4063-b1e2-1e441c5c878a" />
<img width="377" height="792" alt="image" src="https://github.com/user-attachments/assets/3a7745d9-ce84-4d6e-b2d5-ad21c45911dc" />
<img width="382" height="785" alt="image" src="https://github.com/user-attachments/assets/91827cc2-84ea-4d92-b72d-3760655f047e" />
<img width="384" height="782" alt="image" src="https://github.com/user-attachments/assets/cb3fc1e2-45a6-4475-8215-6241e7cb32ce" />
<img width="396" height="781" alt="image" src="https://github.com/user-attachments/assets/5f57ddf3-1fc3-48b0-951d-8755bed4d821" />
<img width="372" height="794" alt="image" src="https://github.com/user-attachments/assets/70e29fff-d737-4b08-8eed-ff53c030b475" />
<img width="391" height="794" alt="image" src="https://github.com/user-attachments/assets/7ed48d79-4a31-4abc-9640-76eaaaa082bb" />
<img width="294" height="650" alt="image" src="https://github.com/user-attachments/assets/e81f9076-9d8a-41a8-b9d7-6839fa40fca1" />

**Feature description and pattern:**


- ***Feature: Authentication, Registration & Supabase Startup Metrics***


- ****What we built****

- Email/Password Authentication (sign-in + sign-out).

- User Registration (sign-up) with email verification flow.

- Biometric Quick Login (opt-in, device-secure): dedicated “Sign in with biometrics” button and a replace-prompt when you log in with a different account.

- Startup Performance Telemetry (TTFP): time from app launch to first paint of the Login screen, persisted to Supabase for analysis.

****Why we built it****

- Provide a secure, low-friction entry to the app (biometrics + remembered account).

- Keep the UI responsive and simple (ViewModel + Services separation).

- Track startup performance in the wild to catch regressions and monitor improvements with SQL, charts, and day-over-day aggregates.

****How it works (high-level)****
- Authentication & Registration

- Login

- LoginScreen validates fields and calls LoginViewModel.loginWithEmailPassword → AuthService.signIn.

- On success, if the email is verified: If biometrics is off, the app offers enabling quick login. If biometrics is on and stored email ≠ current email, the app prompts “Replace quick-login account?” and updates the secure store only if confirmed.

- Navigate to /today.

- Sign-up

- SignUpScreen calls SignUpViewModel.signUpWithEmailPassword → AuthService.signUp.

- Sends a verification email and guides the user to verify before proceeding.

- The login flow handles the “unverified” state cleanly (resend link, message).

****Biometric Quick Login (button)****

- Tapping “Sign in with biometrics” calls BiometricService.authenticate().

- On success, we fetch encrypted (email, password) from SecureStore and call the same login path.

- Requires device secure lock (PIN/Pattern/Biometric) and user opt-in..


**Design Patterns (feature + rationale)**

****Observer (ChangeNotifier + Provider)****

Where: LoginViewModel, SignUpViewModel; screens use context.watch() / Consumer.

What: Notifies the UI on state changes (loading, validation, auth result) to rebuild only what’s needed.

Why: Auth screens are highly reactive; Observer gives minimal boilerplate and fine-grained rebuilds.

****Facade (AuthService)****

Where: AuthService wraps Firebase Auth (signIn, signUp, authStateChanges, sendEmailVerification, etc.).

What: Provides a small, app-friendly interface and maps vendor errors to app-level messages.

Why: Keeps the ViewModels vendor-agnostic and easy to test/replace.

****Adapter (BiometricService)****

Where: Thin wrapper around local_auth with consistent error handling.

What: Uniform interface for authenticate/capabilities regardless of Android/iOS differences.

Why: Prevents platform details from leaking into UI/VM; enables mocking in tests.

**Quality attribute tactics**
***Modifiability:***

Layered split (UI / ViewModel / Services) and Facade/Adapter keep dependencies directed and replaceable.

Auth provider or biometric vendor can change without touching UI.

***Performance:***

Observer prevents full rebuilds; only watching widgets update.

TTFP measured in memory (Stopwatch) and sent async; one event per cold start.

***Security:***

Credentials for quick login live in Keystore/Keychain via SecureStore; no plain text.

Biometric is opt-in and requires a secure screen lock.


## Shared/Group
>*Answers to: 1 functionality that is context aware*

### Android
![noticapture](https://github.com/user-attachments/assets/5367c936-6e0b-4880-9187-80be390b0b75)

Feature Description
This feature enables automatic notifications to all members of a shared calendar group when a participant's schedule changes from "busy" to "free" status. The system monitors user events (exams, classes, assignments) and triggers notifications when these events end, allowing team members to coordinate activities in real-time.

Notification System Implementation

Core Notification Logic

The notification system operates through Firebase Cloud Functions that monitor user event changes:
<img width="751" height="170" alt="image" src="https://github.com/user-attachments/assets/9c78b594-297d-42d4-8d85-4ff38edf4098" />

Event Monitoring
- Real-time tracking: System monitors all user events (classes, exams, assignments)
- Status detection: Automatically detects when events end and users become available
- Group context: Only notifies members of the same shared calendar group

Notification Delivery
- Firebase Cloud Messaging: Delivers push notifications to group members
- Real-time updates: Immediate notification when someone becomes available
- Contextual information: Includes details about what event ended and who is now free

Design Patterns Implemented

1. MVVM (Model-View-ViewModel) Pattern
Shared Screen & Group Detail Screen

- Models: GroupModel, EventModel, UserModel handle data structure
- ViewModels: SharedViewModel, GroupDetailViewModel manage business logic
- Views: SharedScreen, GroupDetailScreen handle UI presentation

Benefits:

- Clear separation of concerns
- Testable business logic
- Reactive UI updates

2. Observer Pattern
Implementation: Provider package for state management
<img width="742" height="142" alt="image" src="https://github.com/user-attachments/assets/d65bb4a3-2632-448e-b175-58a637bf3b94" />

Benefits:

- Automatic UI updates when data changes
- Efficient re-rendering of only affected widgets
- Real-time notification display

3. Repository Pattern
Service Layer: GroupService, NotificationService, AuthBridgeService
<img width="650" height="143" alt="image" src="https://github.com/user-attachments/assets/35d0f09f-3087-4bfa-bce1-660a37e36df7" />

Benefits:

- Abstraction of data sources
- Easy testing with mock implementations
- Centralized data access logic

4. Factory Pattern

Event Type Handling: Different event types (exam, class, assignment) with specific configurations
<img width="667" height="212" alt="image" src="https://github.com/user-attachments/assets/3bded8bd-b45f-402a-8e5d-8ec8ed72af0f" />

Benefits:

- Consistent event styling
- Easy addition of new event types
- Centralized configuration management

5. Strategy Pattern

Platform-Specific Services: Different notification strategies for Android/iOS
<img width="602" height="140" alt="image" src="https://github.com/user-attachments/assets/d4bbac4b-1e6e-4aa1-8bb3-34969659c5fd" />

Benefits:

- Platform adaptation without code duplication
- Consistent API across different platforms
- Easy platform-specific optimizations


### Ios
<img width="359" height="704" alt="Captura de pantalla 2025-10-04 a la(s) 11 24 46 p m" src="https://github.com/user-attachments/assets/733f902e-5645-4440-b028-500234411e44" />
<img width="362" height="717" alt="Captura de pantalla 2025-10-04 a la(s) 12 25 54 p m" src="https://github.com/user-attachments/assets/c4b3eec6-f3a0-4b29-b0f3-78a5141495e9" />
<img width="359" height="704" alt="Captura de pantalla 2025-10-04 a la(s) 11 24 37 p m" src="https://github.com/user-attachments/assets/39755b45-69ea-4f63-8703-d0512377be83" />


**Feature: Authentication, Registration & Firebase Integration (iOS)
What we built**

Email/Password Authentication (sign-in + sign-out).

User Registration (sign-up) with validation and email confirmation flow.

Biometric Quick Login (Face ID / Touch ID opt-in): one-tap access through LocalAuthentication.

Secure Credential Storage: tokens and remembered accounts stored in iOS Keychain.

Startup Metrics (TTFP): time from cold start to first render of LoginView, recorded in Firebase for telemetry.

Why we built it

To provide a fast and secure entry point using biometrics and persistent sessions.

To ensure UI responsiveness and maintain clear separation of concerns via the MVVM + Service layer.

To collect startup performance metrics to monitor user experience and detect regressions over time.

How it works (high-level)
Authentication & Registration

Login

LoginView validates input and calls LoginViewModel.loginWithEmailPassword() → AuthService.signIn().

On success, if the email is verified:

If biometric login is disabled, a prompt offers enabling Face/Touch ID.

If biometric login is enabled and the stored account differs, the app displays “Replace quick-login account?” before updating the Keychain.

Upon success, the user is navigated to the main flow (TodayView).

Sign-Up

SignUpView collects nick, email, and password, invoking SignUpViewModel.register().

The ViewModel calls AuthService.signUp(), which registers the account in Firebase Auth and Firestore.

A verification email is sent; unverified users are guided to complete verification before login.

The login flow detects the verification state and offers a “Resend email” option.

Biometric Quick Login (Button)

The “Login with biometrics” button triggers BiometricService.authenticate().

On success, encrypted credentials (email + token) are fetched from KeychainService and passed to the same AuthService.signIn() flow.

Requires device secure lock (PIN / Face ID / Touch ID) and explicit user consent.

Design Patterns (Feature + Rationale)
Observer (ObservableObject + SwiftUI State Binding)

Where: LoginViewModel, SignUpViewModel; views observe changes via @StateObject / @ObservedObject.

What: Publishes state changes (loading, validation, authentication result) and triggers fine-grained UI updates.

Why: Authentication screens are highly reactive; this pattern minimizes unnecessary re-renders while keeping the UI declarative.

Facade (AuthService)

Where: AuthService wraps Firebase Auth (sign-in, sign-up, verification, session retrieval).

What: Exposes a clean interface to ViewModels and translates Firebase errors into user-friendly messages.

Why: Keeps ViewModels vendor-agnostic and simplifies testing and maintainability.

Adapter (BiometricService)

Where: Thin wrapper around LocalAuthentication (LAContext).

What: Provides a unified interface (authenticate(), canUseBiometry()) with consistent error handling.

Why: Prevents platform APIs from leaking into ViewModels; enables mocking for UI tests.

Quality Attribute Tactics

Modifiability

Layered split (UI → ViewModel → Service) with Facade/Adapter patterns keeps dependencies directed and replaceable.

Auth or biometric providers can be swapped with minimal refactoring.

Performance

SwiftUI’s state system updates only affected components (@Published + @StateObject).

TTFP measured with a local Date/Stopwatch timer and asynchronously logged to Firebase; one record per cold start.

Security

Credentials for biometric quick-login are stored in Keychain with kSecAttrAccessibleWhenUnlockedThisDeviceOnly.

Biometric authentication is opt-in and requires a secure device lock.

No plaintext passwords are persisted; all remote calls use ATS-enforced HTTPS/TLS.



## Assignments

>*Answers to: 1 functionality that is considered a smart feature*



**Feature Description:**
The Assignments feature includes intelligent workload analysis that detects scheduling conflicts and provides proactive recommendations to prevent student burnout. The system analyzes the next 7 days of assignments, identifies days with heavy workload (3+ assignments), and suggests optimal days to start work based on schedule availability.

**Smart Feature: Workload Analyzer**

The WorkloadAnalyzer examines assignment distribution across the upcoming week and applies the following logic:
- Identifies "overload days" when 3 or more assignments are due
- Identifies "light days" with minimal scheduled work (0-1 assignments)
- Generates contextual recommendations to redistribute workload
- Sends proactive notifications to help students plan ahead

**Example Recommendation:**
"Sunday has 4 assignments due. Wednesday looks lighter - consider starting 'Midterm' on Wednesday."

**Key Functionality:**
- Automatic 7-day workload analysis
- Real-time detection of scheduling conflicts
- Smart recommendations based on workload distribution
- Proactive planning suggestions
- Integration with notification system

**Design Pattern: Strategy Pattern + Analyzer Service**

**Architecture:**
AssignmentsListView
↓
TaskViewModel
↓
WorkloadAnalyzer (Smart Logic)
↓
AssignmentRepository → SwiftData

**Pattern Justification:**
- **Analyzer Service** encapsulates complex workload analysis logic
- Separates smart feature logic from data access and UI
- Reusable across different views
- Easy to extend with additional intelligence (ML predictions, patterns)
- Testable independently from UI

**Algorithm Logic:**
1. Fetch all assignments for next 7 days
2. Group assignments by due date
3. Calculate workload score per day (count of incomplete assignments)
4. Identify days with 3+ assignments (overload threshold)
5. Find lightest day in the week
6. Generate recommendation if overload detected and lighter days exist
7. Send notification to user

**Technical Implementation:**
- Swift date calculations using Calendar API
- Dictionary grouping for efficient day-based analysis
- Threshold-based detection (configurable overload level)
- Natural language recommendation generation
- Integration with NotificationService for delivery

**Smart Features Characteristics:**
- **Context-aware**: Analyzes temporal context (weekly schedule)
- **Proactive**: Suggests actions before problems occur
- **Personalized**: Recommendations based on individual workload
- **Actionable**: Provides specific suggestions with named assignments

## Today
>*Answers to: 1 functionality that answers a type 2 BQ 


### Type 2 Question
**Question:** "How many of today's tasks and exams has the student completed, and how many remain pending?"

**Type:** Type 2 (Aggregation and filtering)

**Rationale:** This question requires:
- Filtering assignments by today's date
- Aggregating by completion status
- Calculating counts for completed vs pending
- Real-time updates when tasks are marked complete

**Implementation:**
- Query: Filter all assignments where dueDate = today
- Calculate: Count where isCompleted = true vs false
- Display: Summary card showing completed/pending/total
- Notification: Alert user of pending tasks
- Analytics: Send daily progress events to backend via HTTP

### Architecture Overview

### Pattern 1: MVVM (Model-View-ViewModel)
**Used in:** All views (TodayView, HolidaysView, AssignmentsListView)

**Justification:**
- Separates UI (View) from business logic (ViewModel) and data (Model)
- ViewModels are testable without UI
- SwiftUI's @Published properties enable reactive updates
- Clean separation of concerns

### Pattern 2: Repository Pattern
**Used in:** Assignment data management

**Justification:**
- Abstracts data source (SwiftData) from ViewModels
- ViewModel doesn't know if data comes from local DB or future API
- Easy to mock for testing
- Single source of truth for data operations
- Future-proof: can add backend sync without changing ViewModels


## Holidays
>*Answers to: 1 functionality that uses external services*


<img width="348" height="715" alt="Captura de pantalla 2025-10-04 a la(s) 6 46 49 a m" src="https://github.com/user-attachments/assets/32eba5f1-af12-428e-981a-a34732ef6347" />

<img width="353" height="720" alt="Captura de pantalla 2025-10-04 a la(s) 6 47 19 a m" src="https://github.com/user-attachments/assets/da526136-12d9-48a8-8ca7-c3d4f6496f7f" />

<img width="353" height="720" alt="Captura de pantalla 2025-10-04 a la(s) 6 47 25 a m" src="https://github.com/user-attachments/assets/a8c188c3-0a99-4402-872e-6cf3611e965e" />


**Feature Description:**
The Holidays feature integrates with the Nager.Date REST API to fetch official public holidays for over 100 countries. Users select their country from a dropdown menu, and the app retrieves holidays for the current year, displaying them in a scrollable list.

**Key Functionality:**
- Country selection via dropdown (US, Colombia, UK, Canada, Mexico, etc.)
- Fetches holidays from Nager.Date public API
- Displays holiday name and formatted date
- Error handling for network failures
- Loading states during data fetch
- Automatic refresh when country changes

**Design Pattern: Service Layer**

**Architecture:**

<img width="1431" height="178" alt="architecture drawio" src="https://github.com/user-attachments/assets/d380e352-b1e3-4c21-94ba-08522fa3d22a" />


**Pattern Justification:**
- Service Layer separates API logic from UI and state management
- ViewModel manages reactive state using SwiftUI's @Published
- Clean separation allows easy API replacement or mocking for tests
- Follows MVVM architecture pattern used throughout app

**Technical Implementation:**
- Swift async/await for asynchronous network calls
- URLSession for HTTP requests
- Codable protocol for JSON decoding
- Error handling with do-try-catch
- Reactive UI updates via @Published properties

**External Service Details:**
- API: Nager.Date Public Holidays API
- Endpoint: `GET /api/v3/PublicHolidays/{year}/{countryCode}`
- No authentication required
- Returns JSON array of holiday objects
- Free tier with no rate limits

</details>

<details>
<summary><h1> Ethic Video </h1></summary>
<be>

[Video Link](https://www.canva.com/design/DAG047I4w-Y/WakB3HuKpXmVrSESHaOq2w/edit?utm_content=DAG047I4w-Y&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

</details>


