# Input Management

The InputManager class is responsible for handling communication from and back to the frontend of the application, functioning as the layer in between the frontend logic and the business logic. The InputManager implements a IInputHandling interface which is what the frontend uses to access and call its relevant functions.

The InputManager is composed of the various [handlers](Library-project-‐-Handler), calendar manager, and [data handler](Library-project-‐-Data), which it calls to handle and carry out the functionality that the user calls through the frontend.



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
public List<CalendarDay> GetToDosInGivenMonth()
```

Gets and returns the todos that have a deadline or repeats on the currently set month

**Returns**

- List<[CalendarDay](Library-project-‐-Calendar#calendarday)>

A list of CalendarDay objects, each containing a day of the month and then a list of the todos that have either a deadline or repeats on that day


***

### GetToDosOnDate Method

```C#
public List<ToDo> GetToDosOnDate(DateTime date)
```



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



***

### DeleteToDo Method

```C#
void DeleteToDo(ToDo todo)
```



***

### GetAllTags Method

```C#
List<string> GetAllTags()
```


***

### InitializeSelectedMonth Method

```C#
public void InitializeSelectedMonth()
```

***

### GetSelectedMonthString Method

```C#
public string GetSelectedMonthString()
```

***

### NextMonth Method

```C#
public void NextMonth()
```

***

### PreviousMonth Method

```C#
public void PreviousMonth()
```

***

### NextYear Method

```C#
public void NextYear()
```

***

### PreviousYear Method

```C#
public void PreviousYear()
```

***

### ChangeToMonth Method

```C#
public void ChangeToMonth(int m)
```


***

### SetNewSavePath Method

```C#
void SetNewSavePath(string path)
```



***


# InputManager

```C#
public class InputManager : IInputHandling
```

## Summary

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



***

### SetSelectedMonth Method

```C#
public void SetSelectedMonth(DateTime dt)
```








