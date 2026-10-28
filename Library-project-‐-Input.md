# Input Management

The InputManager class is responsible for handling communication from and back to the frontend of the application, functioning as the layer in between the frontend logic and the business logic. The InputManager implements a IInputHandling interface which is what the frontend uses to access and call its relevant functions.

The InputManager is composed of the various [handlers](Library-project-‐-Handler), calendar manager, and [data handler](Library-project-‐-Data), which it calls to handle and carry out the functionality that the user calls through the frontend.



# IInputHandling

```C#
public interface IInputHandling
```

## Summary

Interface for the implementation of input calls from the frontend.

## Methods



***

# InputManager

```C#
public class InputManager : IInputHandling
```

## Summary

## Constructors

## Properties

| Name | Type | Description |
| :--: | :--: | ----------- |
| toDoHandler | [ToDoHandler](Library-project-‐-Handler#todohandler) | Handler for creating and changing todos |
| dataHandler | [IDataHandler](Library-project-‐-Data#idatahandler) | Handler for saving and loading todos |
| listSorter | [ToDoListSort](Library-project-‐-Handler#todolistsort) | Handler for sorting the todo list |
| calendar | CalendarManager | Manager for handling calendar logic |
| tagFilter | [TagFilter](Library-project-‐-Handler#tagfilter) | Handler for managing tags |


## Methods



