## App Building
The web app uses the standard build setup for [Razor Pages](https://learn.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-10.0&tabs=visual-studio).<br/>
The only exception is the addition of an IInputHandling as a singleton service through dependency injection<br/>
so it would be available across the entire web application.

## Routing
### Pages for specific todoes

## C# HTML split
### OnGet
### OnPost

## Todo handling and presentation
### Creation
### Reading
### Updating
### Deletion
The deletion process happens over two steps
#### Backend deletion
First, we send a post request where we find the Todo and then delete it.
#### Page deletion
If the first step succeeds, we then remove the element from the UI, so we don’t have to reload the page.
## Page setup
<img width="566" height=auto alt="PageSetup" src="https://github.com/user-attachments/assets/9379d7f4-48ab-4219-9f64-ef12fd92f4d7" />
