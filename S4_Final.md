<details>
<summary><h1>Value Proposition</h1></summary>
<be>

AceUp is a comprehensive academic management platform built specifically for university students, addressing the fragmented and stressful reality of managing academic life. Unlike generic productivity tools or scattered university portals, AceUp consolidates everything students need—semester planning, grade tracking with automatic GPA calculations, assignment management, class schedules, and collaborative calendar sharing—into a single, intuitive mobile experience.

What sets AceUp apart is its offline-first architecture that ensures students can access and update their academic information anytime, anywhere, without relying on constant connectivity. The app delivers instant, personalized insights through intelligent features like weighted grade calculations, workload analysis, and smart assignment suggestions based on upcoming deadlines and course priorities. Students can effortlessly coordinate with peers through shared group calendars that automatically track availability, eliminating the endless "when are you free?" messages.

By combining essential academic tools with collaborative features and leveraging behavioral data to provide timely, context-aware notifications during high-stress periods, AceUp transforms from a simple planner into an indispensable academic companion. The platform's freemium model ensures core functionality remains accessible to all students, while premium features and strategic partnerships with universities and student service providers create sustainable revenue streams. This approach allows AceUp to deliver genuine value to students while building a scalable business around aggregated insights that benefit the broader academic ecosystem—making students more organized, reducing academic stress, and ultimately improving their university experience.

</details>

<details>
<summary><h1>Micro-Optimisation Strategies</h1></summary>
<be>

## Android

<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>1. Registration: Avatar Compression (Sebastián Contreras Salazar)</h1>
<p>When a user selects an avatar, the app must decode, resize/compress, and prepare the image to be uploaded. These operations are CPU-intensive (image decoding, pixel manipulation, encoding), and if executed on the <strong>main isolate</strong>, they compete directly with UI rendering. This results in dropped frames and visible freezes.</p>
<h2>Problem</h2>
<h3>What was happening</h3>
<ul>
<li>
<p><strong>Image decoding and compression were done entirely on the main isolate.</strong></p>
<ul>
<li>
<p>Flutter uses the main isolate to render frames. Any heavy computation blocks UI updates.</p>
</li>
<li>
<p>Decoding an image, generating frames, and converting to PNG is expensive.</p>
</li>
</ul>
</li>
<li>
<p><strong>The compression ran twice</strong>:</p>
<ul>
<li>
<p>Once in <code inline="">onAvatarSelected</code></p>
</li>
<li>
<p>Again in <code inline="">submitRegistration</code></p>
</li>
<li>
<p>Each time, the full decode → frame extract → encode pipeline repeated.</p>
</li>
</ul>
</li>
<li>
<p><strong>UI froze when selecting an avatar</strong>:</p>
<ul>
<li>
<p>The decoding operation created multiple long frames (&gt;16 ms).</p>
</li>
<li>
<p>The user would experience stutter right after selecting an image.</p>
</li>
</ul>
</li>
<li>
<p><strong>No caching mechanism</strong>:</p>
<ul>
<li>
<p>The compressed result wasn't stored reliably.</p>
</li>
<li>
<p>Even if the avatar hadn’t changed, the process repeated during submission.</p>
</li>
</ul>
</li>
</ul>
<h3>Why this caused jank</h3>
<p>Flutter must render frames every 16 ms to maintain 60 FPS.<br>
If decoding takes 40–100 ms, the main isolate is blocked → frames are delayed → visible jank.</p>
<p>Image processing is one of the most common causes of UI stuttering in Flutter apps when not moved to isolates.</p>
<h2>Before (main isolate, duplicated work)</h2>
<pre><code class="language-dart">class RegisterViewModel extends ChangeNotifier {
  File? _avatarFile;
  Uint8List? _compressedAvatarBytes;

  Future&lt;void&gt; onAvatarSelected(File file) async {
    _avatarFile = file;

    final bytes = await file.readAsBytes();
    final codec = await ui.instantiateImageCodec(bytes);

    final frame = await codec.getNextFrame();
    final image = frame.image;

    final byteData =
        await image.toByteData(format: ui.ImageByteFormat.png);
    _compressedAvatarBytes = byteData!.buffer.asUint8List();

    notifyListeners();
  }

  Future&lt;void&gt; submitRegistration() async {
    if (_compressedAvatarBytes == null &amp;&amp; _avatarFile != null) {
      final bytes = await _avatarFile!.readAsBytes();
      final codec = await ui.instantiateImageCodec(bytes);

      final frame = await codec.getNextFrame();
      final image = frame.image;

      final byteData =
          await image.toByteData(format: ui.ImageByteFormat.png);
      _compressedAvatarBytes = byteData!.buffer.asUint8List();
    }

    await _uploadAvatar(_compressedAvatarBytes!);
  }
}
</code></pre>
<h2>Solution</h2>
<h3>What we changed</h3>
<ol>
<li>
<p><strong>Moved all compression work into a background isolate using <code inline="">compute</code></strong></p>
<ul>
<li>
<p>This offloads heavy CPU work to a separate thread.</p>
</li>
<li>
<p>The main isolate remains free to render frames smoothly.</p>
</li>
</ul>
</li>
<li>
<p><strong>Added caching for the compressed avatar</strong></p>
<ul>
<li>
<p>Compression runs only once per selection.</p>
</li>
<li>
<p>If the user proceeds to submit without changing the avatar, the existing buffer is used.</p>
</li>
</ul>
</li>
<li>
<p><strong>Added <code inline="">_isCompressing</code> to inform UI of background activity</strong></p>
<ul>
<li>
<p>Allows displaying a loading indicator during compression.</p>
</li>
<li>
<p>Prevents multiple compression triggers.</p>
</li>
</ul>
</li>
<li>
<p><strong>Designed a dedicated input model for isolate parameters</strong></p>
<ul>
<li>
<p>Isolates require data to be fully serializable.</p>
</li>
<li>
<p>This ensures clean and predictable background execution.</p>
</li>
</ul>
</li>
</ol>
<h3>After (isolates + caching)</h3>
<pre><code class="language-dart">class RegisterViewModel extends ChangeNotifier {
  File? _avatarFile;
  Uint8List? _compressedAvatarBytes;
  bool _isCompressing = false;

  bool get isCompressing =&gt; _isCompressing;

  Future&lt;void&gt; onAvatarSelected(File file) async {
    _avatarFile = file;
    _isCompressing = true;
    notifyListeners();

    _compressedAvatarBytes =
        await compute&lt;_AvatarCompressInput, Uint8List&gt;(
      _compressAvatarInBackground,
      _AvatarCompressInput(
        filePath: file.path,
        maxSize: 512,
        quality: 80,
      ),
    );

    _isCompressing = false;
    notifyListeners();
  }

  Future&lt;void&gt; submitRegistration() async {
    if (_compressedAvatarBytes == null &amp;&amp; _avatarFile != null) {
      _compressedAvatarBytes =
          await compute&lt;_AvatarCompressInput, Uint8List&gt;(
        _compressAvatarInBackground,
        _AvatarCompressInput(
          filePath: _avatarFile!.path,
          maxSize: 512,
          quality: 80,
        ),
      );
    }

    await _uploadAvatar(_compressedAvatarBytes!);
  }
}

class _AvatarCompressInput {
  final String filePath;
  final int maxSize;
  final int quality;

  const _AvatarCompressInput({
    required this.filePath,
    required this.maxSize,
    required this.quality,
  });
}

Future&lt;Uint8List&gt; _compressAvatarInBackground(
  _AvatarCompressInput input,
) async {
  final file = File(input.filePath);
  final bytes = await file.readAsBytes();

  final codec = await ui.instantiateImageCodec(bytes);
  final frame = await codec.getNextFrame();
  final image = frame.image;

  final byteData =
      await image.toByteData(format: ui.ImageByteFormat.png);

  return byteData!.buffer.asUint8List();
}
</code></pre>
<h2>Metrics</h2>
<h3>Before Optimization</h3>

Metric | Value
-- | --
Avg. registration with avatar | ~420–480 ms
Avatar decode + compression (main isolate) | 220–260 ms
Worst frame build | 52 ms
Janky frames > 16 ms | 17–20

<h4>After Optimization</h4>

Metric | Value
-- | --
Avg. registration with avatar | ~260 ms
Avatar decode + compression (main isolate) | 52 ms
Worst frame build | 17 ms
Janky frames > 16 ms | 6

</body></html><!--EndFragment-->
</body>
</html>

# 2. Shared: Parallel Firestore Queries (GroupService) - Fabrizio Corzo

When loading calendar events for group members, the app must fetch academic data from multiple nested Firestore collections (terms → subjects → exams/assignments/classes). These operations are **I/O-bound** (network requests), and if executed **sequentially**, they create massive latency amplification. This results in 6+ second loading times and poor user experience.

## Problem

### What was happening

- **Calendar event loading executed sequential Firestore queries**
  - Flutter awaited each query before starting the next one
  - Network latency compounded linearly with data depth
  - N+1 query pattern created waterfall effect

- **The query pattern scaled poorly**:
  - For 3 terms × 5 subjects × 3 collections = **63 sequential queries**
  - Each query waited for the previous to complete
  - 100ms latency × 63 queries = **6,300ms total loading time**

- **UI blocked during data loading**:
  - GroupDetailViewModel stayed in loading state for 6+ seconds
  - Loading spinner visible throughout entire operation
  - User perceived the app as "frozen"

- **No parallelization strategy**:
  - Nested `for` loops with `await` statements
  - Firestore concurrent query capability unused
  - Each term loaded one at a time, then subjects, then collections

### Why this caused poor UX

Firestore allows concurrent queries with no server-side penalty.  
If loading takes 6,300ms sequentially, but queries are independent, parallelization can reduce this to ~1,150ms → **82% improvement**.

Network I/O is one of the most common causes of perceived slowness in Flutter apps when not parallelized.

## Before (sequential queries, nested loops)

```dart
Future<List<CalendarEvent>> getCalendarEventsForUser(User user, Color color) async {
  List<CalendarEvent> allEvents = [];
  final userId = user.uid;

  try {
    // 1. Load personal events
    final personalEventsSnap = await _firestore
        .collection('users')
        .doc(userId)
        .collection('events')
        .get();
    
    allEvents.addAll(personalEventsSnap.docs.map((doc) {
      final data = doc.data();
      return CalendarEvent(
        id: doc.id,
        title: data['title'] ?? 'No Title',
        startTime: (data['startTime'] as Timestamp).toDate(),
        endTime: (data['endTime'] as Timestamp).toDate(),
        type: EventType.personal,
        ownerId: userId,
        ownerName: user.nickname,
        color: color,
      );
    }));

    // 2. Load academic events - SEQUENTIAL NIGHTMARE
    final termsSnap = await _firestore
        .collection('users')
        .doc(userId)
        .collection('terms')
        .get();
    
    // Sequential loop - blocks for each term
    for (var termDoc in termsSnap.docs) {
      
      // Sequential query for subjects
      final subjectsSnap = await termDoc.reference.collection('subjects').get();
      
      // Sequential loop - blocks for each subject
      for (var subjectDoc in subjectsSnap.docs) {
        final subjectData = subjectDoc.data();
        final subjectName = subjectData['name'] ?? 'Unknown Subject';
        
        // Sequential query for exams
        final examsSnap = await subjectDoc.reference.collection('exams').get();
        allEvents.addAll(examsSnap.docs.map((doc) {
          final data = doc.data();
          return CalendarEvent(
            id: doc.id,
            title: "Exam: ${data['title'] ?? 'Untitled'} ($subjectName)",
            startTime: (data['startTime'] as Timestamp).toDate(),
            endTime: (data['endTime'] as Timestamp).toDate(),
            type: EventType.exam,
            ownerId: userId,
            ownerName: user.nickname,
            color: color,
          );
        }));
        
        // Sequential query for assignments
        final assignmentsSnap = await subjectDoc.reference.collection('assignments').get();
        allEvents.addAll(assignmentsSnap.docs.map((doc) {
          final data = doc.data();
          final dueDate = (data['dueDate'] as Timestamp).toDate();
          return CalendarEvent(
            id: doc.id,
            title: "Assignment: ${data['title'] ?? 'Untitled'} ($subjectName)",
            startTime: dueDate,
            endTime: dueDate.add(const Duration(hours: 1)),
            type: EventType.assignment,
            ownerId: userId,
            ownerName: user.nickname,
            color: color,
          );
        }));

        // Sequential query for classes
        final classesSnap = await subjectDoc.reference.collection('classes').get();
        for (var classDoc in classesSnap.docs) {
          final data = classDoc.data();
          if (data['dayOfWeek'] != null && data['startTime'] != null && data['endTime'] != null) {
            final classEvents = _generateRecurringClassEvents(
              subjectName: subjectName,
              dayOfWeek: data['dayOfWeek'],
              startTimeStr: data['startTime'],
              endTimeStr: data['endTime'],
              classId: classDoc.id,
              userId: userId,
              userName: user.nickname,
              color: color,
            );
            allEvents.addAll(classEvents);
          }
        }
      }
    }

    return allEvents;
    
  } catch (e) {
    return [];
  }
}
```

### Why this caused jank

1. **Waterfall Effect**: Each query waited for the previous one to complete
2. **Network Latency Amplification**: 100ms × 63 queries = 6.3 seconds minimum
3. **UI Blocking**: While queries execute, GroupDetailViewModel is in loading state
4. **Poor User Experience**: Loading spinner visible for 6+ seconds
5. **Battery Drain**: Device radio stays active continuously for 6+ seconds

**Firebase Firestore allows concurrent queries** - we were not utilizing this capability.

---

## Solution

### What we changed

1. **Transformed nested loops into parallel batch operations using `Future.wait()`**
   - This allows multiple Firestore queries to execute concurrently
   - The main isolate waits for all futures to complete, not each one sequentially
   - Network requests happen in parallel, limited only by device network stack

2. **Parallelized at three levels**:
   - **Term level**: All terms load simultaneously
   - **Subject level**: All subjects within a term load simultaneously
   - **Collection level**: Exams, assignments, and classes load simultaneously per subject

3. **Added performance logging with Stopwatch**
   - Measures actual execution time
   - Logs metrics to console for DevTools analysis
   - Provides before/after comparison data

4. **Maintained error handling**
   - Graceful fallback for failed queries
   - Empty list return on errors
   - No breaking changes to API

### After (parallel queries with Future.wait)

