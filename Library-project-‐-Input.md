# Input Management

The InputManager class is responsible for handling communication from and back to the frontend of the application, functioning as the layer in between the frontend logic and the business logic. The InputManager implements an IInputHandling interface which is what the frontend uses to access and call its relevant functions.

The InputManager is composed of the various [handlers](Library-project-‐-Handler), [calendar manager](Library-project-‐-Calendar#calendarmanager), and [data handler](Library-project-‐-Data), which it calls to handle and carry out the functionality that the user calls through the frontend.



# IInputHandling

```C#
public interface IInputHandling
```

## Summary

Interface for the implementation of input calls from the frontend.\
The implementing class will be responsible for handling the various user inputs that the frontend sends, including calls to create, update, or delete todos as well as getting todos based on different parameters.

## Methods

### GetToDoList Method

```C#
List<ToDo> GetToDoList()
```

Gets and returns the full list of todos.

**Returns**

- List<[ToDo](Library-project-‐-Models#todo)>

List of the user's current todos.


***

### GetToDo Method

```C#
ToDo? GetToDo(Guid toDoId)
```

Gets and returns the todo that has a matching Id, or null if no such todo could be found.

**Parameters**

- Guid toDoId

Id of the todo to search for.

**Returns**

- ToDo?

The todo with the matching Id, or null if no todo could be found.


***

### GetToDosInGivenMonth Method

```C#
List<CalendarDay> GetToDosInGivenMonth()
```

Gets and returns the todos that have a deadline or repeats on the currently set month

**Returns**

- List<[CalendarDay](Library-project-‐-Calendar#calendarday)>

A list of CalendarDay objects, each containing a day of the month and then a list of the todos that have either a deadline or repeats on that day


***

### GetToDosOnDate Method

```C#
List<ToDo> GetToDosOnDate(DateTime date)
```

Gets and returns the todos that are either due or repeats on a given day

**Parameters**

- DateTime date

DateTime struct defining the day to find todos for

**Returns**

- List<[ToDo](Library-project-‐-Models#todo)>

A list of all the todos that have a deadline or repeats on the given day


***

### CreateNewToDo Method

```C#
ToDo CreateNewToDo(string? title = "Insert title", DateTime? choosenDeadLine = null, RepeatInterval repeat = RepeatInterval.None, int? priority = null, string? description = "", List<string>? tags = null, List<ChecklistItem>? checklist = null)
```

Creates a new todo and adds it to the user's list of todos.
Initial values can be set optionally, with default values being set where neccessary.

**Parameters**

- string? title

Title of the new todo.\
Default will be set to "Insert title".

- DateTime? choosenDeadLine

A DateTime struct representing a deadline for the task.\
Leaving it null means no deadline will be set.

- [RepeatInterval](Library-project-‐-Models#repeatinterval) repeat

Defines whether or not the todo should be repeated, and how often.\
Default is set to RepeatInterval.None.

- int? priority

Defines the priority of the todo as an int between the values of 0 to 10.\
When not set, the priority will default to 0.

- string? description

description of the todo.

- List<string>? tags

A list defining the todos tags.\
Defaults to an empty list.

- List<[ChecklistItem](Library-project-‐-Models#checklistitem)>? checklist

A list defining the sub-checklist items that the todo should have.\
Defaults to an empty list.

**Returns**

- [ToDo](Library-project-‐-Models#todo)

The newly created todo


***

### UpdateToDo Method

```C#
ToDo? UpdateToDo(Guid toDoId, string? title = null, string? description = null,
        DateTime? deadline = null, ToDoStatus? status = null, RepeatInterval? repeat = null,
        List<ChecklistItem>? checklist = null, int? priority = null, List<string>? tags = null, bool removeDeadline = false)
```

Finds the todo with the given toDoId and updates its variables with the non-null values given.\
All the variables are optional, so only the relevant values needs to be set and included in the method call.

**Parameters**

- Guid toDoId

The id of the todo that should be updated.\
Only required parameter of this method.

- string? title

The new title to set.

- string? description

The new description to set.

- DateTime? deadline

The new deadline to set.\
Will be ignored if the removeDeadline parameter is set to true.

- [ToDoStatus](Library-project-‐-Models#todostatus)? status

The new status to set.

- [RepeatInterval](Library-project-‐-Models#repeatinterval)? repeat

The new repeat interval to set.

- List<[ChecklistItem](Library-project-‐-Models#checklistitem)>? checklist

The new list of ChecklistItems which overrides the current one.

- int? priority

The new priority to set.

- List<string>? tags

The new list of tags which overrides the current set of tags.

- bool removeDeadline

Denotes whether the deadline should be removed and set to null or not.\
If set to true, the deadline parameter will be ignored.

**Returns**

- [ToDo](Library-project-‐-Models#todo)?

The newly updated todo, or null if the todo no longer exists.


***

### DeleteToDo Method

```C#
void DeleteToDo(ToDo todo)
```

Deletes the todo and removes it from the todo list.

*Parameters*

- [ToDo](Library-project-‐-Models#todo) todo

The todo to delete.


***

### GetAllTags Method

```C#
List<string> GetAllTags()
```

Gets all unique tags that are present in the todos.

**Returns**

- List<string>

A list of the tags that currently exists on the todos.


***

### InitializeSelectedMonth Method

```C#
void InitializeSelectedMonth()
```

Initializes the Calendar's selected month.


***

### GetSelectedMonthString Method

```C#
string GetSelectedMonthString()
```

Gets and returns the calendar's current selectedMonthString

**Returns**

- string

String that represents the currently selected month.


***

### NextMonth Method

```C#
void NextMonth()
```

Updates the calendar's selected month to the next month.


***

### PreviousMonth Method

```C#
void PreviousMonth()
```

Updates the calendar's selected month to the previous month.


***

### NextYear Method

```C#
void NextYear()
```

Updates the calendar's selected month to 12 months ahead, thereby shifting it to the next year.


***

### PreviousYear Method

```C#
void PreviousYear()
```

Updates the calendar's selected month to 12 months earlier, thereby shifting it to the previous year.


***

### ChangeToMonth Method

```C#
void ChangeToMonth(int m)
```

Updates the calendar's selected month to a specific month.

**Parameters**

- int m

The month to change to.


***

### SetNewSavePath Method

```C#
void SetNewSavePath(string path)
```

Sets a new filepath for the system to save the todo list to.\
Only relevant for file-based data management components, like the [JSONDataHandler](Library-project-‐-Data#jsondatahandler).

**Parameters**

- string path

the new folder path for the system to save the todo to.



***


# InputManager

```C#
public class InputManager : IInputHandling
```

## Summary

Input management class responsible for handling all input calls from the frontend, functioning as a middle layer between the frontend logic and the backend business logic.
Implements the [IInputHandling interface](#iinputhandling).

The InputManager is a composite object containing the different handler and manager classes that it uses to perform the necessary operations.

## Constructors

| Name | Description |
| ---- | ----------- |
| `InputManager(ToDoHandler toDoHandler, IDataHandler dataHandler, ToDoListSort toDoListSort, TagFilter tagFilter, CalendarManager calendar)` | Constructs the InputManager with all its composite components and dependencies. |

## Properties

| Name | Type | Description |
| :--: | :--: | ----------- |
| toDoHandler | [ToDoHandler](Library-project-‐-Handler#todohandler) | Handler for creating and changing todos |
| dataHandler | [IDataHandler](Library-project-‐-Data#idatahandler) | Handler for saving and loading todos |
| listSorter | [ToDoListSort](Library-project-‐-Handler#todolistsort) | Handler for sorting the todo list |
| calendar | CalendarManager | Manager for handling calendar logic |
| tagFilter | [TagFilter](Library-project-‐-Handler#tagfilter) | Handler for managing tags |


## Methods

### GetSelectedMonth Method

```C#
public DateTime GetSelectedMonth()
```

Gets and returns the current selected month from the calendar.

**Returns**

- DateTime

A DateTime struct representing the currently selected month in the calendar.


***

### SetSelectedMonth Method

```C#
public void SetSelectedMonth(DateTime dt)
```

Sets the calendar's selected month to the given DateTime value.

**Parameters**

- DateTime dt

A DateTime value representing the month to change to.
