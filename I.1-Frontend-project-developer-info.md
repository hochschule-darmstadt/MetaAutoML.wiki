# Introduction

This page details the relevant locations of the Blazor frontend project. The official template documentation can be found [here](https://blazor-boilerplate.readthedocs.io/en/latest/index.html).

# Frontend

This section will introduce all files/folders which are relevant to making or changing pages/components.

All frontend pages and components lie within: 
 - *Shared.Modules.BlazorBoilerplate.Theme.Material.Demo*: files displayed to accounts with the user role.
 - *Shared.Modules.BlazorBoilerplate.Theme.Material.Admin*: files displayed to accounts with the admin role.
 - *Shared.Modules.BlazorBoilerplate.Theme.Material*: shared files between everyone.

The listed project follows a similar folder Structure, (note: not every folder is present all of them):
- *Pages*: contains razor components that represent pages
- *Services*: contains service classes
- *Shared/Components*: contains razor components
- *Shared/Layout*: contains razor component that represent layouts
- *wwwroot*: contains addiction files that are provision in the browser

## Razor component difference

In blazor anything that is rendered in the browser is a razor component, but components can have different types depending on keywords in the code:
- *@inherits RootLayout*: Makes a layout component that provides the general structure of the web-apps structure. The MainLayout.razor is what every user is sees as the default layout. Additional there is a LoginLayout.razor, for the structure of the login page, as well as an AdminLayout.razor to display a separate layout for admin users when they switch to the admin interface.
- *@page "/datasets/{id}"*: Makes a page component that provides the structure for a sub-page inside the body of the web app. A page URL is always unique and can be a string or a mix of string and parameters.
- *no keyword*: Makes a normal razor component which can be used within the layout, pages or other simple components.