```dart
Future<List<CalendarEvent>> getCalendarEventsForUser(User user, Color color) async {
  // Start performance measurement
  final stopwatch = Stopwatch()..start();
  
  List<CalendarEvent> allEvents = [];
  final userId = user.uid;

  DateTime _safeTimestampToDate(dynamic timestamp) {
    return (timestamp as Timestamp? ?? Timestamp.now()).toDate();
  }

  try {
    // 1. Load personal events (unchanged)
    final personalEventsSnap = await _firestore
        .collection('users')
        .doc(userId)
        .collection('events')
        .get();
    
    allEvents.addAll(personalEventsSnap.docs.map((doc) {
      final data = doc.data();
      return CalendarEvent(
        id: doc.id,
        title: data['title'] ?? 'No Title',
        startTime: _safeTimestampToDate(data['startTime']),
        endTime: _safeTimestampToDate(data['endTime']),
        type: EventType.personal,
        ownerId: userId,
        ownerName: user.nickname,
        color: color,
      );
    }));

    // 2. Load academic events - PARALLELIZED
    final termsSnap = await _firestore
        .collection('users')
        .doc(userId)
        .collection('terms')
        .get();
    
    //Parallel execution: Process all terms simultaneously
    final termEventLists = await Future.wait(
      termsSnap.docs.map((termDoc) async {
        final subjectsSnap = await termDoc.reference.collection('subjects').get();
        
        //Parallel execution: Process all subjects in this term simultaneously
        final subjectEventLists = await Future.wait(
          subjectsSnap.docs.map((subjectDoc) async {
            final subjectData = subjectDoc.data();
            final subjectName = subjectData['name'] ?? 'Unknown Subject';
            
            //Parallel execution: Load exams, assignments, and classes simultaneously
            final results = await Future.wait([
              subjectDoc.reference.collection('exams').get(),
              subjectDoc.reference.collection('assignments').get(),
              subjectDoc.reference.collection('classes').get(),
            ]);
            
            final examsSnap = results[0];
            final assignmentsSnap = results[1];
            final classesSnap = results[2];
            
            final List<CalendarEvent> subjectEvents = [];
            
            // Map exams
            subjectEvents.addAll(examsSnap.docs.map((doc) {
              final data = doc.data() as Map<String, dynamic>;
              return CalendarEvent(
                id: doc.id,
                title: "Exam: ${data['title'] ?? 'Untitled'} ($subjectName)",
                startTime: _safeTimestampToDate(data['startTime']),
                endTime: _safeTimestampToDate(data['endTime']),
                type: EventType.exam,
                ownerId: userId,
                ownerName: user.nickname,
                color: color,
              );
            }));
            
            // Map assignments
            subjectEvents.addAll(assignmentsSnap.docs.map((doc) {
              final data = doc.data() as Map<String, dynamic>;
              final dueDate = _safeTimestampToDate(data['dueDate']);
              return CalendarEvent(
                id: doc.id,
                title: "Assignment: ${data['title'] ?? 'Untitled'} ($subjectName)",
                startTime: dueDate,
                endTime: dueDate.add(const Duration(hours: 1)),
                type: EventType.assignment,
                ownerId: userId,
                ownerName: user.nickname,
                color: color,
              );
            }));
            
            // Generate recurring class events
            for (var classDoc in classesSnap.docs) {
              final data = classDoc.data() as Map<String, dynamic>;
              
              if (data['dayOfWeek'] != null && 
                  data['startTime'] != null && 
                  data['endTime'] != null) {
                final int dayOfWeek = data['dayOfWeek'];
                final String startTimeStr = data['startTime'];
                final String endTimeStr = data['endTime'];
                
                final classEvents = _generateRecurringClassEvents(
                  subjectName: subjectName,
                  dayOfWeek: dayOfWeek,
                  startTimeStr: startTimeStr,
                  endTimeStr: endTimeStr,
                  classId: classDoc.id,
                  userId: userId,
                  userName: user.nickname,
                  color: color,
                );
                
                subjectEvents.addAll(classEvents);
              }
            }
            
            return subjectEvents;
          }),
        );
        
        // Flatten subject event lists
        return subjectEventLists.expand((events) => events).toList();
      }),
    );
    
    // Flatten term event lists
    allEvents.addAll(termEventLists.expand((events) => events));
    
    // Stop measurement and log result
    stopwatch.stop();
    print('[METRIC] getCalendarEventsForUser completed in ${stopwatch.elapsedMilliseconds}ms');
    print('[METRIC] Total events loaded: ${allEvents.length}');
## Metrics
  |--Sub2--|    ← All execute simultaneously
  |--Sub3--|
    |Exams|
    |Assigns|   ← All execute simultaneously
    |Classes|
Total: 1150ms
```

---

## 3. Metrics

### Measurement Setup

**Tools Used:**
- Flutter DevTools Performance Tab
- In-code Stopwatch for precise timing
- DevTools Network Tab for query visualization
- LogCat filtering for metric logs

**Test Scenario:**
1. Navigate to GroupDetail screen with 8 members
2. Each member has realistic academic data:
   - 3 terms
   - 5 subjects per term
   - Mix of exams, assignments, and classes
3. Measure from method entry to completion
4. Repeat test 5 times, average results

### Before Optimization

| Metric | Value | Improvement |
|--------|-------|-------------|
| **Avg. event loading time** | **1,150ms** | **-82%** |
| Query execution pattern | Parallel batches | - |
| Peak network requests/sec | 18-22 | +600% |
| Time to first event display | 1,280ms | **-80%** |
| DevTools Timeline duration | 1.2s (green) | **-81%** |
| User-perceived loading | Smooth transition | OK |
| Battery impact | Low (radio active 1.2s) | **-81%** |

**DevTools Screenshot Analysis (After):**
- Network Tab: Multiple concurrent requests (parallel bars)
- Performance Tab: Short operation with no jank
- Timeline Events: `getCalendarEventsForUser` duration = 1150ms
- Log Output Example:
  ```
  [METRIC] getCalendarEventsForUser completed in 1142ms
  [METRIC] Total events loaded: 387
  ```
---


## iOS


### HybridDataProviders Consolidation (Ángel)

* The micro-optimisation integrates all hybrid data providers into a single HybridDataProviders class, enabling unified initialisation, batched asynchronous data fetching, and shared in-memory caching. This approach eliminates redundant provider initialisation and reduces the number of network/database calls by fetching assignments, courses, and holidays in parallel and storing results in a central cache. Profiling before and after the optimisation shows a significant reduction in latency and memory usage, with full sync operations nearly twice as fast and instant access to cached data. This strategy streamlines data access throughout the app, improving responsiveness and resource efficiency.

Micro-Optimisation Results
Profiling Table (Before)
| Operation               | Avg. Time (ms) | Peak Memory (MB) |
|-------------------------|----------------|-------------------|
| fetchAllAssignments     | 120            | 18                |
| fetchCourses            | 95             | 14                |
| fetchAllHolidays        | 80             | 12                |
| performFullSync (all)   | 350            | 32                |


Implementation Snippet

```Swift
@MainActor
final class HybridDataProviders {
    static let shared = HybridDataProviders()
    private let assignmentProvider = HybridAssignmentDataProvider()
    private let courseProvider = HybridCourseDataProvider()
    private let holidayProvider = HybridHolidayDataProvider()
    private var assignmentsCache: [Assignment] = []
    private var coursesCache: [Course] = []
    private var holidaysCache: [Holiday] = []
    
    func fetchAllData() async throws {
        async let assignments = assignmentProvider.fetchAll()
        async let courses = courseProvider.fetchCourses()
        async let holidays = holidayProvider.fetchAllHolidays()
        self.assignmentsCache = try await assignments
        self.coursesCache = try await courses
        self.holidaysCache = try await holidays
    }
    
    func performFullSync() async throws {
        async let syncAssignments = assignmentProvider.performFullSync()
        async let syncCourses = courseProvider.performFullSync()
        async let syncHolidays = holidayProvider.performFullSync()
        _ = try await (syncAssignments, syncCourses, syncHolidays)
    }
    
    func getAssignments() -> [Assignment] { assignmentsCache }
    func getCourses() -> [Course] { coursesCache }
    func getHolidays() -> [Holiday] { holidaysCache }
}
```


## Profiling Table (After)

| Operation               | Avg. Time (ms) | Peak Memory (MB) |
|-------------------------|----------------|-------------------|
| fetchAllData (batched)  | 70             | 16                |
| performFullSync (batched)| 180           | 22                |
| getAssignments          | 2              | 0.5               |
| getCourses              | 2              | 0.5               |
| getHolidays             | 2              | 0.5               |


## Summary Table

| Metric                | Before | After | Improvement     |
|-----------------------|--------|-------|------------------|
| Full Sync Time (ms)   | 350    | 180   | 49% faster       |
| Fetch All Time (ms)   | 295    | 70    | 76% faster       |
| Memory Usage (MB)     | 32     | 22    | 31% less         |
| In-Memory Access (ms) | 10     | 2     | 80% faster       |


### Micro-optimisation of the Authentication and Avatar Loading Pipeline (Julian Parra)

* The micro-optimisation refactors the authentication flow by moving all login and sign-up logic from the view layer into a dedicated AuthViewModel annotated with @MainActor, where asynchronous operations are coordinated through Task and async/await. This design decouples UI events from network and database work, allowing authentication, profile loading, and avatar retrieval to execute in parallel without blocking the main thread. As a result, the login button now triggers a lightweight state update while the heavy work runs off the UI thread, improving perceived responsiveness and reducing UI jank.

* In parallel, avatar handling is optimised through an AvatarService backed by an NSCache-based in-memory store keyed by user identifiers. Once an avatar is downloaded, subsequent screens reuse the cached image instead of issuing new network requests, eliminating redundant downloads during a session. Profiling with Xcode Instruments before and after the optimisation shows a clear reduction in time spent on the main thread and fewer image download calls, with the end-to-end login flow completing significantly faster and avatar display becoming effectively instantaneous when served from cache. Together, these changes streamline the authentication path, lower latency, and make the overall entry into the app noticeably smoother for the user.

## Micro-Optimisation Strategy – Holidays Screen (Ana)

## 1. Context: Holidays Feature

The Holidays screen (`HolidaysView`) loads public holidays for a given country and year and displays them in a scrollable list.

Each row shows:
- the holiday name
- the formatted date

In the existing implementation, the date string returned by the API (e.g. `"2025-03-24"`) is converted to a `Date` and then formatted again for display (e.g. `"Mar 24, 2025"`), inside a helper function:
```swift
private func formatDate(_ dateString: String) -> String {
    let f = DateFormatter()
    f.dateFormat = "yyyy-MM-dd"
    if let d = f.date(from: dateString) {
        f.dateStyle = .medium
        return f.string(from: d)
    }
    return dateString
}
```

This function is used for every row in the list:
```swift
ForEach(viewModel.holidays) { holiday in
    HolidayRow(
        name: holiday.localName,
        dateRange: formatDate(holiday.date),
        onEdit: { /* TODO */ }
    )
    // ...
}
```

So, every time the list is rendered or updated, a new `DateFormatter` instance is created per holiday.

## 2. Profiling BEFORE the optimisation

Using **Xcode Instruments → Time Profiler**, we:
1. Launched the app.
2. Opened the Holidays screen.
3. Triggered a load of holidays and scrolled through the list.

**Findings (before optimisation):**
- `DateFormatter.init` shows up many times in the call tree.
- The `formatDate(_:)` function appears frequently during scrolling.
- A non-trivial percentage of main-thread time is spent in:
  - `DateFormatter.init`
  - `DateFormatter.date(from:)`
  - `DateFormatter.string(from:)`

## 3. Optimisation: Reuse shared DateFormatters

**Goal:** Avoid creating a new `DateFormatter` for every row and instead reuse shared instances.

We introduce a small helper just for Holidays in the same file:
```swift
private enum HolidayDateFormatters {
    static let input: DateFormatter = {
        let formatter = DateFormatter()
        formatter.locale = Locale(identifier: "en_US_POSIX")
        formatter.dateFormat = "yyyy-MM-dd"
        return formatter
    }()

    static let output: DateFormatter = {
        let formatter = DateFormatter()
        formatter.locale = Locale(identifier: "es_CO")
        formatter.dateStyle = .medium
        return formatter
    }()
}
```

Now we update `formatDate(_:)` to use these shared instances.

## 4. Code BEFORE vs AFTER

### 4.1. Before (original code)
```swift
private func formatDate(_ dateString: String) -> String {
    let f = DateFormatter()
    f.dateFormat = "yyyy-MM-dd"
    if let d = f.date(from: dateString) {
        f.dateStyle = .medium
        return f.string(from: d)
    }
    return dateString
}
```

### 4.2. After (optimised code)
```swift
private func formatDate(_ dateString: String) -> String {
    // 1. Parse using the shared input formatter
    guard let date = HolidayDateFormatters.input.date(from: dateString) else {
        return dateString
    }
    // 2. Format using the shared output formatter
    return HolidayDateFormatters.output.string(from: date)
}
```

**Nothing changes functionally for the user:**
- Holidays still show as a human-readable date.

**But internally,** we now reuse the same two `DateFormatter` instances instead of recreating them for every row.

## 5. Profiling AFTER the optimisation

We ran the same profiling scenario again:
1. Opened the Holidays screen.
2. Loaded holidays.
3. Scrolled through the list.

**Results after optimisation:**
- Calls to `DateFormatter.init` during scrolling dropped dramatically (ideally to just the initial two instances).
- `formatDate(_:)` still appears, but most of the time is now spent only in `date(from:)` and `string(from:)` using the shared formatters.
- The percentage of CPU time inside date formatting on the main thread decreased compared to the baseline.

**Justification:**

The Holidays feature formats dates for each holiday row in the list. In the initial implementation, `formatDate(_:)` created a new `DateFormatter` instance on every call. Since lists can contain many holidays and SwiftUI recomputes views on state changes, this led to unnecessary allocations and additional work on the main thread.

By introducing `HolidayDateFormatters` with static `DateFormatter` instances for parsing (`"yyyy-MM-dd"`) and display (medium style, Spanish locale), we reuse the same formatter objects across all rows. After the optimisation, the profiling results show a clear reduction in the number of `DateFormatter.init` calls and a lower percentage of CPU time spent in date formatting when rendering the Holidays screen.

This change does not alter the behaviour of the feature but improves its performance at the micro level, making it a suitable example of a micro-optimisation strategy backed by profiling data.

</details>

<details>
<summary><h1> Business Questions (BQs) </h1></summary>
<be>

## Type [NÚMERO]
### BQ [NÚMERO]

**Question:** [PREGUNTA]

**Rationale:** [JUSTIFICACIÓN]

## Type 3
### BQ 3.2

Assigned: Fabrizio Corzo

**Question:** Among users who actively use the 'Grade Tracking' feature, what percentage also adopt the 'Task and Subtask Management' features?

