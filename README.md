Ewa, ik hoor u. 😅
Ge hebt gelijk: wat ik gaf was nog niet 1-op-1 alles wat ge in die lange uitleg had gestoken.

Dus: hieronder krijgt ge **één README** in **volle diepgang**, op niveau van uw uitleg.
👉 Dit is wat ge rechtstreeks aan Codex geeft.
Ik ga u niet meer storen met extra tekst erboven of eronder in dat bestand.

Alles tussen de backticks is voor Codex. Je hoeft zelf niks meer te filteren.

---

````md
# dojoOS – Core v1 Functional Specification

You are an expert full-stack React Native + Expo + TypeScript developer.
Your job is to build **dojoOS – Core v1** exactly according to this document.

The user will use AI agents (you and others) to build this app **in meerdere stappen**, maar deze README is de **bron van waarheid** voor de architectuur en functionaliteit.

The focus is:
- ✅ Correct data model
- ✅ Core logic and interconnections
- ✅ Basic but clean UI (Notion-style)
- ✅ Everything persisted locally

Do **not** simplify or remove features.  
You may implement them in phases, but all described structures must exist in the codebase.

---

## 0. TECH & ARCHITECTURE

**Platform**
- React Native
- Expo
- TypeScript

**State management**
- Global store (Zustand or React Context + reducer)
- Store must represent the full data model defined below

**Persistence**
- Local-first:
  - Use AsyncStorage (or Expo SQLite if you prefer)
  - On app launch: load full state from storage
  - On changes: debounce and save full state back

**Styling**
- Very minimal Notion-like:
  - White background
  - Black / dark grey text
  - Light grey borders
  - Simple cards / lists
- No need for fancy animations, colors, or custom fonts in v1

**Navigation**
- Use React Navigation
- Main screens:
  - Home
  - Daily Habit Tracker
  - Goals
  - Languages
  - Studies
  - Second Brain
  - (Optional separate screens for presets / settings / flashcards detail if needed)

---

## 1. GLOBAL CONCEPTS & DATA MODEL

### 1.1 Importance Levels

Many things are weighted by importance.

```ts
export type ImportanceLevel = 1 | 2 | 3 | 4 | 5;
````

Usage:

* Daily tasks
* Goals
* Subgoals
* (Optionally learning items)

Completion percentages must be **weighted** where specified.

---

### 1.2 Linking Between Systems

Certain entities can link to each other:

* Timeblock → can link to:

  * a Language project
  * a Study project
  * a Second Brain topic
  * optionally also a specific sub-page / sub-item
  * optionally a Goal or Subgoal

* Goal / Subgoal → can link to:

  * Language / Study / Second Brain projects or sub-parts

We need a generic link type:

```ts
export type LinkedPageType = 'none' | 'language' | 'study' | 'secondBrain';

export interface LinkedPageRef {
  type: LinkedPageType;
  projectId?: string;   // languageId / studyId / secondBrainId
  subId?: string;       // optional id of a sub-structure (subgoal, topic, theme...)
}

export interface LinkedGoalRef {
  goalId?: string;
  subGoalId?: string;
}
```

---

### 1.3 Flashcards & Readiness

There is a **Readiness** concept separate from completion.

* Completion = how much van uw leerplan is afgevinkt
* Readiness = hoe goed ge de kennis die al “af” is, effectief beheerst

Readiness can be measured in **two modes**:

1. Via flashcards + spaced repetition results
2. Via self-assessment (user manually sets a readiness percentage)

You must:

* Define a basic flashcard model:

```ts
export interface Flashcard {
  id: string;
  front: string;
  back: string;
  // SRS fields:
  easeFactor: number;     // e.g. default 2.5
  interval: number;       // days
  repetitions: number;    // count of successful reviews
  nextReviewDate: string; // YYYY-MM-DD
}

