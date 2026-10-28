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

## Summary

## Constructors

## Properties

## Methods