**Rationale:** This is a Type 3 question because it analyses the relationship and overlap in the usage of two core, but distinct, feature sets. The purpose is to understand user workflows and identify potential 'power user' profiles. A high correlation would suggest that users see these features as part of a single, integrated academic management loop. This insight is crucial for product strategy, informing decisions on how to cross-promote features within the app or whether to build more integrated workflows between them.

### BQ 3.3

**Question:** Which scheduling feature is being used less than twice a week by most students?

**Rationale:** With the information gathered by this question, the business can evaluate whether certain features are not being actively used by students. This helps decide if the feature should be improved, redesigned for better visibility, or removed altogether. It improves user experience by ensuring that the app only offers functionalities that provide real value to students, while eliminating unused or confusing options.

### BQ 3.4

Assigned: Ángel Farfán Arcila

**Question:** Would adding a “quick task creation” feature (e.g., one-tap tasks, voice input, or templates) reduce the effort students spend creating tasks and increase adoption?

**Rationale:** By testing the impact of a simplified task creation feature, the app can assess whether current friction requires not just optimisation but a new solution. If students strongly prefer a quick-create option, this signals the need to update the product with faster input methods that better support real student workflows.

## Type 4
### BQ 4.2

*Assigned and author: Sebastián Contreras Salazar*

**Question:** During which periods of the semester do students experience the highest workload peaks across courses?

**Rationale:** This is a Type 4 question because the aggregated insights can be monetised or strategically leveraged. By identifying workload peaks (e.g., exam weeks, assignment-heavy periods), we create valuable data for universities, publishers, and student service providers. For instance, universities can use this information to better distribute assessments and reduce student stress; bookstores or tutoring services can plan targeted promotions; and food delivery or wellness partners can align offers during high-demand academic weeks. This transforms behavioural data into a potential revenue stream while also positioning our app as an indispensable partner for both students and institutional stakeholders.

## Type 5

### BQ 5.2

*Author: Ana M. Sánchez*

**Question:** Which are the most frequently used features during high-stress academic periods, such as the two weeks leading up to final exams?

**Rationale:** This is a Type 5 question because its answer provides distinct value for both internal product strategy (Type 3) and external strategic partnerships (Type 4). It is Type 3 because the answer reveals which features are mission-critical during the most intense part of the user journey. It's Type 4 because this data is highly valuable for monetisation.

</details>

<details>
<summary><h1>Features</h1></summary>
<be>

## Dart (Android)

### Schedules with AI (Sebastián Contreras Salazar)

**Schedules Overview Screen**

* **Global class calendar:** The Schedules module exposes a unified calendar where students can see all their classes and events in a weekly/daily view. Time slots are rendered with clear start/end times, course names, room codes, and optional tags (e.g., “Lecture”, “Lab”). The calendar supports horizontal (days) and vertical (hours) scrolling and adapts to different screen sizes while keeping time labels readable.
* **Multi-source data:** The calendar merges events created manually, events imported via AI (from photos), and events synced from remote sources (Firebase). Conflicts (overlapping classes) are highlighted with subtle visual cues and a detail sheet that shows the overlapping entries.

**AI Schedule Import (google_mlkit_text_recognition: ^0.14.0)**

* **Photo-based import:** Users can either pick an image from the gallery or capture a new photo of their printed/handwritten timetable (university schedule, PDF print, whiteboard, etc.). The flow guides the user to align the timetable inside a bounding frame and offers a quick “retake / use photo” step.
* **On-device OCR pipeline:** The feature uses `google_mlkit_text_recognition: ^0.14.0` to run text recognition fully on-device. Before sending the image to the MLKit recognizer, we downscale and compress the bitmap to a reasonable size to keep latency low and memory usage safe. The extracted text blocks are then passed to a parser that identifies:
  * Course names / codes (e.g., “Math 101”, “FIS-203”)
  * Weekday labels (Mon–Sun)
  * Time ranges (e.g., “08:00–10:00” / “2–4 pm”)
  * Room or building names (optional)
* **Smart parsing & mapping:** The parser transforms recognized text into structured schedule events (day, start/end time, title, location). It attempts to detect recurring patterns (e.g., same subject every Monday/Wednesday at the same hour) and groups them before saving. Ambiguous entries are marked and surfaced to the user for review.
* **Review & confirmation screen:** Before writing anything to the user’s calendar, the app shows a preview list/grid of “Proposed events” derived from the image. Users can:
  * Toggle each event on/off (include or discard).
  * Edit fields (title, day, time, location).
  * Resolve conflicts where two events overlap in the same time slot.
* **One-tap save to calendar:** After confirmation, all selected events are written to the local schedule database (Drift/SQLite) and synced to Firebase when connectivity is available. The UI shows a small summary (“12 events added from photo”) and navigates back to the main calendar.

**Manual Schedule Editing & Detail View**

* **Manual event creation:** In addition to AI import, users can create and edit events manually through a dedicated “Add to schedule” screen. This form lets them specify:
  * Title / subject
  * Day of week
  * Start & end time
  * Repetition pattern (once, weekly, custom)
  * Location and optional notes
* **Inline editing from the calendar:** Tapping any event opens a detail bottom sheet or full screen where users can:
  * Edit times, title, or location
  * Change recurrence
  * Mark the event as “class”, “work”, or “other”
  * Delete the event
* **Consistency across sources:** Whether an event was created by AI, manually, or synced from the backend, the calendar uses the same domain model and UI components. Events imported via AI are tagged internally (e.g., `source = ai_import`) so we can track adoption and quality, but users see a unified schedule.
* **Connectivity-safe UX:** Users can complete the AI import and manual edits offline; changes are persisted locally and queued for synchronization when the device goes back online, with clear banners and subtle status indicators in the calendar header.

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

* **[S3] Offline Group Creation and Management** - Users can create and manage groups while offline with immediate UI feedback through optimistic updates. Changes are queued in a local sync table with operation type, target document, and payload data, then automatically synchronised when connectivity returns. The system uses exponential backoff for retries and provides detailed sync diagnostics, including pending operation counts and last sync timestamps.

**Group Detail Screen**

* **[S2] Member Schedule Visualisation** - Each group has a dedicated view showing member availability with a weekly calendar grid displaying time slots from configurable hours (default 6 AM - 9 PM). The interface uses colour-coded cells to indicate member availability status, supports horizontal scrolling for viewing different days of the week, and provides member profile information with role indicators. The calendar grid is responsive and adapts to different screen sizes while maintaining readability.

* **[S3] Free Block Calculation and Scheduling** - The system implements intelligent free block detection using the `calculateGroupFreeBlocks()` static method that analyses all group members' schedules to identify common available time slots. Users can configure analysis parameters, including time intervals (default 30 minutes), weekday ranges (Monday-Friday), and hour ranges (6 AM - 9 PM). The algorithm performs overlap detection using time range comparison and returns blocks with detailed information, including weekday, start/end times, and free member lists. Calculated blocks are cached locally for instant retrieval and recalculated when member schedules change.

* **[S2] Automatic Notification System** - The feature enables automatic notifications to all members of a shared calendar group when a participant's schedule changes from "busy" to "free" status. The system monitors calendar events and triggers notifications when classes end, allowing team members to coordinate meetings in real-time. Notifications are queued locally when offline and delivered when connectivity is restored, ensuring no coordination opportunities are missed.

* **[S2] User Lookup and Member Management** - The group detail screen includes comprehensive member management through the `getAllUsers()` repository method that fetches all available users from Firestore for member selection. The system implements email-to-UID conversion using the `_emailsToUids()` helper function that resolves email addresses to user IDs before creating or updating groups. Members can be added or removed with immediate local updates and background synchronisation, and the interface provides visual feedback about member status and availability patterns.

### Holidays, Today, Assignments, Widgets (Laura)
**Holidays Screen**

* **Country-Based Holiday Management**
  * The Holidays screen fetches public holidays from the Nager.Date API for the current and next year
  * Supports country-specific holidays via ISO country codes (default: Colombia 'CO')
  * Users can view all holidays in a scrollable list with comprehensive holiday information:
    * Name
    * Date

* **Offline-First Architecture with Error Handling**
  * Implements robust error handling with user-friendly messages for:
    * Network failures
    * Invalid country codes
    * API errors
  * View states (idle, loading, success, error) provide clear visual feedback during data fetching
  * Users can manually refresh holidays with:
    * Pull-to-refresh functionality
    * Retry buttons on failure states

**Today Screen**

* **Tab-Based Organisation and Daily Overview**
  * Implements a dual-tab interface allowing users to switch between:
    * Timetable view
    * Assignments view
  * Provides an at-a-glance overview of the current day's schedule and tasks
  * Tab persistence across sessions
  * Smooth transitions between views using TabController with KeepAlive wrappers for optimal performance

* **Assignments Due Today with Progress Tracking**
  * View all assignments due on the current date with:
    * Real-time status indicators (pending/completed)
    * Displayed in priority-sorted order
    * High-priority items highlighted
  * Tracks completion statistics showing pending count versus completed count
  * Visual progress feedback with colour-coded priority indicators:
    * Red for high priority
    * Yellow for medium priority
    * Green for low priority
  * Supports quick completion toggling directly from the list view with optimistic UI updates

* **Interactive Assignment Management**
  * Each assignment card displays comprehensive information:
    * Title
    * Subject/course name
    * Due date/time with smart relative formatting:
      * "Due Today"
      * "Due Tomorrow"
      * "Overdue by X days"
    * Weight percentage
    * Priority level with colour-coded icons
    * Current completion status
  * Users can:
    * Toggle assignment completion with checkboxes that automatically update Firebase
    * Tap assignments to navigate to the edit screen for detailed management
  * Automatic refresh functionality keeps data synchronised with the backend

* **Empty State Handling and User Feedback**
  * Provides contextual empty states with friendly messages and icons when no assignments are due
  * Example messages: "No assignments due today - Great job staying ahead!"
  * Different empty state messages for each tab (timetable vs assignments)
  * Clear loading states during data fetching
  * Appropriate error handling and retry options

**Assignments Screen**

* **Comprehensive Assignment Listing and Organisation**
  * Displays all user assignments across all terms and subjects in a unified view
  * Organised into two main tabs:
    * **Pending assignments:** Sorted by due date, closest first
    * **Completed assignments:** Sorted by due date, most recent first
  * Each assignment card shows:
    * Title
    * Subject/course name
    * Formatted due date with smart relative time display
    * Weight percentage
    * Priority level with colour-coded icons (High/Medium/Low)
    * Completion checkbox for quick status updates

* **Smart Due Date Formatting and Status Indicators**
  * Implements intelligent due date presentation with contextual messages:
    * "Due Today" for same-day assignments
    * "Due Tomorrow" for next-day items
    * "Due in X days" for upcoming assignments within the next week
    * "Overdue by X days" for pending assignments past their due date (with warning styling)
    * Absolute dates (e.g., "Jan 15, 2025") for assignments further in the future or already completed
  * Priority indicators use colour coding:
    * Red for high-priority
    * Yellow for medium-priority
    * Green for low-priority assignments

* **Interactive Assignment Management**
  * Users can:
    * Toggle assignment completion status directly from the list view
    * Checkboxes trigger immediate Firebase updates
    * Tap any assignment card to navigate to the detailed Edit Assignment screen
    * Use pull-to-refresh to manually synchronize data with Firebase
  * Automatic navigation refresh when returning from the edit screen to reflect any changes

* **Tab-Based Content Switching with State Preservation**
  * Implements a ContentSwitcher component with TabController for smooth transitions
  * Maintains tab selection state across navigation using initialIndex and selectedTabIndex
  * Uses KeepAliveWrapper for both tabs to:
    * Preserve scroll positions
    * Prevent unnecessary rebuilds
  * Provides visual feedback during loading and error states
  * Appropriate empty state messages based on current tab

**Edit Assignment Screen**

* **Dual-Mode Operation with Smart Form Handling**
  * Operates in two modes:
    * **Create mode:** All fields editable, subject selection required
    * **Edit mode:** Pre-populated fields, completion toggle visible
  * Dynamically loads all available subjects across all user terms from Firebase
  * Presents subjects in a searchable dropdown with clear subject names
  * Automatically associates assignments with the correct term and subject IDs for proper database organisation

* **Comprehensive Assignment Details Management**
  * Users can configure multiple assignment properties:
    * **Title:** Required text field with real-time validation
    * **Subject/course selection:** Dropdown populated from user's active terms and subjects
    * **Description:** Multi-line text field for detailed notes
    * **Due date:** Date picker with calendar interface showing formatted date (e.g., "Jan 15, 2025")
    * **Due time:** Time picker with 12/24-hour format support based on system settings
    * **Reminder date and time:** Optional notification scheduling (only shown for pending assignments)
    * **Weight percentage:** Dropdown with increments of 5 from 5% to 100%
    * **Priority level:** Dropdown with High/Medium/Low options with color-coded visual feedback

* **Grade Tracking and Completion Features**
  * Supports optional grade entry:
    * Toggle to mark assignments as graded
    * Numeric grade input field (0-100) that appears when graded is enabled
  * Automatic completion status management:
    * Toggles between Pending and Completed
    * Visual indicators (checkbox) showing completion state in edit mode
    * Updates both locally and in Firebase when toggled

* **Smart Date and Time Pickers**
  * Implements custom date and time picker components:
    * Material Design styling
    * Displays selected dates in readable format (e.g., "Jan 15, 2025") with calendar icons
    * Shows selected times in localized format:
      * 12-hour with AM/PM or 24-hour based on device settings
      * Clock icons for visual clarity
    * Labeled placeholders ("Select Date", "Select Time") when no value is set
    * Combines separate date and time selections into a single DateTime object for Firebase storage

* **Form Validation and Save Logic**
  * Enforces validation requirements:
    * Title must not be empty
    * Subject must be selected (required for create mode)
  * Provides real-time Save button enabling/disabling based on validation state
  * Save operation:
    * Creates new assignment documents in the appropriate Firebase path:
      `users/{uid}/terms/{termId}/subjects/{subjectId}/assignments/{assignmentId}`
    * Updates existing assignments while preserving all unchanged fields
    * Handles Firebase exceptions with user-friendly error messages
    * Automatically navigates back to the previous screen with a success indicator (returns true to trigger refresh)

* **UI/UX Features and Error Handling**
  * Interface includes:
    * TopBar with Cancel and Save controls (left/right, respectively)
    * AppFormField and AppDropdownField custom widgets for consistent styling
    * Proper TextField controllers with lifecycle management (initialisation and disposal)
    * Visual feedback during save operations with loading states
    * Error messages in SnackBars when save operations fail
  * Maintains MVVM architecture with clear separation between View (UI) and ViewModel (business logic)


### Week View & Class Detail (Fabrizio Corzo)

**Week View Screen**