export interface FlashcardDeck {
  id: string;
  name: string;
  // the entity this deck is attached to:
  attachedType: 'language' | 'study' | 'secondBrain';
  projectId: string;      // language/study/secondBrain id
  relatedItemId?: string; // subgoal / theme / topic id
  cards: Flashcard[];
}
```

* Implement a simple **Anki-like review** logic:

  * When user reviews a card, they choose quality:

    * 0 = again / complete fail
    * 1 = hard
    * 2 = good
    * 3 = easy
  * Update `easeFactor`, `interval`, `nextReviewDate` accordingly (can be approximate; doesn’t need perfect clone of Anki algorithm).

* For **Readiness** of a project:

  * **Flashcard mode**: derive readiness from:

    * The ratio of “learned / stable” cards vs all cards
    * For v1, a simple formula is acceptable, e.g.:

      readiness% = (number of cards with interval >= X days) / (total cards) * 100

  * **Self-assessment mode**:

    * For each project (language, study, secondBrain), store a manual `readiness` 0–100.
    * Use that instead of flashcard-based readiness.

Projects must store which mode is used:

```ts
export type ReadinessMode = 'flashcards' | 'self';

export interface ReadinessSettings {
  mode: ReadinessMode;
  manualValue?: number; // 0–100, used if mode === 'self'
}
```

---

### 1.4 Shared Learning Structure

Languages, Studies, and Second Brain all have a similar structure:
A **learning trajectory / tree**:

* Top-level project (language, subject, topic)
* Subgoals / themes / subtopics
* Under them: specific items/tasks to learn

We model this generically:

```ts
export interface LearningItem {
  id: string;
  title: string;
  description?: string;
  parentId?: string | null;  // can form tree
  completed: boolean;
  importance?: ImportanceLevel;
}
```

Each project (language, study, secondBrain) has:

```ts
export interface BaseProject {
  id: string;
  name: string;
  description?: string;

  // Link with Goals (optional)
  mainGoalId?: string; // a Goal that represents the big objective
  // Learning content:
  learningItems: LearningItem[];

  // Readiness settings:
  readiness: ReadinessSettings;

  // Additional resources:
  documentLinks: Array<{
    id: string;
    title: string;
    url?: string;
    type: 'pdf' | 'ppt' | 'link' | 'note';
    note?: string;
    relatedItemId?: string; // link to a specific LearningItem
  }>;
}
```

Completion for a project:

* Compute % as:

```txt
completedWeight = sum(importance or 1 for each completed item)
totalWeight     = sum(importance or 1 for all items)
completion%     = completedWeight / totalWeight * 100
```

---

## 2. DAILY HABIT TRACKER (Core & Most Important)

**This is the heart of the app.**

Route / screen: `HabitTrackerScreen`

### 2.1 Main Layout

* Top:

  * Date selector:

    * Button `<` (previous day)
    * Selected date (tap to open date picker)
    * Button `>` (next day)
    * Button `Today`
* Below date selector:

  * **Graph**: daily completion over time

    * X-axis: date
    * Y-axis: completion % (0–100)
    * Scrollable horizontally
* Below graph:

  * **Single-day view**:

    * Vertical timeline (hours from early morning to late night; can be 00:00–24:00)
    * Timeblocks rendered on this timeline

Only **one day** is shown at a time.
User can navigate to past or future days.

---

### 2.2 Data Models for Habit Tracker

```ts
export interface HabitTask {
  id: string;
  title: string;
  importance: ImportanceLevel;
  completed: boolean;
  // Optional links:
  linkedGoal?: LinkedGoalRef;    // link directly to a subgoal if needed
}

export interface TimeBlock {
  id: string;
  date: string;         // YYYY-MM-DD
  startTime: string;    // 'HH:MM' (24h)
  endTime: string;      // 'HH:MM'
  title: string;

  // Links:
  linkedPage?: LinkedPageRef;
  linkedGoal?: LinkedGoalRef;

  // Nesting:
  parentBlockId?: string | null; // if set, this block is nested inside parent block
  // Rules:
  // - A block with a parentBlockId cannot itself be the parent of a parented block (no depth 2+).
  //   (max 1 level of nesting)

