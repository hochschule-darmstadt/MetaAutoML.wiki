# Introduction

This is a guide on how to set up the debug environment for this project as well as how to debug multiple components at the same time.
You should have installed all required tools before beginning this guide, the installation guide can be found here [Installation guide](https://github.com/hochschule-darmstadt/MetaAutoML/wiki/Developer-Guide#required-tools).

# Frontend

No further steps are required, you can start debugging the frontend Project. 
Open Visual Studio and select the [BlazorBoilerplate.sln](https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/frontend/src/BlazorBoilerplate.sln) file as project.
Select the BlazorBoilerplate.Server project in the top bar next to the debug buttons:

![image](https://user-images.githubusercontent.com/79153884/174568992-79c8228e-5af8-400f-8d09-8998a93231e9.png)

Info: if this is the first time starting the application, it might take a while before the web page is displayed. Blazor is setting up the database.

After a while a browser with the page will open automatically:

![image](https://user-images.githubusercontent.com/79153884/174569308-c1aee8a0-ed2a-4441-ba2f-dfed3b918ce5.png)

You can login using the default user:
Name: **user**
Password: **user123**

Info: when reaching the main page after login in, you might be greeted by a massive error message. This message lets you know that the controller can not be reached. You need to start the controller project and reload the page.

## Backend

### Controller

