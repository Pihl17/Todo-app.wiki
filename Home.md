
# Building and testing the application

In order to be able to build and test the application, you will need the following dependencies:
- .NET 10

Before you can build or test the project, you will first need to clone it to a local directory using any git interface of your choice.

## Testing the solution

To run the test suite on the application, first open up a command prompt, then run the following command in it:\
`dotnet test "<path to solution folder>"` \
Where `<path to project folder>` is the path to the cloned solution folder. Quotation marks will be unnecessary if there are no spaces in the path.

## Building the executable for the WinForms UI

To build the project and executable file for the WinForms UI, first open up a command prompt, then run the following command in it:\
`dotnet build "<path to solution folder>\ToDo App.WindowsApp" --output "<output folder path>"` \
Where `<path to project folder>` is the path to the cloned solution folder, and is the same path as used to test the project above.
`<output folder path>` is the path to the folder where you want the build to be put into.
Quotation marks will be unnecessary for the output path if there are no spaces in the path.

## Building the executable for the Webside UI

To build the project and executable file for the Webside UI, first open up a command prompt, then run the following command in it:\
`dotnet build "<path to solution folder>\ToDo App.WebApp" --output "<output folder path>"` \
Where `<path to project folder>` is the path to the cloned solution folder, and is the same path as used to test the project above.
`<output folder path>` is the path to the folder where you want the build to be put into.
Quotation marks will be unnecessary for the output path if there are no spaces in the path.

Upon opening the executable, a command prompt will pop up and the application can be accessed by accessing your localhost on port 5000, which can be accessed by opening a browser and enter "localhost:5000" as the url.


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