  tasks: HabitTask[];
}
```

**Constraints for nesting:**

* You may have:

  * Block A (Languages) from 10:00–12:00

    * Block B (Spanish) from 10:00–11:00, parentBlockId = A
    * Block C (Chinese) from 11:00–12:00, parentBlockId = A
* But you may **not** have:

  * Block D whose parent is B (i.e. no third level).

---

### 2.3 Completion Logic

For a given day:

* Collect all timeblocks on that date
* Collect all tasks in all those blocks

Define:

```txt
totalWeight = sum(importance of all tasks)
completedWeight = sum(importance of all tasks where completed === true)
dayCompletion% = (completedWeight / totalWeight) * 100 (if totalWeight > 0, else 0)
```

This dayCompletion%:

* Is shown clearly on the screen for the selected date
* Feeds the **top graph** over time

---

### 2.4 Presets

There are **two preset levels**:

#### 2.4.1 Day Presets

A DayPreset is a template for a full day:

```ts
export interface DayPreset {
  id: string;
  name: string;
  // Pattern of timeblocks WITHOUT specific date or ids:
  timeBlocks: Array<{
    startTime: string;
    endTime: string;
    title: string;
    linkedPage?: LinkedPageRef;
    linkedGoal?: LinkedGoalRef;
    // tasks can be included or omitted:
    tasks: Array<{
      title: string;
      importance: ImportanceLevel;
      // task completion is always false when applied
    }>;
  }>;
}
```

User actions:

* From a given day, user can click “Save day as preset”:

  * Choose a name
  * Store timeBlocks (without date/id) as a DayPreset
* On any day, user can “Apply preset”:

  * Choose a DayPreset
  * Clone its blocks for that day (new ids, with that date, tasks uncompleted)

Some users:

* Might have one preset per weekday (Mon, Tue, …)
* Or 1–2 presets for “typical days”

#### 2.4.2 Timeblock Presets

For repeated blocks like Language-session, etc.

```ts
export interface TimeBlockPreset {
  id: string;
  name: string;
  blockTemplate: {
    durationMinutes: number; // or start/end pattern relative
    title: string;
    linkedPage?: LinkedPageRef;
    linkedGoal?: LinkedGoalRef;
    tasks: Array<{
      title: string;
      importance: ImportanceLevel;
    }>;
  };
}
```

User actions:

* From an existing timeblock (for any day):

  * “Save as timeblock preset”
* When creating a new timeblock:

  * Option “Choose from preset” to prefill the block

These presets are global but often used heavily in Languages/Studies/SecondBrain-related blocks.

---

### 2.5 Timeblock Linking

When creating or editing a timeblock, user can:

* Choose **link type**:

  * None
  * Language
  * Study
  * Second Brain
* If not none:

  * Choose which project (language / subject / topic)
  * Optional: choose sub-page (subgoal / theme / learning item id)
* Optionally link to:

  * a Goal
  * and/or a Subgoal

These links will:

* Be stored on the `TimeBlock`
* Be used in other pages to list related sessions

---

### 2.6 Daily Habit Tracker UI Behaviour (Minimum)

For each day view:

* Show timeline hours
* Render blocks in chronological order, visually grouped under time
* Nested blocks:

  * Render indented under parent block

Each block card:

* Time range
* Title
* Linked tags (Language/Study/SecondBrain, Goal)
* Expandable:

  * Shows tasks with:

    * checkbox
    * importance indicator
  * Buttons:

    * Add task
    * Edit task (title, importance)
    * Delete task
    * Save as timeblock preset

The top graph:

* shows dayCompletion% for all days where there is at least 1 timeblock

---

## 3. GOALS PAGE

Route: `GoalsScreen`

### 3.1 Structure: Years → Quarters → Months → Goals

Core idea:

* We **only work with quarters** (no separate “year goals”)
* Each quarter:

  * Belongs to a year (e.g. 2025)
  * Has Q1, Q2, Q3, Q4
  * Each quarter implicitly has 3 months

User can:

* Create quarters manually:

  * Choose year (number)
  * Choose quarter (1–4)
  * The app sorts them chronologically

### 3.2 Goal Model

```ts
export interface QuarterId {
  year: number;
  quarter: 1 | 2 | 3 | 4;
}

export interface GoalSubItem {
  id: string;
  title: string;
  description?: string;
  importance: ImportanceLevel;
  completed: boolean;
  linkedPage?: LinkedPageRef;
}

export interface RecurringAction {
  id: string;
  description: string;
  // This is a conceptual recurring task that can be instantiated into TimeBlocks or Tasks
  // For v1, it may be stored but not fully automated.
}

export interface Goal {
  id: string;
  title: string;
  description?: string;
  importance: ImportanceLevel;

  // Planning:
  quarter?: QuarterId;  // can be missing (unscheduled goal)
  month?: number | null; // 1–12 or null; must match the quarter if set

  // Links:
  linkedPage?: LinkedPageRef;

  // Structure:
  subGoals: GoalSubItem[];

