<details>
<summary><h1>Value Proposition</h1></summary>
<be>

> Propose and justify the value proposition of your app based on your implemented features, implemented business questions, proposed revenue model, and collected data. 

</details>

<details>
<summary><h1>Micro-Optimisation Strategies</h1></summary>
<be>

> Design, implement and justify micro-optimisation strategies within the app. For this, you first have to evaluate the performance using the profiling tool before the micro-optimisation implementation, then implement the optimisation, and finally use the profiling tool again to test the modified features. (This is evaluated in the Wiki) “Since you have to show the implementation of micro-optimisation, you have to show your code and the results on the profiling tool before implementing the micro-optimisation, then you have to show also snippets of code for the implementation and also the results of the profiling tool.

</details>

<details>
<summary><h1> Business Questions (BQs) </h1></summary>
<be>

## Type [NÚMERO]
### BQ [NÚMERO]

**Question:** [PREGUNTA]

**Rationale:** [JUSTIFICACIÓN]

## Type [NÚMERO]
### BQ [NÚMERO]

**Question:** [PREGUNTA]

**Rationale:** [JUSTIFICACIÓN]

## Type 3
### BQ 3.4

Assigned: Ángel Farfán Arcila

**Question:** Would adding a “quick task creation” feature (e.g., one-tap tasks, voice input, or templates) reduce the effort students spend creating tasks and increase adoption?

**Rationale:** By testing the impact of a simplified task creation feature, the app can assess whether current friction requires not just optimisation but a new solution. If students strongly prefer a quick-create option, this signals the need to update the product with faster input methods that better support real student workflows.

## Type 4
### BQ 4.2

*Assigned and author: Sebastián Contreras Salazar*

**Question:** During which periods of the semester do students experience the highest workload peaks across courses?

**Rationale:** This is a Type 4 question because the aggregated insights can be monetised or strategically leveraged. By identifying workload peaks (e.g., exam weeks, assignment-heavy periods), we create valuable data for universities, publishers, and student service providers. For instance, universities can use this information to better distribute assessments and reduce student stress; bookstores or tutoring services can plan targeted promotions; and food delivery or wellness partners can align offers during high-demand academic weeks. This transforms behavioural data into a potential revenue stream while also positioning our app as an indispensable partner for both students and institutional stakeholders.


### BQ 5.2

*Author: Ana M. Sánchez*

**Question:** Which are the most frequently used features during high-stress academic periods, such as the two weeks leading up to final exams?

**Rationale:** This is a Type 5 question because its answer provides distinct value for both internal product strategy (Type 3) and external strategic partnerships (Type 4). It is Type 3 because the answer reveals which features are mission-critical during the most intense part of the user journey. It's Type 4 because this data is highly valuable for monetisation.

</details>

<details>
<summary><h1>Features</h1></summary>
<be>

## Dart (Android)

###  Authentication (Sebastián Contreras Salazar)
**Login Screen**
* **[S2] Email + password sign-in** via Firebase Authentication.
* **[S2] Biometric quick login** (Fingerprint/Face) backed by Android Keystore via local_auth
* **[S?] Offline login (EC) after first online success:** Stores salted PBKDF2-HMAC-SHA256 verifier (no plaintext) + salt + iterations in SecureStorage. When offline, the password is verified locally; on success, we bootstrap a local session and navigate to Today. TTL for the offline verifier (~90 days) and automatic invalidation on logout/online password change.
* **[S3] Auto-cache of user settings in SharedPreferences (local/private) post sign-in (no prompts).**
* **[S?] Error handling:** friendly messages for invalid credentials, network failures, and biometric fallback to password.
* **[S?] Connectivity-safe UX:** friendly errors, no blocking spinners, offline banner on failures.

**Register Screen**
* **[S2] Account creation** with Firebase Authentication (email + password).
* **[S2] Client-side validation:** required fields, email format, and basic password checks.
* **[S3] Profile image support** with on-device compression + cache for fast preview and low upload time.
* **[S?] Secure bootstrap:** on successful sign-up, seeds SecureStorage so biometric and offline login work on the next launch.
* **[S2] Session completion and routing to the app after sign-up**

### Shared Calendars & Group Detail (Fabrizio)
**Shared Calendars Screen**
* **[S2-S3] Group Management with Offline-First Architecture** - The Shared Calendars screen implements a comprehensive offline-first pattern using SQLite (Drift) as the local source of truth with Firestore synchronisation. Users can create new calendar groups with customizable names and member lists, view all their groups in an organised list with member counts, and access group details instantly from local cache. The system supports full CRUD operations on groups with automatic background synchronisation when connectivity is available.

