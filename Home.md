# Project Structure 

The solution consists of four projects: 

 

## ToDo App.Library 

Contains the core business logic and data handling. 

Calendar 

- CalendarManager 

Data 

- DataHandler 

- JSONDataHandler 

- DataQueryResult

Handler 

- ToDoHandler 

- StatusHandler 

- ToDoListSort 

- TagFilter 

Input 

- InputManager 

- IInputHandling 

Models 

- ToDo 

- ChecklistItem 

- ToDoSattus 

- RepeatInterval 

 

## Todo App.WindowsApp 

Contains the windows Forms user interface. 

Main components include: 

- MainForm 

- ToDoDisplay 

- ToDoDetailForm 

- CalendarUI 

- DayAllTaskDisplay 

- FormInputReader 

These forms and controls provide the desktop user experience and communicate with the business logic through IInputHandling 

 

## ToDo App.WebApp 

This project contains the web application. 

Main components 

- Pages 

- wwwroot 

- Program.cs 

The web application provides a browser-based interface while reusing the same business logic from ToDoApp.Library and communicate with the business logic through IInputHandling. 

 

## ToDo App.Test 

This project contains automated tests. 

Test Categories 

- Calendar tests 

- InputManager tests 

- ToDo tests 

- Checklist tests 

- Data tests 

- Handler tests 

- Windows Forms tests 

- Web-related tests 

The tests verify both business logic and user interface functionality.