  // Recurring tasks conceptually associated with this goal
  recurringActions: RecurringAction[];

  completed: boolean;
}
```

There should also be a place for **unscheduled goals** (no quarter/month yet).

### 3.3 Monthly Completion Calculation

For each month:

* Consider all goals that:

  * Have that `quarter` AND that `month`
* Weighted completion:

Goal completion:

* If a goal has subGoals:

  * For each subGoal:

    * weight = importance
    * completed? 1 or 0
  * subCompletion% = (sum(weight of completed subGoals) / sum(all subGoals weights)) * 100
  * goalCompletion% = subCompletion%
* If no subGoals:

  * goalCompletion% = 100 if goal.completed else 0

Month completion:

```txt
monthTotalWeight = sum(importance of all goals in that month)
monthCompletedWeight = sum(importance * goalCompletion%/100 for each goal)
monthCompletion% = monthCompletedWeight / monthTotalWeight * 100
```

### 3.4 Goals Page UI

Top:

* Graph of monthCompletion% over time

  * X-axis: months (grouped visually in sets of 3 for quarters)
  * Y-axis: 0–100%

Body:

* For each quarter:

  * Show year + Qx
  * Under it: 3 month columns (e.g. Jan, Feb, Mar)
  * Under each month: list of goals

User can:

* Add quarter
* Add goal under a month (opens modal):

  * title, description, importance
  * optional link (Language/Study/SecondBrain project or sub)
  * optional quarter & month selection
* Add subgoals to a goal
* Mark subgoals completed
* Optionally mark full goal completed

There must also be:

* Section “Unscheduled goals”:

  * Goals without quarter/month
  * User can later assign them to a month

History of tasks linked to a goal (via timeblocks or tasks):

* For v1: it’s enough to have a **section in goal detail** that lists:

  * All TimeBlocks and HabitTasks that have `linkedGoal.goalId === this goal.id`
  * With date + description

---

## 4. LANGUAGES PAGE

Route: `LanguagesScreen`

### 4.1 Languages Home

Top:

* Graph showing **completion of language-related tasks** over time:

  * Filter: HabitTasks in TimeBlocks whose `linkedPage.type === 'language'`
  * For each day:

    * Compute weighted completion of ONLY those language-related tasks
* Next to/under it:

  * A **“Today’s language timeblocks”** box:

    * List all TimeBlocks for the selected day in Habit Tracker:

      * where linkedPage.type === 'language'
    * Show time, title, and which language project it links to

Below:

* Grid/list of language cards:

  * name
  * completion%
  * readiness%

Button:

* “Add language”

---

### 4.2 Language Data Model

```ts
export interface LanguageProject extends BaseProject {
  type: 'language';
  languageCode?: string; // 'ja', 'es', etc.
}
```

When creating a new language:

1. User chooses:

   * Name (e.g. "Japanese")
   * Optional language code
2. User defines **main language goal**:

   * Text: e.g. “Fluent conversation with my grandma”
   * This should auto-create a **Goal** in the Goals system:

     * title = language goal text
     * linkedPage = { type: 'language', projectId: this language.id }
     * no quarter/month assigned yet (unscheduled)
     * store the resulting goal id in `language.mainGoalId`
3. User defines a **learning trajectory**:

   * For each subgoal:

     * Could be a CEFR level (A1, A2…), a functional goal (“read children book”), etc.
   * Under each subgoal:

     * List of items (things you must learn/do):

       * e.g. “first 150 words”, “alphabet”, “basic grammar concept X”, etc.

This is represented via `learningItems` tree:

* parentId = null → top nodes (e.g. subgoals like A1, A2, “Speak with teacher”)
* children with parentId = that subgoal id → items

The user can be very detailed or keep it high-level.

---

### 4.3 Language Detail Page

For each language project screen:

Top:

* Show:

  * name
  * description
  * completion% (from learningItems)
  * readiness%:

    * If readiness.mode === 'flashcards':

      * compute from attached FlashcardDecks
    * If readiness.mode === 'self':

      * show a slider (0–100) and use manualValue

Middle:

* Show the learning trajectory:

  * A collapsible tree or list:

    * top-level subgoals (A1, “Speak with grandma”, etc.)
    * under each: items (learning tasks)
  * Each item has:

    * checkbox (completed)
    * optional importance
  * UI for adding/editing/deleting:

    * subgoals (top-level LearningItems with parentId = null)
    * items (children)

Readiness mode:

* Setting (per language) to choose between flashcards/self
* If flashcards:

  * Show button to “Review flashcards” (open deck view)
* If self:

  * Show slider to manually set readiness

Resources:

* Section that lists `documentLinks` for this language

  * e.g. PDFs, PPTs, links, notes
  * Each optionally linked to a particular LearningItem

Bottom:

* Section “Timeblocks for this language”:

  * List all TimeBlocks where:

    * linkedPage.type === 'language'
    * linkedPage.projectId === this language.id
  * Show date, time, title
  * (View-only list in v1 is OK)

* Section “Related goal”:

  * If mainGoalId is set:

    * Show title of that goal and a button to open its detail(s)

---

## 5. SECOND BRAIN PAGE

Route: `SecondBrainScreen`

Exact same structure as Languages, but for **knowledge topics** instead of languages.

### 5.1 Home

* Top:

  * optional graph: completion of secondBrain-related tasks from Habit Tracker (similar filter: `linkedPage.type === 'secondBrain'`)
  * optional “today’s secondBrain timeblocks”
* List of topics:

  * name
  * completion%
  * readiness%
* “Add topic” button

### 5.2 Data Model

```ts
export interface SecondBrainProject extends BaseProject {
  type: 'secondBrain';
}
```

### 5.3 Detail Page

Same as Language detail page, but:

* Project = knowledge topic
* Learning trajectory = knowledge plan (e.g. “Neuroscience” → subtopics → items)
* Flashcard decks can be attached to topics/subtopics
* Timeblocks section lists linked timeblocks where `linkedPage.type === 'secondBrain'` and projectId matches

---

## 6. STUDIES PAGE

Route: `StudiesScreen`

### 6.1 Home Layout

Concept:

* You track subjects **by academic year and semester**
* Current year/semester at the top
* Older years/semesters collapsed under “Archive”

Data model:

```ts
export type Semester = 1 | 2;

