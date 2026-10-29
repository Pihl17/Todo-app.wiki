# Calendar

The calendar functionality is implemented in the `Calendar` folder in `ToDo App.Library`.

Namespace:

```csharp
ToDo_App.Library.Calendar
```

The purpose of the calendar system is to calculate deadlines, repeating occurrences and monthly calendar views.

The calendar logic is separated from the user interface and can therefore be reused by both the Windows Forms application and the web application.

---

# Overview

| Class | Responsibility |
|---------|---------------|
| `CalendarManager` | Handles deadlines, recurring dates and monthly calendar views |
| `CalendarDay` | Represents a single day in the calendar and its associated ToDos |

---

# UML Diagram

**_Diagram Missing HERE_**

---

# CalendarManager

The `CalendarManager` class handles all calendar-related logic.

## Responsibilities

- Calculate deadline dates
- Calculate recurring task dates
- Find ToDos on a specific date
- Generate calendar views for a given month
- Navigate between months

The class does not display anything itself. It only returns data that can be shown in a user interface.

---

# Deadline Dates

The method:

```csharp
GetDeadlineDates()
```

returns all dates that contain deadlines.

Example:

```text
Task A → 10 Oct 2026
Task B → 15 Oct 2026
```

Result:

```text
10 Oct 2026
15 Oct 2026
```

The dates are sorted and duplicates are removed.

---


# Repeating Tasks

The method:

```csharp
GetRepeatDates()
```

returns dates where repeating tasks occur again.

Supported repeat intervals:

- Daily
- Weekly
- Weekdays
- Monthly
- Yearly

Example:

```text
Deadline: 1 October
Repeat: Weekly
```

Occurrences:

```text
1 Oct
8 Oct
15 Oct
22 Oct
29 Oct
```

---

# GetToDosOnDate

The method:

```csharp
GetToDosOnDate()
```

returns all ToDos that occur on a given date.

This includes:

- Normal deadlines
- Recurring deadlines

Example:

```text
Date: 15 October 2026

Result:
- Buy milk
- Weekly report
- Team meeting
```

---

# Monthly Calendar View

The method:

```csharp
GetToDosInGivenMonth()
```

creates the data used by the calendar user interface.

The result contains one `CalendarDay` object for each day in the selected month.

Each day contains:

- The date
- A list of ToDos that occur on that date

Example:

```text
CalendarDay
├── Date = 2026-10-15
└── ToDosOfTheDay
     ├── Buy milk
     └── Weekly report
```

---

# Navigation

The selected month is stored in:

```csharp
selectedMonth
```

The displayed month text is stored in:

```csharp
selectedMonthString
```

Methods:

```csharp
NextMonth()
PreviousMonth()
InitializeSelectedMonth()
```

These methods are used by both user interfaces to navigate through the calendar.

---

# CalendarDay

`CalendarDay` represents a single day in the calendar.

## Properties

| Property | Type | Description |
|-----------|------|-------------|
| `Date` | `DateTime` | The represented date |
| `ToDosOfTheDay` | `List<ToDo>` | All ToDos occurring on the date |

---

# Testing

The calendar functionality is tested in the `ToDo App.Test` project.

## Relevant Test Classes

- `CalendarManagerTests`

The tests verify:

- Deadlines
- Repeating tasks
- Daily repeats
- Weekly repeats
- Weekday repeats
- Monthly repeats
- Yearly repeats
- Month navigation
- Calendar generation
- Month and year boundaries

Special attention is given to edge cases such as February, varying month lengths and recurring deadlines.

---

