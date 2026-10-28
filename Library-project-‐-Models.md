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
