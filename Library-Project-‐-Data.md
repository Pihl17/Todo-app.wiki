# Data Management

Data management is structured with an outward facing IDataHandler interface, which the InputManager calls to either get information or save changes to a todo. The general structure is visualised below:

<img width=auto height="473" alt="DataHandlingInterface class" src="https://github.com/user-attachments/assets/5725a398-a2d5-41e9-a78f-90fffee45f46" />

# Overview

| Type | Description |
| ---- | ----------- |
| [IDataHandler](#idatahandler) | Interface for handling saving and loading of todos |
| [DataQueryResult](#dataqueryresult) | Result class for reporting result of a data query operation |
| [JSONDataHandler](#jsondatahandler) | Class for handling saving and loading of todos using JSON files |






# IDataHandler

```C#
public interface IDataHandler
```

## Summary 

Interface for data handler classes, which are used to load and save todos for storage.

## Methods

### AddTodo Method

```C#
DataQueryResult AddTodo(ToDo todo)
```

Adds the todo to the list and saves it into the data-set.

**Parameters**

- [ToDo](Library-project-‐-Models#todo) todo

The todo to be be saved to the data-set.

**Returns**

- [DataQueryResult](#dataqueryresult)

DataQueryResult object that reports whether the operation was successful or not.
Contains an exception if anything went wrong.


***

### RemoveToDo Method

```C#
DataQueryResult RemoveTodo(Guid todoId)
```

Deletes the todo with the given Id from the data-set.

**Parameters**

- Guid todoId

A guid value matching the id of the todo that should be deleted.

**Returns**

- [DataQueryResult](#dataqueryresult)

DataQueryResult object that reports whether the operation was successful or not.
Contains an exception if anything went wrong.


***

### UpdateToDo Method

```C#
DataQueryResult UpdateTodo(ToDo updatedTodo)
```

Updates all of a todo's values to match that of the given updatedTodo. 
The todo that gets updated is the one that has a matching Id to the updatedTodo argument.

**Parameters**

- [ToDo](Library-project-‐-Models#todo) updatedTodo

The new, updated todo that the data-set should be updated with. It's id is used to determine and find which todo to update in the data.

**Returns**

- [DataQueryResult](#dataqueryresult)

DataQueryResult object that reports whether the operation was successful or not.
Contains an exception if anything went wrong.


***

### LoadToDo Method

```C#
DataQueryResult LoadTodo(Guid todoId, out ToDo todo)
```

Finds and returns a todo with a given id, if one exists. Otherwise, returns null.

**Parameters**

- Guid todoId

the Id of the todo to find.

- out [ToDo](Library-project-‐-Models#todo) todo

Output variable for the ToDo that the data handler found in the data-set.
If no todo was found, this value will be returned as null.

**Returns**

- [DataQueryResult](#dataqueryresult)

DataQueryResult object that reports whether the operation was successful or not.
Contains an exception if anything went wrong.


***

### LoadToDoList Method

```C#
DataQueryResult LoadTodoList(out List<ToDo> todoList)
```

Loads and returns the complete list of todos saved in the data-set.

**Parameter**

- out List<[ToDo](Library-project-‐-Models#todo)> todoList

Output variable for the list of todos that the data handler loads.

**Returns**

- [DataQueryResult](#dataqueryresult)

DataQueryResult object that reports whether the operation was successful or not.
Contains an exception if anything went wrong.


***

# DataQueryResult

```C#
public class DataQueryResult
```

## Summary

Data class used to report on the success or failure of a data handler operation.

## Constructors

| Name | Description |
| ---- | ----------- |
| `DataQueryResult(bool isSuccess, Exception? exception = null)` | Creates a DataQueryResult object reporting the success of the operation, with the option for reporting an exception |

## Properties

| Name | Type | Description |
| :----: | :----: | ----------- |
| IsSuccess | bool | Indicates whether the data query operation ended in a success or not |
| Exception | Exception? | Variable containing any exception if one was thrown during the data query attempt, otherwise, it will be null |





# JSONDataHandler

```C#
public class JSONDataHandler : IDataHandler
```

## Summary

Data handler class that handles the saving and loading of todos using JSON files. Implements the [IDataHandler interface](#idatahandler).

The JSONDataHandler generates and uses two seperate JSON files: an UserPreference.json and a todos.json.
todos.json is the file that contains the list of todos, persisting them between application close and open.
While UserPreference.json keeps track of the path to the todos.json file, so that the handler can find and load it again.

Upon loading the list of todos from the json file, the JSONDataHandler keeps it as a local `ToDos` property, so that it doesn't have to constantly load the list from the json file everytime its asked to find, update, or remove a single todo.

The JSONDataHandler saves additions, updates, and deletions of todos by completely overwriting the todos.json file with the new and current list of todos.

## Constructors

| Name | Description |
| ---- | ----------- |
| `JSONDataHandler()` | Default constructor |

## Properties

| Name | Type | Description |
| :----: | :----: | ----------- |
| ToDos | List<[ToDo](Library-project-‐-Models#todo)> | internally kept list of todo, created when the list is first loaded and updated as todos are updated on it. |
| Path | string | Path to the JSON file containing the saved todo list. |
| UserPreferences | string | Path to the JSON file for user preferences. |

## Methods

### SelectSavePath Method

```C#
public void SelectSavePath(string newpath)
```

Changes the Path variable to the newpath location, and moves the todo list JSON file to the new location.

**Parameters**

- string newpath

The new path that the saved todo list file should be moved to.


***

### GetPath Method

```C#
public void GetPath()
```

Gets the JSONDataHandler object to read the path to the todo list JSON file from the user preference file.
If the user preference file doesn't exist, then a new one is generated with the current or default path.


***

### UpdateList Method

```C#
public void UpdateList(List<ToDo> list)
```

Overwrites the current todo list file with the given list of todos, thereby saving the current state of the todo list.

**Parameters**

-  List<[ToDo](Library-project-‐-Models#todo)> list

The list of todos to overwrite the save file with.


