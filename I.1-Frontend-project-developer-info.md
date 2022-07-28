# Introduction

This page details the relevant locations of the Blazor frontend project. The official template documentation can be found [here](https://blazor-boilerplate.readthedocs.io/en/latest/index.html).

# Frontend

This section will introduce all files/folders which are relevant to making or changing pages/components.

All frontend pages and components lie within: 
 - *Shared.Modules.BlazorBoilerplate.Theme.Material.Demo*: files displayed to accounts with the user role.
 - *Shared.Modules.BlazorBoilerplate.Theme.Material.Admin*: files displayed to accounts with the admin role.
 - *Shared.Modules.BlazorBoilerplate.Theme.Material*: shared files between everyone.

One Exception is the base index page which can be found here: *Server.BlazorBoilerplate.Server.Pages._index.cshtml* This provides the basic HTML page template.

The listed project follows a similar folder Structure, (note: not every folder is present all of them):
- *Pages*: contains razor components that represent pages
- *Services*: contains service classes
- *Shared/Components*: contains razor components
- *Shared/Layout*: contains razor component that represent layouts
- *wwwroot*: contains addiction files that are provision in the browser

## Razor component difference

In blazor anything that is rendered in the browser is a razor component, but components can be of different types depending on keywords in the code:
- *@inherits RootLayout*: Makes a layout component that provides the general structure of the web-apps structure. The MainLayout.razor is what every user is sees as the default layout. Additional there is a LoginLayout.razor, for the structure of the login page, as well as an AdminLayout.razor to display a separate layout for admin users when they switch to the admin interface.
- *@page "/datasets/{id}"*: Makes a page component that provides the structure for a sub-page inside the body of the web app. A page URL is always unique and can be a string or a mix of string and parameters.
- *no keyword*: Makes a normal razor component which can be used within the layout, pages or other simple components.

## Important component imports

When creating a new page or component some "imports" are of relevance depending on the goal of said page or component:
- Razor component difference, see above if required
- *@inject IStringLocalizer<Global> L*: Used for internationalizing strings, currently only needed for the default features by the template, should always be included.
- *@inject IApiClient apiClient*: Used to interact with the backend API, see backend on how to expand the apiClient with new methods.
- *@inject IViewNotifier viewNotifier*: Used to display notification messages.
- *@attribute [Authorize]*: Used to restrict pages to only logged-in users, always include in page components. (will redirect a user to the login page if not logged in).

# Backend

## Proto messages

The frontend project does not require a compiled version of the .proto files like in python. But all up-to-date .proto files must be present inside the project and will automatically be compiled during execution.
The location of the .proto files is:
- *Shared.BlazorBoilerplate.Constants.Protos*: If a new .proto file is added or a filename is changed the *Shared.BlazorBoilerplate.Constants* project file must be updated accordingly.

## Backend API

The Backend server project provides the API used by the frontend (ApiClient) to POST/GET data. The project can be found here: *Server/BlazorBoilerplate.Server*, the following folders, and file are relevant to providing new or update API functionality:
- *Controllers*: The API entry point
- *Managers*: The implementation of API functionality
- *Startup.cs*

### How to add new API endpoint

In Blazor API endpoints are defined with their name, for example: localhost/api/Something/GetSomething.
- *api*: informs the backend that it must root this request to the API controllers
- *Something*: tells which controller is responsible
- *GetSomething*: tells the controller which method is being called

If we want to add an entirely new controller endpoint following steps must be performed:
- *Add a Manager interface*: we use Manager classes to perform logic to abstract it from the controller. For this, we must create a new manager class responsible for the new controller's action. But before that, we need to define the functionality of said manager class in an interface class.
This is needed so the manager can be injected during runtime.
Within *Shared.BlazorBoilerplate.Infrastructure.Server* lies in the Interface classes. Here a new Interface must be created. Important is the naming scheme: The type name is always used in the naming for all related component, for example from Dataset:
- *IDatasetManager*: Interface class name
- *DatasetManager*: Manager class name
- *DatasetController*: Controller class name

Notice: When creating the interface it is important to set the accessibility to public, default is internal but with internal the interface can not be used by the other projects.
Use the IDatasetManager interface as an example of how to design an interface method.
The return type of every method is *Task<ApiResponse>* within the ApiResponse other objects can be returned.

DTO notice: blazor uses Data Transfer Objects, to avoid sending logic code to the frontend. If Data is received or sent by the Method each DTO must be first created inside: *Shared.BlazorBoilerplate.Shared.Dto*. (don't forget to set the accessibility to public of the DTO !!).
For DTOs use the respective naming scheme, for example, the *GetDataset* method:
- *GetDatasetRequestDto*: for the Dto that gets sent to the controller
- *GetDatasetResponseDto*: for the Dto that is returned from the controller

Next create the new Manager class within *Server/BlazorBoilerplate.Server.Managers*. Important dependencies, the manager will be registered as a service, and therefor will have access to other services to be injected. Following important dependencies exists:
- *ApplicationDbContext _dbContext*: to access the frontends SQL database (currently irrelevant for us mostly)
- *ControllerService.ControllerServiceClient _client*: to access the GRPC interface to the controller.
- *IHttpContextAccessor _httpContextAccessor*: to access the HTTP context of the user request, required to get the OMA-ML user ID
- *ICacheManager _cacheManager*: to access the redis cache to manage Ontology objects.

Those dependencies must be requested in the constructor of the manager to be accessible during a session. See DatasetManager for correct implementation

Next a new Controller must be created inside the *Server/BlazorBoilerplate.Server.Controllers* folder. When using the empty default override the class and method keywords by using the one inside the DatasetController. The Controller requires the injection of our previously created Manager

The final step to providing the new API endpoint is to register the Manager as a service in the *Server/BlazorBoilerplate.Server.Startup.cs* file.
Arround line 150~ you can find a service comment block, below are all new services registered we use.

### How to Update an Endpoint.
Following the same guide on how to add a new endpoint. But instead of creating new files, the current ones are updated and no new service need to be registered as it is already present.

### Update ApiClient

If a new endpoint is added or already existing one is updated, the ApiClient must be updated to allow the frontend to use it.
- *Shared.BlazorBoilerplate.Shared.Interfaces.IApiClient.cs*: the Interface location
- *Shared.BlazorBoilerplate.Shared.Services.ApiClient.cs*: the implementation location
 