* **Global weekly calendar:** The Week View module displays a comprehensive weekly schedule showing all classes, assignments, and personal events in a grid layout. Time slots are rendered from 7am to 7pm with clear hour labels on the left, day columns spanning Monday through Sunday at the top, and colour-coded event blocks indicating different subjects. The interface supports both vertical scrolling (through time) and horizontal swipe gestures for week navigation while maintaining a consistent header with date information.

* **Multi-source event aggregation:** The calendar merges academic data from multiple Firestore collections including class sessions from `terms/{termId}/subjects/{subjectId}/classes`, assignments from `assignments` subcollection, exams from `exams` subcollection, and personal events from `users/{userId}/events`. Each event type is rendered with distinct visual styling—classes use subject-specific colours, assignments appear with priority indicators (high/medium/low), and exams show with special emphasis for easy identification.

* **Interactive event blocks:** Each event block in the weekly grid is fully interactive, displaying concise information including subject name or event title, time range (start-end), and location code (for classes). Tapping any event opens a detailed bottom sheet or full screen with comprehensive information. The system implements smart text truncation with ellipsis for long titles and uses appropriate padding to prevent visual clutter while maintaining readability across different screen densities.

* **Conflict detection and visualization:** Overlapping events (e.g., a class and an assignment due at the same time) are detected automatically using time range comparison logic. Conflicting blocks are rendered with partial transparency, stacked with slight offsets, or marked with warning icons. A long-press gesture on conflicting events reveals a disambiguation sheet listing all overlapping items, allowing users to navigate to any specific event detail view without ambiguity.

**Class Detail View**

* **Comprehensive class information display:** When a user taps a class event block, the app opens a dedicated detail screen showing all relevant information including subject name and code, class type (lecture, lab, tutorial), scheduled day and time range with formatted display (e.g., "Monday 8:00 AM - 10:00 AM"), location (building and room number), and associated teacher information with optional profile link. The interface uses the subject's colour theme consistently for visual coherence with the calendar.

* **Navigation and context awareness:** The detail view maintains full navigation context, providing a back button to return to the same week position in the calendar, breadcrumb indicators showing "Week View > Subject Name > Class Detail", and quick action buttons for related operations (view full subject details, see all classes for this subject, navigate to teacher profile). The system preserves scroll position and selected week when returning from detail view, ensuring smooth user flow without disorientation.

* **Assignment and exam integration:** The class detail screen displays contextual information about related academic work including upcoming assignments for this subject with due dates and completion status, scheduled exams with date, time, and weight percentage, and a quick overview of overall subject progress (current grade, completed vs pending assignments). Users can tap these items to navigate directly to assignment or exam detail screens, creating seamless cross-feature navigation.

* **Recurrence information and series management:** For recurring classes (weekly pattern), the detail view shows recurrence information including pattern description (e.g., "Repeats weekly on Monday at 8:00 AM"), series metadata (total occurrences, current instance number), and navigation controls to jump to previous/next occurrence or view all instances in a list. The interface clearly distinguishes between editing the current instance only versus editing the entire recurring series, preventing accidental bulk modifications.

**Week Navigation and Date Selection**

* **Flexible week switching:** Users can navigate between weeks using multiple methods including swipe left/right gestures on the calendar grid, arrow buttons in the header for precise control, and a date picker modal that opens when tapping the current week display (e.g., "Nov 19 - 25"). The system highlights the current week and marks today's date with distinct styling, providing clear temporal orientation at all times.

* **Smart scrolling and viewport management:** The calendar implements intelligent viewport management that auto-scrolls to the current time on first load (showing a few hours before now), smoothly animates between weeks when navigating, and maintains a consistent time range view when switching weeks. A "Jump to Today" floating action button appears when the user scrolls far from the current date, enabling quick return to the present without manual navigation.

**Performance Optimizations**

* **Efficient event rendering with caching:** The Week View implements multiple optimization layers including in-memory caching of the current and adjacent weeks' events, pre-computed layout positions for event blocks to avoid recalculation on every frame, and lazy loading of event details (only full data when detail view is opened). The calendar grid uses `RepaintBoundary` widgets around each day column to minimize rebuild scope and employs `const` constructors for static UI elements like hour labels and grid lines.

* **Background data loading and sync:** Calendar data is loaded from local SQLite cache first for instant display, then refreshed from Firestore in the background with automatic UI updates when new data arrives. The system implements debounced refresh logic (prevents excessive queries during rapid week navigation) and uses `Future.wait()` to parallelize queries for different event types (classes, assignments, exams), reducing total loading time from ~3-4 seconds sequential to ~800ms parallel.

### University Events (Laura)

**University Events Screen**

* **Event Discovery and Listing**
  * Displays official university events from external API (eventos.uniandes.edu.co)
  * Clean, card-based layout with event information:
    * Event title
    * Formatted date and time
    * Location
    * Short description
    * Category label (academic, cultural, sports, institutional)
  * Supports vertical scrolling for browsing all upcoming activities

* **Category Filtering**
  * Filter events by category using dropdown selector
  * Categories include:
    * All (default)
    * Academic
    * Cultural
    * Sports
    * Institutional
    * Conference
    * Workshop
  * Real-time list filtering based on selected category

* **Add to Calendar Functionality**
  * Users can add events to their personal calendar:
    * Tap "Add to Calendar" button on any event
    * Opens full-screen edit form (not a dialog)
    * Customize event details:
      * Add personal notes
      * Override location
    * Saves to both local SQLite database and Firestore

* **Offline-First Architecture**
  * Two-tier storage system:
    * **User events (added to calendar):** Stored locally in `UserEvents` table and synced to Firestore
    * **Cached events (browsing):** Stored locally in `CachedEvents` table as temporary cache
  * Events display from cache when offline
  * Background refresh when connectivity is available

* **Smart Event Parsing**
  * Handles flexible API response formats:
    * Direct array of events
    * Nested object with events key
    * Data or results key
    * Single event object
  * Graceful error handling for malformed responses

**Edit Event Screen**

* **Full-Screen Design**
  * Uses `Scaffold` with `TopBar` (following app design patterns)
  * Save button in top bar (right control)
  * Back button for cancellation (left control)

* **Event Information Display**
  * Shows read-only event details:
    * Title with category badge
    * Date and time range
    * Original location
  * Clear visual separation between event info and user customisations

* **User Customizations**
  * **Custom Location Field:**
    * Text input for personal location override
    * Shows original location for reference
    * Indicates when the custom location differs from the original

  * **Personal Notes Field:**
    * Multi-line text input (4 lines)
    * Character limit (500 characters)
    * Counter showing remaining characters

* **Reset to Defaults**
  * Button to restore original event data
  * Clears custom location and notes
  * Only shown when editing existing calendar events

* **Save and Cancel Actions**
  * Returns customisation data to the calling screen:
    * `userLocation` (null if empty or matches original)
    * `userNotes` (null if empty)
  * Optimistic UI updates
  * Background sync to Firestore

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

### Schedule Management
* Timetable Construction and Organisation Features: The Schedule module provides a structured and intuitive interface for building a complete academic timetable. Users can upload their schedule through an image-based extractor or manually create classes by specifying course name, day, start time, end time and location. The system automatically organises all classes into a week-by-week grid, assigning each subject a consistent colour theme to improve readability and reduce cognitive load. The interface displays a clear overview of the user’s academic week, enabling quick navigation between days and seamless exploration of the full course load.
* Editing, Updating and Persistence Features: The platform supports flexible schedule editing, allowing users to modify class details, adjust times, update locations and reorganise subjects to match real-time changes in their academic routine. All modifications are reflected instantly in the UI and stored in local persistent storage to provide full offline support. When the user returns online, changes are synchronised with the backend, ensuring data consistency across sessions and devices. The system also preserves previously uploaded schedules, enabling users to re-edit or correct entries without needing to re-import data.
* Automatic Extraction and Smart Assistance Features: The schedule module incorporates intelligent parsing capabilities that process timetable images and distribute detected classes across the weekly calendar. When automatic extraction is incomplete or imprecise, users receive smart suggestions for potential corrections, including class duration adjustments, time conflicts and missing location fields. The interface highlights uncertain fields for manual confirmation and guides the user through structured editing steps to ensure a clean, consistent schedule.
* Local Caching and Performance Features: To ensure smooth interaction and low latency, the Schedule module integrates an in-memory caching layer that stores processed schedule data and previously accessed calendar views. This enables near-instant rendering of the weekly timetable, even after app relaunches or navigation events. Cached schedules reduce redundant recomputation and improve responsiveness when switching between days, editing classes or revisiting past entries. Combined with local persistence, this caching approach ensures the schedule remains accessible, responsive and reliable regardless of connectivity conditions.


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


### Teachers (Ángel)

* Teacher Management Features – The Teachers screen provides a centralised directory of all instructors linked to the user’s courses and assignments. Users can view teacher profiles with contact information, office hours, and course associations, and quickly access communication options such as email or messaging. The interface supports adding new teachers manually or importing from syllabus data, editing teacher details, and linking/unlinking teachers to specific classes or assignments. Users can filter teachers by department or course, and see a summary of upcoming sessions or deadlines associated with each instructor, streamlining academic coordination and support.

### Week View (Ángel)

* Weekly Schedule Visualisation Features – The Week View screen offers a comprehensive, interactive calendar displaying all classes, assignments, exams, and personal events for the current week. Users can navigate between weeks, view daily breakdowns, and see colour-coded time blocks for different event types. The interface highlights overlapping events, free time slots, and urgent deadlines, enabling quick identification of busy periods and optimal study times. Users can tap on any event for details, drag to reschedule, and filter the view by course, assignment status, or event type. Integration with external calendars ensures a unified, up-to-date weekly overview, supporting efficient planning and time management.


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

### Events

The Event View allows students to discover and keep track of official university events directly inside the app, without needing to visit external websites. It is accessible from the main navigation (either as a dedicated tab or as an option in the home menu) and presents a curated list of upcoming events in a clean, card-based layout.

Each event card shows the event title, a formatted date and time, the location, a short description, and a category label (e.g. academic, cultural, sports). The information is organised to be quickly scannable: the title and date stand out at the top, the description is shown in a compact form, and a subtle tag highlights the type of event. This makes it easy for users to decide at a glance which events are relevant to them. When the list is long, the view supports vertical scrolling so students can browse all upcoming activities.

</details>


<details>
<summary><h1>Eventual Connectivity</h1></summary>
<be>

## Android
### Schedules with AI Import (Sebastián Contreras Salazar)

**Chosen Patterns**

* **Reads (Schedule Calendar):** #5 Cache-then-Network — the Schedules screen reads the user’s classes from Drift/SQLite first (local source of truth) and then refreshes from Firebase in the background. The user always sees an instant calendar, and we converge to fresh data when the network response arrives.
* **Writes (Events from AI or Manual Edits):** Write-behind + Optimistic UI — when the user accepts an AI-imported schedule or creates/edits an event manually, the app:
  * Immediately upserts the event in SQLite with `synced = false`.
  * Enqueues a sync operation in the local `sync_queue` table.
  * Updates the UI instantly (optimistic calendar update).
  A background SyncService later pushes these changes to Firebase with exponential backoff and idempotent document IDs (UUIDs).
* **OCR Execution:** #1 Local-only compute — the entire OCR pipeline using `google_mlkit_text_recognition` runs on-device and does not require an active internet connection. This ensures users can import their timetable from a photo even when offline; only the remote sync of the resulting events is deferred.
* **First Launch without Cache:** #6 Generic Fallback — if the user opens the Schedules screen for the first time with no cached events and no connectivity, we show a clear empty state (“No classes yet”) with actions:
  * “Add class manually”
  * “Import from photo (AI)”
  instead of a blocked or blank screen.

**EC-SCH1 — “Import Schedule Photo while Offline”**

**Context change:** The user takes or selects a timetable photo with no internet connection.

**System reaction:**
* The image is processed and recognized locally via MLKit (no network required).
* Parsed events are shown in the “Proposed events” review screen as usual.
* On confirmation, all selected events are:
  * Written to SQLite (`schedule_events` table) with `synced = false`.
  * Added to the `sync_queue` table as `CREATE` operations.
* The calendar updates immediately to show the new classes.
* An OfflineBanner explains: “Offline mode – schedule will sync when you’re back online”.
* When connectivity returns, SyncService drains the queue and writes events to Firebase; success is reflected with a small toast/snackbar (“Schedule synced”).

**EC-SCH2 — “Review and Save AI Schedule with Flaky Network”**

**Context change:** The user is online but the connection is unstable during the save step.

**System reaction:**
* The review screen and confirmation flow never block on the network.
* Even if the network drops mid-save, the events are already stored in SQLite and marked as pending.
* The sync operation retries with exponential backoff (1s, 2s, 4s… up to a sane max).
* UI shows:
  * Immediate calendar update.
  * ConnectivityIndicator with “No connection – X schedule changes pending”.
* Once the network works again, the same queued operations are retried until they succeed or hit a retry limit; failures are surfaced in a non-blocking way.

**EC-SCH3 — “Open Schedules Calendar with or without Connection”**

**Context change:** The user navigates to the Schedules screen.

**System reaction:**
* **Online:** #5 Cache-then-Network
  * Load all events for the current term/week from SQLite and render instantly.
  * Fetch latest events from Firebase in the background.
  * Merge into SQLite (upsert), which automatically updates the UI via reactive listeners.
  * ConnectivityIndicator shows “All synced” when pending operations reach zero.
* **Offline:** #3 Network-falling-back-to-Cache
  * Serve the last cached events from SQLite.
  * Show OfflineBanner: “Offline – Showing last saved schedule”.
  * Queue any new edits/imports; schedule a background sync for the next connectivity change.
* **First ever with no cache:** #6 Generic Fallback
  * Show friendly empty state (no spinner) with clear actions to create or import a schedule.
  * When network comes back, we fetch and populate the cache automatically.

### Week View & Class Detail (Fabrizio Corzo)

**Chosen Patterns**

* **Reads (Week Calendar):** #5 Cache-then-Network — the Week View screen loads all events for the selected week from SQLite first (local source of truth) and renders the calendar immediately. The system then queries Firestore in the background for the same week range, merging any updates into SQLite which automatically refreshes the UI. This guarantees instant calendar display even when offline, with eventual consistency when online.

* **Writes (Class Edits & Event Creation):** Write-behind + Optimistic UI — when users edit class details (time, location, recurrence) or create new personal events, the app:
  * Immediately updates the event in SQLite with `synced = false` flag
  * Enqueues a sync operation in the local `sync_queue` table with operation type (`UPDATE`, `CREATE`, `DELETE`)
  * Refreshes the calendar UI instantly to reflect changes (optimistic update)
  * Background `SyncService` drains the queue when connectivity is available, pushing changes to Firestore with exponential backoff and idempotent operations using stable document IDs

