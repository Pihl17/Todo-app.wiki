# Models

The model classes represent the application's data structures.

They are located in the `Models` folder in `ToDo App.Library` and use the namespace:

```csharp
ToDo_App.Library.Models
```

The models store the data used throughout the application and contain a small number of validation rules. They do not handle saving, sorting, filtering, calendar functionality or user interface behavior.

## Overview

| Type | Description |
|--------|-------------|
| `ToDo` | One ToDo note |
| `ChecklistItem` | One checklist item belonging to a ToDo |
| `ToDoStatus` | The current status of a ToDo |
| `RepeatInterval` | Defines how often a ToDo repeats |

                <<enumeration>>
                 ToDoStatus
               ----------------
                 NotDone
                 InProgress
                 Done

                       ^
                       |
                 Status|
                       |
+-----------------------------------+
|               ToDo                |
+-----------------------------------+
| Id : Guid                         |
| Title : string                    |
| Description : string              |
| CreationDate : DateTime?          |
| CompletionDate : DateTime?        |
| Deadline : DateTime?              |
| Priority : int                    |
| Repeat : RepeatInterval           |
| Taglist : List<string>            |
| Checklist : List<ChecklistItem>   |
+-----------------------------------+
| ToDo()                            |
| MarkProgress()                    |
| AddTag()                          |
+-----------------------------------+
         ♦
         |
         | 0..*
         |
+-------------------+
|   ChecklistItem   |
+-------------------+
| Description       |
| IsDone            |
+-------------------+

                       |
                 Repeat|
                       v

             <<enumeration>>
             RepeatInterval
             ----------------
             None
             Daily
             Weekly
             Weekdays
             Monthly
             Yearly
---


# ToDo

A `ToDo` represents a single task.

A repeating ToDo is still represented by a single ToDo object. The application does not create copies when a task repeats.


## Properties

| Property | Type | Description |
|-----------|-------|-------------|
| `Id` | `Guid` | Unique identifier |
| `Title` | `string` | Title of the ToDo |
| `Description` | `string` | Additional information |
| `CreationDate` | `DateTime?` | Creation timestamp |
| `CompletionDate` | `DateTime?` | Completion timestamp |
| `Deadline` | `DateTime?` | Optional deadline |
| `Status` | `ToDoStatus` | Current status |
| `Priority` | `int` | Priority between 0 and 10 |
| `Repeat` | `RepeatInterval` | Repeat pattern |
| `Taglist` | `List<string>` | Tags assigned to the ToDo |
| `Checklist` | `List<ChecklistItem>` | Checklist items |


## Rules

### Unique identifier

Each ToDo automatically receives a unique `Guid` when it is created.

### Priority limits

Priority values are limited to the range `0–10`.

Examples:

```csharp
Priority = -3  // becomes 0
Priority = 15  // becomes 10
```

No exception is thrown.

### Automatic creation date

The constructor automatically sets the creation date.

### Status changes

The `Status` property has a private setter and can only be modified through:

```csharp
MarkProgress(ToDoStatus status)
```

### Completion date

When status changes to:

```csharp
ToDoStatus.Done
```

the completion date is automatically set.

### Collections

`Checklist` and `Taglist` are always initialized and are never `null`.

---

> [!IMPORTANT]
> In the application, ToDos should normally be created and modified through `InputManager`, which ensures that changes are validated and saved correctly.

---


## Methods

| Method | Description |
|----------|-------------|
| `ToDo()` | Creates a new ToDo with default values |
| `MarkProgress(ToDoStatus status)` | Updates the status and completion date |
| `AddTag(string tag)` | Adds a tag if it does not already exist |


## ChecklistItem

Represents a single checklist item.

### Properties

| Property | Type | Description |
|-----------|--------|-------------|
| `Description` | `string` | Description of the task |
| `IsDone` | `bool` | Indicates whether the item is completed |

---

## ToDoStatus

Represents the progress of a ToDo.

### Values

| Value | Meaning |
|---------|---------|
| `NotDone` | The task has not been started |
| `InProgress` | The task is currently being worked on |
| `Done` | The task has been completed |

---

## RepeatInterval

Defines how often a ToDo repeats.

### Values

| Value | Meaning |
|---------|---------|
| `None` | Does not repeat |
| `Daily` | Every day |
| `Weekly` | Every seven days |
| `Weekdays` | Monday to Friday |
| `Monthly` | Once per month |
| `Yearly` | Once per year |

---

# Design Principles

The model classes are intentionally simple.

They:

- Store application data
- Contain basic validation rules
- Do not handle data persistence
- Do not perform sorting or filtering
- Do not interact with the user interface
- Do not contain calendar logic

Business logic is implemented in the Handler, Calendar, Data and Input layers.

---

## Testing

The model classes are tested in the `ToDo App.Test` project.

- `ToDoTests`
- `ToDoChecklistTests`

The tests verify:

- Default values
- Status handling
- Checklist functionality
- Priority limits
- Tag handling
- Core model behavior

---

# Related Documentation

- Input
- Handler
- Calendar
- Data
- Test Project