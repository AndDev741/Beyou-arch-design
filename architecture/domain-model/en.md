---
title: "Domain Model"
summary: "Every entity in Beyou: the core loop of habits, tasks, goals, and routines, plus the history, snapshot, Focus Mode, mood, calendar, Ideas board, Second Brain, study notebook, feedback, AI chat, and outside apps families built around it."
---

This document covers every entity in the Beyou domain, explaining what each one does for the user and how it is structured in the database. The goal is a clear mental model of the data layer before reading or writing code.

One ground rule shapes everything here: the schema belongs to Flyway. Migrations under `db/migration/` create and evolve every table, and Hibernate runs with `ddl-auto: validate` in every environment, so an entity mapping that disagrees with the migrations fails at startup instead of silently rewriting the schema.

## The big picture

Beyou's domain revolves around a simple idea: a user creates habits, tasks, and goals, organizes them into categories, and executes them through daily routines. Every check generates XP and writes history. Around that core loop sit the supporting families: daily history rows, immutable routine snapshots, the Focus Mode's cycles and micro-tasks, mood entries and the journal, dated calendar tasks, the notes on the Ideas board, Second Brain's profile and questions, the study notebook, feedback threads, the AI agent's chats, and the Google account a person connected to the assistant with its approval queue.

```mermaid
flowchart TD
  U["👤 User"]
  U --> CAT["📂 Categories"]
  U --> HAB["💪 Habits"]
  U --> TSK["📝 Tasks"]
  U --> GOL["🎯 Goals"]
  U --> RTN["📋 Routines"]

  CAT -.-|"tags"| HAB
  CAT -.-|"tags"| TSK
  CAT -.-|"tags"| GOL

  RTN --> SEC["📑 Sections"]
  SEC --> HG["Habit Groups"]
  SEC --> TG["Task Groups"]
  HG -.-|"references"| HAB
  TG -.-|"references"| TSK

  HG --> CHK["✅ Checks"]
  TG --> CHK
  CHK -->|"generates"| XP["🎮 XP"]
  CHK -->|"writes"| HIST["📅 Daily history<br/>check + xp rows"]
  RTN -->|"frozen daily into"| SNAP["🧊 Snapshots"]
```

## User

**Product role**: the central entity. Every piece of data in Beyou belongs to a user. The user has a profile (name, photo, motivational phrase), preferences (theme, language, timezone, dashboard widgets), a gamification state (XP, level, streaks), and two small text fields the AI agent uses as memory.

**Key fields**

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Auto-generated |
| name | String | |
| email | String | Unique |
| password | String | BCrypt hash |
| isGoogleAccount | boolean | True for OAuth users. Means Google specifically, not federation in general: an account created through another provider has this false |
| emailVerified | boolean | New accounts confirm by e-mail before first login |
| verificationToken / verificationTokenExpiry | String / LocalDateTime | Verification state lives as columns here, not in a separate entity |
| verificationTokenSentAt | Instant | When the last verification mail went out, read by the resend cooldown. An Instant against the LocalDateTime beside it because it is compared to a clock and never displayed. Null means no mail on record, which is how every row predating the column reads, and how a row whose send failed is reset |
| perfilPhrase / perfilPhraseAuthor | String | Optional motivational quote |
| perfilPhoto | String (512) | The Google CDN avatar URL, set at OAuth sign-in. NOT a path to an uploaded photo: an upload writes `{upload-dir}/user-photos/{userId}.jpg` and never touches this column, so it stays null for accounts that never signed in with Google. A profile is served the file first and this second, and removal has to clear both |
| themeInUse / languageInUse | String | Preferences. languageInUse is `en` or `pt`, set at signup from the language the client is showing and filled on boot for older accounts; empty means English to every prompt and mail |
| timezone | String | Required. The account's IANA zone, taken from the client at signup and falling back to UTC. Every date the app ever writes is resolved against it |
| timezoneSource | TimezoneSource enum | DEFAULT, DETECTED or EXPLICIT: whether the zone above was ever actually chosen. Only DEFAULT may be corrected automatically |
| widgetsIdInUse | List of String | Active dashboard widget IDs |
| isTutorialCompleted | boolean | Onboarding flag |
| userContext | String (2000) | What is left of the note the AI agent kept about this user before Second Brain memory. Nothing writes it any more: the person keeps or deletes its lines on the Second Brain page, and until then it still rides in the agent's prompt |
| xpDecayStrategy | XpDecayStrategy enum | GRADUAL, FLAT, or TIME_WINDOW; how late check-ins lose XP |
| maxConstance | Integer | Highest streak ever achieved |
| completedDays | Set of LocalDate | Days with completed routine activity |
| userRole | UserRole enum | USER or ADMIN (admin only by manual database update) |
| constanceConfiguration | ConstanceConfiguration enum | ANY or COMPLETE |

**Embedded**: XpProgress and CheckProgress (both described below).

**Relationships**: the user owns six collections, all OneToMany with cascade ALL and orphan removal: categories, habits, tasks, goals, routines, and routine snapshots. Account deletion works entirely through this cascade; the tasks collection was added precisely to close a gap in it.

**Business logic**: implements Spring Security's UserDetails. Streak calculation used to live here as a walk over completedDays; it now belongs to UserStreakService in the checkday package, on top of the daily history rows.

## Category

**Product role**: categories organize habits, tasks, and goals by life area ("Health", "Career"). Categories earn XP too, so users can see where they invest the most effort.

**Key fields**: name, description, iconId, timestamps.

**Embedded**: XpProgress only. Deliberately no CheckProgress: a category earns XP but is never itself checked.

**Relationships**

- Belongs to a User (ManyToOne).
- Tagged to Habits, Tasks, and Goals as the inverse side of three ManyToMany joins (habit_category, task_category, goal_category).

## Habit

**Product role**: a behavior the user wants to build. Each habit has its own level and XP progression, plus a streak record, so showing up keeps paying.

**Key fields**

| Field | Type | Notes |
|-------|------|-------|
| name / description / iconId | String | |
| importance | Integer | 1 to 5 |
| dificulty | Integer | 1 to 5. Yes, misspelled: it is the real field, column, and wire-format name |
| motivationalPhrase | String | Optional |

**Embedded**: XpProgress and CheckProgress. The old standalone `constance` counter is gone; CheckProgress replaced it.

**Relationships**

- Belongs to a User (ManyToOne).
- Tagged by Categories (ManyToMany, owning side, join table habit_category).
- Referenced by HabitGroups inside routines (OneToMany, cascade ALL, no orphan removal).

## Task

**Product role**: a concrete action. Unlike habits, tasks can be one-time ("Buy groceries"). One-time tasks get a soft-delete date after being checked, giving the system a grace period before a scheduler removes them.

**Key fields**

| Field | Type | Notes |
|-------|------|-------|
| name / description / iconId | String | |
| importance / dificulty | Integer, nullable | Optional, unlike on a Habit: 1 to 5 when set, null when the user chose nothing. A missing value counts as 1 in the check XP formula. Same misspelling as Habit on the column; the wire accepts both spellings |
| oneTimeTask | boolean | True for non-recurring tasks |
| markedToDelete | LocalDate | Set on completion of one-time tasks; TaskCleanupScheduler collects them |

**Embedded**: CheckProgress only. A task carries no XP of its own; checking one feeds the user, the routine, and the categories.

**Relationships**: belongs to a User (ManyToOne); tagged by Categories (ManyToMany, owning side, join table task_category).

## Goal

**Product role**: a measurable objective ("Run 100 km"). Progress is currentValue against targetValue, and completion pays a calculated XP reward.

**Key fields**

| Field | Type | Notes |
|-------|------|-------|
| name / iconId / description | String | |
| targetValue / currentValue | Double | The measurable part |
| unit | String | km, books, etc. |
| complete | Boolean | Completion flag |
| motivation | String | Optional |
| startDate / endDate | LocalDate | Window and deadline |
| xpReward | double | Calculated on completion |
| completeDate | LocalDate | |
| status | GoalStatus enum | NOT_STARTED, IN_PROGRESS, COMPLETED (stored as strings) |
| term | GoalTerm enum | SHORT_TERM, MEDIUM_TERM, LONG_TERM |
| parentId | UUID, nullable | The goal this one sits under. Null for a top-level goal |
| archivedAt | Instant, nullable | When the goal was put away. Null while active. Not a status (see Archiving) |

**Relationships**: belongs to a User (ManyToOne); tagged by Categories (ManyToMany, owning side, join table goal_category); optionally nested under another Goal (ManyToOne to itself, `parent_id`, lazy, with a read-only mirror column so the id reaches the response without touching the relation).

**Nesting**: a goal may hang under another goal, three levels at most: a big goal, a medium one under it, a small one under that. The tree is a single nullable self-reference, not a second entity, because every read already loads all of a user's goals in one query and both clients assemble the tree from `parentId` in shared code. The rules live once, in `GoalService.resolveParent`, and the pickers on web and mobile only pre-filter what it would refuse: the parent must be the same user's (GOAL_NOT_OWNED), must not be the goal itself or a descendant (GOAL_PARENT_CYCLE), and the chain must fit in three levels counting both the ancestors above the new parent and the subtree already under the goal (GOAL_DEPTH_EXCEEDED). A parent is a normal goal with its own target, unit and XP; the sub-goal summary shown on cards is computed on the client. The one server-side link between levels: the first increment on a sub-goal moves a NOT_STARTED parent to IN_PROGRESS, the same way a goal's own first increment does.

**Archiving**: a goal can be put away without being deleted. It is a nullable `archived_at` timestamp and not a fourth GoalStatus, because status carries the complete/status invariant below and a finished goal and an abandoned one both archive: archiving moves no XP and leaves status, complete and xpReward alone. `PUT /goal/archive` takes the state wanted, not a toggle. The sub-goals go with the goal, all stamped with the same instant, and that instant is how restoring knows what came along: it clears the goal and exactly the descendants carrying it, so a sub-goal archived on its own earlier stays archived. Nothing new goes under an archived goal (GOAL_PARENT_ARCHIVED), but an existing link survives an edit, since every edit sends the parent back. `GET /goal` still returns archived goals with the field set, so the list stays one cached query, and each screen filters: the goals page shows them only under its Archived view, and the viewer, the dashboard and the parent pickers leave them out. On the server the daily briefing, the category card's goal list and the agent's plans skip them. A sub-goal restored on its own under a parent still archived shows as a top-level goal, the way a deleted parent's children do.