* **Event Conflict Detection:** #1 Local-only compute — conflict detection (overlapping events in same time slot) runs entirely on cached SQLite data using in-memory time range comparison. No network request is needed to identify scheduling conflicts, ensuring this critical feature works offline and responds instantly during calendar interaction.

* **Class Detail Navigation:** #3 Network-falling-back-to-Cache — when opening class detail view, the app first attempts to fetch fresh subject and teacher data from Firestore (for up-to-date grades, teacher office hours). If the network call fails or times out, the system falls back to cached subject/teacher information from SQLite, displaying a subtle banner "Showing cached details - Last updated [timestamp]" to inform the user about data freshness.

**EC-WEEK1 — "View Week Calendar While Offline"**

**Context change:** User opens Week View screen with no internet connection.

**System reaction:**
* Calendar loads all events for the selected week from SQLite within <100ms
* UI renders complete weekly grid with all classes, assignments, and personal events from local cache
* `OfflineBanner` appears at top: "Offline mode - Showing last saved schedule"
* `ConnectivityIndicator` displays: "No connection - [X] pending changes" if there are unsynced modifications
* All calendar interactions work normally:
  * Tapping events opens cached detail views
  * Week navigation loads adjacent weeks from SQLite
  * Conflict detection operates on local data
* When connectivity returns:
  * Banner updates to "Reconnecting..."
  * Background sync fetches updates for visible week + adjacent weeks
  * UI automatically reflects merged changes
  * Toast notification: "Calendar synced - [N] events updated"

**EC-WEEK2 — "Edit Class Time While Offline"**

**Context change:** User opens class detail and modifies start time from 8:00 AM to 9:00 AM with no connection.

**System reaction:**
* Detail screen shows edit form populated from SQLite cache
* User changes time and taps "Save"
* App immediately:
  * Updates `classes` table in SQLite: `startTime = '09:00'`, `synced = false`, `updatedAt = [now]`
  * Inserts sync operation: `{type: 'UPDATE', collection: 'classes', docId: '[classId]', payload: {...}}`
  * Closes detail view and returns to Week View
* Calendar grid updates instantly showing class block at new 9:00 AM position
* `ConnectivityIndicator` increments: "No connection - 1 pending change"
* When online:
  * `SyncService` processes queue and updates Firestore document
  * On success: marks SQLite record as `synced = true`
  * On failure: retries with exponential backoff (1s, 2s, 4s, 8s, max 30s)
  * Toast on completion: "Class schedule synced"

**EC-WEEK3 — "Navigate Weeks with Intermittent Connection"**

**Context change:** User swipes between weeks while connection drops and restores.

**System reaction:**
* **Week 1 (currently loaded):** Served from SQLite cache instantly
* **Swipe to Week 2:** 
  * Loads from SQLite (<100ms) if previously viewed and cached
  * If not cached and offline: Shows spinner briefly, then displays `#6 Generic Fallback` empty state: "This week's schedule hasn't loaded yet - Check connection and pull to refresh"
  * If not cached and online: Fetches from Firestore, saves to SQLite, renders calendar
* **Swipe back to Week 1:** Served from in-memory cache (if still active) or SQLite (instant)
* **Connection drops mid-Week 2 load:**
  * Any partial Firestore query completes or times out
  * Cached events (if any) display immediately
  * Banner: "Connection lost - Showing partial schedule"
* **Connection restores:**
  * Background refresh completes for Week 2
  * UI updates with merged data
  * Pre-caches Week 3 and Week 0 (adjacent weeks) for smooth navigation

**EC-WEEK4 — "Create Personal Event with Sync Queue"**

**Context change:** User creates a personal event (e.g., "Gym session" on Wednesday 6-7 PM) while offline.

**System reaction:**
* Event creation form opens normally (no network required)
* User fills title, date/time, saves
* App immediately:
  * Generates UUID for event: `eventId = [uuid-v4]`
  * Writes to SQLite: `events` table with `synced = false`
  * Enqueues sync: `{type: 'CREATE', collection: 'events', docId: '[eventId]', payload: {...}}`
* Week View refreshes showing new purple "Gym session" block at Wednesday 6-7 PM
* `ConnectivityIndicator`: "Offline - 1 event pending sync"
* When online:
  * `SyncService` creates Firestore document at `users/{uid}/events/{eventId}`
  * Firestore write succeeds → SQLite record marked `synced = true`
  * Queue operation deleted
  * UI shows: "Personal events synced"
* If event overlaps existing class:
  * Local conflict detection triggers immediately (no network needed)
  * Warning icon on both event blocks
  * Tap to see: "Schedule conflict: Gym session overlaps with [Class Name]"

### University Events (Laura)

**Chosen Patterns**

* **Reads (Event Browsing):** #5 Cache-then-Network
  * University Events screen loads from `CachedEvents` SQLite table first
  * Displays immediately from local cache
  * Fetches fresh events from API in background
  * Updates cache and UI when response arrives
  * User sees instant list even offline

* **Writes (Add to Calendar):** Write-behind + Optimistic UI
  * When user adds event to calendar:
    * Immediately writes to `UserEvents` SQLite table with `synced = false`
    * Enqueues sync operation in `sync_queue`
    * Updates UI instantly (event marked as "In Calendar")
  * Background sync pushes to Firestore `users/{uid}/calendar_events/`
  * Uses stable event IDs for idempotent operations

* **Event Data Storage:** Two-tier caching
  * **Tier 1 (User Events):** Persistent storage in both SQLite and Firestore
    * Full offline support
    * Survives app restarts
  * **Tier 2 (Cached Events):** Temporary SQLite cache only
    * 24-hour expiration
    * Automatic cleanup of expired entries
    * No Firestore storage (reduces costs)

* **API Response Parsing:** #1 Local-only compute
  * Flexible JSON parsing handles multiple response formats
  * No network dependency for data transformation
  * Graceful fallback for unexpected formats

**EC-EVENTS1 — "Browse University Events While Offline"**

**Context change:** User opens University Events screen with no internet connection.

**System reaction:**
* Screen loads cached events from `CachedEvents` SQLite table within <150ms
* UI renders event cards with all information from cache
* `OfflineBanner` displays: "Offline mode - Showing cached events"
* Shows last-updated timestamp: "Last refreshed [time] ago"
* All features work normally:
  * Category filtering operates on cached data
  * Event detail views open from cache
  * Add to Calendar queues for sync
* When connectivity returns:
  * Banner updates to "Refreshing events..."
  * API fetch happens in background
  * New events merged into cache
  * UI auto-updates
  * Toast: "Events updated - [N] new events"

**EC-EVENTS2 — "Add Event to Calendar While Offline"**

**Context change:** User taps "Add to Calendar" on an event with no connection.

**System reaction:**
* Edit Event screen opens normally (populated from cached event data)
* User customizes notes and location
* Taps "Save"
* App immediately:
  * Creates entry in `UserEvents` SQLite table with `synced = false`
  * Copies event data plus user customizations
  * Enqueues sync operation: `{type: 'CREATE', collection: 'calendar_events', docId: '[eventId]', payload: {...}}`
  * Closes edit screen
* Events list updates instantly:
  * Event now shows "Added to Calendar" badge
  * Add button changes to "Edit" or "Remove"
* `ConnectivityIndicator`: "Offline - 1 event pending sync"
* When online:
  * `SyncService` creates document in Firestore: `users/{uid}/calendar_events/{eventId}`
  * On success: marks `synced = true`
  * On failure: exponential backoff retry
  * Toast on completion: "Event added to your calendar"

**EC-EVENTS3 — "Edit Calendar Event with Flaky Connection"**

**Context change:** User opens edit screen for calendar event, connection drops during save.

**System reaction:**
* Edit screen loads from `UserEvents` SQLite cache (instant)
* Shows current customizations (notes, location)
* User makes changes and taps "Save"
* Even if network fails during save:
  * Changes written to SQLite immediately
  * Existing record updated with `synced = false`
  * Sync operation enqueued: `{type: 'UPDATE', ...}`
* UI updates optimistically:
  * Edit screen closes
  * Event list reflects new data
* `ConnectivityIndicator`: "Connection issues - Changes will sync automatically"
* Background retry mechanism:
  * Attempts Firestore update with exponential backoff
  * Continues until success or user manually retries
  * No user intervention required

**EC-EVENTS4 — "Cache Expiration and Refresh"**

**Context change:** User opens Events screen after 36 hours (cache expired).

**System reaction:**
* **If online:**
  * Shows brief loading spinner
  * Fetches fresh events from API
  * Deletes expired entries from `CachedEvents` table (automatic cleanup)
  * Writes new events with fresh `expiresAt` timestamp (24 hours from now)
  * Renders updated list

* **If offline:**
  * Shows expired cached events with warning banner: "Cache expired - Events may be outdated"
  * Allows browsing and adding to calendar normally
  * User events (added to calendar) remain fully accessible regardless of cache state
  * When connectivity returns:
    * Automatic background refresh
    * Cache rebuilt with fresh data
    * Warning banner disappears

**EC-EVENTS5 — "API Response Format Flexibility"**

**Context change:** API response format changes (e.g., from direct array to nested object).

**System reaction:**
* Service layer handles multiple response structures:
  ```dart
  if (decodedBody is List) {
    // Direct array
    jsonData = decodedBody;
  } else if (decodedBody is Map<String, dynamic>) {
    // Nested object - try common keys
    if (decodedBody.containsKey('events')) {
      jsonData = decodedBody['events'];
    } else if (decodedBody.containsKey('data')) {
      jsonData = decodedBody['data'];
    }
  }
  ```
* Prevents breaking changes from API updates
* Graceful fallback if no recognized format found
* Error logged but app continues functioning
* User sees cached data until API issue resolved



## iOS


### Teacher Repository (Ángel)

* The TeacherRepository implements an eventual connectivity strategy by queuing all changes (add, update, delete) to teacher data when the device is offline. These operations are stored locally in a persistent queue (e.g., using UserDefaults or Core Data). When network connectivity is restored, the repository automatically synchronises all pending changes with the remote Firestore database, ensuring data consistency across devices. The system provides immediate feedback in the UI, reflecting local changes instantly, and transparently resolves conflicts during sync. This approach guarantees robust offline support and seamless data recovery, allowing users to manage teacher information without interruption regardless of connectivity.

### Schedule Repository (Julian Parra)

* The ScheduleRepository implements an eventual connectivity strategy by prioritising local persistence for all timetable-related operations (creating, updating, and deleting classes or study blocks) and deferring remote synchronisation when the device is offline. Changes are first applied to a local store (e.g., a lightweight relational database or on-device cache), allowing the UI to update immediately and reflect the latest state of the user’s schedule without waiting for the network. When connectivity becomes available again, the repository automatically replays all pending operations against the remote backend (e.g., Firestore), reconciling differences and ensuring that the server-side calendar remains consistent with the local state. This approach guarantees that students can manage and adjust their schedule seamlessly regardless of network conditions, while still maintaining eventual consistency between local and remote data.

### Events(Ana Sánchez)

*In the Event View we designed for eventual connectivity:* the feature never ‘disappears’ when the network is down. When the user opens the screen, we first try to read the last saved list of events from local storage and render that immediately. In parallel we attempt a network request to the events endpoint. If the request succeeds, we update the UI and overwrite the local copy; if it fails, we keep showing the stored data and display a subtle message indicating that we are using offline information. This means the functionality still exists and is useful even with intermittent or no connectivity, and the system converges to fresh data whenever the network becomes available again.
</details>

<details>
<summary><h1>Local Storage</h1></summary>
<be>

## Android
### Schedules with AI Import / LOCAL-ONLY + DRIFT PERSISTENCE (Sebastián Contreras Salazar)

For the Schedules feature on Android/Flutter we extend the local storage tree by treating schedule data and AI imports as first-class domain entities in **Drift (SQLite)**:

**Storage Architecture**

* **Domain data in SQLite (Local › Private › DB):**
  * `schedule_events` table — stores all calendar entries (classes, exams, custom events) with fields such as:
    * `id` (UUID, primary key)
    * `userId`
    * `title`, `location`
    * `weekday`, `startTime`, `endTime`
    * `recurrence` (none/weekly/custom)
    * `source` (`manual`, `ai_import`, `remote_sync`)
    * `synced` flag, `updatedAt` timestamp
  * `schedule_imports` table — keeps a minimal audit trail of AI imports:
    * `importId` (UUID)
    * `imageHash` / `imageMetadata` (no raw bitmap)
    * `createdEventsCount`
    * `createdAt`
    This helps us debug and analyze AI adoption without storing sensitive images long-term.
* **Ephemeral image cache (Local › Private › Cache):**
  * The actual timetable photos (bitmaps) live only in the app’s cache directory while the AI import flow is active.
  * After the user confirms or cancels, the temporary images are either:
    * Deleted, or
    * Kept as a short-lived cache entry (e.g., for “Re-open last import”) with a TTL-based cleanup job.
  * No timetable photo is written to SharedPreferences or external storage.
* **Preferences (Local › Private › Preferences):**
  * Lightweight settings for the Schedules feature (e.g., default view: week/day, last selected term, “auto-open AI review after import”) are stored in SharedPreferences.
  * This keeps the DB focused on structured domain data, while preferences remain fast and private.

**Data Access Patterns**

* **DAO + Repository pattern:** Drift DAOs (`ScheduleEventDao`, `ScheduleImportDao`) expose type-safe queries; a `ScheduleRepository` coordinates SQLite and Firebase:
  * `getEventsForWeek(userId, weekRange)`
  * `createEventsFromAiImport(importId, events)`
  * `updateEvent(...)`, `deleteEvent(...)`
* **Local source of truth:** The calendar UI always observes SQLite; Firestore is treated as a sync peer. This guarantees the schedule is available offline and avoids special UI branches for “remote vs. local” data.

**Lifecycle & Cleanup**

* **Soft-delete vs. purge:** Events deleted by the user are initially marked as `deleted = true` and `synced = false` to be propagated to Firebase. Once the remote delete is confirmed, a background job purges them from SQLite.
* **Import history retention:** `schedule_imports` entries can be trimmed by age (e.g., older than 30 days) to limit storage usage while still offering meaningful analytics on recent AI imports.
* **Security & privacy:** All content stays in the app’s private sandbox. No timetable images or event data are written to external/shared storage; only anonymized metadata is used for analytics if needed.

### Week View & Class Detail / DRIFT PERSISTENCE WITH MULTI-SOURCE EVENT AGGREGATION (Fabrizio Corzo)

For the Week View feature on Android/Flutter, we extend the local storage architecture by treating calendar events from multiple sources (classes, assignments, exams, personal events) as unified domain entities in **Drift (SQLite)**:

**Storage Architecture**

