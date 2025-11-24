# Tasker

A mobile-first, ADHD-friendly task app built with React Native + Expo.

Tasker is a “brain storage” app for tiny actionable items. It focuses on:

- **Fast capture** using a one-line DSL (mini language) for tasks
- **Configurable widgets** you can arrange in a grid inside the app
- **Randomizer widgets** to help with decision fatigue (e.g. pick a task, a book, or a person to text)
- A design that aims to **reduce overwhelm** and support ADHD / novelty-seeking brains
- Extreme but **hidden** customizability

> Status: very early prototype / playground. Expect breaking changes.

---

## Core Ideas

- **One-line DSL for tasks**  
  Every task can be created with a single line of text:
  `Email professor about project #school @tomorrow 9am !! ~15m`
  Parsed into:
    - title: Email professor about project
    - tags: ["school"]
    - dueAt: tomorrow at 9am
    - priority: !! → medium/high
    - estimateMinutes: 15
- **Lists = tags, not rigid folders**
  There are no hard “lists” in the schema. A “list” is just a view over tags.
- **Widgets as views over data**
  The home screen is a grid of widgets, such as:
    - Today & overdue tasks
    - Short tasks (e.g. ≤ 10 minutes)
    - Random task from a tag (e.g. #books, #people)
    - Recently completed tasks
    - Text / affirmation widgets
- **ADHD-aware design**
  The app aims to:
    - Be useful with zero configuration
    - Hide advanced options behind progressive disclosure
    - Use novelty (e.g. randomizer widgets) to encourage engagement
    - Avoid alert fatigue with sane, batched notifications (later milestones)

## Tech Stack
- Frontend
  - React Native
  - Expo
  - TypeScript
- Backend (planned)
  - Supabase
  - `tasks` table for core task data
  - `custom_field_definitons` for user-defined fields (e.g. health, energy)
Initially, the app will run in local-only mode (in-memory or local storage) before wiring up to Supabase

## Data Model (Draft)

### Task
```ts
type Priority = 0 | 1 | 2 | 3; // 0 = none, 3 = highest

type Task = {
  id: string;
  userId: string;

  title: string;
  description?: string | null;

  // Original one-liner that created this task
  rawInput?: string | null;
  parsedAt?: string | null;    // ISO timestamp of last parse

  // Time
  dueAt?: string | null;       // ISO
  createdAt: string;           // ISO
  updatedAt: string;           // ISO
  completedAt?: string | null; // ISO

  // Meta
  tags: string[];
  priority: Priority;
  estimateMinutes?: number | null;

  // User-defined dimensions, e.g. health = "high"
  customFields?: {
    [fieldName: string]:
      | string
      | number
      | boolean
      | null
      | string[]
      | number[];
  };

  // Optional cached score used for sorting
  importanceScore?: number | null;
};
```

### Custom Field Definition
```ts
type CustomFieldDefinition = {
  id: string;
  userId: string;
  name: string;         // "Health"
  key: string;          // "health" (used in DSL & JSON)
  type: "enum" | "number" | "boolean";
  options?: {
    value: string;      // "low"
    label: string;      // "Low"
    weight?: number;    // for scoring (optional)
  }[];
  createdAt: string;
  updatedAt: string;
};
```

### Widget Config (In-App Dashboard)
```ts
type WidgetSize = "small" | "medium" | "large";

type WidgetType =
  | "todayTasks"
  | "shortTasks"
  | "randomFromTag"
  | "completedRecently"
  | "textRotator";

type WidgetConfig = {
  id: string;
  userId: string;
  type: WidgetType;

  size: WidgetSize;     // small, medium, large
  x: number;            // column index in grid
  y: number;            // row index in grid

  settings: {
    tag?: string;
    maxItems?: number;
    phrases?: string[];
  };

  createdAt: string;
  updatedAt: string;
};
```

### DSL Syntax
**Goal:** Fast, predictable, mobile-friendly
- **Title:** any text that isn't recognized as a modifier
- **Tags:** `#tag`
- **Due date/time**: `@tomorrow`, `@fri`, `@2025-11-24`, `@6pm`, `@tomorrow 6pm`
- **Priority**:
  - `!` = low
  - `!!` = medium
  - `!!!` = high
- **Time-to-Complete Estimate:**
  - `~30m` = 30 minutes
  - `~1h` = 60 minutes

Example:
```
Finish math homework #school @tomorrow 6pm !! ~45m
```
A future version may add user-defined fields via syntax like health:high

### Getting Started (Development)
#### Prerequisites
- Node.js
- npm or pnpm
- macOS with Xcode if you want to run the iOS simulator
- Expo Go app on your phone (optional but nice)

#### 1. Clone & Install
```
git clone https://github.com/gavinpicard/tasker.git
cd tasker
npm install
```

#### 2. Run the app
```
npx expo start
```
- Press `i` to open iOS Simulator
` Scan QR code with phone's camera to open in Expo Go

### Roadmap
This is intentionally incremental to avoid scope-creep hell.
#### Milestone 0 - Local prototype
- Basic React Native + Expo app running
- Single input field with live DSL parsing preview
- In-memory task list (no backend yet)
- Extremely simple "Today" widget rendered on home screen
#### Milestone 1 - Widgets & grid layout
- Implement a grid layout for in-app widgets (small/medium/large)
- Built-in widgets:
  - Today & Overdue
  - Short Tasks (`~estimate <= 10m`)
  - Random from tag
  - Recently completed
- Simple UI for enabling/disabling/reordering widgets
#### Milestone 2 - Persistence & Sync (Supabase)
- Set up Supabase project
- `tasks` table with JSONB for `custom_fields`
- `widgets` table for per-user layouts
- Auth (email / password or magic link)
- Sync tasks & widgets between devices
#### Milestone 3 - Custom Fields, Scoring
- `custom_field_definitions` table
- UI to define custom fields (e.g. `health`, `energy`)
- Optional importance score based on priority, urgency, custom weights
- "Sort by Importance" view
#### Milestone 4 - iOS Widgets (WidgetKit)
- Native iOS home screen widgets that mirror in-app widgets
- Shared data between React Native app and WidgetKit extension
- Basic refresh logic
#### Milestone 5 - AI-powered helpers (optional)
- Suggest subtasks for large/ambiguous tasks
- Optional varied notification phrasing for repeated reminders
- Weekly review summary

## Contributing
Right now this is a personal project / experiment. Contributions, issue reports, and ideas are welcome, but APIs and structure may change rapidly.