* **[S3] Real-Time Connectivity Indicators** - The interface provides visual feedback about connectivity status through dedicated UI components: ConnectivityIndicator shows online/offline status with pending operation counts, OfflineBanner displays persistent warnings when working offline, and sync progress indicators show real-time synchronisation status. The system tracks pending operations and displays clear messages like "Sin conexión - X cambio(s) pendiente(s)" or "Todo sincronizado" based on the current state.

* **[S?] Offline Group Creation and Management** - Users can create and manage groups while offline with immediate UI feedback through optimistic updates. Changes are queued in a local sync table with operation type, target document, and payload data, then automatically synchronised when connectivity returns. The system uses exponential backoff for retries and provides detailed sync diagnostics, including pending operation counts and last sync timestamps.

**Group Detail Screen**

* **[S2] Member Schedule Visualisation** - Each group has a dedicated view showing member availability with a weekly calendar grid displaying time slots from configurable hours (default 6 AM - 9 PM). The interface uses colour-coded cells to indicate member availability status, supports horizontal scrolling for viewing different days of the week, and provides member profile information with role indicators. The calendar grid is responsive and adapts to different screen sizes while maintaining readability.

* **[S?] Free Block Calculation and Scheduling** - The system implements intelligent free block detection using the `calculateGroupFreeBlocks()` static method that analyses all group members' schedules to identify common available time slots. Users can configure analysis parameters, including time intervals (default 30 minutes), weekday ranges (Monday-Friday), and hour ranges (6 AM - 9 PM). The algorithm performs overlap detection using time range comparison and returns blocks with detailed information, including weekday, start/end times, and free member lists. Calculated blocks are cached locally for instant retrieval and recalculated when member schedules change.

* **[S2] Automatic Notification System** - The feature enables automatic notifications to all members of a shared calendar group when a participant's schedule changes from "busy" to "free" status. The system monitors calendar events and triggers notifications when classes end, allowing team members to coordinate meetings in real-time. Notifications are queued locally when offline and delivered when connectivity is restored, ensuring no coordination opportunities are missed.

* **[S?] User Lookup and Member Management** - The group detail screen includes comprehensive member management through the `getAllUsers()` repository method that fetches all available users from Firestore for member selection. The system implements email-to-UID conversion using the `_emailsToUids()` helper function that resolves email addresses to user IDs before creating or updating groups. Members can be added or removed with immediate local updates and background synchronisation, and the interface provides visual feedback about member status and availability patterns.

### Holidays, Today, Assignments, Widgets (Laura)
**Holidays Screen**
* **[S2] Country-Based Holiday Management** - The Holidays screen fetches public holidays from the Nager.Date API for the current and next year, supporting country-specific holidays via ISO country codes (default: Colombia 'CO'). Users can view all holidays in a scrollable list with comprehensive holiday information, including name, local name, date, and holiday type classification (public, national, regional).

* **[S3] Offline-First Architecture with Error Handling** - The holidays feature implements robust error handling with user-friendly messages for network failures, invalid country codes, and API errors. The view states (idle, loading, success, error) provide clear visual feedback during data fetching, and users can manually refresh holidays with pull-to-refresh functionality or retry buttons on failure states.}

**Today Screen**

* **[S2] Tab-Based Organisation and Daily Overview** - The Today screen implements a dual-tab interface allowing users to switch between the Timetable view and the Assignments view. The screen provides an at-a-glance overview of the current day's schedule and tasks, with tab persistence across sessions and smooth transitions between views using TabController with KeepAlive wrappers for optimal performance.

* **[S2] Assignments Due Today with Progress Tracking** - Users can view all assignments due on the current date with real-time status indicators (pending/completed), displayed in priority-sorted order with high-priority items highlighted. The system tracks completion statistics showing pending count versus completed count, provides visual progress feedback with colour-coded priority indicators (red for high, yellow for medium, green for low), and supports quick completion toggling directly from the list view with optimistic UI updates.

* **[S2] Interactive Assignment Management** - Each assignment card displays comprehensive information, including title, subject/course name, due date/time with smart relative formatting ("Due Today", "Due Tomorrow", "Overdue by X days"), weight percentage, priority level with colour-coded icons, and current completion status. Users can toggle assignment completion with checkboxes that automatically update Firebase and reorder the list, tap assignments to navigate to the edit screen for detailed management, and benefit from automatic refresh functionality that keeps data synchronised with the backend.