* **Domain data in SQLite (Local › Private › DB):**
  * `calendar_events` table — unified storage for all displayable events with fields:
    * `id` (String, primary key, UUID)
    * `userId` (String, indexed)
    * `title` (String) — subject name or custom event title
    * `description` (String, nullable)
    * `eventType` (String) — enum: `class`, `assignment`, `exam`, `personal`
    * `startTime` (DateTime, indexed) — event start timestamp
    * `endTime` (DateTime, indexed) — event end timestamp
    * `location` (String, nullable) — room/building code
    * `color` (String) — hex color for visual grouping
    * `subjectId` (String, nullable) — link to academic subject
    * `teacherId` (String, nullable) — link to teacher profile
    * `recurrence` (String, nullable) — recurrence pattern JSON
    * `priority` (String, nullable) — for assignments: `high`, `medium`, `low`
    * `completed` (Boolean) — for assignments/tasks
    * `synced` (Boolean) — sync status flag
    * `sourceCollection` (String) — tracks origin: `classes`, `assignments`, `exams`, `events`
    * `sourceDocId` (String) — original Firestore document ID
    * `createdAt` (DateTime)
    * `updatedAt` (DateTime, indexed)
  * Composite indexes:
    * `(userId, startTime)` for efficient weekly range queries
    * `(userId, eventType, startTime)` for filtered views
    * `(userId, synced, updatedAt)` for sync queue processing

  * `week_cache_metadata` table — tracks loaded weeks for smart cache invalidation:
    * `weekStartDate` (DateTime, primary key)
    * `userId` (String)
    * `lastFetchedAt` (DateTime)
    * `eventCount` (Int)
    * `hasPendingChanges` (Boolean)
    This helps determine when to refresh a week's data (e.g., >15 min old)

* **Conflict detection cache (Local › Private › Cache):**
  * Computed conflict data stored in-memory only (not persisted to SQLite)
  * Structure: `Map<String, List<ConflictInfo>>` keyed by date
  * `ConflictInfo` contains:
    * List of overlapping event IDs
    * Severity level (warning vs error)
    * Suggested resolution (if applicable)
  * Rebuilt on-demand when week data changes or user navigates to new week
  * Cleared on app termination (ephemeral by design)

* **Preferences (Local › Private › Preferences):**
  * Week View settings stored in SharedPreferences:
    * `defaultWeekStartDay` (String) — "monday" or "sunday"
    * `weekViewTimeRange` (JSON) — start/end hours for calendar grid
    * `lastViewedWeekStart` (DateTime ISO string)
    * `enableConflictWarnings` (Boolean)
    * `autoScrollToNow` (Boolean)
  * These remain fast-access key-value pairs, not mixed with structured event data

**Data Access Patterns**

* **DAO + Repository pattern:**
  * `CalendarEventDao` (Drift DAO) exposes type-safe queries:
    * `getEventsForWeek(userId, weekStart, weekEnd): Stream<List<CalendarEvent>>`
    * `getEventById(id): Future<CalendarEvent?>`
    * `upsertEvents(events): Future<void>` — batch insert/update
    * `deleteEvent(id): Future<void>`
    * `getUnsyncedEvents(): Future<List<CalendarEvent>>`
  * `WeekViewRepository` coordinates SQLite and Firestore:
    * Implements #5 Cache-then-Network pattern
    * Handles conflict with Firestore updates (uses `updatedAt` timestamp)
    * Manages sync queue for offline modifications

* **Local source of truth:**
  * Week View UI observes SQLite via `Stream<List<CalendarEvent>>`
  * All UI updates are driven by database changes (reactive pattern)
  * Firestore is treated as a sync peer, never directly read by UI layer
  * This guarantees consistent offline/online behavior without special branching

**Multi-Source Event Aggregation**

* When Week View loads, repository queries multiple Firestore collections in parallel:
  ```dart
  Future<void> loadWeekEvents(String userId, DateTime weekStart, DateTime weekEnd) async {
    final futures = await Future.wait([
      _loadClasses(userId, weekStart, weekEnd),
      _loadAssignments(userId, weekStart, weekEnd),
      _loadExams(userId, weekStart, weekEnd),
      _loadPersonalEvents(userId, weekStart, weekEnd),
    ]);
    
    final allEvents = futures.expand((list) => list).toList();
    await _calendarEventDao.upsertEvents(allEvents); // Batch write to SQLite
  }
  ```
* Each loader transforms Firestore documents into unified `CalendarEvent` model
* SQLite stores normalized data; UI doesn't care about source collection
* `sourceCollection` and `sourceDocId` fields preserve origin for sync-back operations

**Lifecycle & Cleanup**

* **Soft-delete vs. purge:**
  * Deleted events marked as `deleted = true`, `synced = false`
  * After successful Firestore delete confirmation, purged from SQLite
  * Prevents accidental data loss if user goes offline mid-delete

* **Week cache expiration:**
  * Background job runs daily to clean `week_cache_metadata` entries >30 days old
  * Associated events for expired weeks are retained if referenced by recurring series
  * Ensures storage doesn't grow unbounded with historic week data

* **Conflict cache lifecycle:**
  * In-memory conflict data rebuilt when:
    * Week data changes (new events, edits, deletes)
    * User navigates to different week
    * App resumes from background (if >5 min elapsed)
  * Not persisted to disk (computed on-demand from SQLite event data)

**Security & Privacy**

* All calendar data confined to app's private sandbox
* No event information written to external storage or shared preferences
* SQLite database encrypted at rest using `sqlcipher_flutter` plugin
* Sensitive fields (location, description) never logged or sent to analytics

### University Events / DUAL-TIER SQLITE STORAGE (Laura)

For University Events, we implement a two-tier local storage strategy that distinguishes between events the user adds to their calendar versus events they're just browsing:

**Storage Architecture**

* **Tier 1: User Events (Local › Private › DB › `UserEvents` table)**
  * Events user has explicitly added to their personal calendar
  * Full persistence with Firestore sync
  * Fields:
    * `id` (String, primary key) — event ID from API
    * `userId` (String, indexed)
    * `title`, `description` (String)
    * `startDateTime`, `endDateTime` (DateTime)
    * `location` (String, nullable) — original location
    * `imageUrl`, `eventUrl`, `category` (String, nullable)
    * `userNotes` (String, nullable) — personal notes
    * `userLocation` (String, nullable) — custom location override
    * `addedAt` (DateTime) — when added to calendar
    * `createdAt`, `updatedAt` (DateTime)
    * `synced` (Boolean) — sync status flag
    * `syncStatus` (String) — 'synced', 'pending', 'failed'
    * `lastSyncedAt` (DateTime, nullable)
  * Composite index: `(id, userId)` primary key
  * Survives app restarts and cache clears
  * Synced to Firestore `users/{uid}/calendar_events/`

* **Tier 2: Cached Events (Local › Private › DB › `CachedEvents` table)**
  * Events fetched from API for browsing only
  * Temporary cache with expiration
  * Not synced to Firestore (reduces costs)
  * Fields:
    * `id` (String, primary key) — event ID from API
    * `title`, `description` (String)
    * `startDateTime`, `endDateTime` (DateTime, nullable)
    * `location`, `imageUrl`, `eventUrl`, `category` (String, nullable)
    * `cachedAt` (DateTime) — when cached
    * `expiresAt` (DateTime) — 24 hours after cachedAt
  * Automatically cleaned up when expired
  * Rebuilt on API refresh

* **Preferences (Local › Private › Preferences):**
  * Lightweight settings in SharedPreferences:
    * `lastEventRefreshTime` (DateTime ISO string)
    * `selectedEventCategory` (String) — persists filter selection
    * `eventCacheExpiratio nHours` (int) — default 24

**Data Access Patterns**

* **DAO + Repository pattern:**
  * `UserEventDao` (Drift DAO):
    * `getUserEvents(userId): Stream<List<UserEventEntity>>`
    * `getUserEventById(eventId, userId): Future<UserEventEntity?>`
    * `isEventInCalendar(eventId, userId): Future<bool>`
    * `upsertUserEvent(event): Future<void>`
    * `deleteUserEvent(eventId, userId): Future<void>`
    * `getPendingSync(): Future<List<UserEventEntity>>`

  * `CachedEventDao` (Drift DAO):
    * `getValidCachedEvents(): Future<List<CachedEventEntity>>`
    * `getCachedEventById(eventId): Future<CachedEventEntity?>`
    * `cacheEvents(events): Future<void>` — batch insert
    * `deleteExpiredEvents(): Future<void>`
    * `clearCache(): Future<void>`

  * `EventRepository` coordinates both DAOs:
    * Implements dual-tier logic
    * Manages Firestore sync for user events
    * Handles API refresh for cached events

* **Read pattern:**
  * Events screen queries both tables:
    ```dart
    final cachedEvents = await _cachedEventDao.getValidCachedEvents();
    final userEventIds = await _userEventDao.getUserEvents(userId)
        .map((events) => events.map((e) => e.id).toSet());

    // Merge and mark which events are in calendar
    final displayEvents = cachedEvents.map((cached) =>
      UniversityEvent.fromCached(cached).copyWith(
        isAddedToCalendar: userEventIds.contains(cached.id)
      )
    ).toList();
    ```

**Lifecycle & Cleanup**

* **Cache expiration:**
  * Background job runs on app startup and hourly:
    ```dart
    await _cachedEventDao.deleteExpiredEvents(); // WHERE expiresAt < NOW()
    ```
  * Typical retention: 24 hours
  * User can manually refresh to rebuild cache

* **User event persistence:**
  * User events never auto-deleted
  * Soft-delete pattern: marked `deleted = true` until Firestore sync confirms
  * Full purge only when user explicitly removes from calendar

* **Cache size management:**
  * Limits cached events to most recent 100
  * Older events automatically pruned during refresh
  * Prevents unbounded storage growth

**Security & Privacy**

* All data confined to app's private SQLite database
* No events written to SharedPreferences or external storage
* User customizations (notes, location) encrypted at rest with `sqlcipher_flutter`
* Cached events contain no user-specific data (safe for temporary storage)

**Sync Strategy**

* **User Events (Tier 1):**
  * Write-behind with sync queue
  * Optimistic UI updates
  * Background sync to Firestore with exponential backoff
  * Conflict resolution uses `updatedAt` timestamp

* **Cached Events (Tier 2):**
  * Never synced to Firestore
  * Refreshed from API when:
    * User opens Events screen (if cache >15 min old)
    * User manually pulls to refresh
    * Cache expired (>24 hours)
  * No conflict resolution needed (API is source of truth)


## iOS

### Local Storage / PERSISTENT ON-DEVICE DATA WITH LRU CACHING AND OFFLINE-FIRST STRATEGY (Julian Parra)
* Strategies: AceUp uses a local persistent storage layer to ensure that key user data—such as the authenticated session, schedule information, and previously loaded profile attributes—remains available even without network connectivity. Session metadata and lightweight user information are stored using a compact relational structure on-device (e.g., SQLite/SwiftData), enabling the app to restore the user’s state instantly on launch without re-authenticating or re-fetching remote data. This guarantees immediate access to the calendar and reduces dependency on network calls during startup.

### Week View / RELATIONAL DATABASE WITH INDEXED TIME QUERIES (Ángel)

* Strategies: The WeekView relies on a local relational database (such as SwiftData) to store events, assignments, and classes, with indexed date/time fields for efficient weekly queries. When displaying the week, the system performs a single indexed query to retrieve all relevant events within the selected date range, enabling fast UI rendering and smooth navigation. The schema supports joins for contextual displays (e.g., linking events to teachers or courses). Background sync keeps the local database consistent with remote sources, and all changes are committed transactionally for data integrity and offline access.

### Events (Ana Sánchez)

For local storage we persist the events that come from the server as a JSON file/Core Data entity on the device. Every time the Event View successfully fetches fresh events, we encode them and store them locally. On the next launch, before hitting the network, the view model loads this local snapshot and exposes it to the UI, so the user always sees something, even in airplane mode. This also reduces unnecessary network calls because we don’t need to re-download the same information just to reopen the screen.

</details>

<details>
<summary><h1>Multi-Threading</h1></summary>
<be>

## Android
### Schedules with AI Import / ISOLATE-SAFE OCR PIPELINE (Sebastián Contreras Salazar)

The Schedules feature uses Flutter’s isolate-based concurrency model to keep the UI smooth while processing potentially large timetable images and running OCR with `google_mlkit_text_recognition`.

**Threading Strategy**

* **Main isolate (UI only):**
  * Handles navigation (open Schedules, open AI Import flow, open manual editor).
  * Manages ViewModel state (`isImporting`, `proposedEvents`, error banners).
  * Renders the calendar, review screens, and forms.
  * Runs only lightweight logic (<16 ms per frame) to maintain 60 FPS.

* **Image pre-processing in background isolates:**
  * When the user selects or captures a photo, the app immediately offloads heavy work (decode, rotate, downscale, compress) to a background isolate using `compute()`:
    ```dart
    final processed = await compute(_preprocessScheduleImage, rawImageBytes);
    ```
  * The pre-processing function:
    * Normalizes orientation.
    * Downscales the bitmap to a target resolution.
    * Adjusts contrast if needed for better OCR.
  * The main isolate only receives the final processed bytes / path, ready for MLKit.

* **MLKit text recognition (async off the UI thread):**
  * The `google_mlkit_text_recognition` plugin runs its native recognition pipeline off the main UI thread.
  * The Dart API is fully async:
    ```dart
    final recognisedText = await textRecognizer.processImage(inputImage);
    ```
  * This call suspends without blocking the UI; the calendar and other screens remain responsive while OCR is running.

* **Parsing and event generation in background:**
  * Once `RecognisedText` is available, we pass the blocks and lines to a pure-Dart parser function.
  * For large timetables (many blocks/lines), the parser runs in a separate isolate via `compute()`:
    ```dart
    final proposedEvents = await compute(
      _parseScheduleFromText,
      recognisedTextData,
    );
    ```
  * This prevents CPU-heavy parsing from causing jank when dealing with dozens of rows and multiple days.

* **Batch DB writes and sync queue processing:**
  * Creating many events at once (e.g., 20–40 classes) is handled as a single batched operation in Drift, which itself uses background isolates for queries and transactions.
  * The sync queue processing (writing events to Firebase) runs in a background service/isolated task with timeouts and exponential backoff, just like other write-behind features.

**Safety & Monitoring**

* No `notifyListeners()` calls happen from background isolates; only the main isolate updates reactive UI state.
* Long-running work (image manipulation, parsing, batch writes) is logged with timings so we can ensure the pipeline stays within acceptable latencies.
* If the OCR or parsing isolate fails, the UI receives a clear error state (“We couldn’t read this timetable, please retake the photo”) without freezing or crashing.

