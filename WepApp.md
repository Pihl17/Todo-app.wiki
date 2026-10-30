## App Building
The web app uses the standard build setup for [Razor Pages](https://learn.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-10.0&tabs=visual-studio).<br/>
The only exception is the addition of an IInputHandling as a singleton service through dependency injection<br/>
so it would be available across the entire web application.

## Routing
Routing in Razor Pages is done by matching URLs to file paths, starting from the root Razor Pages folder, which is named Pages by default.<br/>
By default, Razor Pages uses the file name and its location in the Pages folder to determine the pages routing:
| File name and path| matching URL|
|---------|---------------|
| /Pages/Index.cshtml | / or /Index |
| /Pages/Contact.cshtml | /Contact |
| /Pages/Store/Contact.cshtml | /Store/Contact |
| /Pages/Store/Index.cshtml | /Store or /Store/Index|

However, you can also make use of the @Page directive to easily modify the route template of a page.<br/>
We made use of this to:
1. Create pathing.
2. Set id parameter we then used to get Todos from the backend.

## C# HTML split
In our setup for the web app, we made sure to make a clear cut between the cshtml<br/>
pages and their page models, which was done so:
1. That the frontend would only ever read the content of the model and never directly edit it.
2. That all communication to the backend only happened through Razor pages handler methods.

### Handler methods
Handler methods in Razor Pages are methods that are automatically executed as a result of a matching HTTP request.
#### OnGet
Runs on the initial HTTP GET request for the page used for:
* Getting specific Todos.
#### OnPost
Runs when a HTTP POST request is made, used for:
* Posting Todos.
* Updating Todos.
* Deleting Todos.

## Todo handling and presentation
### Creation
On post request send the form data to the backend before redirecting back to the todoes page
### Reading
On get request or Model setup get data from the backend and set it to a Todo or a list of Todos
### Updating
On post request send form data to backend and before redirect back to the todoes page.
### Deletion
The deletion process happens over two steps.
#### Backend deletion
First, we send a post request where we find the Todo and then delete it.
#### Page deletion
If the first step succeeds, we then remove the element from the UI, so we don’t have to reload the page.
## Page setup
<img width="566" height=auto alt="PageSetup" src="https://github.com/user-attachments/assets/9379d7f4-48ab-4219-9f64-ef12fd92f4d7" />
