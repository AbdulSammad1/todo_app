# Todo App API Documentation

This document describes the public APIs, classes, widgets, providers, and database helpers available in this Flutter Todo application. It includes purpose, properties, methods, and usage examples.

## Table of Contents
- [App Entry](#app-entry)
  - [main](#main)
  - [TodoApp](#todoapp)
- [Models](#models)
  - [Task](#task)
- [State Management](#state-management)
  - [Tasksprovider](#tasksprovider)
- [Database Helper](#database-helper)
  - [DBHelper](#dbhelper)
- [Screens](#screens)
  - [TasksListScreen](#taskslistscreen)
  - [CompletedTasksListScreen](#completedtaskslistscreen)
  - [AllTasksListScreen](#alltaskslistscreen)
  - [AddTaskScreen](#addtaskscreen)
- [Widgets](#widgets)
  - [AppDrawer](#appdrawer)

---

## App Entry

### main
- **Signature**: `void main()`
- **Location**: `lib/main.dart`
- **Description**: Application entry point. Boots the Flutter app by running `TodoApp`.
- **Example**:
```dart
void main() => runApp(const TodoApp());
```

### TodoApp
- **Type**: `StatelessWidget`
- **Location**: `lib/main.dart`
- **Description**: Root widget that sets up global `ChangeNotifierProvider` for `Tasksprovider` and defines application routes.
- **Key Responsibilities**:
  - Provides `Tasksprovider` to the widget tree
  - Configures `MaterialApp` theme, home, and named routes
- **Routes**:
  - `/` -> `TasksListScreen`
  - `/add-task` -> `AddTaskScreen`
  - `/all-tasks` -> `AllTasksListScreen`
  - `/completed-tasks` -> `CompletedTasksListScreen`
- **Usage**: Provided automatically by `main()`.

---

## Models

### Task
- **Location**: `lib/models/task.dart`
- **Description**: Represents a todo task.
- **Fields**:
  - `String id` — Unique identifier
  - `String title` — Task title
  - `bool completed` — Completion status (default: `false`)
- **Constructors**:
  - `Task({ required String id, required String title, bool completed = false })`
- **Methods**:
  - `Map<String, dynamic> toMap()` — Serializes to DB map
  - `static Task fromMap(Map<String, dynamic> map)` — Deserializes from DB map
- **Examples**:
```dart
final task = Task(id: 't1', title: 'Buy milk');
final map = task.toMap();
final same = Task.fromMap(map);
```

---

## State Management

### Tasksprovider
- **Location**: `lib/provider/tasks_provider.dart`
- **Type**: `ChangeNotifier`
- **Description**: Central state holder for tasks; mediates between UI and the database.
- **Private State**:
  - `_items: List<Task>` — Current working set of tasks
  - `_completedTasks: List<Task>` — Reserved for completed tasks (not publicly mutated directly)
- **Public Getters**:
  - `List<Task> get items` — Defensive copy of `_items`
  - `List<Task> get completedTasks` — Defensive copy of `_completedTasks`
- **Public Methods**:
  - `void addTask(String title)` — Adds a new task, persists to DB, notifies listeners
  - `void toggleCompleteStatus(int index)` — Toggles completion for task at index and updates DB
  - `void delTask(String id)` — Deletes task by id from memory and DB
  - `Future<void> fetchAndSetTasks()` — Loads all tasks from DB into `_items`
  - `Future<void> fetchUncompletedTasks(int d)` — Loads tasks filtered by completion flag (`0` uncompleted, `1` completed) into `_items`
- **Usage Examples**:
```dart
// Add a new task
Provider.of<Tasksprovider>(context, listen: false).addTask('Read a book');

// Toggle status of task at index
Provider.of<Tasksprovider>(context, listen: false).toggleCompleteStatus(0);

// Delete a task by id
Provider.of<Tasksprovider>(context, listen: false).delTask(taskId);

// Load tasks
await Provider.of<Tasksprovider>(context, listen: false).fetchAndSetTasks();
await Provider.of<Tasksprovider>(context, listen: false).fetchUncompletedTasks(0); // uncompleted
await Provider.of<Tasksprovider>(context, listen: false).fetchUncompletedTasks(1); // completed
```

---

## Database Helper

### DBHelper
- **Location**: `lib/helper/db_helper.dart`
- **Description**: Utility class providing CRUD operations for the `usertasks` SQLite table using `sqflite`.
- **Database**:
  - File: `tasks1.db`
  - Schema: `CREATE TABLE usertasks(id TEXT PRIMARY KEY, title TEXT, completed INTEGER)`
- **Public API**:
  - `static Future<Database> get database` — Lazily initializes/singletons the database handle
  - `static Future<sql.Database> dataBase()` — Opens or creates the database
  - `static Future<void> insert(String table, Map<String, Object> data)` — Inserts a row (conflict: replace)
  - `static Future<void> updateTask(Task task)` — Updates title and completed for a task by id
  - `static Future<void> deleteData(String table, String id)` — Deletes a row by id
  - `static Future<List<Map<String, dynamic>>> getData(String table)` — Reads all rows
  - `static Future<List<Map<String, dynamic>>> getUncompletedTasks(String table, int d)` — Reads rows filtered by completion flag
  - `static Stream<List<Task>> getUncompletedTasksStream(String table, int d)` — Streams filtered tasks by completion flag
- **Usage Examples**:
```dart
// Insert
await DBHelper.insert('usertasks', {
  'id': 't2',
  'title': 'Walk the dog',
  'completed': 0,
});

// Update
await DBHelper.updateTask(Task(id: 't2', title: 'Walk the dog', completed: true));

// Query all
final rows = await DBHelper.getData('usertasks');

// Query filtered
final uncompleted = await DBHelper.getUncompletedTasks('usertasks', 0);

// Stream filtered tasks (requires a previously initialized DBHelper.database)
final stream = DBHelper.getUncompletedTasksStream('usertasks', 0);
stream.listen((tasks) => print(tasks.length));
```

> Note: Some DB methods in this app open and close connections per call; consider pooling or ensuring consistent lifecycle in production apps.

---

## Screens

### TasksListScreen
- **Location**: `lib/screens/tasks_list_screen.dart`
- **Type**: `StatefulWidget`
- **Route**: `/` (home)
- **Purpose**: Displays uncompleted tasks and allows marking them as done via swipe-to-complete or deleting them.
- **Key Behaviors**:
  - Loads uncompleted tasks: `fetchUncompletedTasks(0)` via `FutureBuilder`
  - Dismiss to complete with confirmation; calls `toggleCompleteStatus(i)`
  - Delete with confirmation; calls `delTask(id)`
  - FAB navigates to `AddTaskScreen`
- **Example Usage**: Used as the home screen by `TodoApp`.

### CompletedTasksListScreen
- **Location**: `lib/screens/completed_tasks.dart`
- **Type**: `StatefulWidget`
- **Route**: `/completed-tasks`
- **Purpose**: Displays completed tasks and allows marking them as undone or deleting.
- **Key Behaviors**:
  - Loads completed tasks: `fetchUncompletedTasks(1)`
  - Dismiss to mark undone; calls `toggleCompleteStatus(i)`
  - Delete with confirmation
  - FAB navigates to `AddTaskScreen`

### AllTasksListScreen
- **Location**: `lib/screens/all_tasks.dart`
- **Type**: `StatelessWidget`
- **Route**: `/all-tasks`
- **Purpose**: Displays all tasks with visual indicator for completion status; supports editing placeholder and deletion.
- **Key Behaviors**:
  - Loads all tasks via `fetchAndSetTasks()`
  - Shows green check for completed; red cancel for uncompleted

### AddTaskScreen
- **Location**: `lib/screens/add_task_screen.dart`
- **Type**: `StatefulWidget`
- **Route**: `/add-task`
- **Purpose**: Form for adding a new task.
- **Public API**:
  - `static const routeName = '/add-task'`
- **Key Behaviors**:
  - Validates non-empty title and calls `Tasksprovider.addTask`

---

## Widgets

### AppDrawer
- **Location**: `lib/widgets/app_drawer.dart`
- **Type**: `StatelessWidget`
- **Purpose**: Navigation drawer for switching between Home, Completed Tasks, and All Tasks.
- **Navigation**:
  - Home: `'/'`
  - Completed Tasks: `CompletedTasksListScreen.routeName`
  - All Tasks: `AllTasksListScreen.routeName`
- **Usage**:
```dart
Scaffold(
  drawer: const AppDrawer(),
  // ...
)
```

---

## Notes and Conventions
- This app uses `provider` for state management and `sqflite` for persistence.
- The completion flag uses `0` for uncompleted and `1` for completed.
- All public APIs are exposed via providers, widgets, and helper classes in the `lib/` directory.

