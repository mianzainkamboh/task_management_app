# App Flow Diagram

## Navigation Flow

```
┌─────────────────────┐
│   App Launches      │
│   (main.dart)       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Splash Screen      │
│  - Shows logo       │
│  - 3 second timer   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Login Screen       │
│  - Email input      │
│  - Password input   │
│  - Validation       │
└──────────┬──────────┘
           │
           │ (Valid credentials)
           ▼
┌─────────────────────┐
│  Home Screen        │◄──────────┐
│  - Task list        │           │
│  - Add task         │           │
│  - Complete task    │           │
│  - Delete task      │           │
└──────────┬──────────┘           │
           │                      │
           │ (Calculator icon)    │
           ▼                      │
┌─────────────────────┐           │
│  Counter Screen     │           │
│  - Increment        │           │
│  - Decrement        │           │
│  - Reset            │           │
│  - Back button      │───────────┘
└─────────────────────┘
```

## Data Flow

```
┌──────────────┐
│  User Action │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  UI Event    │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  State Update    │
│  (setState)      │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Storage Service  │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│SharedPreferences │
│  (Local Storage) │
└──────────────────┘
```

## Feature Map

```
Task Management App
│
├── Authentication
│   └── Login Screen
│       ├── Email Validation
│       ├── Password Validation
│       └── Forgot Password
│
├── Task Management
│   └── Home Screen
│       ├── View Tasks
│       ├── Add Task
│       ├── Complete Task
│       ├── Delete Task
│       └── Empty State
│
├── Counter Demo
│   └── Counter Screen
│       ├── Increment
│       ├── Decrement
│       └── Reset
│
├── Data Persistence
│   └── Storage Service
│       ├── Save Tasks
│       ├── Load Tasks
│       ├── Update Tasks
│       └── Delete Tasks
│
└── Bonus Features
    └── Splash Screen
        ├── Branding
        └── Auto-navigation
```

## Screen Components

### Splash Screen
```
┌─────────────────────────┐
│                         │
│         [ICON]          │
│                         │
│     Task Manager        │
│                         │
│         (●)             │
│                         │
└─────────────────────────┘
```

### Login Screen
```
┌─────────────────────────┐
│       [ICON]            │
│   Welcome Back!         │
│                         │
│  ┌──────────────────┐   │
│  │ Email            │   │
│  └──────────────────┘   │
│                         │
│  ┌──────────────────┐   │
│  │ Password         │   │
│  └──────────────────┘   │
│                         │
│      Forgot Password?   │
│                         │
│  ┌──────────────────┐   │
│  │      Login       │   │
│  └──────────────────┘   │
└─────────────────────────┘
```

### Home Screen (Empty)
```
┌─────────────────────────┐
│ My Tasks          [🔢]  │
├─────────────────────────┤
│                         │
│         [ICON]          │
│                         │
│     No tasks yet!       │
│  Tap + to add a task    │
│                         │
│                         │
│                    [+]  │
└─────────────────────────┘
```

### Home Screen (With Tasks)
```
┌─────────────────────────┐
│ My Tasks          [🔢]  │
├─────────────────────────┤
│ ┌─────────────────────┐ │
│ │ ☐ Buy groceries  🗑 │ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ ☑ Finish homework 🗑│ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ ☐ Call mom       🗑 │ │
│ └─────────────────────┘ │
│                         │
│                    [+]  │
└─────────────────────────┘
```

### Counter Screen
```
┌─────────────────────────┐
│ ← Counter App           │
├─────────────────────────┤
│                         │
│    Counter Value:       │
│                         │
│          42             │
│                         │
│      [-]    [+]         │
│                         │
│      [Reset]            │
│                         │
└─────────────────────────┘
```

## State Management Flow

```
User taps "Add Task"
       │
       ▼
Dialog opens
       │
       ▼
User enters text
       │
       ▼
User taps "Add"
       │
       ▼
Create Task object
       │
       ▼
Call StorageService.addTask()
       │
       ▼
Save to SharedPreferences
       │
       ▼
Reload tasks from storage
       │
       ▼
setState() triggers rebuild
       │
       ▼
UI updates with new task
```

## Validation Flow

```
User taps "Login"
       │
       ▼
Form validates
       │
       ├─── Email valid? ───┐
       │                    │
       │                   NO
       │                    │
       │                    ▼
       │            Show error message
       │
       ├─── Password not empty? ───┐
       │                            │
       │                           NO
       │                            │
       │                            ▼
       │                    Show error message
       │
      YES (both valid)
       │
       ▼
Navigate to Home Screen
```

## Data Persistence Flow

```
App Starts
    │
    ▼
Load from SharedPreferences
    │
    ├─── Tasks exist? ───┐
    │                    │
    │                   YES
    │                    │
    │                    ▼
    │            Deserialize JSON
    │                    │
    │                    ▼
    │            Create Task objects
    │                    │
    │                    ▼
    │            Display in UI
    │
   NO
    │
    ▼
Show empty state
```

---

## Key Interactions

1. **Add Task**: FAB → Dialog → Input → Save → Reload → Display
2. **Complete Task**: Checkbox → Toggle → Save → Reload → Update UI
3. **Delete Task**: Trash icon → Remove → Save → Reload → Update UI
4. **Counter**: Button → Increment/Decrement → Save → Update display
5. **Login**: Input → Validate → Navigate → Load data

---

## Technology Stack

```
┌─────────────────────────┐
│      Flutter App        │
├─────────────────────────┤
│   Material Design UI    │
├─────────────────────────┤
│   State Management      │
│      (setState)         │
├─────────────────────────┤
│   Storage Service       │
├─────────────────────────┤
│  SharedPreferences      │
├─────────────────────────┤
│   Platform Storage      │
│  (iOS/Android/Web)      │
└─────────────────────────┘
```

---

This diagram provides a visual overview of how the app works and how data flows through the system.