* **[S2] Empty State Handling and User Feedback** - The system provides contextual empty states with friendly messages and icons when no assignments are due (e.g., "No assignments due today - Great job staying ahead!"), different empty state messages for each tab (timetable vs assignments), and clear loading states during data fetching with appropriate error handling and retry options.

**Assignments Screen**

* **[S2] Comprehensive Assignment Listing and Organisation** - The Assignments screen displays all user assignments across all terms and subjects in a unified view, organised into two main tabs: Pending assignments (sorted by due date, closest first) and Completed assignments (sorted by due date, most recent first). Each assignment card shows detailed information, including title, subject/course name, formatted due date with smart relative time display, weight percentage, priority level with colour-coded icons (High/Medium/Low), and completion checkbox for quick status updates.

* **[S2] Smart Due Date Formatting and Status Indicators** - The system implements intelligent due date presentation with contextual messages including "Due Today" for same-day assignments, "Due Tomorrow" for next-day items, "Due in X days" for upcoming assignments within the next week, "Overdue by X days" for pending assignments past their due date (with warning styling), and absolute dates (e.g., "Jan 15, 2025") for assignments further in the future or already completed. Priority indicators use colour coding with red for high-priority, yellow for medium-priority, and green for low-priority assignments.

* **[S2] Interactive Assignment Management** - Users can toggle assignment completion status directly from the list view with checkboxes that trigger immediate Firebase updates, tap any assignment card to navigate to the detailed Edit Assignment screen, use pull-to-refresh to manually synchronize data with Firebase, and benefit from automatic navigation refresh when returning from the edit screen to reflect any changes made to assignments.

* **[S2] Tab-Based Content Switching with State Preservation** - The interface implements a ContentSwitcher component with TabController for smooth transitions between Pending and Completed views, maintains tab selection state across navigation using initialIndex and selectedTabIndex, uses KeepAliveWrapper for both tabs to preserve scroll positions and prevent unnecessary rebuilds, and provides visual feedback during loading and error states with appropriate empty state messages.

**Edit Assignment Screen**

* **[S3] Dual-Mode Operation with Smart Form Handling** - The Edit Assignment screen operates in two modes: Create mode for new assignments (all fields editable, subject selection required) and Edit mode for existing assignments (pre-populated fields, completion toggle visible). The system dynamically loads all available subjects across all user terms from Firebase, presents subjects in a searchable dropdown with clear subject names, and automatically associates assignments with the correct term and subject IDs for proper database organisation.