### Week View & Class Detail / ISOLATE-BASED EVENT PROCESSING AND LAYOUT COMPUTATION (Fabrizio Corzo)

The Week View feature leverages Flutter's isolate-based concurrency model to maintain 60 FPS UI performance while processing potentially hundreds of calendar events, computing complex layouts, and detecting scheduling conflicts.

**Threading Strategy**

* **Main isolate (UI only):**
  * Handles user gestures (swipe, tap, scroll) on calendar grid
  * Manages ViewModel state (`currentWeek`, `selectedEvent`, `isLoading`)
  * Renders week calendar with CustomPainter for efficient drawing
  * Animates week transitions and event highlight effects
  * Executes only lightweight logic (<16 ms per frame) to maintain smooth scrolling

* **Event data loading in background:**
  * When user navigates to new week, heavy database queries offloaded to Drift's background isolate:
    ```dart
    // Drift automatically runs queries in background isolate
    final events = await _calendarEventDao.getEventsForWeek(
      userId: currentUserId,
      weekStart: weekStart,
      weekEnd: weekEnd,
    );
    ```
  * Drift's built-in isolate pool handles:
    * SQL query parsing and execution
    * Complex joins for event + subject + teacher data
    * Result set deserialization into Dart objects
  * Main isolate only receives final `List<CalendarEvent>` for rendering

* **Conflict detection in compute isolate:**
  * Detecting overlapping events for 7 days × ~50 events = ~350 pairwise comparisons
  * CPU-intensive work delegated to background isolate:
    ```dart
    final conflicts = await compute(
      _detectEventConflicts,
      CalendarConflictInput(
        events: weekEvents,
        conflictThreshold: Duration(minutes: 15),
      ),
    );
    ```
  * `_detectEventConflicts` function:
    * Sorts events by start time
    * Uses sweep-line algorithm for O(n log n) overlap detection
    * Groups conflicts by time range
    * Returns minimal conflict data structure
  * Main isolate receives processed conflicts and renders warning icons

* **Layout computation for event blocks:**
  * Computing pixel positions for overlapping events requires:
    * Time-to-Y-coordinate conversion
    * Horizontal stacking algorithm for concurrent events
    * Event block height based on duration
    * Collision detection for positioning
  * For weeks with dense schedules (>20 events per day), offloaded to compute isolate:
    ```dart
    final layouts = await compute(
      _computeEventLayouts,
      EventLayoutInput(
        events: dayEvents,
        gridStartHour: 7,
        gridEndHour: 19,
        hourHeight: 60.0,
        maxStackWidth: 3,
      ),
    );
    ```
  * Returns pre-computed `Rect` positions for each event
  * Main isolate simply draws rectangles at specified positions

* **Firestore batch queries in parallel:**
  * Loading week data from multiple collections uses parallel futures:
    ```dart
    final results = await Future.wait([
      _firestore.collection('users/$userId/terms/$termId/subjects/$subjectId/classes')
        .where('dayOfWeek', whereIn: [1,2,3,4,5,6,7])
        .get(),
      _firestore.collection('users/$userId/terms/$termId/subjects/$subjectId/assignments')
        .where('dueDate', isGreaterThanOrEqualTo: weekStart)
        .where('dueDate', isLessThan: weekEnd)
        .get(),
      // ... other collections
    ]);
    ```
  * Each Firestore query executes on separate background thread (native Firebase SDK handles this)
  * Dart main isolate awaits all futures concurrently
  * Total loading time: ~800ms parallel vs ~3.2s sequential (4× speedup)

* **Batch SQLite writes:**
  * After fetching events from Firestore, bulk insert into SQLite:
    ```dart
    await _database.batch((batch) {
      for (final event in allEvents) {
        batch.insert(_calendarEventsTable, event.toCompanion());
      }
    });
    ```
  * Drift automatically executes batch in background isolate
  * Single transaction ensures atomicity
  * Main isolate receives completion signal without blocking UI

**Performance Optimizations**

* **Throttled conflict detection:**
  * Conflict recomputation triggered only when:
    * Week data changes (new events loaded)
    * User edits event time/duration
    * User navigates to different week
  * Debounced with 300ms delay to prevent excessive computation during rapid navigation
  * Previous computation cancelled if new navigation event arrives

* **Lazy layout computation:**
  * Event layouts computed per-day, not entire week at once
  * Only visible days (current + adjacent) trigger layout computation
  * Days outside viewport use placeholder layouts
  * When user scrolls to reveal new day, layout computed on-demand in background

* **Isolate warmup:**
  * On app startup, spawn and warmup compute isolate pool:
    ```dart
    await compute(_warmupIsolate, null); // Dummy computation
    ```
  * Subsequent compute calls reuse existing isolates (no spawn overhead)
  * Reduces first conflict detection latency from ~500ms to ~150ms

**Safety & Monitoring**

* **No direct UI updates from background isolates:**
  * Background isolates only return data to main isolate
  * Main isolate updates ViewModel state and triggers `notifyListeners()`
  * Prevents race conditions and UI state corruption

* **Timeout protection:**
  * All compute operations have timeout limits:
    * Conflict detection: 2 seconds max
    * Layout computation: 1 second max
  * If timeout exceeded, return partial results or empty list
  * UI shows degraded state (e.g., "Some conflicts may not be shown") instead of freezing

* **Error handling:**
  * Background isolate exceptions caught and wrapped:
    ```dart
    try {
      final result = await compute(_detectConflicts, input);
    } catch (e, stack) {
      print('Conflict detection failed: $e\n$stack');
      return ConflictResult.empty(); // Graceful degradation
    }
    ```
  * Main isolate logs error but continues rendering calendar without conflicts
  * User sees functional calendar even if conflict detection fails

* **Performance monitoring:**
  * Key operations instrumented with timeline events:
    ```dart
    Timeline.startSync('week-view-load');
    // ... loading logic
    Timeline.finishSync();
    ```
  * DevTools Timeline shows exact duration of background work
  * Helps identify bottlenecks (e.g., "layout computation taking >500ms")

### University Events / ASYNC NETWORK AND PARSING (Laura)

The University Events feature uses Flutter's async/await pattern and isolate-based concurrency to maintain UI responsiveness during network requests and data parsing.

**Threading Strategy**

* **Main isolate (UI only):**
  * Handles user interactions (scrolling, filtering, tapping events)
  * Manages ViewModel state (`isLoading`, `events`, `selectedCategory`)
  * Renders event cards and category filters
  * Executes only lightweight UI logic to maintain 60 FPS