**Invariant worth knowing**: constructing a goal with status COMPLETED silently downgrades it to IN_PROGRESS. Only the explicit complete endpoint pays XP, so nobody can post a pre-completed goal and farm a reward. Nesting changes none of that: a parent pays its own XP on its own completion, whatever its children did.

**XP calculation**: GoalXpCalculator multiplies four factors.

```mermaid
flowchart LR
  TV["🎯 Target Value"] --> BASE["Base XP<br/>50 / 100 / 200 / 300"]
  TV --> DIFF["Difficulty<br/>1.0x – 2.0x"]
  DL["📅 Days in window"] --> URG["Urgency<br/>1.0x – 1.5x"]
  CD["✅ Completed before deadline?"] --> CON["Consistency<br/>1.0x – 1.3x"]
  BASE --> TOTAL["Total XP Reward"]
  DIFF --> TOTAL
  URG --> TOTAL
  CON --> TOTAL
```

- Base XP scales with target value: 50 under 10, 100 under 50, 200 under 200, 300 above.
- Difficulty rewards bigger targets, up to 2.0x at 200+.
- Urgency rewards tight windows: 1.5x for 7 days or less, 1.2x up to 30.
- Finishing before the deadline multiplies by 1.3x.

## The two shared components

Two embeddables carry the gamification state, and which entities embed which is a design decision in itself.

### XpProgress

| Field | Type | Notes |
|-------|------|-------|
| xp | double | Total accumulated XP |
| level | int | Current level |
| actualLevelXp / nextLevelXp | double | Boundaries of the current level |

Embedded by **User, Category, Habit, and Routine**: the four things that level up. `addXp` and `removeXp` walk the level curve in both directions through a level-lookup function, and cap at the top level.

### CheckProgress

| Field | Type | Notes |
|-------|------|-------|
| check_current_streak / check_best_streak | int | Streaks |
| check_total_check_ins | int | Lifetime count |
| check_first_check_in_date / check_last_check_in_date | LocalDate | Nullable bounds |

Embedded by **User, Habit, Task, and Routine**: the four things that get checked. Category is excluded on purpose, and Task appears here despite having no XP.

## Routine

**Product role**: the daily execution tool, in one of two shapes. A **daily** routine has sections ("Morning", "Work", "Evening"), each holding habit and task groups with their own time windows. A **list** routine drops both: a flat, ordered checklist the user ticks off whenever they like during the day. Checking items generates XP across every related entity, identically for the two.

**Inheritance**: Routine is an abstract base using single-table inheritance with a `dtype` discriminator. DiaryRoutine is the only concrete type, and the shape is a `routineType` column (DAILY or LIST) rather than a second subclass. That was deliberate: the whole check path casts the routine it reaches through the item's section to DiaryRoutine on every branch, and the snapshot writer, the day-close resolver and the schedule service are all typed to it. A column leaves every one of those untouched, so a list routine is scheduled, snapshotted, checked, streaked and levelled by exactly the code that already serves a daily one. `routines_routine_type_check` mirrors the enum; adding a value in Java without adding it there makes every write of the new kind fail.

A list routine still stores its items in **one** RoutineSection, created server-side with null start and end times. That section is an internal representation and never reaches a client: the API takes and returns a flat `items` array instead.

```mermaid
flowchart TD
  R["📋 Routine<br/>(abstract, single-table)"]
  R --> DR["📋 DiaryRoutine<br/>routineType: DAILY | LIST"]
  DR --> RS1["📑 Section: Morning<br/>(DAILY)"]
  DR --> RS2["📑 Section: Evening<br/>(DAILY)"]
  DR --> LS["📑 One implicit section<br/>(LIST, no times)"]
  RS1 --> HG1["💪 Habit Group"]
  RS1 --> TG1["📝 Task Group"]
  LS --> HG2["💪 Habit Group"]
  HG1 --> HC["✅ HabitGroupCheck"]
  TG1 --> TC["✅ TaskGroupCheck"]
```

### Routine (abstract base)

Fields: name, iconId, routineType. Embeds XpProgress and CheckProgress.

`routineType` is never null: the migration that added it defaults to DAILY, so every routine written before the list shape existed, and every client that has never heard of the field, keeps exactly the behaviour it had. Read it through `isList()` / `isDaily()` rather than comparing the enum at call sites — those two are the seam, and what a reader greps for to find everywhere the shapes actually diverge.

**Relationships**

- Belongs to a User (ManyToOne).
- Owns a Schedule (OneToOne, nullable, cascade REMOVE, owning side). Deliberately no orphan removal: unscheduling sets the reference to null and deletes the schedule row explicitly.

### DiaryRoutine

Extends Routine, adding routineSections (OneToMany, cascade ALL, orphan removal, ordered by orderIndex).

### RoutineSection

Fields: name, iconId, startTime, endTime, orderIndex, favorite.

The times are nullable, and a list routine's single section leaves both null. Its name and icon follow the routine's own, because the column is NOT NULL and because that name is what the snapshot writer copies onto every SnapshotCheck — a history row reading "Errands" is at least true.

**Relationships**: belongs to a Routine (ManyToOne); contains HabitGroups and TaskGroups (OneToMany, cascade ALL, orphan removal). One quirk to be aware of: these collections are unidirectional and mapped through join tables (routine_sections_habit_groups, routine_sections_task_groups), while ItemGroup also carries its own routine_section_id column. The section-to-group link is effectively mapped twice.

## Schedule

**Product role**: which days of the week a routine is active, which decides whether it appears on the dashboard for a given day.

The entity is minimal: an id plus a set of WeekDay enums stored in the schedule_days collection table. The foreign key lives on the routine's side. One gotcha: the enum identifiers are capitalized words (Monday, Tuesday, ...), not SCREAMING_CASE, and they are stored as strings, which is also what a CHECK constraint on the table enforces and what every response emits. Incoming JSON is the one place that forgives a mismatch — any letter case, and the Portuguese day names, resolve to the same constant — because an agent tool call that guessed SCREAMING_CASE used to cost an entire LLM round trip to correct.

## Item groups and checks

**Product role**: placing a habit or task inside a routine section creates a "group", the trackable instance that gets checked or skipped each day. Each check is a historical record with date, time, and the XP it generated.

**ItemGroup** (abstract, joined inheritance): startTime, endTime, orderIndex, and the ManyToOne back to its section. `orderIndex` is read only by list routines, which have no times to sort by; a daily routine orders its items by startTime in both clients and ignores the column, though it is written for both so the two shapes share one merge path. Concrete types HabitGroup (references a Habit) and TaskGroup (references a Task), each owning their check collections (cascade ALL, no orphan removal, so history survives).