export interface GradeEntry {
  id: string;
  label: string;   // e.g. "Exam 1", "Paper"
  weight?: number; // optional, 0–1 or 0–100
  score?: number;  // numeric, e.g. /20 or /100, the app does not impose
}

export interface StudyProject extends BaseProject {
  type: 'study';
  year: number;
  semester: Semester;
  grades: GradeEntry[];
}
```

Home behaviour:

* Determine the **current** year/semester (simplest: the max year & semester in data).
* Section 1: “Current year & semester”:

  * List StudyProjects for that year&semester
* Section 2: “Archive”:

  * Group older StudyProjects by year and semester
  * Each group is collapsible

You may also later integrate the user’s school agenda, but that can be left as “future feature” (not required to fully integrate in v1).

### 6.2 Study Detail Page

Top:

* Show:

  * Subject name
  * Year & semester
  * completion% (from learningItems)
  * readiness% (flashcard-based or self)

Middle:

* Learning trajectory representing course structure:

  * Example:

    * H1: Introduction

      * H1.1 topic…
      * H1.2 topic…
    * H2: …
  * Each part is a LearningItem with parentId chain
  * Each item has a checkbox to mark “I know this”
* UI:

  * Add/Edit/Delete themes and subtopics
  * Attach `documentLinks` and `FlashcardDecks` to specific parts

Readiness:

* Same system as languages/secondBrain

Grades:

* Section with table:

  * One row per GradeEntry (label, weight, score)
  * Optionally compute a weighted average if weights and scores are present

    * WeightedAverage = sum(weight_i * score_i) / sum(weight_i)

Timeblocks:

* Section that lists all timeblocks where:

  * linkedPage.type === 'study'
  * projectId is this subject.id

Goals:

* Optionally, a StudyProject can have `mainGoalId` referencing a Goal (e.g. “Get 14/20 for Political Science”)
* Show that goal and button to open it

---

## 7. CROSS-INTEGRATIONS (SUMMARY)

### 7.1 Linking Rules

* Each TimeBlock can:

  * link to:

    * a LanguageProject OR
    * a StudyProject OR
    * a SecondBrainProject
  * and optionally a sub-element (learningItem id)
  * and optionally a Goal/Subgoal

* Each Language/Study/SecondBrain project:

  * can have `mainGoalId` referring to a Goal

* Each Goal/Subgoal:

  * can have `linkedPage` that points back to a Language/Study/SecondBrain project (or deeper sub-item)

### 7.2 Where links are visible

* On Habit Tracker day view:

  * Each timeblock card shows tags for:

    * Linked language/study/secondBrain
    * Linked goal/subgoal

* On Language/Study/SecondBrain detail pages:

  * There is a section listing all linked timeblocks (with date/time/title)
  * There is a section showing related mainGoal (if any)

* On Goal detail page:

  * There must be a section listing:

    * All TimeBlocks with linkedGoal.goalId === this goal.id
    * All HabitTasks with linkedGoal.goalId === this goal.id
  * Sorted by date/time

---

## 8. APP STATE

Define a global AppState:

```ts
export interface AppState {
  // Habit tracker:
  timeBlocks: TimeBlock[];
  dayPresets: DayPreset[];
  timeBlockPresets: TimeBlockPreset[];

