# Library Project

The `ToDo App.Library` project contains all core functionality and business logic used by both the Windows Forms application and the web application.

The library is independent of the user interface and acts as the central component of the system.

Its responsibilities include:

- Creating and managing ToDos
- Handling status changes
- Managing recurring tasks
- Sorting ToDos
- Filtering tags
- Managing calendar functionality
- Saving and loading data
- Providing a common API for the user interfaces

Both frontends communicate with the library through `InputManager` and the `IInputHandling` interface.

---

# Architecture

_**Diagram here?**_

The user interfaces never communicate directly with handlers or data classes.

All requests pass through `InputManager`, which coordinates the business logic.

---

# Project Structure

| Folder | Purpose |
|----------|----------|
| `Models` | Data structures used throughout the application |
| `Handler` | Business logic and application rules |
| `Input` | Interface between the UI and the library |
| `Calendar` | Calendar and recurring task functionality |
| `Data` | Saving and loading data |

---

# Components

## Models

Contains the application's core data structures.

Examples:

- `ToDo`
- `ChecklistItem`
- `ToDoStatus`
- `RepeatInterval`

See: **Library Project - Models**

---

## Handler

Contains the business logic.

Examples:

- `ToDoHandler`
- `StatusHandler`
- `ToDoListSort`
- `TagFilter`

See: **Library Project - Handler**

---

## Input

Provides a common entry point to the library.

Examples:

- `InputManager`
- `IInputHandling`

The user interfaces interact with the library through these classes.

See: **Library Project - Input**

---

## Calendar

Handles calendar functionality and recurring task calculations.

Examples:

- `CalendarManager`
- `CalendarDay`

See: **Library Project - Calendar**

---

## Data

Handles persistence and storage.

Examples:

- `DataHandler`

Responsible for loading and saving application data.

See: **Library Project - Data**

---

# Design Principles

The library follows several important design principles:

## Separation of Concerns

Business logic is separated from the user interface.

This allows multiple frontends to reuse the same functionality.

## Single Responsibility

Each class focuses on a specific task.

Examples:

- `ToDoHandler` modifies ToDos
- `StatusHandler` manages status changes
- `DataHandler` handles persistence