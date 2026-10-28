# Handler

The handler classes contain the application's business logic.

They are located in the `Handler` folder in `ToDo App.Library` and use the namespace:

```csharp
ToDo_App.Library.Handler
```

The handlers operate on the model classes and implement the rules used by both the Windows Forms application and the web application.

---

# Overview

| Class | Responsibility |
|---------|---------------|
| `ToDoHandler` | Creates and updates ToDos |
| `StatusHandler` | Handles status changes and recurring ToDos |
| `ToDoListSort` | Sorts ToDos |
| `TagFilter` | Retrieves and filters tags |

---

# UML Diagram

**Diagram here?**

The user interfaces communicate with the handlers through `InputManager`.

---

# ToDoHandler

The `ToDoHandler` class is responsible for creating and modifying ToDos.

## Responsibilities

## Responsibilities

- Create new ToDos
- Update titles
- Update descriptions
- Update priorities
- Update deadlines
- Update repeat intervals
- Update checklists
- Remove deadlines

The class acts as the primary modification layer for ToDo objects.
---

The class acts as the primary modification layer for ToDo objects.

---

# StatusHandler

The `StatusHandler` class handles status changes and recurring ToDos.

## Responsibilities

- Mark ToDos as completed
- Mark ToDos as in progress
- Mark ToDos as not done
- Handle recurring ToDos
- Move deadlines for recurring ToDos

## Repeat Logic

A repeating ToDo remains a single ToDo object.

When a recurring ToDo is marked as completed:

1. The deadline is moved to the next occurrence.
2. The status is reset.
3. The same ToDo continues to be used.

No duplicate ToDos are created.

---

# ToDoListSort

The `ToDoListSort` class is responsible for sorting ToDos before they are displayed.

## Responsibilities

- Sort ToDos by deadline
- Sort ToDos by priority
- Return a consistently ordered list

## Sorting Rules

The application sorts ToDos using:

1. Deadline
2. Priority

Tasks with earlier deadlines appear first.

When two tasks have the same deadline, priority is used as the secondary sorting criterion.

---

# TagFilter

The `TagFilter` class manages tags across all ToDos.

## Responsibilities

- Collect all available tags
- Remove duplicate tags
- Return a sorted list of tags
- Support tag-based filtering

The class works on existing tags stored in ToDo objects and does not store any data itself.

---

# Relationships

```text
InputManager
      |
      +-- ToDoHandler
      +-- StatusHandler
      +-- ToDoListSort
      +-- TagFilter
```

All handlers are used through `InputManager`.

User interfaces do not communicate directly with the handler classes.

---

# Design Principles

The handler classes:

- Contain business rules
- Operate on model objects
- Do not contain user interface code
- Do not depend on Windows Forms
- Do not depend on the web application
- Can be tested independently

This separation keeps the business logic in one place and allows multiple user interfaces to reuse the same functionality.

The handlers are coordinated through `InputManager`, which acts as a façade between the user interface and the underlying business logic.

---

# Testing

The handler classes are tested in the `ToDo App.Test` project.

## Relevant Test Classes

- `ToDoHandlerTests`
- `StatusHandlerTests`
- `TagFilterTests`
- `ToDoListSortTests`

## Tested Functionality

The tests verify:

- ToDo creation
- ToDo updates
- Deadline handling
- Status transitions
- Repeat handling
- Sorting behavior
- Tag retrieval
- Tag filtering

Edge cases, such as missing deadlines and recurring tasks, are included in the test suite.g

---

# Related Documentation

- Home
- Models
- Input
- Calendar
- Data
- Test Project

See the coorespomding Wiki pages for additional details about the system architecture and implementation.