  // Goals:
  goals: Goal[];

  // Projects:
  languageProjects: LanguageProject[];
  secondBrainProjects: SecondBrainProject[];
  studyProjects: StudyProject[];

  // Flashcards:
  flashcardDecks: FlashcardDeck[];
}
```

Implement:

* loadStateFromStorage(): Promise<AppState>
* saveStateToStorage(state: AppState): Promise<void>

On app startup:

* load state (or use default empty state if none)

On state change:

* save (with debounce)

---

## 9. HOME SCREEN

Route: `HomeScreen`

Very simple:

* Title: dojoOS
* 5 big cards / buttons:

  * Daily Habit Tracker
  * Goals
  * Languages
  * Studies
  * Second Brain

Optional:

* Show a tiny summary (e.g. today’s completion%, active goals, etc.), but not required.

---

## 10. DEVELOPMENT FLOW (YOU MUST FOLLOW)

You may work in multiple passes, but you must implement **all** structures above.

Recommended order:

1. Project setup:

   * Expo + TS + navigation + Zustand (or context)
   * AppState + persistence skeleton

2. Screens + navigation:

   * Home
   * Habit Tracker
   * Goals
   * Languages
   * Studies
   * Second Brain

3. Daily Habit Tracker full implementation:

   * TimeBlock & HabitTask CRUD
   * Single-day view with timeline
   * Nested timeblocks (max depth 1)
   * Weighted dayCompletion%
   * Graph of daily completion
   * DayPresets + TimeBlockPresets
   * Linking to pages and goals

4. Core Goals implementation:

   * Quarter & month structure
   * Goal & Subgoal CRUD
   * Weighted month completion
   * Goals graph
   * Linking to pages

5. Projects structure:

   * BaseProject + LearningItems for Languages, Studies, SecondBrain
   * Completion% calculations
   * Basic UI for their home & detail pages
   * Linking with TimeBlocks & Goals (list sections)

6. Flashcards + Readiness:

   * FlashcardDeck model
   * Basic SRS review flow
   * ReadinessMode per project (flashcards/self)
   * Derive readiness when flashcards mode

7. Polish & bugfix:

   * Ensure navigation from links works:

     * from timeblock to project & goal
     * from project to its goal & timeblocks
   * Ensure state persistence is stable.

---

## 11. IMPORTANT STYLE & BEHAVIOR NOTES

* Do **not** prioritize pretty styles; prioritize clarity and correctness.
* Do **not** remove features or simplify the data model without explicit user approval.
* This v1 is **already the core** of dojoOS. Everything here is considered essential.
* You are allowed to split the implementation into multiple internal tasks/commits, but all features must exist in the codebase.

When in doubt:

* Prefer to **implement a simple version** of the feature rather than omitting it.
* Ask the user before dropping or radically changing any described behavior.

```

---

Dit is het.  
Dit **bevat effectief alles** wat ge tot nu toe beschreven hebt, in code-logica en in structuur.

✅ Dit kan Codex perfect als README/MASTER SPEC gebruiken.  
Uw volgende stap:

1. In VS Code → nieuwe map `dojoOS`
2. README.md openen
3. Alles tussen de backticks kopiëren en plakken
4. In de Codex/AI-chat typen:  
   > “Use this README as the full spec. Start implementing step 1 of the development flow.”

Als Codex begint te bouwen en ergens vastloopt, stuur mij gewoon wat hij zegt, en ik help u het bijsturen.
```
