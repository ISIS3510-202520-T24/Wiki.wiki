<details>
<summary><h1> Business Questions (BQs) </h1></summary>
<be>

## Type 1

### BQ 1.1

**Question:** What is the average app loading time across iOS and Android devices, and is it within the target performance threshold of under 1 second?

**Rationale:** Measuring the loading time helps ensure a smooth user experience, as delays in starting the app can negatively affect engagement and retention. This question focuses on performance metrics that are internally monitored by the development team to detect bottlenecks and maintain optimal performance.

## Type 3

### BQ 3.1

**Question:** What percentage of academic subjects created by users have all the necessary data fields (i.e., total credits and individual assignment weights) filled out to enable automatic GPA calculation?

**Rationale:** This question measures the rate of "successful feature adoption," going beyond simple usage clicks to determine if users are engaging deeply enough to unlock the feature’s core value (automatic GPA calculation). The purpose is to identify potential friction points or a lack of perceived value in the grade-tracking workflow, providing a clear metric to guide UX improvements or user education efforts for this key feature.

## Type 4        
                                                                                                                                                            
### BQ 4.1

**Question:** What are the most common free-time slots shared by students?

**Rationale:** This question fits under Type 4 because the insights generated can be monetised or strategically leveraged. By identifying overlapping free-time periods across students’ calendars, we produce valuable internal data that can be shared with or sold to third parties such as universities, campus event organisers, restaurants, or cafeterias. For instance, understanding when the majority of students are available enables partners to optimise operations, tailor marketing strategies, and schedule events or promotions during peak engagement windows. In doing so, behavioural insights are transformed into a revenue-generating asset, while also fostering partnerships that create value for both students and stakeholders.

### BQ 4.2

**Question:** During which periods of the semester do students experience the highest workload peaks across courses?

**Rationale:** This is a Type 4 question because the aggregated insights can be monetised or strategically leveraged. By identifying workload peaks (e.g., exam weeks, assignment-heavy periods), we create valuable data for universities, publishers, and student service providers. For instance, universities can use this information to better distribute assessments and reduce student stress; bookstores or tutoring services can plan targeted promotions; and food delivery or wellness partners can align offers during high-demand academic weeks. This transforms behavioural data into a potential revenue stream while also positioning our app as an indispensable partner for both students and institutional stakeholders.

## Type 5        
                                                                                                                                                            
### BQ 5.1  

**Question:** How much time do users typically take to update their availability, schedules, or personal information within the app?

**Rationale:** This question is relevant because it combines aspects of Type 2 (improving the user experience) and Type 3 (improving the User Interface and deciding whether to implement, remove or update features). On one hand, it helps us understand whether users face difficulties when updating key information such as availability, class schedules, work hours, or events. If users are spending too much time or abandoning the process, this may indicate usability issues in the app’s design. Moreover, it could help us know if we need to send notifications to the User in case it hasn't updated their availability, schedules, or personal information. On the other hand, analysing these update times provides insight into whether we should redesign the interface, simplify workflows, or add new features that reduce friction. Ultimately, by identifying and addressing these bottlenecks, we can enhance the overall usability and engagement of the platform.


</details>

<details>
<summary><h1> Features </h1></summary>
<be>

# Features

## Dart (Android)


###  Authentication (Sebastián Contreras Salazar)
**Login Screen**
* Email + password sign-in via Firebase Authentication.
* Biometric quick login (Fingerprint/Face) backed by Android Keystore via local_auth
* Offline login (EC) after first online success: Stores salted PBKDF2-HMAC-SHA256 verifier (no plaintext) + salt + iterations in SecureStorage. When offline, the password is verified locally; on success, we bootstrap a local session and navigate to Today. TTL for the offline verifier (~90 days) and automatic invalidation on logout/online password change.
* Auto-cache of user settings in SharedPreferences (local/private) post sign-in (no prompts).
* Error handling: friendly messages for invalid credentials, network failures, and biometric fallback to password.
* Connectivity-safe UX: friendly errors, no blocking spinners, offline banner on failures.

**Register Screen**
* Account creation with Firebase Authentication (email + password).
* Client-side validation: required fields, email format, and basic password checks.
* Profile image support with on-device compression + cache for fast preview and low upload time.
* Secure bootstrap: on successful sign-up, seeds SecureStorage so biometric and offline login work on the next launch.
* Session completion and routing to the app after sign-up

### Shared Calendars & Group Detail (Fabrizio)
**Shared Calendars Screen**

* **Group Management with Offline-First Architecture** - The Shared Calendars screen implements a comprehensive offline-first pattern using SQLite (Drift) as the local source of truth with Firestore synchronization. Users can create new calendar groups with customizable names and member lists, view all their groups in an organized list with member counts, and access group details instantly from local cache. The system supports full CRUD operations on groups with automatic background synchronization when connectivity is available.

* **Real-Time Connectivity Indicators** - The interface provides visual feedback about connectivity status through dedicated UI components: ConnectivityIndicator shows online/offline status with pending operation counts, OfflineBanner displays persistent warnings when working offline, and sync progress indicators show real-time synchronization status. The system tracks pending operations and displays clear messages like "Sin conexión - X cambio(s) pendiente(s)" or "Todo sincronizado" based on current state.

* **Offline Group Creation and Management** - Users can create and manage groups while offline with immediate UI feedback through optimistic updates. Changes are queued in a local sync table with operation type, target document, and payload data, then automatically synchronized when connectivity returns. The system uses exponential backoff for retries and provides detailed sync diagnostics including pending operation counts and last sync timestamps.

**Group Detail Screen**

* **Member Schedule Visualization** - Each group has a dedicated view showing member availability with a weekly calendar grid displaying time slots from configurable hours (default 6 AM - 9 PM). The interface uses color-coded cells to indicate member availability status, supports horizontal scrolling for viewing different days of the week, and provides member profile information with role indicators. The calendar grid is responsive and adapts to different screen sizes while maintaining readability.

* **Free Block Calculation and Scheduling** - The system implements intelligent free block detection using the `calculateGroupFreeBlocks()` static method that analyzes all group members' schedules to identify common available time slots. Users can configure analysis parameters including time intervals (default 30 minutes), weekday ranges (Monday-Friday), and hour ranges (6 AM - 9 PM). The algorithm performs overlap detection using time range comparison and returns blocks with detailed information including weekday, start/end times, and free member lists. Calculated blocks are cached locally for instant retrieval and recalculated when member schedules change.

* **Automatic Notification System** - The feature enables automatic notifications to all members of a shared calendar group when a participant's schedule changes from "busy" to "free" status. The system monitors calendar events and triggers notifications when classes end, allowing team members to coordinate meetings in real-time. Notifications are queued locally when offline and delivered when connectivity is restored, ensuring no coordination opportunities are missed.

* **User Lookup and Member Management** - The group detail screen includes comprehensive member management through the `getAllUsers()` repository method that fetches all available users from Firestore for member selection. The system implements email-to-UID conversion using the `_emailsToUids()` helper function that resolves email addresses to user IDs before creating or updating groups. Members can be added or removed with immediate local updates and background synchronisation, and the interface provides visual feedback about member status and availability patterns.

### Holidays, Today, Assignments, Widgets (Laura)

**Holidays Screen**

* **Country-Based Holiday Management** - The Holidays screen fetches public holidays from the Nager.Date API for the current and next year, supporting country-specific holidays via ISO country codes (default: Colombia 'CO'). Users can view all holidays in a scrollable list with comprehensive holiday information, including name, local name, date, and holiday type classification (public, national, regional).

* **Smart Data Presentation and Filtering** - The system provides multiple data viewing options, including holidays grouped by year, holidays grouped by month within a specific year, upcoming holidays from the current date forward, and past holidays. The interface displays holidays with formatted dates showing both short form (e.g., "Jan 1") and full form (e.g., "January 1, 2025"), along with weekday information and nationwide/regional indicators.

* **Offline-First Architecture with Error Handling** - The holidays feature implements robust error handling with user-friendly messages for network failures, invalid country codes, and API errors. The view states (idle, loading, success, error) provide clear visual feedback during data fetching, and users can manually refresh holidays with pull-to-refresh functionality or retry buttons on failure states.}

**Today Screen**

* **Tab-Based Organisation and Daily Overview** - The Today screen implements a dual-tab interface allowing users to switch between Timetable view and the Assignments view. The screen provides an at-a-glance overview of the current day's schedule and tasks, with tab persistence across sessions and smooth transitions between views using TabController with KeepAlive wrappers for optimal performance.

* **Assignments Due Today with Progress Tracking** - Users can view all assignments due on the current date with real-time status indicators (pending/completed), displayed in priority-sorted order with high-priority items highlighted. The system tracks completion statistics showing pending count versus completed count, provides visual progress feedback with colour-coded priority indicators (red for high, yellow for medium, green for low), and supports quick completion toggling directly from the list view with optimistic UI updates.

* **Interactive Assignment Management** - Each assignment card displays comprehensive information, including title, subject/course name, due date/time with smart relative formatting ("Due Today", "Due Tomorrow", "Overdue by X days"), weight percentage, priority level with colour-coded icons, and current completion status. Users can toggle assignment completion with checkboxes that automatically update Firebase and reorder the list, tap assignments to navigate to the edit screen for detailed management, and benefit from automatic refresh functionality that keeps data synchronised with the backend.

* **Empty State Handling and User Feedback** - The system provides contextual empty states with friendly messages and icons when no assignments are due (e.g., "No assignments due today - Great job staying ahead!"), different empty state messages for each tab (timetable vs assignments), and clear loading states during data fetching with appropriate error handling and retry options.

**Assignments Screen**

* **Comprehensive Assignment Listing and Organization** - The Assignments screen displays all user assignments across all terms and subjects in a unified view, organized into two main tabs: Pending assignments (sorted by due date, closest first) and Completed assignments (sorted by due date, most recent first). Each assignment card shows detailed information including title, subject/course name, formatted due date with smart relative time display, weight percentage, priority level with color-coded icons (High/Medium/Low), and completion checkbox for quick status updates.