* **[S3] Comprehensive Assignment Details Management** - Users can configure multiple assignment properties including title (required text field with real-time validation), subject/course selection (dropdown populated from user's active terms and subjects), description (multi-line text field for detailed notes), due date (date picker with calendar interface showing formatted date like "Jan 15, 2025"), due time (time picker with 12/24-hour format support based on system settings), reminder date and time (optional notification scheduling, only shown for pending assignments), weight percentage (dropdown with increments of 5 from 5% to 100%), and priority level (dropdown with High/Medium/Low options with color-coded visual feedback).

* **[S3] Grade Tracking and Completion Features** - The screen supports optional grade entry with a toggle to mark assignments as graded, numeric grade input field (0-100) that appears when graded is enabled, automatic completion status management that toggles between Pending and Completed, and visual indicators (checkbox) showing completion state in edit mode that update both locally and in Firebase when toggled.

* **[S3] Smart Date and Time Pickers** - The system implements custom date and time picker components with Material Design styling, displays selected dates in readable format (e.g., "Jan 15, 2025") with calendar icons, shows selected times in localized format (12-hour with AM/PM or 24-hour based on device settings) with clock icons, provides labeled placeholders ("Select Date", "Select Time") when no value is set, and combines separate date and time selections into a single DateTime object for Firebase storage.

* **[S3] Form Validation and Save Logic** - The edit screen enforces validation requirements where the title must not be empty, the subject must be selected (required for create mode), and provides a real-time Save button enabling/disabling based on validation state. The save operation creates new assignment documents in the appropriate Firebase path (users/{uid}/terms/{termId}/subjects/{subjectId}/assignments/{assignmentId}), updates existing assignments while preserving all unchanged fields, handles Firebase exceptions with user-friendly error messages, and automatically navigates back to the previous screen with a success indicator (returns true to trigger refresh).

* **[S2-S3] UI/UX Features and Error Handling** - The interface includes a TopBar with Cancel and Save controls (left/right respectively), uses AppFormField and AppDropdownField custom widgets for consistent styling across the app, implements proper TextField controllers with lifecycle management (initialization and disposal), provides visual feedback during save operations with loading states, displays error messages in SnackBars when save operations fail, and maintains MVVM architecture with clear separation between View (UI) and ViewModel (business logic).


## Swift (iOS)

### Authentication (Julian)
**Login Screen**
* Email + password sign-in via Firebase Authentication.
* Biometric quick login (Face ID / Touch ID) that reads credentials from Keychain; never stored in UserDefaults.
* Session persistence, reuses currentUser across launches; Firebase refreshes tokens.
* Offline tolerance (post-login): if a valid local session exists, the app opens with cached data; remote actions surface connectivity errors instead of blocking UI.
* Error handling: friendly messages for invalid credentials, network failures, and biometric fallback to password.
* Connectivity feedback: offline banner + graceful retries during sign-in attempts.

**Register Screen**
* Account creation with Firebase Authentication (email + password).
* Client-side validation: required fields, email format, and basic password checks.
* Secure bootstrap, on successful sign-up, seeds Keychain so biometric login works next time.
* Session completion and routing, the user ends signed in and is routed to the app; token lifecycle handled by Firebase.
* Error handling, clear messages for duplicate email, weak password, and network issues.


### Shared/Group (Ángel)

**Shared Calendars**

* Group Management Features - The Shared Calendars screen provides comprehensive group management capabilities, including creating new calendar groups with customizable names, descriptions, and colour themes, joining existing groups through unique invite codes, and displaying group statistics showing total groups, active members, and smart suggestions. Users can view all their calendar groups in an organised list with member counts and quick access to group details.

* Sharing and Collaboration Features - The platform implements advanced sharing functionality through QR code generation for easy group invitations, deep linking support for seamless group joining via aceup://join/[code] URLs, and comprehensive sharing options including invite codes, group details, and QR codes through the native iOS share sheet. Users can copy invite codes to the clipboard and share group information across multiple platforms with customised activity item providers.

* Smart Suggestions and Analytics Features - The system provides intelligent recommendations based on group collaboration patterns, analyses optimal meeting times for group members, tracks group productivity metrics, including meeting frequency and availability rates, and offers smart insights about collaboration opportunities. The interface displays confidence scores for suggestions and provides actionable recommendations for improving group coordination.

**Groups**

* Group Calendar Visualisation Features - Each group has a dedicated calendar view showing weekly schedules with member availability, common free time slots highlighted for easy meeting scheduling, and conflict detection to identify scheduling overlaps. The calendar supports date navigation with intuitive controls and displays member availability in an easy-to-understand visual format with colour-coded time slots.

* Event Creation and Management Features - Users can create group events by selecting available time slots, add detailed event descriptions and categorise by type (meeting, study session, project work), and view event details with participant information. The system automatically detects common free slots among group members and suggests optimal meeting times based on everyone's availability.

* Member Management and Communication Features - Group administrators can view detailed member lists with roles and permissions, manage group membership, including adding or removing participants, and access member availability patterns for better scheduling. The interface provides member profile information and allows for role-based access control within calendar groups.

### Assignments (Ángel)

* Assignment Creation and Management Features - The assignments system provides comprehensive CRUD operations, allowing users to create assignments with detailed information, including title, course, due date, weight percentage, priority levels, and estimated completion hours. Users can add tags for better organisation, set custom descriptions, and categorise assignments by course with automatic course management. The system supports assignment editing, deletion, and status updates with real-time synchronisation across devices.

* Smart Assignment Analytics and Recommendations Features - The platform implements intelligent workload analysis that predicts upcoming busy periods, analyses assignment distribution across time, and provides personalised recommendations for time management. The system generates smart suggestions for early task completion, identifies potential scheduling conflicts, and offers workload distribution insights to help students balance their academic responsibilities effectively.

* Progress Tracking and Completion Features - Users can track assignment progress through subtask management, mark assignments as completed with optional grade recording, and view completion percentages with visual progress indicators. The system provides filtering options by status (pending, in-progress, completed, overdue), supports assignment search functionality, and offers priority-based sorting to help students focus on the most critical tasks first.

### Today/Insights (Ángel)

* Daily Progress Analytics Features - The Today view implements Business Question 2.2 analytics, showing how many of today's assignments and exams have been completed versus those remaining pending. Users receive real-time progress summaries with completion percentages, motivational messages based on their progress, and visual progress indicators. The system tracks daily productivity patterns and provides insights into task completion rates throughout different times of the day.

* Smart Insights and Productivity Scoring Features - The platform generates personalised productivity scores based on task completion rates, assignment quality, and consistency patterns. Users receive smart reminders about upcoming high-priority assignments, workload predictions for the next 7 days, and motivational messages tailored to their current academic performance. The system identifies collaboration opportunities and suggests optimal study times based on historical productivity data.

* Predictive Analytics and Workload Management Features - The insights system provides advanced workload prediction capabilities that identify peak assignment periods, analyse upcoming deadline clusters, and suggest proactive time management strategies. Users receive early warning notifications about heavy workload days, recommendations for task distribution, and smart suggestions for maintaining academic momentum. The system tracks long-term productivity trends and provides actionable insights for improving study habits and assignment completion rates.


### Settings (Ángel)

* User Profile and Account Management Features - The Settings view provides comprehensive user profile management with avatar display, account information editing, and connection status indicators showing online/offline state. Users can view their profile details, including name and email, with visual indicators for account status and data synchronisation state. The interface includes a clean profile section with circular avatar display and hierarchical information layout.

* App Preferences and Customisation Features - The platform offers extensive customisation options, including country selection for localised content and holidays, theme selection with light, dark, and system-adaptive modes, and language preferences supporting multiple languages with system integration. Users can configure notification settings with customizable default times, enable or disable various app features, and set personal preferences for optimal user experience with real-time preference synchronisation.

* Data Synchronisation and Connectivity Management Features - The settings include sophisticated data management capabilities with real-time sync status monitoring, manual and automatic synchronisation options, and configurable sync frequency settings (manual, hourly, daily, automatic). Users can access offline settings for managing cached data, view sync diagnostics with detailed connection information and pending sync counts, and control data management, including cache size monitoring and selective data clearing with comprehensive offline functionality controls.

### Holidays (Ana)

* Change country: tap the world icon to switch country; the list updates immediately.
* See Holidays: fetch the year’s holidays from the API and store locally for quick re-opens.
* Offline-first: show last downloaded holidays if you’re offline; retry quietly when you’re back online.
* Quick actions: open holiday details.

### Planner/Terms (Ana)

* Pick a term: see your semesters with quick KPIs (credits / avg grade).
* Offline-first: instant open from SQLite; background refresh updates quietly.
* Search & pull-to-refresh; tap a term to enter its subjects.
* Caching: tiny KPIs cached in memory for smooth scrolling.

### Term / Subjects list (Ana)

* View courses for the selected term with filters/sorting (by name/code).
* Badges show colour, credits and current grade; optional avatar for the course/teacher.
* Offline-first: list renders from SQLite; background refresh merges updates.
** Caching: NSCache for sorted IDs per (term, filter, sort) and small badge renders; Kingfisher for avatars (downsampled).

### Subject / Assignments (Ana)

* See assignments for this class only with status filters (pending/in-progress/completed/overdue) and sort (due date/weight).
* Open details, attachments, and quick actions (mark done, edit).
* Offline-first: reads from SQLite; silent refresh when online.
* Caching: NSCache for per-filter sorted IDs; image/file thumbnails via Kingfisher (if shown).

### Subject / Timetable (Ana)

* Weekly view of class sessions and exams; detect overlaps at a glance.
* Offline-first: timetable opens from SQLite; syncs changes later.
* Caching: NSCache for precomputed weekly layout so navigation feels instant.

### Subject / Grades (Ana)

* Weight breakdown and current/target grade; quick “what-if” check.
* Offline-first: local data shows immediately; refresh on demand or in the background.
* Caching: small rendered summaries (labels/badges) kept in memory for snappy re-entry.
* Clear context: show last sync time and course colour.

</details>


<details>
<summary><h1>Eventual Connectivity</h1></summary>
<be>

## Android

## iOS

</details>

<details>
<summary><h1>Local Storage</h1></summary>
<be>

## Android

## iOS

</details>

<details>
<summary><h1>Multi-Threading</h1></summary>
<be>

## Android

## iOS

</details>

<details>
<summary><h1>Caching</h1></summary>
<be>

## Android

## iOS

</details>

<details>
<summary><h1>Ethics Video</h1></summary>
<be>

> Link al video

</details>