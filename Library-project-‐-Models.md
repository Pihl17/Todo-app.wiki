# Models

The models are the data of the application. They are located in the `Models` folder in `ToDo App.Library` and use the namespace `ToDo_App.Library.Models`.

The models only contain data and a few simple rules. They do not handle saving, sorting, filtering or user interface functionality.

## Overview

| Type | Description |
|--------|-------------|
| `ToDo` | One ToDo note |
| `ChecklistItem` | One checklist item belonging to a ToDo |
| `ToDoStatus` | The current status of a ToDo |
| `RepeatInterval` | Defines how often a ToDo repeats |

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

- A unique `Guid` is generated when the ToDo is created.
- Priority values are automatically limited to the range 0-10.
- The creation date is set automatically.
- Status can only be changed through `MarkProgress()`.
- Completion date is set automatically when status becomes `Done`.
- Checklist and tag collections are initialized as empty lists and are never `null`.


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