* **Smart Due Date Formatting and Status Indicators** - The system implements intelligent due date presentation with contextual messages including "Due Today" for same-day assignments, "Due Tomorrow" for next-day items, "Due in X days" for upcoming assignments within the next week, "Overdue by X days" for pending assignments past their due date (with warning styling), and absolute dates (e.g., "Jan 15, 2025") for assignments further in the future or already completed. Priority indicators use color coding with red for high-priority, yellow for medium-priority, and green for low-priority assignments.

* **Interactive Assignment Management** - Users can toggle assignment completion status directly from the list view with checkboxes that trigger immediate Firebase updates, tap any assignment card to navigate to the detailed Edit Assignment screen, use pull-to-refresh to manually synchronize data with Firebase, and benefit from automatic navigation refresh when returning from the edit screen to reflect any changes made to assignments.

* **Tab-Based Content Switching with State Preservation** - The interface implements a ContentSwitcher component with TabController for smooth transitions between Pending and Completed views, maintains tab selection state across navigation using initialIndex and selectedTabIndex, uses KeepAliveWrapper for both tabs to preserve scroll positions and prevent unnecessary rebuilds, and provides visual feedback during loading and error states with appropriate empty state messages.

**Edit Assignment Screen**

* **Dual-Mode Operation with Smart Form Handling** - The Edit Assignment screen operates in two modes: Create mode for new assignments (all fields editable, subject selection required) and Edit mode for existing assignments (pre-populated fields, completion toggle visible). The system dynamically loads all available subjects across all user terms from Firebase, presents subjects in a searchable dropdown with clear subject names, and automatically associates assignments with the correct term and subject IDs for proper database organization.

