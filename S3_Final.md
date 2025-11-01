<details>
<summary><h1> Business Questions (BQs) </h1></summary>
<be>

## Type [NÚMERO]

### BQ [NÚEMRO]

**Question:** [PREGUNTA]

**Rationale:** [JUSTIFICACIÓN DEL TIPO]

### BQ [NÚEMRO]

**Question:** [PREGUNTA]

**Rationale:** [JUSTIFICACIÓN DEL TIPO]


## Type 4        
                                                                                                                                                            
### BQ 4.1


**Question:** What are the most common free-time slots shared by students?

**Rationale:** This question fits under Type 4 because the insights generated can be monetised or strategically leveraged. By identifying overlapping free-time periods across students’ calendars, we produce valuable internal data that can be shared with or sold to third parties such as universities, campus event organisers, restaurants, or cafeterias. For instance, understanding when the majority of students are available enables partners to optimise operations, tailor marketing strategies, and schedule events or promotions during peak engagement windows. In doing so, behavioural insights are transformed into a revenue-generating asset, while also fostering partnerships that create value for both students and stakeholders.

### BQ 4.2

**Question:** During which periods of the semester do students experience the highest workload peaks across courses?

**Rationale:** This is a Type 4 question because the aggregated insights can be monetised or strategically leveraged. By identifying workload peaks (e.g., exam weeks, assignment-heavy periods), we create valuable data for universities, publishers, and student service providers. For instance, universities can use this information to better distribute assessments and reduce student stress; bookstores or tutoring services can plan targeted promotions; and food delivery or wellness partners can align offers during high-demand academic weeks. This transforms behavioural data into a potential revenue stream while also positioning our app as an indispensable partner for both students and institutional stakeholders.

## Type 5        
                                                                                                                                                            
### BQ 5.1  

Assigned: Ángel Farfán Arcila

**Question:** How much time do users typically take to update their availability, schedules, or personal information within the app?

**Rationale:** This question is relevant because it combines aspects of Type 2 (improving the user experience) and Type 3 (improving the User Interface and deciding whether to implement, remove or update features). On one hand, it helps us understand whether users face difficulties when updating key information such as availability, class schedules, work hours, or events. If users are spending too much time or abandoning the process, this may indicate usability issues in the app’s design. Moreover, it could help us know if we need to send notifications to the User in case it hasn't updated their availability, schedules, or personal information. On the other hand, analysing these update times provides insight into whether we should redesign the interface, simplify workflows, or add new features that reduce friction. Ultimately, by identifying and addressing these bottlenecks, we can enhance the overall usability and engagement of the platform.



</details>

<details>
<summary><h1> Features </h1></summary>
<be>

# Features

## Dart (Android)

### Authentication
**Login Screen**
* [Feature]
* [Feature]
* [Feature]

**Register Screen**
* [Feature]
* [Feature]
* [Feature]

## Swift (iOS)

### Authentication
**Login Screen**
* [Feature]
* [Feature]
* [Feature]

**Register Screen**
* [Feature]
* [Feature]
* [Feature]

### Shared/Group (Ángel)
**Shared Calendars**
* [Feature]
* [Feature]
* [Feature]

**Groups**
* [Feature]
* [Feature]
* [Feature]

### Assignments (Ángel)
* [Feature]
* [Feature]
* [Feature]

### Today/Insights (Ángel)
* [Feature]
* [Feature]
* [Feature]

</details>

<details>
<summary><h1> Eventual Connectivity </h1></summary>
<be>

## Android

### [PANTALLA/FEATURE]
[Estrategias]

### [PANTALLA/FEATURE]
[Estrategias]

## iOS

### Term / Create Course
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

### [PANTALLA/FEATURE]
[Estrategias]

</details>

<details>
<summary><h1> Local Storage </h1></summary>
<be>

## Android

### [PANTALLA/FEATURE]
[Estrategias]

## iOS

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

### [PANTALLA/FEATURE]
[Estrategias]

### [PANTALLA/FEATURE]
[Estrategias]

## iOS

### [PANTALLA/FEATURE]
[Estrategias]

</details>


<details>
<summary><h1> Caching </h1></summary>
<be>

## Android

### [PANTALLA/FEATURE]
[Estrategias]

## iOS

### [PANTALLA/FEATURE]
[Estrategias]

### [PANTALLA/FEATURE]
[Estrategias]


</details>


<details>
<summary><h1> Ethics Video </h1></summary>
<be>
[LINK AL VIDEO]