An item can also carry **days** (table item_group_days, mapped like a schedule's days): the weekdays it runs on, inside the days its routine runs on. A routine scheduled on Saturday and Sunday can hold "clean the fish tank" limited to Saturday. No rows means the item follows its routine, which is what every item meant before the table existed. The days sit on the item's place in one routine and not on the habit or task, so one habit can run on different days in two routines. `ScheduledOnDayResolver` holds the rule (`itemActiveOn`, `itemRunsOn`, `runsOn`), and everything that asks "did this run on day D" goes through it: the day-close pass stamps NOT_SCHEDULED for an item on a day its days leave out, so the habit's streak is untouched; `GET /routine/today` serves only the day's items; the snapshot records only them; COMPLETE mode counts only them; and a check or skip on such a day is refused with ROUTINE_ITEM_NOT_ACTIVE_ON_DAY. A routine whose every item is limited away from a day does not run that day at all.

**BaseCheck** (abstract, joined inheritance): checkDate, checkTime, checked, skipped, xpGenerated. Concrete types HabitGroupCheck and TaskGroupCheck, each owned by their group.

## Daily history: EntityCheckDay and EntityXpDay

**Product role**: the dashboard's history and progress widgets need per-day answers ("what happened to this habit on Tuesday?", "how much XP did this category earn this week?"). Walking the raw check tables for that is expensive and fragile, so two dedicated history tables record one row per entity per day.

**EntityCheckDay** (table entity_check_day): one outcome per entity per day, unique on (owner_type, owner_id, day).

- Outcomes: DONE, SKIPPED, MISSED, NOT_SCHEDULED, NOT_IN_ROUTINE. Only DONE advances a streak.
- Owner types: HABIT, TASK, ROUTINE, USER.
- The owner reference is a bare UUID with no foreign key, on purpose: history must outlive the routine or habit it was recorded through. The user reference is a real FK with cascade delete, so account deletion still sweeps it.

**EntityXpDay** (table entity_xp_day): the net XP delta per entity per day, same uniqueness pattern.

- The value is signed: unchecking an item produces a negative delta. Summing an owner's rows reproduces its XpProgress total.
- Owner types: USER, CATEGORY, HABIT, ROUTINE. Exactly the four XpProgress carriers, and deliberately different from the check-day set (this one has CATEGORY and no TASK).
- These rows feed the /xp/history endpoint, which returns dense series: one entry per day of the window, zeros included, so charts never skip days.

## Routine snapshots

**Product role**: routines change. Sections get renamed, habits get removed, whole routines get deleted. Without snapshots, yesterday's view of your day would silently rewrite itself. So every scheduled day, each routine is frozen into an immutable copy, and past days render exactly as they looked. The copy holds the items that ran that day: an item limited to other weekdays is left out of the structure and gets no SnapshotCheck, and a section it leaves empty is dropped.

**RoutineSnapshot** (table routine_snapshot): unique per (routine, day).

- References the routine and, denormalized, the user, so a whole day loads in one query.
- Copies routineName and routineIconId, and stores structureJson: the full section/item tree as JSON, kept verbatim for rendering.
- Owns its SnapshotChecks (cascade ALL, orphan removal).

**SnapshotCheck** (table snapshot_check): one row per habit or task group in the frozen routine.

- Denormalized copies of the item's name, icon, difficulty, and importance, plus its section name.
- Difficulty and importance are always a number here, even for a task that left its own unset: the snapshot columns are not nullable, so the missing-counts-as-1 rule is applied on the way in rather than by every reader afterwards.
- originalItemId and originalGroupId are loose UUIDs with no foreign keys, the same pattern as the history tables: the snapshot must survive edits and deletions of what it points at.
- Mutable state: checked, skipped, checkTime, xpGenerated. Item type is HABIT or TASK.

**Late check-ins and XP decay**: checking a past day through a snapshot still pays XP, but decayed according to the user's chosen XpDecayStrategy:

| Strategy | Behavior |
|----------|----------|
| GRADUAL | 0.8x one day late, then 0.6x, 0.4x, and 0.2x from four days on |
| FLAT | 0.5x no matter how late |
| TIME_WINDOW | Full XP up to two days late, nothing after |

The snapshot scheduler runs per timezone, using each account's own timezone column, so a routine is frozen at that user's midnight rather than the server's.

## Focus Mode history

**Product role**: the Focus Mode is the screen that stays open while the person executes the day, one item at a time, with a pomodoro timer and a short list of small things to do between cycles. Its history answers a different question from the snapshots — not "what did I do" but "how did I execute it".

**FocusCycle** (table focus_cycles): one row per COMPLETED cycle.

- One row per cycle rather than one per sitting, and that is the load-bearing decision. A sitting has no reliable end: the app can be killed, the tab closed, the phone can die, and an "open session" row would need reconciling forever by something that has to guess. A completed cycle is a fact that never needs closing, and "four pomodoros today" is a count over rows.
- Nothing is written for an abandoned cycle. The feature has no failure state by design, so there is nothing to record.
- `kind` is POMODORO, SHORT_BREAK or LONG_BREAK, stored as a varchar mirrored by a CHECK constraint (the V19/V25 pattern). `minutes` is bounded 1..180 by a CHECK too, restating the client's own clamp where it cannot be bypassed.
- `item_group_id` is nullable and `ON DELETE SET NULL`: a cycle can run with nothing selected, and deleting a routine must not erase the fact that somebody focused for 25 minutes that morning.
- `cycle_date` is the OWNER's local day, resolved from their timezone, like every other dated row here.
- `notebook_page_id` (added in V34) names the study notebook page the cycle was run on, when it started from one. A plain id, not an association: nothing here reads the page, and the notebook only sums POMODORO minutes by page id. The study cycles read the same column: a pomodoro recorded with a page credits the cycle that holds the page's topic, and today's slice and a cycle's history sum these minutes by topic. `ON DELETE SET NULL` for the same reason as the item group.

**FocusMicroTask** (table focus_micro_tasks): a small thing done alongside one routine item, on one day.

- Scoped to a routine ITEM (`item_group_id NOT NULL`, cascade on delete), not to a sitting. Changing item does not carry the list over.
- `pinned` is a template flag. Selecting another item creates a row for that name there too, so a pinned "stretch" walked across four items leaves four rows, one per item, each independently tickable. The pinned set is derived from the user's own rows where `pinned = true` — no second table to keep in step — and pinning is a property of the NAME: pin it anywhere and it is pinned everywhere, unpin it anywhere and it stops being a template everywhere.
- `UNIQUE (user, day, item, name)` is what makes materialising a template idempotent: the list read for an item creates the missing pinned rows first, and the second read creates nothing. The set is capped at the 50 most recently pinned names, because that read runs on a GET and inserts rows. Deleting a pinned row also unpins the NAME — otherwise the next read brought it straight back.
- Both writers of an item's list (the add and that materialising read) take a transaction-scoped advisory lock on (user, item) before reading it. Without it, two requests landing together both read the list before either committed, both inserted, and the second died on the unique constraint as a 409. That was not hypothetical: the phone's text field submitted on Done and again on the blur Done caused, and prod logged the pair 6 ms apart. An advisory lock rather than a row lock, because the row that decides the race does not exist yet. The ordinary read, with nothing to materialise, takes no lock.
- `done_at` is a timestamp rather than a boolean, so "done" carries when. Null is open.
- `order_index` is the position in that item's list, scoped to (user, day, item). Rows written before ordering existed carry 0, and `created_at` stays the tiebreaker in the query, so a list nobody has dragged comes back in the order it was written. Reordering sends the WHOLE list rather than one move: the client already holds what it is showing, and two clients dragging at once then land on one of the two orders instead of an interleaving neither asked for.

**How it reaches the snapshot**: the day's snapshot response joins both tables on `SnapshotCheck.originalGroupId`, so each check row carries the micro-tasks created for that habit or task and the count of pomodoros run on it. Two reads for the day, joined in memory — never one lookup per check row, which would be an N+1 sized by the routine on the history screen.

## Mood entries and the journal

**Product role**: how a day felt, and anything the person wanted to keep about it. Habits, goals and routines all record what was DONE. None of them records how it went.

**MoodEntry** (table mood_entries): one row per user per day, added in V31.

- `UNIQUE (user_id, entry_date)` carries the model. A day has one mood, so recording again is an update, and every reader (the week strip, the month calendar, the streak count) can trust that one date means one row.
- Writes go through a native `INSERT ... ON CONFLICT DO UPDATE` rather than read-then-save. Two taps on the dashboard widget half a second apart both pass any check the application could make. The loser then hits the unique constraint INSIDE a transaction, which poisons it, so there is nothing left to retry with. Letting Postgres settle the conflict means there is no race to recover from.
- **Two write verbs, and the difference matters.** `PUT /mood/{date}` replaces the entry including the note. `PATCH /mood/{date}` sets the level and has no field that could carry a note, so the dashboard widget and the assistant, which both use PATCH, cannot delete writing they never loaded. A single upsert route would have made losing a diary entry a one-tap accident: journal in the morning, tap a face at night, writing gone.
- `mood` is an integer 1..5 with a CHECK mirroring the scale, not a varchar enum like V19 and V27. This one is genuinely ordinal, since the week average is arithmetic on it, and the labels are translated in the clients. It is `integer` and not `smallint` because the entity field is an `Integer` and Hibernate's `ddl-auto: validate` refuses to boot on int2-against-INTEGER.
- `note` is `text` with no length limit in the column. The 4000-character cap lives in the DTO, where exceeding it is a validation error the client can show rather than a truncation nobody can undo.
- `entry_date` is the OWNER's local day, resolved through `UserDateResolver` before the write, like every other dated row here. Days after the owner's today are refused in the service with `MOOD_FUTURE_DATE`, so the calendar's disabled cells are a convenience rather than the enforcement. Past days stay editable.
- `ON DELETE CASCADE`. A journal is not history worth keeping past the account that wrote it, and this is the most personal data the product stores.
- **No XP and no link to the gamification tables.** Paying for a feeling turns the scale into something to farm, and a farmed scale describes nothing. The only streak shown is counted client-side from these rows.
- Deliberately not cached, unlike the other domains. Every read is a date range, so a `@Cacheable` keyed on the user would serve one range's answer for another, and a composite key would need its own eviction path on every write.

**Privacy**: the note is the one place in the product where somebody writes at length for themselves. It never reaches browser storage (the `mood` slice is on the web persist blacklist and mobile redux is in-memory), the account export carries every entry with the words intact, and the assistant's read tool returns dates, levels and whether a day has a note, never the note itself.

## Calendar tasks

**Product role**: a one-off obligation that belongs to a date, like signing a lease or booking the dentist, with a reminder before it. Before the calendar the only way to get one into the app was a one-time task added to a routine, which was slow enough that it rarely happened.

**CalendarTask** (table calendar_tasks): one row per task, added in V40.

| Field | Type | Notes |
|-------|------|-------|
| title | String (255) | Required, 2 to 255 characters |
| note | String (1000), nullable | A short note, not a journal. The cap sits in the column as well, so a client that skips the DTO cannot put a novel in a reminder mail |
| taskDate | LocalDate | The owner's own day, like every other date here |
| taskTime | LocalTime, nullable | Minutes only. Null means "some time that day", and the reminder then uses the owner's default reminder time |
| advanceMinutes | int | How long before the time the reminder fires. 0 to 10080 (a week), with a CHECK mirroring the DTO; the clients offer up to a day |
| completedAt | Instant, nullable | Completion is this timestamp. There is no separate flag |
| xpAwarded | double | What completing paid, so un-completing takes back exactly that and not whatever the formula says that day |
| acknowledgedAt | Instant, nullable | When the browser notification was clicked |
| reminderEmailSentAt | Instant, nullable | When the fallback mail went out |
| createdAt / updatedAt | Instant | `updatedAt` is also how the mail job tells that a task was edited while its mail was being sent |

- **A table of its own rather than a date on `tasks`.** A routine task completes only through a routine check, pays streak-aware XP and deletes itself the day after a one-time check. A calendar task does none of that: it completes on its own, pays a flat amount, and stays on its day for good, done or not. Folding the two together would bend all three rules for every routine task to serve this one. A past task nobody completed stays on its own day as not done and never moves to today.
- **No stored reminder instant.** The instant is the date at its time (or at the owner's default time), minus the advance, in the owner's timezone, and `CalendarReminderTime.instantOf` works it out on every read. The response's `notifyAt`, the upcoming list the browser polls and the mail job all call that one function. A stored column would go stale the day the owner changed timezone or default time, and nothing would notice. Whole days of advance come off the calendar and the rest off the clock, so "1 day before" keeps its wall-clock time across a daylight-saving change.
- **Whether anyone reacted is two timestamps.** `acknowledged_at`, `reminder_email_sent_at` and `completed_at` are the whole reminder state. Editing the date, time or advance clears the first two, so a moved task reminds again on both channels.
- Every lookup is by id and owner together (`findByIdAndUserId`), so someone else's task reads exactly like one that does not exist: 404 `CALENDAR_TASK_NOT_FOUND`.
- Three indexes. `(user_id, task_date)` serves every client read. A partial one on `task_date` covers the tasks nobody has reacted to yet, which is what the mail job scans every five minutes across all accounts, and a partial one on `reminder_email_sent_at` lets the job count the day's mails for its cap. Done and answered tasks, most of the table after a while, cost the job nothing.
- The calendar's day view joins these rows with routine snapshots, the routine schedule, goal end dates and mood entries at read time. None of that is copied here.
- `ON DELETE CASCADE`, like `mood_entries`. A to-do list means nothing past the account that wrote it.
- Deliberately not cached, like mood and the notebook. Every read is a date range.

## Quick notes (the Ideas board)

**Product role**: an inbox for raw ideas. Somebody gets a thought out of their head in a few seconds, as a post-it on a free board, and decides later whether it becomes a task or goes in the bin. No XP and no streak.

**QuickNote** (table quick_notes): one row per note, added in V42.

| Field | Type | Notes |
|-------|------|-------|
| text | String (500) | Required, stored with the ends trimmed. Post-it length. The cap sits in the column too, so a client that skips the DTO cannot store more than the board can draw |
| color | QuickNoteColor (varchar 16) | YELLOW, PINK, BLUE, GREEN, PURPLE or ORANGE, default YELLOW, with a CHECK mirroring the enum. The declaration order is the tidy order |
| x / y | int | The note's top-left corner in board units, the same on every client. Each between -100000 and 100000, with a CHECK mirroring `QuickNote.COORD_LIMIT` |
| z | int | Stacking order among the owner's notes, higher in front |
| archivedAt | Instant, nullable | Null while the note is on the board |
| convertedTaskId | UUID, nullable | The task the note became. A bare id rather than a mapped relation |
| createdAt / updatedAt | Instant | |

- **A spot of its own.** The board is free on purpose, chosen over an ordered grid, so a note stays where it was dropped and reads the same on the web and the phone. The server moves notes that are already on the board only when somebody presses "Tidy up".
- **The grid lives on the server.** `QuickNotePlacement` holds it: a note is 200 by 160, a cell is that plus a 24 unit gap in each direction (224 by 184), five columns, as many rows as needed. A note created without a spot takes the first cell, row by row from (0, 0), whose note-sized rectangle overlaps no active note. "Tidy up" lays every active note out on the same grid, grouped by colour in enum order and then by creation, and gives each a `z` equal to its place. The class is pure and unit-tested on its own, and the clients mirror its sizes in `@beyou/types` so they draw notes the size the server places them at.
- **Archiving is a timestamp on the row.** An archived note keeps its text, colour and spot, so a restore puts it back where it was. The 200-notes limit counts `archived_at IS NULL` rows only, and the `(user_id, archived_at)` index serves both the board read and that count.
- **`converted_task_id` is ON DELETE SET NULL from `tasks`.** The task has a life of its own once it exists. Deleting it, by hand or through the one-time task cleanup, must not be blocked by an archived post-it, and the note simply stops pointing at it. A partial index on the column (only rows that have one) keeps that SET NULL from scanning every account's notes on each task delete. The id is not mapped as a `@ManyToOne` so that a board read never drags in a task, its categories and the task cache.
- **The writes that decide from the whole board take turns.** Create, restore and tidy each take a transaction-scoped advisory lock keyed on the account (`pg_advisory_xact_lock(hashtext('quick-notes:' + userId))`) before reading the active notes. An empty board has no row to lock, and without the lock a double Enter lands two notes on one cell and two creates at 199 make 201. The conversion to a task locks the note's own row instead, so a double submit makes one task and a 409.
- Every lookup is by id and owner together (`findByIdAndUserId` and its locking twin), so someone else's note reads exactly like one that does not exist: 404 `QUICK_NOTE_NOT_FOUND`, the second domain after the calendar to answer that way.
- `ON DELETE CASCADE` from `users`, like `calendar_tasks`. An idea board means nothing past the account that wrote it.
- Deliberately not cached, like mood and the notebook. A read is one indexed query over at most two hundred short rows, and nothing else in the product is computed from them.

## Second Brain

**Product role**: the page that tells a person whether they are on course toward what they said they want, or drifting. It keeps six things: the switches for what it may read, a short profile, the questions it asked with their answers, the last overview it wrote, dated notes about the person's habits, goals, routines and categories, and one review for each closed week. The rules and the class that owns each are in the [Second Brain topic](/architecture/second-brain).

Four tables arrived together in V45. The notes followed in V47 and the weekly reviews in V49.

**SecondBrainSourceSetting** (table second_brain_sources): one row per account and source the person has touched.

| Field | Type | Notes |
|-------|------|-------|
| userId / source | UUID / SecondBrainSource (varchar 24) | Together they are the primary key. ROUTINES, GOALS, MOOD, CALENDAR, NOTEBOOK or IDEAS, with a CHECK mirroring the enum. There is no JOURNAL value, on purpose: the mood journal is never read by this feature |
| enabled | boolean | |
| updatedAt | Instant | |

**SecondBrainFact** (table second_brain_facts): one row per line of the profile.

| Field | Type | Notes |
|-------|------|-------|
| kind | SecondBrainFactKind (varchar 16) | OBJECTIVE, LIKE or ABOUT, with a CHECK mirroring the enum |
| text | String (200) | One line, stored with the ends trimmed. The cap sits in the column as well, so a client that skips the DTO, or a model that ignores its prompt, cannot store more than a chat prompt should carry |
| origin | SecondBrainFactOrigin (varchar 16) | USER for a line typed on the page, ANSWER for one learned from an answer, ASSISTANT for one the assistant saved in a conversation, OLD_NOTE for one kept from the old hidden note. Never updated: a learned line the person corrected was still learned |
| createdAt / updatedAt | Instant | |

**SecondBrainQuestion** (table second_brain_questions): one row per question ever asked, open or closed.

| Field | Type | Notes |
|-------|------|-------|
| kind | SecondBrainQuestionKind (varchar 24) | PROFILE_OBJECTIVES, PROFILE_LIKES, PROFILE_ABOUT, CHECK_IN, FOLLOW_UP, NEW_THING or, since V49, DRIFT. The enum carries the fixed wording of the first four in English and Portuguese, NEW_THING's three wordings (habit, goal, routine) with the thing's name filled in, and DRIFT's two, a habit's with its name and how many of the last times it was done and a goal's with its name |
| text | String (300) | Stored in the language the account read Beyou in when the question was asked |
| status | SecondBrainQuestionStatus (varchar 12) | OPEN, ANSWERED or SKIPPED, default OPEN. Since V49 also WAITING, for a NEW_THING question created while five were open. It is stored and never sent to a client, and a refill turns it OPEN when there is room |
| answer | String (2000), nullable | What the person wrote back. Null while OPEN and for a SKIPPED question |
| createdAt | Instant | |
| answeredAt | Instant, nullable | Set when answered. A skipped question keeps it null |
| subjectType / subjectId | SecondBrainSubjectType (varchar 16) / UUID, nullable | The habit, goal or routine a NEW_THING question asks about, or the habit or goal of a DRIFT question. Null on every other kind. Added in V47, so a thing is asked about once and its open question goes when it is deleted |

**SecondBrainInsight** (table second_brain_insights): the generated overview, one row per account, keyed by the account's id and replaced on every rewrite.

| Field | Type | Notes |
|-------|------|-------|
| text | String (1200) | The service stops the model at 900 characters (`SecondBrainInsight.TEXT_MAX`). The column leaves headroom, so raising that cap a little is not a migration |
| verdict | SecondBrainVerdict (varchar 16) | ON_COURSE, DRIFTING or TOO_EARLY, with a CHECK mirroring the enum. A column of its own because the page shows it as a label |
| generatedAt | Instant | The overview is stale once this falls before the account's current day |

**SecondBrainNote** (table second_brain_notes, V47): one row per note about one of the person's things.

| Field | Type | Notes |
|-------|------|-------|
| subjectType | SecondBrainSubjectType (varchar 16) | HABIT, GOAL, ROUTINE, CATEGORY or LOOSE, with a CHECK mirroring the enum |
| subjectId | UUID, nullable | The thing's id. Null exactly when LOOSE, which a CHECK holds. No foreign key: it can point at four tables, and deleting the thing must not delete what the person said about it |
| subjectName | String (256) | The thing's name when the note was written, and its last name once it is gone |
| formerType | SecondBrainSubjectType (varchar 16), nullable | What the thing was, once its notes moved on a delete: HABIT, GOAL or ROUTINE |
| text | String (500) | One note. A thing keeps 30, and a 31st removes the oldest |
| origin | SecondBrainNoteOrigin (varchar 16) | USER, ANSWER or ASSISTANT. Never updated, like a fact's |
| createdAt / updatedAt | Instant | createdAt places the note on its thing's timeline |

**SecondBrainWeeklyReview** (table second_brain_weekly_reviews, V49): one row per account and closed week, with `UNIQUE (user_id, week_start)`.

| Field | Type | Notes |
|-------|------|-------|
| weekStart | LocalDate | The Monday of the week the review closes, on the account's own calendar |
| facts | JSON in a text column | The week as it stood when the review was written: the routine counts with seven days, the goals completed, moved and behind, the areas and the mood average. Two more values are read only by the server: how many items held steady in all, which the mail quotes, and a map from goal id to value, which the next review compares against to say which goals moved |
| text | String (700), nullable | The model's paragraph over those facts. Null when the AI side was not in use or the call failed |
| intention | String (200), nullable | What the person said they want from the week after this one |
| seenAt | Instant, nullable | When the person first saw the review on the page. The morning dialog and the weekly mail both read it |
| createdAt | Instant | |

- **A missing switch is the default.** Routines, goals and mood are on, and calendar, notebook and ideas are off. The default lives in the `SecondBrainSource` enum and `SecondBrainStore.effectiveSources` is the only reader, so nothing was backfilled and a source added later needs no rows either. The row is read through JPA and written only by a native `INSERT ... ON CONFLICT`, because two toggles of a switch with no row yet would otherwise both insert.
- **`userId` is a bare id on all six**, not a mapped relation. Nothing here needs the account itself, and the foreign key and its cascade live in the migration.
- **At most 20 facts and 5 open questions per account.** The writes that decide from everything the account holds (a new fact, a refill of the questions, the facts learned from an answer) take a transaction-scoped advisory lock keyed on the account first (`pg_advisory_xact_lock(hashtext('second-brain:' + userId))`). A new account has no row to lock, and without the lock a page that mounts twice would ask every starter question twice. A WAITING question does not count toward the five.
- **A DRIFT question is rationed.** Two can be open at once. No thing is asked about twice inside 21 days, and a thing whose DRIFT question is still open gets no new one however old that question is.
- **Closed questions are kept.** The starter rule ("never ask this question twice") and the follow-up prompt ("do not repeat yourself") both read them. A question closes once, because answer and skip read it under a row lock.
- **The overview row is also the opt-in.** `SecondBrainStore.hasInsight` is how the service knows the person has asked for a first overview, and until that row exists no model is called for the questions, the answers or a weekly review's paragraph. `DELETE /second-brain/insight` deletes the row, which turns the AI side off again and leaves every other table as it is. An overview refresh that was already running when the person turned it off does not put the row back.
- Every lookup of a fact or a question is by id and owner together (`findByIdAndUserId`, `lockByIdAndUserId`), so someone else's row reads exactly like one that does not exist: 404 `SECOND_BRAIN_FACT_NOT_FOUND` or `SECOND_BRAIN_QUESTION_NOT_FOUND`. Notes and weekly reviews are looked up the same way and answer `SECOND_BRAIN_NOTE_NOT_FOUND` and `SECOND_BRAIN_REVIEW_NOT_FOUND`. It is the third domain to answer that way, after the calendar and the Ideas board.
- Two indexes: `(user_id)` on the facts, which every read and the count behind the limit use, and `(user_id, status)` on the questions, for the page's open list and the refill's count.
- **A review is a closing.** Its numbers are stored once and a later check for one of its days does not rewrite them. An account keeps 52, and the oldest is deleted when a 53rd is written. A week with nothing asked and no goal completed or moved gets no row.
- **Patterns and drift have no table.** Both are computed from the routine snapshots, the goals and the mood levels on every read of the page.
- Three parts are read outside the page. The assistant's system prompt carries the profile on every turn, and the intention of the last weekly review when there is one (see [AI agent chats](#ai-agent-chats)). The daily briefing reads whether the newest review is still unseen, next to the drift list.
- The journal has no column here and is never copied here. Mood levels are read at request time through a query that does not select the note.
- `ON DELETE CASCADE` from `users` on all five, like `quick_notes`. None of this has a meaning past the account it describes.
- Deliberately not cached, like quick notes and mood. Every read is one indexed query over a few dozen short rows, and a switch flipped on the phone has to show on the web at the next read.

## Study notebook

**Product role**: where somebody organises a subject they are learning. A topic is laid out as a roadmap board, every node opens a page of notes, sources attach to pages for a grounded study AI, and flashcards come back on a spaced schedule. Nine tables arrived together in V34, every one cascading from `users`. The rules and the class that owns each are in the [study notebook topic](/architecture/study-notebook).

**NotebookPage** (table notebook_pages): everything is a page, a topic included.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| user_id | UUID | Owner, cascade |
| kind | NotebookPageKind | TOPIC or PAGE, varchar with a CHECK |
| parent_id | UUID | Null only on a topic. Cascade: deleting a page deletes its subtree |
| topic_id | UUID | The root topic, stored on the row so a topic's tree is one indexed read. Null on the topic itself |
| title / icon / description | varchar 255 / 64 / 600 | |
| content | text | The BlockNote document as JSON. Text and not JSONB, like every other JSON this schema stores, because nothing queries inside it |
| content_text | text | Plain text extracted on the server by `BlockText` on every save, never taken from the client. What the AI reads and the export ships |
| content_revision | bigint | Goes up on every write of `content`; every writer writes with a compare-and-set on it, and a save from an older revision is refused (NOTEBOOK_CONTENT_CONFLICT) and merged by the client. Added in V37 |
| status | NotebookStatus | TO_STUDY, STUDYING or DONE. Stored, written only by `NotebookProgressService` |
| status_manual | boolean | Set by hand on a page whose board has nodes. False lets the nodes decide |
| position | integer | Order among siblings in the tree |
| goal_id / category_id / habit_id | UUID | Optional links on a topic, each `ON DELETE SET NULL`. The category receives the topic's XP |
| done_xp_at | timestamptz | When the 15 XP for finishing was paid. Set once and never cleared, so done, undone, done pays once |
| last_opened_at | timestamptz | Feeds "continue studying". Written by an UPDATE query that never loads the row dirty |
| study_goal | varchar(300) | The study room's goal for the page, sent ahead of the passages with every answer. Added in V36 |
| study_scope | varchar(16) | Whose notes the study AI reads: PAGE (the page and the pages above, the default), SUBTREE or TOPIC. CHECK-constrained |
| study_setup_at | timestamptz | When the study room was last set up; null opens it on its setup screen |
| archived_at | timestamptz | Set on a topic the person put away, null while it is in use. Never set on a PAGE. Pages read their topic's through `ProgressGraph`. An archived topic leaves the home, search and the general review and keeps everything else. Added in V54 |

A CHECK constraint holds the shape: a TOPIC has no parent and no topic, a PAGE has both. The entity is `@DynamicUpdate`, so the autosave and a status change landing in the same moment each write only their own columns.

**NotebookBoardNode** (notebook_board_nodes) and **NotebookBoardEdge** (notebook_board_edges): one board per page, keyed by `board_page_id`.

- A node is PAGE (`page_id` set, the page it opens) or SECTION (`page_id` null, a labelled band with `width` and `height`), enforced by a CHECK.
- `page_id` is the node's own column and does not reuse the tree, because a linked node opens a page whose home is in another topic. `UNIQUE (board_page_id, page_id)` puts a page on a board once.
- Positions are `x` and `y` in board pixels.
- An edge joins two nodes of the same board, once per direction (`UNIQUE (source_node_id, target_node_id)`, plus a CHECK against self-loops). Edges only order nodes.

**NotebookCard** (notebook_cards) and **NotebookCardReview** (notebook_card_reviews):

- A card has `front`, `back`, an optional `source_label`, and the SM-2 state: `due_on` (a date in the owner's timezone), `interval_days` (capped at 365), `ease` (2.5 to start, floor 1.3), `reps` and `lapses`.
- A review row records `rating` (AGAIN, HARD, GOOD, EASY), `review_date` in the owner's timezone and `xp_paid`. The review streak counts distinct review days. `POST /notebook/reviews/finish` pays the day's unpaid rows, 30 at most, and there is no back pay for a day that was never collected.

**NotebookSource** (notebook_sources) and the chunks (notebook_source_chunks):

- A source is PDF, LINK or TEXT, attached to one page and readable from every page below it. `status` is PENDING, READING, READY or FAILED, with `progress` 0 to 100 and an `error_key` when it failed. `enabled` switches it off without deleting it.
- Since V48 a PDF uploaded from the app keeps its file, for the book reader, at `{upload-dir}/notebook-books/{user_id}/{source_id}.pdf`. Four nullable columns came with it. `file_size` (bigint) is the stored file's bytes, and "has a file" means exactly `file_size IS NOT NULL`, which is false on every source written before V48 and on every link and pasted text. `file_sha256` (varchar 64) is the hex hash the clients key their local copy on. `reading_page` (integer, 1-based physical page) and `reading_updated_at` (timestamptz) are where the person left the book, written only by a targeted UPDATE because ingestion writes status and progress to the same row from another thread; the entity is `@DynamicUpdate` as well. `page_count` holds the whole document's page count, even past the 2000 pages that are read.
- The bytes do not cascade with the row. A source deleted through the service takes its file after the commit, account deletion purges the user's books directory, and a nightly sweep removes any file whose row is gone, which is how a page delete (cascading its sources in SQL) loses its books.
- A chunk holds about 1000 characters of `content`, its `ordinal` and the PDF `page_number`. `search` is a generated `tsvector` (`simple` config, GIN index) for the full-text fallback, and `embedding` is a `real[]` with the `embedding_model` that made it. No JPA entity maps this table: `SourceChunkStore` reads and writes it with plain SQL. No pgvector either; the study notebook topic explains why.

**NotebookStudyOutput** (notebook_study_outputs) and **NotebookChatMessage** (notebook_chat_messages):

- An output is OVERVIEW, SUMMARY, STUDY_GUIDE or QUIZ. `content` is markdown inside JSON for the first three and the questions with their answers for a quiz, which never leave the server until grading. `score` and `total` hold the last grading, and `passed_at` the first pass, the moment the 20 XP was paid. A page keeps one OVERVIEW.
- A chat message has `role` USER or ASSISTANT, its `content`, and the answer's `citations` as JSON. Since V41 an answer can also carry `diagram`, the diagram the tutor drew with it, cleaned and stored as JSON in `text`; it is null on questions and on answers without one. Since V48 a question asked from the book reader carries `passage`, JSON in `text` with `sourceId`, `sourceTitle`, `pageNumber` and `text`, so the history shows what it was about. It is null on answers and on every other question.

**NotebookBookHighlight** (notebook_book_highlights), added in V48: a passage marked in a book.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| user_id | UUID | Owner, cascade |
| source_id | UUID | The book, cascade, so deleting a source, a page or an account takes its highlights |
| page_number | integer | Physical page, 1-based, CHECK `>= 1`. The same numbering as `notebook_source_chunks.page_number`, so a highlight and a chunk name the same page without conversion |
| rects | text | JSON `[{x,y,w,h}]`, every value 0 to 1 relative to the page box, so it survives zoom and screen size. At most 64 rectangles, checked by the request DTO |
| quote | varchar(4000) | The selected text, trimmed |
| prefix / suffix | varchar(200) | Text either side of the quote, the W3C text quote selector, to find the passage again. Null when none was sent |
| color | varchar(16) | YELLOW, GREEN, BLUE or PINK, CHECK-constrained to mirror `HighlightColor` |
| note | varchar(4000) | The person's note on it, nullable |
| created_at / updated_at | timestamptz | |

Indexed on `(source_id, page_number)` for the reader's list and the 3000-per-book count, and on `(user_id, created_at)` for the export. The service looks a highlight up by id and owner together (404 `NOTEBOOK_HIGHLIGHT_NOT_FOUND`).

**NotebookRoadmapDraft** (notebook_roadmap_drafts), added in V35:

- A "New topic with AI" draft, kept until a topic is created from it or the person deletes it. `status` is DRAFTING while the model writes it in the background, then READY or FAILED with an `error_key`.
- `request` is what was asked for, `result` the drafted nodes and `choices` the person's ticks, one per node, all JSON in `text`. `started_at` is when the current model call began, for the dialog's timer.
- Only a DRAFTING row receives a result, so deleting a draft mid-call is final. At most 20 per person.

**Study cycles**, seven tables added in V39. A cycle is an ordered queue of study blocks over notebook topics, studied lap after lap; the rules are in the study notebook topic. The enums are `varchar` columns with a CHECK, as in V19, and the small numbers are `integer` for the reason V31 gives.

**StudyCycle** (study_cycles) and **StudyCycleDay** (study_cycle_days):

- A cycle has its `name` (80 characters), the `default_mode` new blocks get (TIME or GOAL, GOAL by default), `max_block_minutes` (15 to 240, 90 by default), and `position` among the person's cycles. `lap_number` and `lap_started_at` describe the lap in progress; closed laps are rows of their own. `archived_at` set means archived: the cycle keeps its history and frees its topics, and nothing unarchives it.
- `@DynamicUpdate`, and every write that moves the lap takes the row's lock first, so a rename and a credit that closes the lap cannot overwrite each other.
- The week is seven rows, one per `weekday` (MONDAY to SUNDAY), keyed by `(cycle_id, weekday)`. All seven always exist, so a rest day is a row with `minutes = 0` (0 to 720) and the week's minutes are a plain sum. `start_time` is optional and gives the day's slice its clock times.

**StudyCycleTopic** (study_cycle_topics): a cycle's subject, any notebook page (a root topic or a page under one), kept in `topic_id` for history, with `importance` and `mastery` (1 to 5 each, the planner's weights), an optional `minutes_override` per lap (5 to 600), `position`, and `active`.

- `UNIQUE (cycle_id, topic_id)` lists a topic once per cycle.
- A partial unique index on `(topic_id) WHERE active` keeps the same page from being an active subject twice. Overlap along the home chain (a subject above or below another) is refused by `StudyCycleService` under a per-user advisory lock, since an index cannot see ancestry. Archiving sets `active` to false, which is what frees the topic.
- Deleting the topic page cascades here and takes the topic out of the cycle.

**StudyCycleBlock** (study_cycle_blocks): one block of the queue. Configuration only, so a re-plan can rewrite it without touching what was studied.

- `position` is the 1-based place in the queue, `topic_id` the topic it studies (cascade), `mode` TIME or GOAL, and `planned_minutes` 5 to 600.
- `goal_source` (NEXT or PAGE) is set on GOAL blocks only. `page_id` is the chosen concept of a GOAL + PAGE block, or an optional hint on a TIME block, and `ON DELETE SET NULL` leaves the block when the page goes. `require_quiz` asks for the page's quiz as well, and `note` holds up to 200 characters.

**StudyCycleLapBlock** (study_cycle_lap_blocks) and **StudyCycleLap** (study_cycle_laps):

- A lap block is the progress of one block in one lap: `minutes` (can pass the planned minutes, since a topic's last block takes the leftover), `target_page_id` (the concept a GOAL block resolved to, `SET NULL` if the page is deleted), `state` (OPEN, DONE, UNDERSTOOD or TURN_USED) and `closed_at`. `UNIQUE (block_id, lap_number)`. The row is created the first time the lap credits, resolves or closes the block, so a block with no row is OPEN with no minutes. `@DynamicUpdate`, because a credit writes the minutes and a page finishing elsewhere writes the state.
- A lap row is a closed lap, frozen: `number`, `started_at`, `closed_at`, `minutes`, `planned_minutes`, `understood`, `turns_used` and `blocks`, `UNIQUE (cycle_id, number)`. The figures are stored because a block edited or deleted later would change them if they were recomputed.

**StudySession** (study_sessions): study logged by hand. `topic_id` (cascade), an optional `page_id` (SET NULL), `minutes` 1 to 600, `studied_on` (the owner's local date, which only places the session in the history), a `note` of up to 200 characters, and `created_at`. `cycle_id` and `lap_number` record where the minutes were credited, so a delete takes them back from that lap and no other; both are null when nothing was credited, and `cycle_id` is `SET NULL` when the cycle is deleted, which keeps the session as the topic's history. Indexed on `(user_id, studied_on)`.

## FederatedIdentity

**Product role**: one external identity an account may be entered through, beyond the
password and Google. Added in V29.

Identity is the pair `(issuer, subject)` and nothing else. Both come from a verified ID
token and neither can be reassigned to a different person by anyone but that issuer. The
address the provider claimed is kept as a record of what was said, never as a way to find
a user, because a provider that could reach an account by asserting its address could
reach every account.

**Key fields**

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Auto-generated |
| user | User | ON DELETE CASCADE, so account deletion is never blocked by a link |
| issuer | String | The `iss` claim, compared byte-for-byte, never normalised |
| subject | String | The `sub` claim. UNIQUE together with issuer |
| emailAtLink | String | What the provider claimed at link time. Recorded, never queried |
| createdAt | LocalDateTime | |
| lastLoginAt | LocalDateTime | Touched on every sign-in through this identity |
| providerRefreshToken | String | V46. Apple's refresh token, kept only so that deleting the account can revoke the link. Null for every other provider, and when no Sign in with Apple key was configured. Never exported, never logged |
| providerClientId | String | V46. The `aud` that token was issued to, which Apple's revoke call has to name |

Google rows appear lazily rather than by backfill: its subject was never stored, so the
row is written on the account's next Google sign-in. See the security document for the
resolution rule these rows feed.

Sign in with Apple writes its row (issuer `https://appleid.apple.com`) at the first Apple
sign-in, and it is the only provider that fills the two token columns V46 added.

## Feedback

**Product role**: users report bugs and ask for features inside the app; an admin reads, replies, and tracks status.

- **Feedback** (table feedback): belongs to a User, holds the body text plus an embedded FeedbackContext (screen, app version, platform, language, theme) captured at send time. Category is BUG, FEATURE_REQUEST, or OTHER; status is OPEN, TAKING_CARE, or CLOSED and only the admin ever sees or changes it.
- **FeedbackReply**: a threaded reply. The author reference is nullable on purpose, so a reply survives its author's account deletion.
- **FeedbackAttachment**: a screenshot index row (width, height, size). The JPEG bytes live on disk under the upload directory, not in the database.

## AI agent chats

**Product role**: the agent chat that can create routines and answer questions keeps its conversations in the domain, with two layers of memory.

- **Chat** (table chats): belongs to a User, has a title and userContextInChat, a 1000-character chat-scoped memory the model rewrites as the conversation evolves. The user entity still carries the 2000-character account-wide note (userContext) the model used to write; it is read-only now, see the User table.
- **AgentMessage** (table agent_message): deliberately has no JPA relationship to Chat, just a chatId column with the cascade owned by a database FK. Each message stores its role, a JSON array of content segments, and a sequenceId, unique per chat, which makes ordering explicit instead of timestamp-dependent.
- Spring AI manages its own spring_ai_chat_memory table for the model's short-term window; it has no JPA entity.
- Every turn's system prompt also carries the person's Second Brain profile, the names of the things they have notes about, and the intention of their last weekly review when it has one. Those are not agent state: they live in second_brain_facts, second_brain_notes and second_brain_weekly_reviews (above). The model adds to them through `rememberAboutUser` and `rememberAboutItem` but cannot edit or delete them, and clearing all conversations leaves them in place.
- A tool segment can carry `approvalId`, the id of a row in agent_approvals (below). The assistant's own check writes its notes as assistant messages into one conversation per account, "Assistant updates", whose id is kept in agent_proactive.

## Outside apps and the approval queue

**Product role**: the assistant reads a person's Google Calendar and Gmail once they connected a Google account, proposes events and emails that wait for an Approve, and can check new mail and the calendar once a day with nobody at the keyboard. Four tables arrived together in V50. None of them holds mail or events. The flow is in the [AI agent topic](/architecture/ai-agent) and the routes are in the [Connections API](/api/connections).

**ConnectedAccount** (table connected_accounts): the one Google account of a person.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| userId | UUID | FK to users with ON DELETE CASCADE. Unique together with `provider`, and that constraint is the index every read uses |
| provider | ConnectionProvider (varchar 20) | `GOOGLE`, the only value so far, with a CHECK mirroring the enum |
| accountEmail | varchar 320, nullable | The Google address. The page shows it and the next trip to Google uses it as the login hint |
| refreshTokenEnc | text | Google's refresh token, encrypted with AES-256-GCM by `TokenCipher`. No route returns it and the export leaves it out |
| grantedScopes | text | The scopes Google granted, separated by spaces. The ceiling of each app is computed from them |
| calendarLevel / gmailLevel | ConnectionLevel (varchar 8) | `OFF`, `READ` or `ACT`, each with a CHECK. What the person chose, capped by what the scopes cover |
| needsReconnect | boolean, default false | Google refused the stored grant. Every level reads as `OFF` while it is set |
| createdAt / updatedAt | Instant | |

- Connecting again with the same Google address updates the row. Another address takes its place, and the earlier grant is revoked at Google.
- Disconnecting revokes the grant at Google and deletes the row. Account deletion reads the token before the cascade runs and revokes it after the commit.

**ConnectionTicket** (table connection_tickets): a trip to Google's consent screen that has not come back yet.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| userId | UUID | FK to users with ON DELETE CASCADE, indexed. The account that started the trip is the only one that can finish it |
| ticketHash | varchar 64, unique | The SHA-256 of the OAuth `state`, in hex. The state itself is never stored |
| client | ConnectionClient (varchar 8) | `WEB` or `MOBILE`, with a CHECK |
| calendarLevel / gmailLevel | ConnectionLevel (varchar 8) | The levels asked for, applied when the trip completes |
| expiresAt | Instant | 15 minutes after the start |
| createdAt | Instant | |

- An account has one ticket at a time, because a new start deletes the earlier ones.
- Completing a trip deletes its ticket, and that delete is what makes a state work once.

**AgentApproval** (table agent_approvals): one thing the assistant wants to do, still waiting for the person's answer or already answered.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| userId | UUID | FK to users with ON DELETE CASCADE. Indexed together with `status` and `createdAt` |
| kind | ApprovalKind (varchar 30) | `GOOGLE_CALENDAR_EVENT`, `GMAIL_SEND`, `CALENDAR_TASK`, since V51 `BEFREE_ACTION` (one call to a beFree tool that changes the ledger) or, since V52, `NOTION_ACTION` (one call to a Notion tool that changes the workspace), with a CHECK |
| status | ApprovalStatus (varchar 12) | `PENDING`, `DONE`, `REJECTED`, `EXPIRED` or `FAILED`, with a CHECK |
| title | varchar 255 | The card's one line |
| detail | text | The whole action as JSON, with keys that depend on the kind. An email's recipients and body are in it |
| reason | varchar 500, nullable | Why the assistant proposes it |
| origin | ApprovalOrigin (varchar 8) | `CHAT` for a conversation, `PASS` for the assistant's own check, with a CHECK |
| chatId | UUID, nullable | The conversation it was proposed in. It has no FK on purpose, so deleting a conversation leaves a decision still owed in the queue |
| createdAt / expiresAt | Instant | `expiresAt` is an event's start, seven days after an email was proposed, or the end of a task's day |
| decidedAt | Instant, nullable | Set by the claim of an Approve and by a Reject. A released claim sets it back to null |
| errorKey | varchar 60, nullable | Why a `FAILED` proposal failed, or why the last Approve of a `PENDING` one could not run |
| link | varchar 1000, nullable | Where the result opens once `DONE` |
| pushSentAt | Instant, nullable (V53) | When a phone was told that this proposal waits. Set by a conditional update before the notification is sent, so a proposal is announced once |

- At most 20 proposals are `PENDING` per account (`AgentApproval.MAX_PENDING`), a rule `ApprovalService` enforces.
- Every status change is a conditional update in the repository (`claim`, `release`, `finish`, `reject`, `expire`, `failStuck`) that matches the state it expects, so of two requests only one changes the row.
- A read of the queue deletes closed rows that ended more than 30 days earlier, counting from `decided_at`, or from `expires_at` for a row nobody answered.

**AgentProactive** (table agent_proactive): where the assistant's own check stands for one account.

| Field | Type | Notes |
|-------|------|-------|
| userId | UUID | The primary key, and the FK to users with ON DELETE CASCADE |
| enabled | boolean, default false | The person's switch. An account with no row reads as off |
| lastRunAt | Instant, nullable | When the last check ran to its end |
| lastRunDay | LocalDate, nullable | The account's local day of the last scheduled run, which keeps the scheduler to one run a day |
| mailSeenUntil | Instant, nullable | The moment up to which new mail was looked at. It is all Beyou keeps about a mailbox |
| updatesChatId | UUID, nullable | The conversation the check writes into. No FK: a deleted conversation is replaced at the next note |
| unread | boolean, default false | A note was written since the person last looked |
| createdAt / updatedAt | Instant | |

**BefreeConnection** (table befree_connections, V51): the beFree connection of one administrator's account, and the trip that makes it.

| Field | Type | Notes |
|-------|------|-------|
| userId | UUID | The primary key, and the FK to users with ON DELETE CASCADE. One connection per account |
| clientId | varchar 160, nullable | The client this server registered at beFree for the trip that made the connection. beFree asks for it with every renewal. Null while the row only holds an unfinished trip |
| level | ConnectionLevel (varchar 8) | `OFF`, `READ` or `ACT`, with a CHECK. Never above what `writeGranted` allows |
| writeGranted | boolean, default false | What the person allowed on beFree's own screen. `ACT` needs it |
| refreshTokenEnc | text, nullable | beFree's refresh token under AES-256-GCM (`TokenCipher`). Rewritten at every renewal, since beFree replaces it each time |
| needsReconnect | boolean, default false | beFree refused the stored grant. The row stays so the page can say so |
| pendingClientId / pendingStateHash / pendingVerifierEnc / pendingLevel / pendingExpiresAt | nullable | The trip in progress: the client registered for it, the SHA-256 of the OAuth state, the PKCE verifier (encrypted), the level asked for (`READ` or `ACT`) and the moment the trip stops being accepted, 15 minutes after the start |
| connectedAt | Instant, nullable | |
| createdAt / updatedAt | Instant | |

- The trip lives apart from `clientId`, so a reconnect given up half way leaves the working connection alone.
- Completing a trip clears the `pending_*` columns with one conditional update (`spendTrip`), which is what makes a state work once.
- No ledger entry is stored anywhere. Disconnecting revokes the grant at beFree and deletes the row.

**NotionConnection** (table notion_connections, V52): the Notion connection of one administrator's account, and the trip that makes it. It has the shape of BefreeConnection and one column more.

| Field | Type | Notes |
|-------|------|-------|
| userId | UUID | The primary key, and the FK to users with ON DELETE CASCADE. One connection per account |
| clientId | varchar 160, nullable | The client this server registered at Notion for the trip that made the connection. Notion asks for it with every renewal. Null while the row only holds an unfinished trip |
| level | ConnectionLevel (varchar 8) | `OFF`, `READ` or `ACT`, with a CHECK. It is the only limit on what the assistant may do in the workspace |
| writeGranted | boolean, default false | True for every finished connection, since Notion has no reading-only grant. Kept so the level rules read like beFree's |
| workspaceName | varchar 200, nullable | The workspace the person picked, as Notion named it with the first tokens. Shown in Connected apps |
| refreshTokenEnc | text, nullable | Notion's refresh token under AES-256-GCM (`TokenCipher`). Rewritten at every renewal, since Notion replaces it each time |
| needsReconnect | boolean, default false | Notion refused the stored grant. The row stays so the page can say so |
| pendingClientId / pendingStateHash / pendingVerifierEnc / pendingLevel / pendingExpiresAt | nullable | The trip in progress, as in BefreeConnection |
| connectedAt | Instant, nullable | |
| createdAt / updatedAt | Instant | |

- Completing a trip clears the `pending_*` columns with one conditional update, which is what makes a state work once.
- No page, comment or database row of Notion is stored anywhere. Disconnecting revokes the grant at Notion and deletes the row.

**McpClient, McpGrant and McpToken** (tables mcp_clients, mcp_grants, mcp_tokens, V56): outside agents let into Beyou over MCP. A client is an app that registered itself and belongs to nobody. A grant is one person's yes to one app, and deleting it is what disconnecting means.

| Field | Type | Notes |
|-------|------|-------|
| McpClient.clientId | varchar 80, unique | What the app sends on every OAuth call |
| McpClient.name | varchar 80 | What the app calls itself. Shown, never trusted |
| McpClient.redirectUris | text | One per line. The only addresses a code may go to |
| McpClient.approvedAt | timestamptz, nullable | The first yes from anybody. Rows without one are swept after seven days |
| McpGrant.userId | UUID | FK to users with ON DELETE CASCADE |
| McpGrant.writeAccess / outsideApps | boolean | The two permissions the person gave |
| McpGrant.lastUsedAt | timestamptz, nullable | Kept to the minute |
| McpToken.kind | varchar 8 | `CODE`, `ACCESS` or `REFRESH`, with a CHECK |
| McpToken.tokenHash | varchar 64, unique | SHA-256. The token itself is never stored |
| McpToken.expiresAt / superseded | | `superseded` marks a refresh token already traded for a newer one |
| McpToken.codeChallenge / redirectUri | nullable | Codes only |

**PushDevice** (table push_devices, V53): one phone that asked to be told when the assistant left a note or something waits for an answer. The row is the switch, and no preference column exists beside it.

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| userId | UUID | FK to users with ON DELETE CASCADE. Indexed together with `lastSeenAt` |
| token | text, unique | The registration token Firebase Cloud Messaging gave the install, 1 to 4,096 characters by a CHECK. Never returned by a route and never exported |
| platform | varchar 8 | `ANDROID` or `IOS`, with a CHECK. Only Android registers today |
| createdAt | Instant | |
| lastSeenAt | Instant | Moved every time the phone sends its token again, which it does on every start |

- A token belongs to one account at a time. Registering is an upsert on `token`, so the same phone under another account moves the row.
- At most five phones per account (`PushDevice.MAX_PER_ACCOUNT`). Registering a sixth removes the one seen longest ago.
- A row is deleted when the phone asks (`forget`), and when Firebase answers that the token is no longer registered.

## Auth and account entities

Five small entities hang off the account. Three hold hashes for the security flows, all ManyToOne to User; the other two hold the mail preferences and a log of the engagement mail they allowed:

| Entity | Table | What it holds |
|--------|-------|---------------|
| RefreshToken | refresh_tokens | Hash of the 15-day refresh token, expiry, revokedAt |
| PasswordResetToken | password_reset_tokens | Hash of the reset token, expiry, usedAt |
| AccountDeletionCode | account_deletion_codes | BCrypt hash of a six-digit code, expiry, usedAt, and an attempts counter that kills the code after a few wrong guesses |
| NotificationPreferences | notification_preferences | Whether the account may be sent engagement mail, the token an unsubscribe link carries, since V40 how calendar reminders reach the account, and since V49 whether Second Brain may mail it (columns below). OneToOne rather than ManyToOne, keyed by the user's own id via `@MapsId` so the key and the association cannot disagree |
| NotificationSend | notification_sends | One row per engagement mail actually sent, and since V49 per Second Brain mail (`SECOND_BRAIN_WEEKLY_REVIEW`, `SECOND_BRAIN_DRIFT`): the kind, and the RECIPIENT'S local date rather than the server's. The kind is a varchar with a CHECK listing the `NudgeKind` names, so a new kind needs a migration beside it. A UNIQUE constraint on (user, kind, day) is what stops the hourly pass mailing the same thing twice; the same rows answer the per-account gap and the global daily cap |

E-mail verification is the exception: it lives as columns on the users table rather than as its own entity. That also means the token sits there in plaintext, unlike the reset and deletion tokens beside it, which are stored as BCrypt hashes.

The unsubscribe token is stored raw too, and that one is a decision rather than an inheritance. The three above are one-shot secrets, so a hash is free. An unsubscribe token is stable: every engagement mail for the rest of the account's life links to it, and a hash cannot be un-hashed to build that link, so hashing would force a new token per send and kill the link in every message already delivered. A row's absence means the account has never been mailed and never opened the setting; readers must treat that as opted in to the nudges and the reminders, and as opted out of Second Brain mail.

Unlike the three token tables, this one has no expiry and no single-use marker: a preference is not spent by being used.

**notification_preferences columns**

| Column | Type | Default | Notes |
|--------|------|---------|-------|
| user_id | UUID | | Primary key and foreign key to `users` |
| engagement_email | boolean | true | Engagement nudges. The unsubscribe link turns it off |
| second_brain_email | boolean | false | The Second Brain mails: the weekly review and the drift question. The only switch here that starts off, because a mail naming somebody's habits is opt-in. The unsubscribe link turns it off too |
| reminder_email | boolean | true | The calendar's fallback mail for a reminder nobody reacted to. Independent of `engagement_email`: turning off nudges nobody asked for must not silence a reminder somebody set |
| reminder_web | boolean | true | Browser notifications for calendar reminders. Stored so the choice follows the account; each browser still grants its own permission, and only the client reads it |
| reminder_default_time | time | 09:00 | When a calendar task with no time of its own reminds, before its advance is taken off |
| unsubscribe_token | String (64) | | Stored raw, for the reason above |
| created_at / updated_at | Instant | | |

The three reminder columns arrived in V40 with constant defaults, and a missing row reads as those same defaults, so `NotificationPreferencesService` and the migration have to agree on them. `second_brain_email` arrived in V49 the same way, with false as its default. The calendar reads the settings without creating a row, inside read-only transactions where `getOrCreate` could not insert.

## XP progression system

### The level curve

XpByLevel (table xp_by_level) is a pure reference table: one row per level, holding the XP threshold to reach it. It is seeded by a repeatable Flyway migration with a quadratic curve:

```
threshold(level) = round(50 × level²)
```

Levels run 0 to 100. Early levels come fast (level 2 costs 200 XP), late ones demand sustained effort (level 100 sits at 500,000). Lookups are cached per level, and XpProgress walks this curve in both directions when XP is added or removed.

### XP flow on a routine check

```mermaid
sequenceDiagram
  participant U as User
  participant R as Routine Service
  participant X as XpProgress
  participant H as History tables

  U->>R: Check habit in routine
  R->>X: habit.addXp / category.gainXp / routine.addXp / user.addXp
  R->>R: Record HabitGroupCheck with xpGenerated
  R->>H: Write EntityXpDay deltas (user, category, habit, routine)
  R->>H: Write EntityCheckDay outcome (DONE)
  R-->>U: Updated XP across all entities
```

## Inheritance strategies

| Strategy | Used by | How it works |
|----------|---------|-------------|
| **Single table** | Routine → DiaryRoutine | One table with a dtype discriminator. Fast queries; tolerable NOT NULL embedded columns only because there is a single subclass. |
| **Joined** | ItemGroup → HabitGroup / TaskGroup, BaseCheck → HabitGroupCheck / TaskGroupCheck | Base table plus child tables joined by foreign key. Cleaner schema, one more join per query. |

## Daily Briefing

**Product role**: the dialog a user meets on the first dashboard open of a new day. What is still open from yesterday, and what today holds.

**DailyBriefing** (table daily_briefing): at most one row per user per day, added in V32.

- **Most of the briefing is not stored here.** The facts it shows, what was missed yesterday, which open goals are closest to their date and at what pace, and where the streak stands, are recomputed from the live tables on every read. They cost about ten indexed queries, flat in the size of the routine, and the user can change them from inside the dialog itself. Caching them would mean either a stale panel or an invalidation hook on every check path, and both are worse than asking again.
- The narrative is the opposite. It costs an LLM call against free-tier quota, it is prose rather than data, and nothing the user does during the day makes yesterday's recap wrong enough to pay for it again. So it is written once per day and read from here afterwards.
- **The journal never reaches this row or the model.** The prose is written from mood levels and their trend; the text a user writes in the diary stays in `mood_entries`, and the dialog reads yesterday's entry from the mood API itself.
- `UNIQUE (user_id, briefing_date)` carries the model. The service reads before it writes, but two clients opening within the same second both get past that read, and the constraint is what makes the loser retry against the winner's row instead of paying for a second paragraph.
- `narrative_status` is `PENDING | READY | UNAVAILABLE`, a varchar with a CHECK, following V19 and V27. None of the three means something went wrong. The facts half always answers, so a null narrative is an ordinary state, and the clients render their own translated copy.
- Generated **on demand**, at the first dashboard open, and deliberately not in the nightly day-close pass. That pass walks every account that exists. A model call inside it would spend the quota of people who open the app on people who do not, and it would write the "today" half at 02:00, before anything about today had happened. An account that never opens the dialog creates no row at all.
- `briefing_date` is the account's own day, resolved through `UserDateResolver` like every other date in this schema.
- **Second Brain's part is not stored here either.** The response's `secondBrain` field (an unseen weekly review and the drift list) is read from Second Brain's own tables and the snapshots on every briefing, and the narrator's prompt does not carry it.
- **No new write path for the items themselves.** Each open item carries the `snapshotId` and `snapshotCheckId` that `POST /routine/snapshot/check` and `/skip` already take. The retroactive rules (XP decay, the outcome stamped on the snapshot's own date, the ownership check) stay in the one service that already enforces them.

## Cascade and deletion rules

Understanding the cascades matters most at account deletion, which relies on them end to end.

| Parent | Children | Cascade | Orphan removal |
|--------|----------|---------|----------------|
| User | Categories, Habits, Tasks, Goals, Routines, RoutineSnapshots | ALL | Yes. Deleting a user removes everything |
| User (DB level) | EntityCheckDay, EntityXpDay rows | ON DELETE CASCADE | Handled by the database FK |
| DiaryRoutine | RoutineSections | ALL | Yes |
| RoutineSection | HabitGroups, TaskGroups | ALL | Yes |
| Routine | Schedule | REMOVE | No. Unscheduling is explicit |
| Habit | HabitGroups | ALL | No. Deleting a habit does not silently rewrite routines |
| HabitGroup / TaskGroup | Checks | ALL | No. Check history is preserved |
| Goal (DB level) | Sub-goals | ON DELETE SET NULL | Children are promoted to top level, never deleted with the parent. The UI says so before the delete |
| RoutineSnapshot | SnapshotChecks | ALL | Yes |
| User (DB level) | DailyBriefing rows | ON DELETE CASCADE | Handled by the database FK. A briefing is derived data with no meaning past the account |
| User (DB level) | Every notebook table | ON DELETE CASCADE | Account deletion takes the whole notebook |
| User (DB level) | StudyCycle, StudySession | ON DELETE CASCADE | The other five study cycle tables cascade through `study_cycles`, so account deletion takes all seven |
| StudyCycle (DB level) | Its days, topics, blocks, lap blocks and closed laps; StudySession.cycle_id | ON DELETE CASCADE, and SET NULL for the session | Deleting a cycle takes everything under it. A logged session stays as the topic's history |
| User (DB level) | FocusCycle, FocusMicroTask, FederatedIdentity, MoodEntry, CalendarTask, QuickNote, NotificationPreferences, NotificationSend rows | ON DELETE CASCADE | Handled by the database FK |
| User (DB level) | SecondBrainSourceSetting, SecondBrainFact, SecondBrainQuestion, SecondBrainInsight, SecondBrainNote, SecondBrainWeeklyReview rows | ON DELETE CASCADE | Handled by the database FK. The switches, the profile, the questions with their answers, the overview, the notes and the weekly reviews all go with the account |
| User (DB level) | ConnectedAccount, ConnectionTicket, AgentApproval, AgentProactive rows | ON DELETE CASCADE | Handled by the database FK. The grant is also revoked at Google once the deletion commits |
| User (DB level) | PushDevice rows | ON DELETE CASCADE | Handled by the database FK. A deleted account's phones are told nothing more |
| Chat (no FK) | AgentApproval.chat_id, AgentProactive.updates_chat_id | None | Deleting a conversation leaves the proposals it queued in the queue, and the own check starts a new conversation at its next note |
| Habit, Goal, DiaryRoutine, Category (service level) | SecondBrainNote rows about them | Moved, never deleted | `SecondBrainHooks` in the delete's own transaction. There is no FK, since a note's subject can be any of four tables. A habit or goal hands its notes to its first category by name; a routine, a category, or a habit or goal with no category turns them LOOSE. A NEW_THING question about the thing, open or waiting, is deleted, and so is an open DRIFT question |
| Task (DB level) | QuickNote.converted_task_id | ON DELETE SET NULL | The archived note stays and stops pointing at the task. Deleting a task is never blocked by the post-it it came from |
| ItemGroup (DB level) | item_group_days rows | ON DELETE CASCADE | The days mean nothing without the item. The account-deletion runbook deletes item groups in bulk SQL, which a plain FK would block |
| ItemGroup (DB level) | FocusMicroTask rows, and FocusCycle.item_group_id | ON DELETE CASCADE, and SET NULL for the cycle | A micro-task means nothing without its item. A finished cycle stays on the record with its minutes |
| NotebookPage (DB level) | Child pages, board nodes and edges, cards and their reviews, sources and their chunks, outputs, chat messages | ON DELETE CASCADE | Deleting a page deletes its subtree. A page linked onto its boards from another topic has its home elsewhere and stays; only the node goes |
| NotebookPage (DB level) | FocusCycle.notebook_page_id | ON DELETE SET NULL | The minutes stay on the record |
| NotebookPage (DB level) | A cycle's topic rows and blocks, and sessions, by `topic_id`; a block's `page_id` and a lap block's `target_page_id` | ON DELETE CASCADE by topic, SET NULL by page | Deleting a topic takes it out of its cycle. A deleted page leaves the block in the queue with no page |
| Goal / Category / Habit (DB level) | A topic's links | ON DELETE SET NULL | The links decorate a topic. Deleting the goal must not delete a notebook |

Two tests hold this table to the schema. `AccountDeletionIntegrationTest` and `ManualAccountDeleteRunbookTest` read every foreign key that points at `users` from the live database, put a row behind each one, delete the account, and expect nothing left. A new user-owned table fails both until it gets a row there, which is the point: a cascade nobody exercises is only a comment. `UserExportCompletenessIntegrationTest` reads the same list and fails for any table that has no section in the export and no entry under `notIncluded`.

## Database tables summary

```mermaid
flowchart LR
  subgraph core["Core"]
    users
    categories
    habits
    tasks
    goals
  end

  subgraph joins["Join tables"]
    habit_category
    task_category
    goal_category
    schedule_days
    item_group_days
  end

  subgraph routine["Routine"]
    routines
    routine_sections
    schedules
    item_groups
    habit_groups
    task_groups
    base_checks
    habit_group_checks
    task_group_checks
  end

  subgraph history["History & snapshots"]
    entity_check_day
    entity_xp_day
    routine_snapshot
    snapshot_check
    focus_cycles
    focus_micro_tasks
    mood_entries
    daily_briefing
  end

  subgraph calendar["Calendar"]
    calendar_tasks
  end

  subgraph ideas["Ideas board"]
    quick_notes
  end

  subgraph secondbrain["Second Brain"]
    second_brain_sources
    second_brain_facts
    second_brain_questions
    second_brain_insights
    second_brain_notes
    second_brain_weekly_reviews
  end

  subgraph notebook["Study notebook"]
    notebook_pages
    notebook_board_nodes
    notebook_board_edges
    notebook_cards
    notebook_card_reviews
    notebook_sources
    notebook_source_chunks
    notebook_study_outputs
    notebook_chat_messages
    notebook_roadmap_drafts
    notebook_book_highlights
  end

  subgraph cycles["Study cycles"]
    study_cycles
    study_cycle_days
    study_cycle_topics
    study_cycle_blocks
    study_cycle_lap_blocks
    study_cycle_laps
    study_sessions
  end

  subgraph support["Feedback & AI"]
    feedback
    feedback_reply
    feedback_attachment
    chats
    agent_message
    spring_ai_chat_memory
  end

  subgraph connections["Outside apps"]
    connected_accounts
    connection_tickets
    agent_approvals
    agent_proactive
    befree_connections
    notion_connections
    push_devices
    mcp_clients
    mcp_grants
    mcp_tokens
  end

  subgraph auth["Auth"]
    refresh_tokens
    federated_identities
    password_reset_tokens
    account_deletion_codes
    notification_preferences
    notification_sends
  end

  subgraph system["Reference & docs"]
    xp_by_level
    docs_tables["docs_* (8 tables)"]
  end
```

All primary keys are UUIDs except xp_by_level, whose key is the level itself, and second_brain_sources, which is keyed by the user and the source. The key of agent_proactive is the user's own id, and so are the keys of befree_connections and notion_connections. Timestamps are set via JPA lifecycle callbacks. The docs_* tables follow one repeated pattern: a topic root with a unique key plus a per-locale content row, imported from the beyou-arch-design repository.