* **Comprehensive Assignment Details Management** - Users can configure multiple assignment properties including title (required text field with real-time validation), subject/course selection (dropdown populated from user's active terms and subjects), description (multi-line text field for detailed notes), due date (date picker with calendar interface showing formatted date like "Jan 15, 2025"), due time (time picker with 12/24-hour format support based on system settings), reminder date and time (optional notification scheduling, only shown for pending assignments), weight percentage (dropdown with increments of 5 from 5% to 100%), and priority level (dropdown with High/Medium/Low options with color-coded visual feedback).

* **Grade Tracking and Completion Features** - The screen supports optional grade entry with a toggle to mark assignments as graded, numeric grade input field (0-100) that appears when graded is enabled, automatic completion status management that toggles between Pending and Completed, and visual indicators (checkbox) showing completion state in edit mode that update both locally and in Firebase when toggled.

* **Smart Date and Time Pickers** - The system implements custom date and time picker components with Material Design styling, displays selected dates in readable format (e.g., "Jan 15, 2025") with calendar icons, shows selected times in localized format (12-hour with AM/PM or 24-hour based on device settings) with clock icons, provides labeled placeholders ("Select Date", "Select Time") when no value is set, and combines separate date and time selections into a single DateTime object for Firebase storage.

* **Form Validation and Save Logic** - The edit screen enforces validation requirements where title must not be empty, subject must be selected (required for create mode), and provides real-time Save button enabling/disabling based on validation state. The save operation creates new assignment documents in the appropriate Firebase path (users/{uid}/terms/{termId}/subjects/{subjectId}/assignments/{assignmentId}), updates existing assignments while preserving all unchanged fields, handles Firebase exceptions with user-friendly error messages, and automatically navigates back to the previous screen with a success indicator (returns true to trigger refresh).

* **UI/UX Features and Error Handling** - The interface includes a TopBar with Cancel and Save controls (left/right respectively), uses AppFormField and AppDropdownField custom widgets for consistent styling across the app, implements proper TextField controllers with lifecycle management (initialization and disposal), provides visual feedback during save operations with loading states, displays error messages in SnackBars when save operations fail, and maintains MVVM architecture with clear separation between View (UI) and ViewModel (business logic).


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
* Session completion and routing, user ends signed-in and is routed to the app; token lifecycle handled by Firebase.
* Error handling, clear messages for duplicate email, weak password, and network issues.


### Shared/Group (Ángel)

**Shared Calendars**

* Group Management Features - The Shared Calendars screen provides comprehensive group management capabilities including creating new calendar groups with customizable names, descriptions, and color themes, joining existing groups through unique invite codes, and displaying group statistics showing total groups, active members, and smart suggestions. Users can view all their calendar groups in an organized list with member counts and quick access to group details.

* Sharing and Collaboration Features - The platform implements advanced sharing functionality through QR code generation for easy group invitations, deep linking support for seamless group joining via aceup://join/[code] URLs, and comprehensive sharing options including invite codes, group details, and QR codes through the native iOS share sheet. Users can copy invite codes to clipboard and share group information across multiple platforms with customized activity item providers.

* Smart Suggestions and Analytics Features - The system provides intelligent recommendations based on group collaboration patterns, analyzes optimal meeting times for group members, tracks group productivity metrics including meeting frequency and availability rates, and offers smart insights about collaboration opportunities. The interface displays confidence scores for suggestions and provides actionable recommendations for improving group coordination.

**Groups**

* Group Calendar Visualization Features - Each group has a dedicated calendar view showing weekly schedules with member availability, common free time slots highlighted for easy meeting scheduling, and conflict detection to identify scheduling overlaps. The calendar supports date navigation with intuitive controls and displays member availability in an easy-to-understand visual format with color-coded time slots.

* Event Creation and Management Features - Users can create group events by selecting available time slots, add detailed event descriptions and categorize by type (meeting, study session, project work), and view event details with participant information. The system automatically detects common free slots among group members and suggests optimal meeting times based on everyone's availability.

* Member Management and Communication Features - Group administrators can view detailed member lists with roles and permissions, manage group membership including adding or removing participants, and access member availability patterns for better scheduling. The interface provides member profile information and allows for role-based access control within calendar groups.

### Assignments (Ángel)

* Assignment Creation and Management Features - The assignments system provides comprehensive CRUD operations allowing users to create assignments with detailed information including title, course, due date, weight percentage, priority levels, and estimated completion hours. Users can add tags for better organization, set custom descriptions, and categorize assignments by course with automatic course management. The system supports assignment editing, deletion, and status updates with real-time synchronization across devices.

* Smart Assignment Analytics and Recommendations Features - The platform implements intelligent workload analysis that predicts upcoming busy periods, analyzes assignment distribution across time, and provides personalized recommendations for time management. The system generates smart suggestions for early task completion, identifies potential scheduling conflicts, and offers workload distribution insights to help students balance their academic responsibilities effectively.

* Progress Tracking and Completion Features - Users can track assignment progress through subtask management, mark assignments as completed with optional grade recording, and view completion percentages with visual progress indicators. The system provides filtering options by status (pending, in-progress, completed, overdue), supports assignment search functionality, and offers priority-based sorting to help students focus on the most critical tasks first.

### Today/Insights (Ángel)

* Daily Progress Analytics Features - The Today view implements Business Question 2.2 analytics showing how many of today's assignments and exams have been completed versus those remaining pending. Users receive real-time progress summaries with completion percentages, motivational messages based on their progress, and visual progress indicators. The system tracks daily productivity patterns and provides insights into task completion rates throughout different times of the day.

* Smart Insights and Productivity Scoring Features - The platform generates personalized productivity scores based on task completion rates, assignment quality, and consistency patterns. Users receive smart reminders about upcoming high-priority assignments, workload predictions for the next 7 days, and motivational messages tailored to their current academic performance. The system identifies collaboration opportunities and suggests optimal study times based on historical productivity data.

* Predictive Analytics and Workload Management Features - The insights system provides advanced workload prediction capabilities that identify peak assignment periods, analyze upcoming deadline clusters, and suggest proactive time management strategies. Users receive early warning notifications about heavy workload days, recommendations for task distribution, and smart suggestions for maintaining academic momentum. The system tracks long-term productivity trends and provides actionable insights for improving study habits and assignment completion rates.


### Settings (Ángel)

* User Profile and Account Management Features - The Settings view provides comprehensive user profile management with avatar display, account information editing, and connection status indicators showing online/offline state. Users can view their profile details including name and email, with visual indicators for account status and data synchronization state. The interface includes a clean profile section with circular avatar display and hierarchical information layout.

* App Preferences and Customization Features - The platform offers extensive customization options including country selection for localized content and holidays, theme selection with light, dark, and system-adaptive modes, and language preferences supporting multiple languages with system integration. Users can configure notification settings with customizable default times, enable or disable various app features, and set personal preferences for optimal user experience with real-time preference synchronization.

* Data Synchronization and Connectivity Management Features - The settings include sophisticated data management capabilities with real-time sync status monitoring, manual and automatic synchronization options, and configurable sync frequency settings (manual, hourly, daily, automatic). Users can access offline settings for managing cached data, view sync diagnostics with detailed connection information and pending sync counts, and control data management including cache size monitoring and selective data clearing with comprehensive offline functionality controls.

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
* Badges show color, credits and current grade; optional avatar for the course/teacher.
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
* Offline-first: local data shows immediately; refresh on demand or in background.
* Caching: small rendered summaries (labels/badges) kept in memory for snappy re-entry.
* Clear context: show last sync time and course color.


</details>

<details>
<summary><h1> Eventual Connectivity </h1></summary>
<be>

## Android

### Login / Registration (Sebastián Contreras Salazar)
Chosen strategies:
* First ever login / sign-up: Network-only (must be online).

* Returning login (after first success): Cache-then-Network for session bootstrap + local password verification (PBKDF2) when offline.

* Settings/user preferences: Cached on network response; stored in SharedPreferences.

* Generic fallback: no “stuck loader”—we show cached state or clear guidance and allow retry.

Scenarios:
* EC-A1: “Login offline (returning user)” Context: user is offline. Reaction: verify locally (PBKDF2), start local session, go to Today, queue analytics; clear banner when network returns.
* EC-A2: “Sign-up with flaky network” Context: image chosen, network jitters. Reaction: image is already compressed & cached; upload retries with backoff; UI remains responsive; if final failure, the cached image persists for next attempt.
* EC-A3: “Password changed online” Context: user changed password on server. Reaction: next online contact invalidates local verifier; user must re-authenticate online; offline login fails with clear copy.

### Shared Calendars & Group Detail (Fabrizio)

**Chosen Patterns**

* **Reads (Group List & Details):** #5 Cache-then-Network — show cached groups and member data immediately from SQLite, then refresh from Firestore in the background and update both cache and UI when the response arrives. This provides instant perceived performance while converging to fresh data without blocking the UI.

* **Reads (Member Schedules):** #3 Network-falling-back-to-Cache — when fetching member schedules for free block calculation, attempt Firestore first, but gracefully fall back to cached schedule data if offline. This ensures group availability analysis works even without connectivity.

* **Writes (Group CRUD Operations):** Write-behind + Optimistic UI (store-and-forward) — when creating, updating, or deleting groups offline, insert the operation into a local sync queue table with operation type, document ID, and payload. The UI updates immediately with optimistic state, and a background SyncService drains the queue with exponential backoff when connectivity returns.

* **Background Sync:** Timer-based periodic sync (every 30 seconds when online) + connectivity-triggered sync (immediate sync when network is restored) + manual sync button in AppBar. The SyncService constructor initializes pending operations count and triggers immediate sync if items exist. The periodic sync includes manual connectivity verification before each attempt. Users can force sync by tapping the cloud icon in the AppBar. The SyncService extends ChangeNotifier to provide reactive UI updates about sync status (isSyncing, pendingOperationsCount).

* **First Launch Without Cache:** #6 Generic Fallback — show empty state with clear explanation "No hay grupos aún" and "Crear grupo" action button, not a blocked or stuck screen. When online, fetch and populate cache automatically.

* **Free Block Calculation:** Computed locally from cached data using static method `SharedRepository.calculateGroupFreeBlocks()` with configurable parameters (intervals, weekdays, hours). Results are cached in local database with automatic invalidation when member schedules change.

**EC Scenarios (what we manage & how the app behaves)**

---

**EC-SH1 — "Create/Update Group Operations Offline"**

**Context change:** User creates a new group or edits an existing group (name, member list) while offline or with flaky network that drops mid-operation.

**System reaction:**
- **Validate locally:** Check non-empty name, valid email formats (no server round-trip).
- **Generate client UUID** (for CREATE) to ensure idempotent retries.
- **Write immediately to SQLite:** Insert/update `groups` table with `synced = false` (optimistic UI).
- **Queue operation:** Insert into `sync_queue` table: `{type: 'CREATE'|'UPDATE', collection: 'groups', docId: UUID, payload: {name, members, updatedAt}, createdAt: timestamp}`.
- **Update UI instantly:** New/updated group appears in list immediately (optimistic update).
- **Show status:** ConnectivityIndicator displays "No connection - 1 pending change" with yellow background.
- **Auto-sync on reconnect:** When ConnectivityManager detects network restoration:
  - SyncService constructor listener triggers sync immediately if pending items exist.
  - Periodic sync (30s) re-verifies connectivity manually before each sync attempt.
  - SyncService drains queue (FIFO order).
  - Executes Firestore operation with 10s timeout.
  - Retry with exponential backoff (1s, 2s, 4s, 8s, max 30s) if timeout.
  - On success: update `synced = true`, delete from queue, notifyListeners().
  - Show "All synced" or "X operations in queue" in real-time.
- **Manual sync:** Users can tap the cloud icon in AppBar to force immediate synchronization.
- **Undo for DELETE:** If deleting a group, show 5-second snackbar "Group deleted. Undo" to prevent accidental data loss.

**Why it's safe:** Client-chosen UUID + Firestore set-with-merge = idempotent retries. Soft-deletes (`deleted = true`) allow undo before final purge.

**Avoided anti-patterns:** No app freeze (#1 Blocked app), no stuck spinner (#2 Stuck progress), clear offline message (#3 Non-informative message), no lost work (#4 Lost content), success feedback when synced (#5 Non-existent result notification).

---

**EC-SH2 — "Open Shared Screen (Cache-then-Network Pattern)"**

**Context change:** User navigates to Shared Calendars screen with or without internet connection.

**System reaction:**
- **#5 Cache-then-Network:** Immediately render group list from SQLite cache (instant UI, ~5-10ms).
- **Background refresh (if online):**
  - Fetch groups from Firestore using `_fetchGroupsFromFirestore(userId)` (non-blocking).
  - Merge results into SQLite (upsert existing, insert new, mark `synced = true`).
  - UI auto-updates via ChangeNotifier when local data changes (reactive).
  - Trigger SyncService if pending operations exist (drain queue).
  - ConnectivityIndicator shows "Todo sincronizado" when complete.
- **Offline fallback (#3 Network-falling-back-to-Cache):**
  - Serve cached group list from SQLite immediately.
  - Display OfflineBanner: "Offline mode - Changes will sync when connection is restored" (persistent, full-width).
  - Schedule background refresh for when connectivity returns (via ConnectivityManager listener).
  - Show pending operations count: "No connection - X pending changes".
  - User can browse, view details, create groups (all queued for sync).
- **First launch without cache (#6 Generic Fallback):**
  - Show empty state: "No groups yet" with "Create Group" FAB.
  - When online, fetch and populate cache automatically.
  - Never show stuck loader or blank screen.

**Why it's instant:** SQLite reads ~1-5ms (L2 cache), Firestore ~100-500ms. Cache-first keeps UI at 60 FPS.

**Avoided anti-patterns:** No blank screen (#6 Generic fallback with actionable UI), informative offline banner (#3), no blocking network requests.

---

**EC-SH3 — "View Group Details & Calculate Free Blocks Offline"**

**Context change:** User taps a group from the list while offline, views member availability, and system calculates common free time slots.

**System reaction:**
- **Fetch from local cache:**
  - Group data: `_db.groupDao.getGroupById(groupId)` (SQLite).
  - Member list: `_db.groupMemberDao.getMembersForGroup(groupId)`.
  - Member schedules: `_db.memberScheduleDao.getScheduleForUser(userId)` (30-min TTL cache).
- **Render immediately:** Group Detail screen appears instantly with cached data (~5-10ms).
- **Display staleness warning:** OfflineBanner shows "Offline - data may be outdated".
- **Calculate free blocks (local computation):**
  - Call static method `SharedRepository.calculateGroupFreeBlocks(memberEvents, ...)` with params:
    - `intervalMinutes`: 30 (configurable)
    - `weekdays`: [1,2,3,4,5] (Mon-Fri)
    - `startHour`: 6, `endHour`: 21 (6 AM - 9 PM)
  - If >10 members, spawn background isolate via `compute()` (avoid UI jank, ~50-100ms).
  - Perform overlap detection using `_overlaps()` helper (N × D × H × I comparisons).
  - Return `List<Map<String, dynamic>>`: `{weekday, startHour, startMinute, endHour, endMinute, freeMembers}`.
  - Convert to `FreeBlock` models with `TimeOfDay` for UI.
- **Cache results:** Store in `free_blocks` table with `calculatedAt` timestamp (L3 cache).
- **Render availability grid:** Color-coded calendar cells show free/busy slots (instant, no network).
- **Invalidation:** Recalculate if cache >30 min old or member schedule changes.

**Why it works offline:** All computation is local; member schedules pre-cached from previous online sessions. Background isolate keeps UI at 60 FPS.

**Avoided anti-patterns:** No blocked UI (#1), instant calculation with shimmer skeleton during compute, clear staleness warning (#3).

---

**EC-SH4 — "Member Selection with User Lookup (Hybrid Online/Offline)"**

**Context change:** User taps "Agregar miembros" in group creation/edit form, system needs to show available users for selection.

**System reaction:**
- **Call `SharedRepository.getAllUsers()`:**
  - **If online:** Fetch from Firestore `users` collection (~200-500ms), cache in local `cached_users` table (1-hour TTL) using batch insert, return list.
  - **If offline:** Serve from cached `cached_users` table (populated during previous online sessions, ~5ms).
  - **If no cache (first run offline):** #6 Generic Fallback → show "Connect to internet to search users" with Retry button (no blank/stuck screen).
- **Display user picker:** Search/filter functionality works entirely from cache (instant).
- **Email→UID conversion:** When saving group:
  - `_emailsToUids()` helper uses cached users: `users.firstWhere((u) => u.email == email).id`.
  - Conversion happens in ViewModel before repository call (no network latency).
  - Firestore groups store member UIDs (internal), but UI shows emails (user-friendly).
- **Cache refresh:** User list automatically cached when fetched, refreshed every time getAllUsers() is called online. Cache has 1-hour TTL managed by UserDao.
- **Member name resolution:** When creating/updating groups offline, system uses 3-tier lookup:
  1. Check CachedUsers table first (fast, ~5ms)
  2. If not cached and online, fetch from Firestore and cache
  3. If offline and not cached, use "User" placeholder
  This prevents "User, User, User" display issues when working offline after previous online sessions.

**Why hybrid approach:** First interaction requires network (user data is dynamic), but subsequent operations use fast local cache. Graceful fallback with clear actionable message.

**Avoided anti-patterns:** No stuck loader (#2), clear "needs connection" message (#3), instant search after cache population.

---

**EC-SH5 — "Background Sync Queue Processing on Reconnect"**

**Context change:** App detects network is back online after period of offline usage with accumulated pending operations (multiple creates/updates/deletes).

**System reaction:**
- **Connectivity detection:** ConnectivityManager fires `onConnectivityChanged` event (using connectivity_plus package).
- **Trigger sync:** SyncService constructor listener calls `syncPendingOperations()` automatically when detecting reconnection with pending items.
- **Startup sync:** On service initialization, if pending operations exist and device is online, immediate sync is triggered.
- **Periodic verification:** Timer-based sync manually re-checks connectivity status before each sync attempt.
- **Fetch pending ops:** Query `sync_queue` table ordered by `createdAt` (FIFO processing ensures causality).
- **Process each operation:**
  - Check `operationType`: 'CREATE', 'UPDATE', or 'DELETE'.
  - Execute corresponding Firestore operation:
    - CREATE: `_firestore.collection('groups').doc(op.documentId).set(payload)`.
    - UPDATE: `_firestore.collection('groups').doc(op.documentId).update(payload)`.
    - DELETE: `_firestore.collection('groups').doc(op.documentId).delete()`.
  - Wrap in `Future.timeout(Duration(seconds: 10))` to prevent hanging.
  - **On success:** Mark local row `synced = true`, delete from `sync_queue`, decrement `pendingOperationsCount`, call `notifyListeners()`.
  - **On failure:** Log error, increment `retryCount`, re-queue with exponential backoff (1s, 2s, 4s, 8s, max 30s, max 10 retries).
- **Real-time UI updates:** ConnectivityIndicator shows progression:
  - "Syncing changes..." (with spinner) → "X operations in queue" → "All synced" (checkmark).
- **Success feedback:** Show snackbar: "X changes synced successfully".
- **Multiple recovery paths:** 
  - Timer-based sync (every 30s when online, with manual connectivity check)
  - Event-based sync (on reconnect via connectivity listener)
  - Startup sync (on service initialization if pending items exist)
  - Manual sync (tap cloud icon in AppBar to force sync)
- **Idempotency:** Client UUIDs + Firestore merge semantics ensure retry safety (no duplicates).

**Why it's robust:** Queue persists across app restarts (SQLite ACID), multiple trigger mechanisms, bounded retries with backoff prevent infinite loops, real-time progress feedback.

**Avoided anti-patterns:** No silent failures (#5 Non-existent result notification), clear progress (#2 Stuck progress), user can trigger manual sync (control), queue survives crashes (#4 Lost content).

## iOS

### Login/ Sign Up (Julian)
We implement one cohesive EC approach around Login (session bootstrap + profile) and Signup (account creation). It covers read-like flows (cached session/profile) and write flows (credential verification, account create), aligned to the deck’s “RECAP of data caching + retrieving strategies” and “Data fetching strategies.”
**Chosen patterns**

* Login - Session profie: #5 Cache-then-Network, show cached session/profile instantly (e.g., last user/email/avatar), then validate the token with the backend and update both cache and UI when the response arrives. This yields fast perceived performance and converges to fresh data
* Login - Session: #3 Network-falling-back-to-Cache — if the device is offline or the validation times out, we keep the last known local state and schedule a re-validation when connectivity returns (avoid blank screens).
* Login - Session: #6 Generic Fallback (first run) — if there’s no cache (first app open on a device), render a clear skeleton with “Retry,” not an empty or blocked view.
* Login - Auth operations: #2 Network-only — verifying credentials requires a server round-trip; we don’t “fake-login” offline. If offline, keep inputs, explain the state, and let the user retry when online.
* Sign up- Account creation: #2 Network-only — creating accounts is non-idempotent and needs server consensus; we preserve the filled form locally and surface a #6 Generic Fallback when offline (no silent failures). After success, fetch profile and #4 Cached-on-network-response to make subsequent screens instant.

**EC Scenarios (what we manage & how the app behaves)**
---
**EC-L1 — “Attempt Login while Offline”**
**Context change:** The user taps Login with no internet.
System reaction: #2 Network-only for actual verification → we don’t authenticate offline. If biometrics + cached profile exist, we can unlock a limited offline UI (read-only cached content) while queueing a background session validation for when connectivity returns. Clear message + Retry; no stuck loaders. (avoid anti-patterns: Blocked app, Stuck progress and Non-informative message).
---
**EC-L2 — “Open Login with Connection”**
**Context change:** The user opens login with internet available.
**System reaction:** #5 Cache-then-Network → show cached session/profile immediately; validate token; update cache + UI on response.
---
**EC-L3 — “Open Login without Connection”**
**Context change:** The user is offline.
**System reaction:** #3 Network-falling-back-to-Cache → show cached session/profile; schedule re-validation when back online; display an informative offline banner (avoid anti-pattern  Non-informative message).
---
**EC-L4 — “First Launch, No Cache”**
**Context change:** First app open on a device, no cached identity/profile, and no internet.
**System reaction:** #6 Generic Fallback → show a minimal placeholder and a Retry button (not a blocked or empty app). When online, fetch and fill the cache. (Avoid anti-pattern Lost content).
---
**EC-SU1 — “Attempt Signup while Offline”**
**Context change:** The user fills the signup form but has no internet.
**System reaction:** #2 Network-only → do not attempt local account creation. Preserve the draft locally and surface #6 Generic Fallback with a clear explanation + Retry. (Avoid anti-patterns Blocked app, Stuck progress, Non-informative messag and Non-existent result notification).
---
**EC-SU2 — “Signup with Connection”**
**Context change:** The user submits the form with internet available.
**System reaction:** #2 Network-only to create the account; on success, immediately fetch the initial profile and #4 Cached-on-network-response so the next screens render instantly.

---
### Term / Create Course (Ana)
We implement one simple, cohesive EC strategy around Courses → Add Course and the Course List. It covers write (offline create) and read (list) flows with minimal code, while aligning to the class “RECAP of data caching + retrieving strategies” and “Data fetching strategies.” 

**Chosen Patterns (mapped to the RECAP)**

* **Reads (Course List):** #5 Cache-then-Network — show cached courses immediately, then refresh from network and update both cache and UI when the response arrives. This gives fast perceived performance and still converges to fresh data.  the slide deck recommends #5 as a standard “show cached first, then refresh” approach used by Facebook/Instagram. It avoids empty screens and reduces user wait. 

* **If offline when opening the list:** #3 Network-falling-back-to-Cache — when the network is unavailable, we serve the most recent cached list, then retry the network later. 

* **If we cannot serve anything (first ever launch without cache):** #6 Generic Fallback — show a skeletal/placeholder list with a clear explanation and a Retry action (no “blocked app” or stuck loaders). 

* **Writes (Add Course while offline):** Write-behind + Optimistic UI (store-and-forward). This is the minimal, practical way to support offline creation: we insert locally, mark Pending, enqueue the op, and on reconnect we sync and clear the badge. (This complements the read strategies above.) The course document uses a client ID (UUID) to make retries idempotent.

**Data Fetching Strategies (how and when we refresh)**

* **At launch (background fetch):** when the app starts, we refresh courses in the background (no blocking splash) and merge into cache/UI if newer. 

* **Pull (on user demand):** Pull-to-refresh on the course list triggers a network fetch that also writes back to cache (#4 “cached on network response”). 

* **Expiration policy:** cached courses are considered stale after 30–60 minutes; if expired, we silently fetch in the background and update. (Expiration is part of the recommended strategies.)


**EC Scenarios (what we manage & how the app behaves)**

---
**EC-S1 — “Add Course while Offline”**

**Context change:** The user taps **Add Course** with no internet.

**System reaction:**
- Create locally and mark ** Pending**.
- Persist a **pending operation** in Files (store-and-forward).
- On reconnect, a small worker **drains the queue** (retry with backoff), writes to backend, clears the badge, and updates `updatedAt`.

**Why it’s safe:** client-chosen document ID (**UUID**) ⇒ retries are **idempotent**.

**Avoided anti-patterns:** no app freeze (**#1**), no stuck spinners (**#2**), no generic “error” (**#3**), no **lost work** (**#4**).

---

**EC-S2 — “Open Course List with Connection”**

**Context change:** The user opens the list with internet available.

**System reaction:** **#5 Cache-then-Network** → show cached list immediately; fetch from network; update cache + UI when the response arrives.

---

**EC-S3 — “Open Course List without Connection”**

**Context change:** The user is offline.

**System reaction:** **#3 Network-falling-back-to-Cache** → serve cached list; schedule a background refresh for when connectivity returns. Show a **clear, informative banner** explaining we’re offline (avoid anti-pattern **#3**).

---

**EC-S4 — “First Launch, No Cache”**

**Context change:** First ever app open, no data cached, and no internet.

**System reaction:** **#6 Generic Fallback** → show a **minimal placeholder** and a **Retry** button (not a blocked or empty app). When online, fetch and fill the cache.


### Settings View / OFFLINE MANAGEMENT (Ángel)

Strategies: The Settings View implements comprehensive offline management through a dedicated OfflineManager that monitors network connectivity using NWPathMonitor and provides real-time feedback to users about their connection status. The system automatically caches essential data (assignments, holidays, courses) when online and validates data age to ensure users can work offline for up to 7 days with fresh data. Users can manually trigger cache refresh, view offline data size and age, and clear cached data when needed. The interface provides visual indicators showing whether the app can function offline and displays sync diagnostics including last sync time and pending sync operations.

### Data Synchronization Manager / BACKGROUND SYNC (Ángel)

Strategies: The DataSynchronizationManager implements a sophisticated background synchronization system that automatically detects network connectivity changes and triggers appropriate sync operations. When connectivity is restored, it performs a full sync to ensure data consistency, while background timers execute light syncs every 30 minutes to keep data current. The system maintains a persistent queue of pending sync operations stored in UserDefaults, allowing operations to be retried when connectivity returns. Error handling is graceful, logging failures without breaking the user interface, and the system provides real-time sync status updates to inform users of ongoing operations.

### Hybrid Data Providers / SEAMLESS FALLBACK (Ángel)

Strategies: The HybridDataProviders (Assignment, Course, Holiday) implement a seamless fallback strategy that automatically switches between remote Firebase and local CoreData providers based on user authentication status and network connectivity. When users are logged in and online, data flows through Firebase for real-time synchronization, but when offline or unauthenticated, the system transparently falls back to local storage without requiring any changes to the consuming code. This hybrid approach ensures data availability regardless of connectivity state while maintaining eventual consistency when the network is restored.


### Offline Manager / SMART CACHING (Ángel)

Strategies: The OfflineManager provides intelligent caching capabilities that proactively prepare the app for offline usage by downloading and storing essential data locally. The system continuously monitors network status and data freshness, calculating whether the app can function effectively offline based on cached data age and availability. When going offline, it automatically updates UI elements to inform users of their capabilities, and when connectivity returns, it triggers background data refresh. The manager maintains detailed offline status information including data size estimation, age tracking, and capability assessment to provide users with transparent feedback about offline functionality.

### Assignment Repository / LOCAL-FIRST OPERATIONS (Ángel)

Strategies: The AssignmentRepository implements a local-first approach where operations are cached in memory for immediate UI responsiveness while background synchronization ensures data persistence. The system maintains a local assignments array that serves as a fast-access cache, reducing the need for repeated network calls during user interactions. When fetching assignments, it first checks the local cache before falling back to network requests, and all CRUD operations update both local state and remote storage. The repository includes intelligent sorting and filtering mechanisms that work entirely from cached data, ensuring smooth user experience even during network interruptions.

### Notification Service / QUEUE MANAGEMENT (Ángel)

Strategies: The NotificationService implements sophisticated queue management for scheduling and tracking notifications across different connectivity states. The system maintains debouncing mechanisms to prevent duplicate notifications and stores notification scheduling state in UserDefaults for persistence across app launches. Notifications are scheduled based on pending assignments and sync status, with automatic cleanup when conditions change. The service includes fallback strategies for when notifications cannot be delivered immediately, queuing them for later delivery when system conditions improve.


### App Initialization / GRACEFUL STARTUP (Ángel)

Strategies: The main app initialization process implements graceful startup strategies that handle various connectivity scenarios during launch. The system includes timeout mechanisms to prevent hanging during network-dependent initialization tasks and continues app launch even if some initialization steps fail. When users are logged in and online, the app proactively prepares offline data and starts background sync services, but when offline, it gracefully degrades to cached data without blocking the user interface. The initialization process is designed to be resilient, ensuring users can always access the app regardless of their connectivity state at launch time.


</details>

<details>
<summary><h1> Local Storage </h1></summary>
<be>

## Android

### Sign-in/ local Storage (Sebastián Contreras Salazar):
On Android we followed a storage memory tree by separating sensitive secrets from lightweight preferences: the offline-auth verifier (salted PBKDF2-HMAC-SHA256 + salt + iterations + last-online timestamp) is stored in SecureStorage (Android Keystore → Local › Private › App-specific), while user settings (theme, toggles, etc.) live in SharedPreferences (Local › Private › Preferences). Our domain data continues in Drift/SQLite (Local › Private › DB) and identity/data truth remains in Firebase remotely. This layout keeps secrets in the secure bucket, preferences fast and private, and the DB as the local source of truth—fully aligned with the course storage diagram.

### Shared Calendars & Group Detail / LOCAL-FIRST WITH DRIFT (Fabrizio)

**Storage Architecture:**

On Android/Flutter, we implement a comprehensive local-first architecture using **Drift (SQLite)** as the persistent source of truth, following the course's storage memory tree: **Local › Private › DB (SQLite)**. All domain data (groups, members, schedules, sync operations) is stored in app-specific private SQLite database files, ensuring data privacy and offline access.

**Data Access Patterns:**

* **DAO (Data Access Object) Pattern:** Each table has a dedicated DAO class (`GroupDao`, `UserDao`, `MemberScheduleDao`, `SyncDao`, etc.) generated by Drift with type-safe queries.
* **Repository Pattern:** `SharedRepository` abstracts DAOs and Firestore, providing unified API: `getGroupsForUser()`, `createGroup()`, etc.
* **3-Tier User Lookup:** When resolving member names for groups:
  1. **Cache-first:** Check `CachedUsers` table via `UserDao.getCachedUser(uid)` (~5ms)
  2. **Firestore fallback:** If not cached and online, fetch from `users` collection and cache via `UserDao.cacheUser()` 
  3. **Placeholder:** If offline and not cached, use "User" as temporary placeholder
  This pattern prevents "User, User, User" issues when working offline after previous online sessions.
* **Import Aliasing:** To avoid name collisions between Drift table classes and domain models, we use:
  ```dart
  import '../local/database/app_database.dart' as db;
  import '../../models/group_model.dart' as models;
  ```
  - `db.Group` = Drift table class, `models.Group` = domain model class.
  - Conversion methods: `_groupFromDb(db.Group)` → `models.Group`, `_groupToDb(models.Group)` → `db.GroupsCompanion`.

**Data Synchronization:**

* **On Network Response (#4 Cached-on-network-response):** When Firestore operations succeed, we immediately write back to SQLite to keep cache fresh. Example: After creating a group online, we insert/update the local `groups` row with `synced = true`.
* **Sync Queue Persistence:** The `sync_queue` table survives app restarts, crashes, and device reboots (SQLite ACID guarantees), ensuring no data loss for offline operations.
* **Conflict Resolution:** Last-write-wins strategy using `updatedAt` timestamps; Firestore writes include client timestamp for server-side comparison.

**Data Lifecycle:**

* **Cache Invalidation:** Member schedules have 30-minute TTL; if `cachedAt` + 30min < now, trigger background refresh when online. Free blocks are invalidated when any member's schedule changes (detected via `updatedAt` comparison).
* **Soft Deletes:** Groups use `deleted = true` flag instead of hard deletes, allowing undo and proper sync (Firestore document deleted on sync, local row purged after confirmation).
* **Cleanup:** Old cache entries (>7 days) are purged on app startup using batch `DELETE` queries with `WHERE cachedAt < ?` predicates.

**Storage Location (Storage Memory Tree Mapping):**

* **SQLite database files:** Stored in `Local › Private › App-specific` directory (Android: `/data/data/com.isis3510.aceup_clean/databases/app_database.db`, iOS equivalent).
* **Firestore (remote):** Truth source for authoritative data, accessible via authenticated network requests.
* **No SharedPreferences/UserDefaults for domain data:** We keep preferences (theme, settings) in SharedPreferences, but all Shared functionality data lives in SQLite for query efficiency and ACID guarantees.

**Why This Approach:**

- **Offline-First Performance:** SQLite reads are ~1-5ms (vs. Firestore 100-500ms over network), making UI instant.
- **ACID Transactions:** Group + member insertions wrapped in Drift transactions ensure consistency.
- **Query Flexibility:** Complex queries (e.g., "groups with >3 members" or "free blocks on Tuesdays") are fast with SQL indexes.
- **Data Privacy:** All data stays in app-private sandbox; no external storage leaks.
- **Resilience:** Store-and-forward queue in SQLite ensures no data loss during connectivity gaps.


## iOS

### Login / Local Storage (Julian).
In the AceUp-Swift project, login state is persisted with a clear split of responsibilities: UserDefaults holds only non-sensitive session context for instant UI boot (the last signed-in email, a “remember me”/biometrics flag), while the Keychain—accessed through the project’s biometric store—keeps sensitive material (the refresh/session token or, in the current build, the credential bundle gated by Face ID/Touch ID). A reactive published view model reads these hints at cold start to render the screen immediately and writes safe fields back to UserDefaults via strongly typed keys and default fallbacks whenever properties change. On successful authentication (or token refresh), the secure store updates the Keychain entry; on profile refresh, the lightweight snapshot in UserDefaults is updated so subsequent launches feel instant. Plaintext passwords are never written to UserDefaults, and Keychain reads require local authentication when biometrics are enabled. Logging out clears in-memory session state; if the user disables biometrics or chooses “Forget this device,” the app removes the Keychain entry alongside the related UserDefaults flags so the next launch starts clean.

### Signup / Local Storage (AceUp-Swift).
Signup uses local storage only to preserve non-sensitive form progress and keep onboarding resilient under flaky connectivity. The SignUpViewModel binds inputs with published and persists a minimal set of fields to UserDefaults—for example the email, country/locale choice, Terms-of-Service acceptance, and the current step index—using strongly typed keys and safe defaults so the user can resume without retyping if the app is backgrounded or the network drops. Secrets are not persisted during signup: the password remains in memory until submission, and nothing sensitive is exported or written outside the app sandbox. On successful account creation the flow clears the signup.* keys, while cancellations offer a clean slate on the next open. This approach gives the form instant, reliable state restoration on device, yet keeps server-verified creation authoritative and secure once connectivity is available.

### Settings / USER PREFERENCES MANAGEMENT (Ángel)

Strategies: The Settings implementation utilizes UserDefaults as the primary local storage mechanism for user preferences, employing a reactive @Published property pattern that automatically persists changes to disk upon value modification. The system stores configuration data including theme preferences, notification settings, country selection, sync frequency, and feature toggles using strongly-typed keys with fallback default values. Export and import functionality is implemented through JSON serialization to the device's documents directory, allowing users to backup and restore their complete preference configurations across app installations.

### Assignments / CORE DATA PERSISTENCE (Ángel)

Strategies: The Assignments feature implements a sophisticated Core Data persistence layer using NSPersistentContainer with automatic merging and conflict resolution through NSMergeByPropertyObjectTrumpMergePolicy. The system employs NSFetchRequest with predicates for user-specific data isolation, NSBatchDeleteRequest for efficient bulk operations, and maintains referential integrity through Core Data relationships between AssignmentEntity, SubtaskEntity, and AttachmentEntity. Entity mapping is handled through extension methods that convert between Core Data entities and domain models, ensuring data consistency across persistence boundaries.

### Shared Calendars / HYBRID STORAGE APPROACH (Ángel)

Strategies: The Shared Calendars feature utilizes a hybrid storage strategy combining CoreDataSharedCalendarDataProvider for local persistence with Firebase synchronization capabilities. The system maintains local copies of calendar groups using SharedCalendarEntity and GroupMemberEntity with automatic fallback to local storage when offline. Data synchronization employs optimistic updates with rollback mechanisms on save failures, and implements cascade deletion for related entities while preserving data integrity through context.save() operations with error handling.


### Holidays / BACKGROUND PERSISTENCE (Ángel)

Strategies: The Holidays feature implements background persistence strategies where API-fetched holiday data is automatically cached to local Core Data storage using CoreDataHolidayDataProvider. The system employs asynchronous save operations that don't block the UI, implements country and year-based data organization using NSPredicate filtering, and provides automatic fallback to cached data when external APIs fail. Data freshness is maintained through user preference synchronization and intelligent cache invalidation based on country selection changes.

### Migration Service / VERSION-AWARE DATA MANAGEMENT (Ángel)

Strategies: The Migration Service implements version-aware local storage management using UserDefaults for tracking app version history and migration states. The system performs automatic data consistency checks, implements progressive migration strategies for Core Data schema evolution, and maintains backward compatibility through version-specific migration handlers. Corrupted data cleanup is achieved through NSFetchRequest queries with orphaned entity detection, and the system provides sample data population for fresh installations while preserving user data integrity across updates.

### Courses / List Courses 

We make this screen offline-first by using SQLite as the local source of truth and a SWR flow: the VM renders immediately from SQLite when the view appears, then refreshes in the background from Firestore and merges the results back into SQLite in a single transaction. The UI observes the DB, not the network, so it updates automatically when rows change. We’ll index queries by (userId, termKey). Data stored per course is the minimal set needed for listing: id, userId, termKey, name, code, credits, instructor, color, semester, year, createdAt, updatedAt. When we fetch the entire term, we “mirror” it locally. 

This approach guarantees the list works and feels instant even without internet, which improves perceived performance and resilience. By centralizing rendering on SQLite, the UI gets consistent ordering and smooth scrolling regardless of network latency. If we add “Add Course offline” later, the list updates automatically because it already listens to local data.

**Steps**

1. Define the table courses and create an index.

2. Implement a LocalRepo with fetchCourses, upsertCourses, and for full-term fetch deleteMissing.

3. In the VM’s onAppear: read from SQLite and render, call refreshCourses in the background.

4. The RemoteRepo queries Firestore by user + term, maps to local models, and returns a batch.

5. The LocalRepo upserts that batch in one transaction and, if we fetched the whole term, deletes rows not returned by the server; update the term’s lastSyncAt in UserDefaults.

6. The view uses a GRDB ValueObservation to auto-re-render when rows change. If refresh fails, we keep the local list and show a small, actionable banner.

</details>


<details>
<summary><h1> Multi-Threading </h1></summary>
<be>

## Android

### Login/Registration (Sebastián Contreras Salazar)
All heavy work runs off the main isolate: PBKDF2 hashing, image decode/compression, and analytics/event flush happen in background tasks (with exponential backoff for uploads), while only navigation and UI binding stay on the main thread. This keeps login/sign-up jank-free, makes retries resilient under flaky networks, and preserves responsiveness even when doing crypto or image processing.

### Shared Calendars & Group Detail / ISOLATE-BASED CONCURRENCY (Fabrizio)

**Flutter/Dart Concurrency Model:**

Flutter uses **isolates** (Dart's lightweight threads) for multi-threading, not traditional threads. All UI code runs on the **main isolate** (equivalent to main thread), while heavy work runs on **background isolates** to avoid jank and maintain 60 FPS frame rate.

**Threading Strategy:**

1. **UI Operations (Main Isolate):**
   - ViewModel state updates (`notifyListeners()` from ChangeNotifier).
   - Widget rebuilds (StatefulWidget `setState()`, Provider `context.watch<>()`).
   - Navigation (`Navigator.push()`).
   - User input handling (button taps, form validation).
   - All these are synchronous and fast (<16ms to maintain 60 FPS).

2. **Database Operations (Background via Drift's async queries):**
   - Drift generates `Future<T>` methods for all queries, which run on a background isolate automatically.
   - Example: `await _db.groupDao.getGroupsForUser(userId)` spawns background work, main isolate is free.
   - Complex queries (joins, aggregations) never block UI.
   - Transactions (`_db.transaction(() async {...})`) are isolated and atomic.

3. **Network Operations (Background via async/await):**
   - Firestore SDK uses internal isolates for HTTP requests.
   - Example: `await _firestore.collection('groups').get()` is non-blocking.
   - Upload/download of large payloads (if any) happens off main isolate.
   - Timeout enforcement: `Future.timeout(Duration(seconds: 10))` prevents hanging.

4. **Heavy Computations (Explicit Background Isolates):**
   - **Free Block Calculation:** The `SharedRepository.calculateGroupFreeBlocks()` method is marked as a **static method** to be callable from any isolate. If member count exceeds threshold (e.g., >10 members), we spawn a compute isolate:
     ```dart
     import 'package:flutter/foundation.dart';
     final blocks = await compute(
       _calculateFreeBlocksIsolate,
       {
         'memberEvents': memberEvents,
         'intervalMinutes': 30,
         'weekdays': [1,2,3,4,5],
         'startHour': 6,
         'endHour': 21,
       },
     );
     ```
   - The `compute()` function creates a new isolate, runs the calculation, and returns the result via message passing (no shared memory).
   - **Why:** Analyzing 10+ schedules with 30-min intervals over 5 days = ~2,000 time slot comparisons, can take 50-100ms on main isolate → causes frame drops. Background isolate keeps UI at 60 FPS.

5. **Sync Queue Processing (Background Task with Timeouts):**
   - SyncService runs `syncPendingOperations()` on a background isolate to avoid blocking UI during bulk syncs.
   - Timer-based sync (`Timer.periodic(Duration(seconds: 30))`) creates background tasks automatically.
   - Each Firestore write is wrapped in `Future.timeout()` to prevent hanging:
     ```dart
     await _firestore
       .collection('groups')
       .doc(op.documentId)
       .set(data)
       .timeout(Duration(seconds: 10));
     ```
   - If timeout occurs, operation is re-queued with exponential backoff (1s, 2s, 4s, 8s, max 30s).

**Concurrency Patterns:**

* **async/await for Sequential Operations:** When order matters (e.g., create group → add members → fetch details), we use `await` to chain operations, but each awaited call releases the main isolate.
  ```dart
  final group = await _repository.createGroup(name, members); // Releases main isolate
  await _repository.addMemberToGroup(group.id, userId);        // Releases main isolate
  notifyListeners();                                            // Back on main isolate
  ```

* **Future.wait() for Parallel Operations:** When fetching multiple independent resources (e.g., schedules for 5 members), we use `Future.wait()` to parallelize:
  ```dart
  final schedulesFutures = memberIds.map((id) => 
    _firestore.collection('users').doc(id).collection('events').get()
  );
  final snapshots = await Future.wait(schedulesFutures); // All fetch concurrently
  ```
  This reduces total wait time from 5×200ms = 1s to ~200ms (limited by slowest member).

* **Stream Processing for Real-Time Updates:** When listening to Firestore snapshots, streams run on background isolates:
  ```dart
  _firestore.collection('groups').snapshots().listen((snapshot) {
    // This callback runs on background, UI updates via setState/notifyListeners
  });
  ```

**Thread Safety:**

* **Drift Database:** Thread-safe by design; concurrent reads are allowed, writes are serialized internally.
* **ChangeNotifier:** Not thread-safe; we always call `notifyListeners()` from main isolate using `WidgetsBinding.instance.addPostFrameCallback()` if needed.
* **No Shared State:** Isolates don't share memory; data is passed via message serialization (JSON, primitives only).

**Performance Monitoring:**

* We track isolate performance using Flutter DevTools Timeline:
  - UI frames should stay under 16ms (60 FPS target).
  - Database queries logged with timestamps to detect slow queries (>50ms).
  - Free block calculation logged: "Calculated 47 blocks for 8 members in 32ms (background)".

**Avoided Anti-Patterns:**

- **No Long-Running Work on Main Isolate:** Heavy computations (free blocks, batch syncs) are offloaded via `compute()` or async queries.
- **No Blocking UI for Network:** All Firestore calls are `async`, UI shows loading indicators or cached data, never freezes.
- **Timeout Enforcement:** No infinite waits; all network operations have 10-30s timeouts with retry logic.
- **Graceful Degradation:** If background isolate fails (rare), we fall back to cached data and show error banner, app remains functional.

## iOS
### LoginView / Multi-Threading (Julian).
Login work is coordinated with Swift Concurrency so that the UI stays strictly on the main thread while network and I/O run off the main thread. The LoginViewModel is annotated and used from the main actor for UI-safe state updates (isLoading, error text, navigation flags), and the actual authentication runs inside Task { ... } so the call to the auth service (Firebase/URLSession under the hood) suspends without blocking the event loop. Key steps that touch disk or security services—loading or saving secure credentials in the Keychain, refreshing tokens, and emitting analytics identifiers—are dispatched to background tasks (e.g., a detached Task or a private DispatchQueue) and only the final state transitions come back to @MainActor. Biometric unlock follows the same pattern: LAContext evaluation is initiated from the UI, the Keychain read executes off the main thread, and the result is marshaled back to the main actor to toggle the UI or start the network sign-in. Timeouts and cancellation are enforced at the task level so a slow connection cannot hold the spinner indefinitely; if the view disappears, pending work is cancelled to prevent leaked tasks. This division—UI on main, network/I/O on background, and explicit main-actor hops for rendering—follows the course guidance for avoiding GUI lag and ANR-like freezes in mobile apps by never running costly work on the main thread

### SignUpView / Multi-Threading (Julian).
Signup uses the same concurrency contract: validation and small, synchronous checks run on the main actor for instant feedback, while the account-creation round-trip and profile bootstrap execute in background tasks. When the user taps Create, the view model starts an async task that calls the auth backend without blocking the UI; a bounded timeout guards the request so progress indicators remain responsive. On success, any follow-up I/O—writing the initial profile document, persisting safe local hints, or scheduling an email-verification check—is performed off the main thread, and only the resulting state (didComplete, success message, navigation) returns to @MainActor. If connectivity is poor, the task cooperatively cancels or times out, the UI sheds the spinner, and the user can retry without the app stalling. By funneling all UI mutations through the main actor and delegating network/disk work to background executors, the signup flow preserves frame rate and touch responsiveness under load, in line with the multi-threading best practices highlighted in the class material.

### Data Synchronization Manager / ASYNC COORDINATION (Ángel)

Strategies: The DataSynchronizationManager implements sophisticated multi-threading coordination using @MainActor for UI-safe state management combined with dedicated background queues for network operations. It employs a custom DispatchQueue labeled "DataSyncNetworkMonitor" for network monitoring operations while ensuring all UI updates happen on the main thread through Task { @MainActor in } blocks. The system uses Timer-based background scheduling that creates async Tasks for periodic synchronization, allowing network operations to run concurrently without blocking the user interface. Network state changes trigger automatic background sync operations using Task blocks that maintain thread safety while performing data synchronization tasks.

### Today Insights Analytics / STRUCTURED CONCURRENCY (Ángel)

Strategies: The TodayInsightsAnalytics service leverages Swift's structured concurrency using withTaskGroup to perform multiple analytics calculations concurrently. The system creates child tasks for different analytics operations (progress analysis, workload prediction, productivity scoring, collaboration opportunities) that run simultaneously while maintaining proper error handling and resource management. All tasks are coordinated under a single parent task group, ensuring that the insights generation completes efficiently while allowing individual analytics components to execute in parallel without blocking each other.

### Assignment Repository / MAIN ACTOR ISOLATION (Ángel)

Strategies: The AssignmentRepository uses @MainActor class-level isolation to ensure all repository operations maintain thread safety for UI updates while allowing async database operations to run on background threads. The repository implements async/await patterns for all CRUD operations, enabling non-blocking data access while automatically marshaling results back to the main thread for UI consumption. The system uses local caching strategies where database operations are performed asynchronously but UI state updates are immediately available through published properties that automatically notify SwiftUI views of data changes.


### Offline Manager / NETWORK MONITORING CONCURRENCY (Ángel)

Strategies: The OfflineManager implements dual-threaded architecture with network monitoring on a dedicated background queue ("OfflineManagerNetwork") while maintaining UI state on the main actor. It uses NWPathMonitor with custom queue isolation for network status detection, ensuring network operations don't block the UI thread. When network status changes are detected, the system uses Task { @MainActor in } blocks to safely update published properties and trigger UI updates. The manager coordinates background data caching operations with foreground UI feedback through careful thread boundary management.


### Assignment ViewModels / ASYNC TASK COORDINATION (Ángel)

Strategies: Assignment-related ViewModels employ Task-based async coordination for all data operations while maintaining @MainActor conformance for UI safety. The system uses async method chains where repository calls are made asynchronously but UI state updates are immediately reflected through published properties. Background operations like workload analysis and notification scheduling are coordinated through Task blocks that ensure proper completion ordering without blocking user interactions. Error handling is managed through async/await patterns that allow graceful failure recovery while maintaining UI responsiveness.

### UI Integration / DISPATCH QUEUE COORDINATION (Ángel)

Strategies: UI components use strategic DispatchQueue.main.asyncAfter coordination for user interaction debouncing and delayed state updates. Button interactions and notification scheduling employ guard statements and temporary state flags to prevent race conditions during async operations. The system uses defer blocks within Task contexts to ensure proper cleanup and state reset regardless of operation success or failure. UI feedback operations are carefully timed using background queue scheduling while maintaining main thread safety for all UI updates and user interaction handling.


### App Initialization / TIMEOUT AND TASK GROUP MANAGEMENT (Ángel)

Strategies: The main app initialization implements sophisticated timeout management using withThrowingTaskGroup for coordinated startup operations. The system creates multiple concurrent initialization tasks (authentication check, migration services, offline data preparation) with a timeout mechanism that prevents hanging during app launch. Background processes are properly managed with task cancellation and resource cleanup, while UI initialization is carefully coordinated to prevent race conditions during app startup. Memory warning monitoring is implemented as a separate background task that runs concurrently with other initialization operations.


### Core Data Providers / BACKGROUND CONTEXT ISOLATION (Ángel)

Strategies: Core Data operations use dedicated background context management through PersistenceController's performBackgroundTask method wrapped in async/await using withCheckedContinuation. The system isolates database writes to background contexts while ensuring thread-safe data access patterns. Batch operations and complex queries are performed on background threads with results marshaled back to the main context for UI consumption. The providers implement async protocols that abstract away the threading complexity while ensuring data consistency across context boundaries.

### Planner / Coroutine with a dispatcher (Ana)

**What we’ll do:** For the Subjects list screen, we start a short-lived task tied to the screen’s lifecycle that (a) paints from SQLite without leaving the main thread blocked, then (b) hops to a background QoS for I/O refresh, and finally (c) returns to main to update the view. This maps the “dispatcher” concept to iOS as main vs. background QoS queues.

**Why:** The slides emphasize that long work must leave the main thread to prevent GUI lag; we use worker threads for the heavy parts and keep UI work on main.

**Decisions:** UI changes only on main; network/DB on utility/background; short tasks, no orphan work; errors surfaced non-blocking (banner/toast). 



### Planner / Multiple coroutines nested with Input/Output (Ana)

**What we’ll do:** We run a small pipeline: I/O (fetch) → CPU (normalize/sort) → I/O (upsert) → UI update. Each stage clearly defines its input (previous stage’s result) and output (data for the next stage). All non-UI stages execute off-main; only the final paint touches the main queue.

**Why:** The deck’s “general strategy” is to keep lengthy tasks off the main thread and to use background workers for I/O/CPU. This staged pipeline prevents the main queue from stalling while still making progress and reporting results back to UI at the end. 

**Decisions:** Explicit stage boundaries; background QoS for I/O/CPU; propagate errors forward; if a stage fails, we keep last known local data and show an action to retry. 


### Planner/ One input/output and one on main (Ana)

**What we’ll do:** We use the canonical pattern: do the heavy work off-main (e.g., compute small “badge” summaries or read a batch from SQLite), then update the view on main. No step blocks the main queue.

**Why:** This is the simplest and most robust split endorsed by the slides: worker threads handle the heavy lifting; the main thread is reserved for UI updates. It ensures responsiveness even on slow devices or poor networks. 

**Decisions:** Background QoS for the worker; only minimal, atomic state changes on main; cancel or ignore results if the screen is no longer visible (to avoid leaked work). 

### Planner / Task results (Ana)

**What we’ll do:** We run local and remote work in parallel—for example, read SQLite and fetch Firestore concurrently—then combine results once both finish. If the remote fails, we keep the local data and show a non-blocking notice; if both succeed, we merge and refresh the screen.

**Why:** The slides present asynchronous execution and futures/promises to avoid blocking and to aggregate results; running independent tasks concurrently reduces perceived latency and aligns with the “don’t block main” rule. 

**Decisions:** Parallel work only for independent operations; bounded lifetimes (scoped to the screen); deterministic merge policy; timeouts and graceful degradation when one branch fails.

</details>


<details>
<summary><h1> Caching </h1></summary>
<be>

## Android

### Registration, avatars, and settings(Sebastián Contreras Salazar)
The registration flow now caches avatars: selected images are down-scaled, compressed, and cached so previews are instant and retries don’t re-encode/re-upload; Settings reuses the same cached bitmap for sub-50 ms re-renders. After a successful online sign-in we also persist user settings to SharedPreferences to bootstrap the UI offline without prompts. Cache entries are refreshed on successful network responses and cleaned on logout/password change so the view always converges to fresh data when connectivity returns. Also, the burger menu includes a new Settings entry that shows the user avatar loaded from the image cache (with a graceful placeholder and offline tolerance); tapping opens profile/preferences where changes are written atomically to SharedPreferences and reflected immediately in the UI. This gives a snappy, consistent experience on revisits and during poor connectivity, with the avatar and settings always available from local storage.

### Shared Calendars & Group Detail / MULTI-LAYER CACHING STRATEGY (Fabrizio)

**Caching Architecture:**

We implement a **3-tier caching strategy** combining in-memory, persistent, and computed caches for optimal performance:

1. **L1 Cache (In-Memory):** Fast access, volatile (cleared on app restart).
2. **L2 Cache (SQLite):** Persistent, survives restarts, queryable.
3. **L3 Cache (Computed Results):** Expensive calculations stored in L2, invalidated on data changes.

**Tier 1 - In-Memory Caching (ViewModel Layer):**

* **Purpose:** Avoid redundant database queries within the same session for frequently accessed data.

* **Implementation:**
  - `SharedViewModel` maintains a `List<models.Group> _cachedGroups` field.
  - On first `fetchGroups()`, we query SQLite, populate `_cachedGroups`, and return.
  - On subsequent calls within the same session, we return `_cachedGroups` immediately (~0ms).
  - Cache is invalidated on any write operation (`addGroup()`, `updateGroup()`, etc.) by setting `_cachedGroups = null`.

* **Example:**
  ```dart
  class SharedViewModel extends ChangeNotifier {
    List<models.Group>? _cachedGroups;
    
    Future<void> fetchGroups() async {
      if (_cachedGroups != null) {
        print('📦 Returning in-memory cached groups (${_cachedGroups!.length})');
        return; // UI already has data via notifyListeners
      }
      
      _cachedGroups = await _repository.getGroupsForUser(userId);
      notifyListeners();
    }
    
    Future<void> addGroup(String name, List<String> memberEmails) async {
      await _repository.createGroup(name, memberEmails);
      _cachedGroups = null; // Invalidate cache
      await fetchGroups();   // Refresh from L2 (SQLite)
    }
  }
  ```

* **Why:** Screen transitions (e.g., Shared → Group Detail → back to Shared) don't re-query SQLite, instant UI.

**Tier 2 - SQLite Persistent Caching (Repository Layer):**

* **Purpose:** Long-term storage of Firestore data for offline access and fast queries.

* **Tables:**
  - `groups`: Caches group documents with sync status (`synced` flag).
  - `group_members`: Caches membership relationships.
  - `member_schedules`: Caches user calendar events with 30-minute TTL.
  - `free_blocks`: Caches computed availability results (see Tier 3).

* **Cache Population:**
  - On successful Firestore fetch, we `upsert` (insert or replace) rows in SQLite:
    ```dart
    Future<void> _cacheGroup(models.Group group) async {
      await _db.groupDao.insertGroup(
        db.GroupsCompanion.insert(
          id: group.id,
          name: group.name,
          ownerId: group.ownerId,
          memberIds: jsonEncode(group.memberIds),
          createdAt: group.createdAt.millisecondsSinceEpoch,
          updatedAt: group.updatedAt.millisecondsSinceEpoch,
          synced: true,
        ),
      );
    }
    ```
  - Drift's `insertGroup()` uses `INSERT OR REPLACE` SQL, ensuring no duplicates.

* **Cache Reads:**
  - Repository always reads from SQLite first (`_db.groupDao.getGroupsForUser(userId)`).
  - If empty and online, fetch from Firestore, populate cache, return results.
  - If offline, return cached data (may be stale, indicated by UI banner).

* **Cache Freshness:**
  - Each row has `updatedAt` timestamp (Unix millis).
  - Background refresh triggered every 5 minutes when online: `if (now - cachedAt > 5min) { backgroundFetch(); }`.
  - Manual refresh via pull-to-refresh gesture: clears cache, fetches fresh, re-populates.

* **Cache Size Management:**
  - Old cache entries (>7 days) purged on app startup: `DELETE FROM member_schedules WHERE cachedAt < ?`.
  - User-initiated cache clear in Settings: truncates all tables except `sync_queue`.

**Tier 3 - Computed Result Caching (Free Blocks):**

* **Purpose:** Avoid recalculating expensive group availability on every screen visit.

* **Algorithm Cost:** For N members, D days, H hours, I intervals: `O(N × D × H × I)` comparisons.
  - Example: 10 members × 5 days × 15 hours × 2 intervals/hour = 1,500 comparisons (~50-100ms).

* **Caching Strategy:**
  1. Calculate free blocks using `SharedRepository.calculateGroupFreeBlocks()` (see Multi-Threading section for background isolate).
  2. Store results in `free_blocks` table: `(groupId, weekday, startHour, startMinute, endHour, endMinute, freeMembers, calculatedAt)`.
  3. On subsequent visits, check if cache exists and is fresh:
     ```dart
     final cached = await _db.freeBlockDao.getBlocksForGroup(groupId);
     if (cached.isNotEmpty && (now - cached.first.calculatedAt < 30.minutes)) {
       return cached; // Use cached results
     }
     ```
  4. Recalculate if:
     - Cache is older than 30 minutes.
     - Any member's schedule changed (detected via `member_schedules.updatedAt` comparison).
     - User manually refreshes.

* **Cache Invalidation:**
  - When a member's schedule updates (new event, edit, delete), we delete cached blocks:
    ```dart
    await _db.freeBlockDao.deleteBlocksForGroup(groupId);
    ```
  - GroupDetailViewModel detects invalidation and triggers background recalculation.

* **UI Feedback:**
  - While recalculating, show shimmer skeleton for availability grid.
  - When cached results load, grid renders instantly (~5ms).

**Caching for User Lookup (getAllUsers):**

* **Problem:** Fetching all users from Firestore on every group creation is slow (200-500ms) and member names show as "User" when offline.
* **Solution:** Cache user list in SQLite `cached_users` table with 3-tier lookup pattern:
  - Columns: `uid`, `nick`, `email`, `avatarPath`, `cachedAt`.
  - **Tier 1 (Cache-first):** When creating/updating groups, check `CachedUsers` table first via `UserDao.getCachedUser(uid)`.
  - **Tier 2 (Firestore):** If not cached and online, fetch from Firestore and cache via `UserDao.cacheUser()`.
  - **Tier 3 (Placeholder):** If offline and not cached, use "User" placeholder.
  - Populated when `getAllUsers()` is called, batch-cached using `UserDao.cacheUsersBatch()` for efficiency.
  - Search/filter operations work entirely from cache (instant).
  - 1-hour TTL managed by UserDao, automatically invalidated on expiration.

* **Email→UID Conversion:**
  - `_emailsToUids()` helper function uses cached users: `users.firstWhere((u) => u.email == email).id`.
  - No network calls during group creation/editing (except initial cache population).

**User Caching Flow:**
```
First time (online):
1. User opens member picker → getAllUsers() called
2. Fetch from Firestore → Batch cache via UserDao.cacheUsersBatch()
3. All users cached with 1-hour TTL

Group creation/update (offline):
1. createGroup()/updateGroup() called with member UIDs
2. For each member: UserDao.getCachedUser(uid)
3. If found: Use cached nick/email ✓
4. If not found: Use "User" placeholder (rare if picker was used)
5. Display correct names in UI even offline
```

## iOS

### LoginView / Caching (Julian).
On the login screen we cache just enough to make the UI feel instant without risking sensitive data. A small in-memory NSCache holds the last profile snapshot (display name, avatar thumbnail keyed by email) so the header paints immediately on cold start, while the network validator runs in the background and refreshes the snapshot on success (responses are written back into cache so subsequent opens are instant). After a successful sign-in, our OfflineManager proactively warms the persistent cache in Core Data: it fetches the user’s assignments, country-aware holidays for the current year, and the course list, tagging each dataset with a freshness timestamp. The cache tracks age with a seven-day threshold and exposes its size and availability; if the app comes online after being offline, a connectivity monitor triggers background refresh to reconcile deltas. Users can see status and clear selectively from Settings, while the login view itself always prefers the fast in-memory snapshot and gracefully converges to fresh data when the network returns.

### SignUpView / Caching (Julian).
During signup we cache only non-sensitive, high-leverage resources to keep the flow resilient and snappy. Static assets needed by the form—such as the country list, localized policy/ToS content, and any small artwork—are cached up front (in-memory with NSCache for tiny visuals and on disk via Core Data for structured reference data), so users can complete the form smoothly even on flaky connections. Once the account is created and the session is established, the same proactive caching routine used after login kicks in: assignments, country-based holidays, and courses are synchronized in the background and stored with a 7-day freshness policy, with automatic refresh on connectivity changes and selective clearing controls in Settings. This keeps the first post-signup experience fast, provides meaningful offline readiness from the very first session, and ensures the cache converges to truth without blocking the UI.

### Offline Manager / PROACTIVE DATA CACHING (Ángel)

Strategies: The OfflineManager implements a sophisticated proactive caching strategy that automatically prepares essential data for offline usage when the user is logged in and online. The system caches assignments, holidays for the current year based on user's selected country, and course information using CoreData as the persistent storage layer. The cache includes intelligent data age validation with a 7-day freshness threshold, automatic size calculation for cached data, and selective cache clearing capabilities. The strategy includes network state monitoring to trigger cache updates when connectivity is restored and provides users with detailed cache status information including data size, age, and availability metrics.

### Assignment Repository / IN-MEMORY CACHE WITH PERSISTENCE FALLBACK (Ángel)

Strategies: The AssignmentRepository employs a multi-layered caching approach with an in-memory cache as the primary fast-access layer and persistent storage as fallback. When fetching assignments by ID, the system first checks the local in-memory assignments array for immediate retrieval before falling back to the data provider layer. This strategy provides instant UI responsiveness while maintaining data consistency through background synchronization. The cache is automatically updated when assignments are created, modified, or deleted, ensuring the in-memory state stays synchronized with the persistent storage layer.

### User Preferences / LIGHTWEIGHT PERSISTENT STORAGE (Ángel)

Strategies: The UserPreferencesManager implements a lightweight caching strategy using UserDefaults for storing user configuration and application state. Each preference change is immediately persisted using property observers, ensuring data consistency across app launches. The system includes comprehensive preference management with export/import capabilities for backup and migration scenarios. The caching strategy supports both simple data types and complex objects through JSON serialization, with automatic fallback to default values when cached data is unavailable or corrupted.

### Holiday Data / API RESPONSE CACHING WITH FALLBACK (Ángel)

Strategies: The HolidayViewModel implements a multi-tier caching strategy that first attempts to fetch fresh data from external APIs, immediately caches successful responses to CoreData for offline access, and provides intelligent fallback to cached data when APIs are unavailable. The system includes background saving operations to avoid blocking the UI thread, comprehensive error handling with graceful degradation, and automatic cache validation based on country and year parameters. The caching strategy ensures users always have access to holiday information regardless of network conditions while maintaining data freshness when possible.

### Data Synchronization Manager / PENDING OPERATIONS CACHE (Ángel)

Strategies: The DataSynchronizationManager maintains a persistent queue of pending synchronization operations using UserDefaults with JSON encoding for cross-session persistence. The cache includes comprehensive metadata for each pending operation including creation timestamps, operation types, and payload data. This strategy ensures that user actions are preserved even when the app is terminated or crashes, allowing for proper synchronization when connectivity is restored. The system provides detailed diagnostics about pending operations and implements efficient batch processing for optimal network usage.

### Terms / ListCourses (Ana)

we’ll use NSCache as an in-memory cache for two small but high-impact artifacts: (1) the sorted IDs array for each (termKey, filter, sort) so switching filters/tabs feels instant, and (2) small rendered badges (color dot + “Credits/Grade”) reused across rows to avoid re-drawing on every cell. NSCache fits perfectly here because it’s fast and simple (O(1) lookups), provides LRU-like auto-eviction under memory pressure that we can tune with countLimit and totalCostLimit, is thread-safe and less crash-prone than a plain dictionary, and doesn’t persist to disk (these are ephemeral UI derivatives). It also plays cleanly with our SQLite SWR flow—SQLite remains the source of truth and NSCache merely removes redundant computation and rendering between interactions.

**Define simple keys Sorted IDs**

**Create one shared cache per type**

* Sorted IDs cache: small countLimit (≈ 50 combos).
* Badges cache: countLimit (≈ 256) and a totalCostLimit (≈ 8 MB).
For images, use a simple “cost” proportional to size (e.g., width × height × 4).

**Use on interaction**
On screen appear or when filter/sort changes:

* Hit → render immediately from cache.
* Miss → read/order from SQLite or draw the badge, store in cache, then render.

**Invalidate when data changes**

* If subjects for the term are added/edited, drop entries for that termKey (or bump key version from v1 to v2).
* If you change the ordering logic, bump the version to refresh all.

**Keep it observable**

* Log a tiny hit/miss counter to verify the effect during viva (you should see near-instant toggles after the first computation).

</details>


<details>
<summary><h1> Ethics Video </h1></summary>
<be>

[YouTube](https://youtu.be/TBWh2EV3AY0)

</details>