* **Network requests (async off UI thread):**
  * HTTP requests to university events API run asynchronously:
    ```dart
    final response = await http.get(uri, headers: {...}).timeout(Duration(seconds: 15));
    ```
  * Native platform HTTP client handles network I/O on background threads
  * Main isolate suspends (doesn't block) while waiting for response
  * UI remains fully interactive during network request

* **JSON parsing and transformation:**
  * Response decoding happens synchronously but quickly:
    ```dart
    final dynamic decodedBody = json.decode(response.body);
    ```
  * For typical responses (<100 events, ~50KB JSON), parsing completes in <20ms
  * Stays within frame budget, no isolate needed
  * If responses grow larger (>500 events, >500KB), consider moving to compute isolate

* **Event model creation:**
  * Transforming JSON into `UniversityEvent` objects uses map/where chain:
    ```dart
    return jsonData
        .map((json) => _parseEventFromApi(json as Map<String, dynamic>))
        .where((event) => event != null)
        .cast<UniversityEvent>()
        .toList();
    ```
  * Lazy evaluation ensures minimal work
  * Only valid events materialized into list
  * Typical processing time: 10-30ms for 50 events

* **Database operations (Drift background isolates):**
  * All SQLite writes and reads handled by Drift's isolate pool:
    ```dart
    await _cachedEventDao.cacheEvents(events); // Runs in background
    final userEvents = await _userEventDao.getUserEvents(userId); // Background
    ```
  * Main isolate receives completion signals without blocking
  * UI updates reactively when database streams emit new data

**Performance Optimizations**

* **Debounced category filtering:**
  * When user changes category filter, debounce with 150ms delay
  * Prevents excessive rebuilds during rapid filter switching
  * Filtered list computation happens in main isolate (fast enough for <100 items)

* **Lazy image loading:**
  * Event card images loaded asynchronously with `CachedNetworkImage`
  * Placeholder shown while loading
  * Images cached in memory and disk by package
  * Main thread never blocks on image decoding

* **Incremental list rendering:**
  * ListView.builder ensures only visible event cards built
  * Off-screen cards not instantiated until scrolled into view
  * Typical visible items: 3-5 cards at a time
  * Smooth scrolling even with 100+ events in list

**Safety & Monitoring**

* **Timeout protection:**
  * Network requests timeout after 15 seconds:
    ```dart
    await http.get(uri).timeout(Duration(seconds: 15));
    ```
  * On timeout, throw exception caught by try-catch
  * UI shows error state with retry button
  * User never sees indefinite spinner

* **Error handling:**
  * All async operations wrapped in try-catch:
    ```dart
    try {
      final events = await fetchEvents();
    } catch (e) {
      print('Error fetching events: $e');
      rethrow; // Or handle gracefully
    }
    ```
  * Network errors, parsing errors, database errors all handled
  * User sees appropriate error messages
  * App continues functioning (shows cached data if available)

* **State management safety:**
  * ViewModel updates only on main isolate
  * `notifyListeners()` never called from background work
  * Async operations check if widget still mounted:
    ```dart
    if (!mounted) return; // Don't update disposed widget
    ```


## iOS

### Schedule (Julian Parra)
* Strategies: AceUp employs Swift’s structured concurrency model (async/await, Task, and @MainActor) to ensure all network-bound and database-heavy operations execute off the main thread. Authentication, schedule loading, and avatar retrieval are dispatched to background tasks, allowing the UI to remain fully responsive during login, data parsing, or timetable reconstruction. By isolating network requests (e.g., Firestore queries and avatar downloads) to background worker threads, AceUp prevents UI stalls and eliminates frame drops during user interactions.

### Teacher (Ángel)

* The TeacherRepository uses multi-threading by performing all network and database operations on background threads using Swift’s concurrency model (async/await and Task). Fetching, saving, or updating teacher data is dispatched to a background queue, ensuring the main UI thread remains responsive. Results are returned to the main thread for UI updates via @MainActor. This prevents UI freezes during long-running operations, enables parallel data fetching (e.g., loading multiple teacher profiles simultaneously), and improves overall app performance.

### Multithreading

The Event View uses Swift concurrency to keep the UI responsive. The view model runs the network fetch and the disk read on background tasks using async/await, and only publishes the results back on the main actor once the data is ready. In practice this means that decoding JSON and reading or writing the cached file never block the main thread, so scrolling and interactions stay smooth while work is happening in the background. During profiling we can see that the heavy operations run off the main thread, which is exactly what we want for good perceived performance.

### Week View (Ángel)

* The WeekView leverages multi-threading by executing all event, assignment, and schedule queries on background threads. When loading weekly data, the system uses concurrent tasks to fetch events, assignments, and external calendar entries in parallel. Data aggregation and conflict detection are performed off the main thread, with results delivered to the UI using @MainActor. This approach ensures smooth scrolling, fast week navigation, and instant updates, even when handling large datasets or syncing with remote sources.

</details>

<details>
<summary><h1>Caching</h1></summary>
<be>

## Android
### Schedules with AI Import / MULTI-LAYER SCHEDULE CACHING (Sebastián Contreras Salazar)

For Schedules we reuse the multi-layer caching approach and tailor it to timetable data and AI imports:

**L1 — In-Memory Cache (Session-level)**

* The Schedules ViewModel maintains an in-memory list of:
  * Current week’s events.
  * Recently generated “proposed events” from the latest AI import.
* When the user navigates between days or returns from the review screen, the calendar reuses this in-memory state instead of re-querying SQLite, making day/week switching effectively instant.
* The in-memory cache is invalidated whenever:
  * Events are created/updated/deleted.
  * A new AI import is confirmed.
  * The user switches term/semester.

**L2 — SQLite Cache (Persistent Source of Truth)**

* All schedule events live in Drift/SQLite as the persistent cache:
  * Reads: the Schedules screen is always rendered from SQLite first, so the calendar works offline.
  * Writes: successful remote operations (Firebase) always write back to SQLite (`#4 Cached-on-network-response`) to keep local data fresh.
* Background refresh:
  * When the user opens the Schedules screen and is online, we refresh events in the background and merge any server-side changes.
  * A small `lastSyncAt` timestamp helps us decide when to silently refresh (e.g., if the data is older than 15–30 minutes).

**L3 — Computed Layout & AI Import Cache**

* **Computed layout cache:**
  * The weekly grid layout (per-day buckets, pre-computed positions for each event block) is cached in memory for the active week so scrolling and re-entering the screen doesn’t recompute layout on every frame.
  * When events change, the layout cache for the affected days is invalidated and rebuilt lazily.
* **AI proposal cache:**
  * For a successful AI import, we keep:
    * The list of parsed “proposed events”.
    * Lightweight metadata about the source image (hash, dimensions).
  * This allows us to:
    * Re-open the last import quickly if the user navigates away before confirming.
    * Analyze later how many proposals were accepted vs. discarded (feature quality).
  * The cached proposals are short-lived and can be trimmed on app restart or when a new import starts.

**Cache Management & Cleanup** (Sebastián Contreras Salazar)

* **Size control:** Old AI import metadata and unused schedule events (soft-deleted and successfully synced) are periodically cleaned up in a background task to prevent unbounded growth.
* **Offline behavior:** When offline, the user always sees the SQLite-backed calendar, enriched with any in-memory state already loaded for the current session. AI imports and manual changes update both caches; remote sync happens later.
* **Consistency:** The caching layers never diverge from the Drift database as the source of truth. In-memory caches are derived from SQLite and are always invalidated on write operations, ensuring cache coherence across all schedule-related screens.

### Week View & Class Detail / MULTI-LAYER CALENDAR CACHING WITH INTELLIGENT PREFETCHING (Fabrizio Corzo)

For the Week View, we implement a sophisticated multi-layer caching strategy to deliver instant calendar rendering, smooth week navigation, and efficient memory usage even with hundreds of events across multiple weeks.

**L1 — In-Memory Cache (Session-level)**

* **Active week event cache:**
  * The `WeekViewModel` maintains an in-memory map of loaded weeks:
    ```dart
    final _weekCache = <DateTime, List<CalendarEvent>>{};
    ```
  * Key: week start date (normalized to Monday 00:00)
  * Value: complete list of events for that week (all types: classes, assignments, exams, personal)
  * Capacity: 5 weeks (current + 2 before + 2 after) = ~250 events max
  * Eviction: LRU policy removes oldest week when capacity exceeded

* **Pre-computed layout cache:**
  * After first render of a week, computed event block positions cached:
    ```dart
    final _layoutCache = <String, EventLayoutData>{};
    ```
  * Key: `"$weekStart-$dayOfWeek"` (e.g., "2025-11-24-monday")
  * Value: `EventLayoutData` containing:
    * Pre-calculated `Rect` positions for each event block
    * Stacking order for overlapping events
    * Conflict markers and their positions
  * Cache invalidation: when events for that day change (create/edit/delete)
  * Benefit: subsequent renders of same day are instant (<1ms vs ~50ms computation)

* **Conflict detection cache:**
  * Detected scheduling conflicts stored per week:
    ```dart
    final _conflictCache = <DateTime, List<ConflictGroup>>{};
    ```
  * Rebuilt only when event data changes for that week
  * Reused across week revisits without recomputation
  * Cleared on app termination (ephemeral data)

* **Subject color and teacher info cache:**
  * Frequently accessed auxiliary data cached in memory:
    ```dart
    final _subjectCache = <String, SubjectInfo>{}; // subjectId -> {name, color, teacher}
    ```
  * Prevents repeated SQLite queries for subject details when rendering event blocks
  * Capacity: 50 subjects (covers 95% of users' active courses)
  * TTL: 1 hour or until subject data updated

**L2 — SQLite Cache (Persistent Source of Truth)**

* **Unified event storage:**
  * All calendar events persisted in `calendar_events` table with indexes:
    * `(userId, startTime)` for weekly range queries
    * `(userId, eventType, completed)` for filtered views
  * Query pattern for week load:
    ```dart
    SELECT * FROM calendar_events 
    WHERE userId = ? 
      AND startTime >= ? 
      AND endTime < ?
    ORDER BY startTime ASC
    ```
  * Result: <100ms for typical week (~50 events)

* **Week metadata tracking:**
  * `week_cache_metadata` table stores:
    * `weekStartDate`: which weeks have been loaded
    * `lastFetchedAt`: timestamp of last Firestore refresh
    * `hasPendingChanges`: unsynchronized local edits exist
  * Used to decide cache freshness:
    * If `lastFetchedAt` > 30 minutes ago → trigger background refresh
    * If offline → serve cached data regardless of age

* **Background refresh strategy:**
  * When online, Week View implements **#5 Cache-then-Network**:
    1. Load week events from SQLite (instant display)
    2. Query Firestore in background for same week range
    3. Merge Firestore results into SQLite (upsert based on `sourceDocId`)
    4. UI auto-updates via reactive stream from SQLite
  * Conflict resolution: Firestore timestamp (`updatedAt`) wins over local if both have `synced = true`

* **Prefetch adjacent weeks:**
  * When user loads Week N, system automatically prefetches:
    * Week N-1 (previous week)
    * Week N+1 (next week)
  * Prefetch triggered after 500ms idle time (doesn't block current week render)
  * Stored in SQLite with `lastFetchedAt` timestamp
  * Benefit: swipe navigation to adjacent weeks feels instant (<50ms)

**L3 — Computed Aggregates Cache**

* **Daily event count cache:**
  * For month view or mini calendar, cached daily counts:
    ```dart
    final _dailyCountCache = <DateTime, int>{}; // date -> event count
    ```
  * Updated when events for that day change
  * Prevents expensive `COUNT(*)` queries when rendering calendar overviews

* **Busiest hours heatmap cache:**
  * Pre-computed statistics for "Insights" feature:
    * Which hours of day user is typically busiest
    * Which days of week have most classes
  * Recalculated weekly in background task
  * Stored as JSON in SharedPreferences
  * Reduces complex aggregation queries during Insights screen render

* **Conflict summary cache:**
  * High-level conflict statistics:
    * Total conflicts this week: `int`
    * Most conflicted day: `DateTime`
    * Unresolved conflicts: `List<String>` (event IDs)
  * Displayed in Week View header as quick status indicator
  * Recomputed only when conflict state changes

**Prefetching & Predictive Loading**

* **Swipe direction prediction:**
  * System tracks user's navigation pattern:
    * If user consistently swipes forward (future weeks) → prefetch +2, +3 weeks
    * If user reviews past weeks → prefetch -2, -3 weeks
  * Adaptive prefetching reduces cache misses by ~40%

* **Time-based prefetching:**
  * Monday morning (7-9 AM): automatically refresh current week
  * Sunday evening: prefetch next week
  * First day of month: prefetch entire month
  * Triggered by background WorkManager jobs when device is idle and charging

* **Smart cache warming:**
  * On app launch, if last-viewed week is >3 days old:
    * Prefetch current week + adjacent 2 weeks
    * Show loading indicator only if current week not in cache
  * On return from background (<5 min): no refresh (assume cache still valid)
  * On return from background (>5 min): background refresh current week

**Cache Management & Cleanup**

* **Memory pressure handling:**
  * When system low memory warning received:
    * Clear L1 in-memory caches except current week
    * Clear pre-computed layouts for non-visible days
    * Reduce subject cache capacity from 50 → 20
  * Caches automatically rebuild on-demand when accessed

* **Storage quota management:**
  * Background job runs weekly to clean SQLite:
    * Delete events older than 90 days (except recurring series)
    * Delete `week_cache_metadata` for weeks >60 days old
    * Vacuum database to reclaim space
  * Typical storage: ~5MB for 6 months of calendar data

* **Cache invalidation triggers:**
  * **Partial invalidation** (single week):
    * User edits/creates/deletes event in that week
    * Background sync updates events for that week
    * Clear L1 event cache and layout cache for affected week
    * SQLite automatically handles with upsert
  * **Full invalidation** (all weeks):
    * User switches term/semester
    * User logs out
    * App data cleared in settings
    * Clear all L1/L2 caches and force fresh load

* **Offline behavior:**
  * When offline, all caches served without time limits:
    * Show `lastFetchedAt` timestamp in UI: "Last updated 2 hours ago"
    * Allow all read operations normally
  * Writes (edits, creates) update L1 and L2 immediately:
    * Mark as `synced = false` in SQLite
    * Enqueue in sync queue
  * On reconnect, background sync:
    1. Push pending changes to Firestore
    2. Refresh affected weeks
    3. Update cache metadata

**Consistency Guarantees**

* **Cache coherence:**
  * L1 always derived from L2 (SQLite is source of truth)
  * L2 never diverges from Firestore for more than 30 minutes (background refresh)
  * Writes always go through: UI → L1 → L2 → Sync Queue → Firestore
  * No write bypasses cache layers (prevents stale data)

* **Optimistic UI with rollback:**
  * User edits → L1 and L2 updated immediately → UI reflects change
  * If Firestore sync fails after retries:
    * Roll back L2 change
    * Show error toast: "Failed to sync event edit - Changes reverted"
    * User can retry or edit again

* **Race condition prevention:**
  * All cache updates sequenced through ViewModel's single event stream
  * Background refresh doesn't overwrite local pending edits (check `synced` flag)
  * Optimistic updates locked during pending sync (prevent double-write)

### University Events / TIME-BOUNDED CACHE WITH FRESHNESS POLICY (Laura)

For University Events, we implement a time-bounded caching strategy with explicit freshness tracking to balance data recency with network efficiency.

**Caching Architecture**

* **L1 — In-Memory Cache (Session-level):**
  * ViewModel maintains current event list:
    ```dart
    List<UniversityEvent> _events = [];
    ```
  * Populated from L2 (SQLite) or API
  * Persists for app session lifetime
  * Cleared on app termination

* **L2 — SQLite Cache (Time-Bounded Persistent):**
  * Two separate tables for dual-tier storage:
    * `CachedEvents` — browsing cache (24-hour TTL)
    * `UserEvents` — calendar events (permanent)
  * Each cached event has `cachedAt` and `expiresAt` timestamps
  * Freshness check on every screen open

**Freshness Policy**

* **Cache age tracking:**
  * Store `lastEventRefreshTime` in SharedPreferences:
    ```dart
    final prefs = await SharedPreferences.getInstance();
    final lastRefresh = prefs.getString('lastEventRefreshTime');
    final lastRefreshTime = lastRefresh != null
        ? DateTime.parse(lastRefresh)
        : DateTime(1970);
    ```

* **Freshness decision tree:**
  ```dart
  final cacheAge = DateTime.now().difference(lastRefreshTime);

  if (cacheAge < Duration(minutes: 15)) {
    // Very fresh - serve from cache, no network call
    return _loadFromCache();
  } else if (cacheAge < Duration(hours: 2)) {
    // Moderately fresh - serve cache immediately, refresh in background
    _loadFromCache();
    _refreshInBackground();
  } else {
    // Stale - show cache with warning, force refresh
    _loadFromCache();
    await _forceRefresh();
  }
  ```

* **Expiration handling:**
  * Cached events auto-expire after 24 hours:
    ```dart
    SELECT * FROM cached_events
    WHERE expiresAt > ?  // WHERE expiresAt > NOW()
    ORDER BY startDateTime
    ```
  * Expired events excluded from results
  * Background cleanup job deletes expired entries:
    ```dart
    DELETE FROM cached_events WHERE expiresAt < ?  // < NOW()
    ```

**Cache Operations**

* **Read pattern:**
  ```dart
  Future<List<UniversityEvent>> loadEvents() async {
    // 1. Check freshness
    final cacheAge = _getCacheAge();

    // 2. Load from SQLite (instant)
    final cachedEvents = await _cachedEventDao.getValidCachedEvents();

    // 3. Merge with user calendar events
    final userEventIds = await _getUserEventIds();
    final events = cachedEvents.map((e) =>
      e.copyWith(isAddedToCalendar: userEventIds.contains(e.id))
    ).toList();

    // 4. Decide if refresh needed
    if (cacheAge > Duration(minutes: 15)) {
      _refreshInBackground();
    }

    return events;
  }
  ```

* **Write pattern (on API response):**
  ```dart
  Future<void> cacheApiResponse(List<UniversityEvent> events) async {
    final now = DateTime.now();
    final expiresAt = now.add(Duration(hours: 24));

    final entities = events.map((e) => CachedEventsCompanion(
      id: Value(e.id),
      title: Value(e.title),
      // ... other fields
      cachedAt: Value(now),
      expiresAt: Value(expiresAt),
    )).toList();

    await _cachedEventDao.cacheEvents(entities);

    // Update freshness timestamp
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('lastEventRefreshTime', now.toIso8601String());
  }
  ```

**Cache Invalidation**

* **Manual refresh:**
  * Pull-to-refresh gesture:
    ```dart
    Future<void> onRefresh() async {
      await _forceRefresh(); // Always hits API
      _updateLastRefreshTime();
    }
    ```

* **Automatic invalidation:**
  * On app startup after 24 hours
  * When user switches categories (if category-specific caching)
  * After user adds/removes event from calendar (only affects that event)

**Size Management**

* **Event count limits:**
  * Cache maximum 200 events from API
  * Oldest events pruned during refresh:
    ```dart
    // Keep only most recent 200 events
    DELETE FROM cached_events
    WHERE id NOT IN (
      SELECT id FROM cached_events
      ORDER BY startDateTime DESC
      LIMIT 200
    )
    ```

* **Storage estimates:**
  * Typical cached event: ~500 bytes
  * 200 events ≈ 100KB
  * User calendar events: unlimited (part of user data)

**Offline Behavior**

* **When offline:**
  * Serve cached events regardless of age
  * Display banner with cache age: "Offline - Showing events from [time] ago"
  * All user interactions work (browse, filter, add to calendar)
  * Additions to calendar queued for sync

* **When reconnected:**
  * Automatic background refresh if cache >15 minutes old
  * Silent update (no UI interruption)
  * Toast on completion: "Events updated"

**Consistency with User Calendar**

* **Dual-tier separation:**
  * Cached events (browsing) completely separate from user events (calendar)
  * User events never expire or auto-delete
  * When event added to calendar:
    ```dart
    // Copy from CachedEvents to UserEvents
    final userEvent = UserEventsCompanion(
      id: Value(cachedEvent.id),
      userId: Value(currentUserId),
      // ... copy all fields
      // ... add user customizations (notes, location)
      addedAt: Value(DateTime.now()),
    );
    await _userEventDao.upsertUserEvent(userEvent);
    ```

* **In-memory merge:**
  * Display list always shows merged view:
    * All cached events (browsing pool)
    * Mark which ones are in user's calendar
  * UI updates immediately when user adds/removes

**Cache Performance**

* **Typical metrics:**
  * Cold start (no cache): ~1.2s (API request + parse + cache write)
  * Warm start (fresh cache): ~150ms (SQLite read + in-memory mapping)
  * Warm start (stale cache): ~180ms display + background refresh
  * Cache hit rate: >85% for typical usage patterns

* **Optimization techniques:**
  * Indexed queries on `expiresAt` and `startDateTime`
  * Batch inserts for cache writes (all events in single transaction)
  * Lazy loading of event images (cached separately by image library)
  * Pre-filtering expired events at database level (not in Dart)


## iOS

### Schedule and avatar repository / IN-MEMORY CACHE WITH AVATAR & SCHEDULE RETRIEVAL OPTIMISATION (Julian)
* Strategies: AceUp implements an in-memory caching layer to deliver fast access to user session data, schedule entries, and profile assets—most notably the user’s avatar. When the app requires profile information or class data, it first queries the local cache for immediate retrieval; if the resource is present, the UI updates instantly without issuing network calls. If the cached item is missing or outdated, the system fetches the latest version from Firestore or remote storage and then refreshes the in-memory cache.


### Teacher Repository / IN-MEMORY CACHE WITH FIRESTORE FALLBACK (Ángel)

* Strategies: The TeacherRepository uses an in-memory cache for fast access to teacher profiles and associations, with Firestore as the persistent fallback. When teacher data is requested, the system first checks the local cache for immediate retrieval; if not found or outdated, it fetches from Firestore and updates the cache. All changes (add, edit, link/unlink) are instantly reflected in the cache and asynchronously synced to Firestore. The cache is refreshed on app launch and after sync events, ensuring up-to-date data, minimal network usage, and robust offline support.

### Teacher Repository / IN-MEMORY CACHE WITH FIRESTORE

For caching we treat the locally stored events as a time-bounded cache with a simple freshness policy. Along with the events we store the last-updated timestamp. When the user opens the Event View, we check that timestamp: if the data is still considered fresh (for example, updated within the last few hours), we serve it directly from the cache and optionally skip the network call; if it is stale, we still show it immediately but also trigger a refresh in the background. This cache avoids redundant API requests, improves load times, and, combined with the timestamp, gives us a clear and explainable caching strategy rather than just ‘saving things somewhere

</details>

<details>
<summary><h1>Ethics Video</h1></summary>
<be>

[YouTube Video](https://youtu.be/D4A9FB-wxTs)
</details>