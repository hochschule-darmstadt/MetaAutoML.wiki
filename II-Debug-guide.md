# Introduction

This is a guide on how to set up the debug environment for this project as well as how to debug multiple components at the same time.
You should have installed all required tools before beginning this guide, the installation guide can be found here [Installation guide](https://github.com/hochschule-darmstadt/MetaAutoML/wiki/Developer-Guide#required-tools).

# Frontend

No further steps are required, you can start debugging the frontend Project. 
Open Visual Studio and select the [BlazorBoilerplate.sln](https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/frontend/src/BlazorBoilerplate.sln) file as "open as project" source.
Select the BlazorBoilerplate.Server project in the top bar next to the debug buttons:

![image](https://user-images.githubusercontent.com/79153884/174568992-79c8228e-5af8-400f-8d09-8998a93231e9.png)

Info: if this is the first time starting the application, it might take a while before the web page is displayed. Blazor is setting up the database.

After a while a browser with the page will open automatically:

![image](https://user-images.githubusercontent.com/79153884/174569308-c1aee8a0-ed2a-4441-ba2f-dfed3b918ce5.png)

You can login using the default user:

Name: **user**

Password: **user123**

Info: when reaching the main page after login in, you might be greeted by a massive error message. This message lets you know that the controller can not be reached. You need to start the controller project and reload the page.

#### Entity generator

When the Data model from the Frontend has been changed, the BlazorBoilerplate.EntityGenerator needs to be executed once using the debug menu.
![image](https://user-images.githubusercontent.com/79153884/174582469-e7b680b0-7c91-43a8-bab0-ea74b4ddbf26.png)

If this is not performed the project will produce errors during runtime when a changed component is used.

# Backend

Each component within the Backend can be opened up individually using Visual Studio Code and the "open folder" option.

## Controller

Open Visual Studio Code and open the folder "controller". 

### Set up the virtual environment (venv)

Next, open a new Terminal, Menu: Terminal->New Terminal.
This will open a new Terminal at the bottom of VS Code. Check the path of the prompt that you are within the controller folder:
![image](https://user-images.githubusercontent.com/79153884/174572049-a2c5db05-61fc-4be4-a8d4-adc09d18b68f.png)

And execute the command: **python -m venv .venv**
This will create a new virtual environment within the controller folder, which will be used to install dependencies and debug the controller.
Now you should be able to see a new folder: .venv:

![image](https://user-images.githubusercontent.com/79153884/174572427-6e778965-1b26-4f8a-8712-9e0f8c47e4b7.png)

VS Code will display a popup if you want to use the newly created venv for debugging. Simply press yes.
Now we are located within said venv, which we can check looking at the bottom right of VS Code:
![image](https://user-images.githubusercontent.com/79153884/174572811-3b038add-a0b9-4850-a59c-e6d5f267c2e9.png)

In case nothing with Python is displayed, manually select any Python file first within VS Code.
In case, you only see your current Python version without any **venv** annotation like is the screenshot, press that number, and VS Code will prompt you to choose between all available environments:

![image](https://user-images.githubusercontent.com/79153884/174573239-9579e430-8932-4774-bba2-24d80075e70f.png)

Now select the one with the venv path.


Finally, open up a **new** Terminal. The new Terminal will use the newly created venv. If a terminal is located within the venv, it will display the name of the venv as a prefix before the prompt:

![image](https://user-images.githubusercontent.com/79153884/174574767-4019d0be-bc9c-44c6-b4f0-e4cbc93b8a4d.png)

Now all required packages can be installed, by executing the command: **pip install -r .\requirements.txt**

This process might take a while. 
In case you receive an error message with "check the permissions", reopen VS Code with Administrator privilege and re-execute the dependencies installation. (Don´t forget to check that the terminal is using the venv!)

### Debug

Switching to the Debug menu in VS Code, the controller can be debugged:
![image](https://user-images.githubusercontent.com/79153884/174575452-1aaf2a16-2b32-4139-af19-a7f5508690c6.png)

Info: Every backend component has a preconfigured debug profile for VS Code. When opening the debug menu in VS Code, the component name should be recognized automatically.

## Adapter

Open Visual Studio Code and open the AutoML folder for the specific AutoML you want to set up/debug. The specific implementation of each AutoML Adapter can be found within the folder "adapter". 

Example: If you want to set up the AutoCVE Adapter open the folder: "/adapters/AutoCVE"

### Set up the virtual environment

Follow the instruction for setting up a virtual environment above [HERE](https://github.com/hochschule-darmstadt/MetaAutoML/wiki/II-Debug-guide#set-up-the-virtual-environment).
But instead of the controller folder, check that the terminal is within the respective AutoML adapter folder.

### Debug

Before any Adapter can be locally debugged a temporary change needs to be made.
Within the AutoML Folder, open the file **config/config.json**. 
Example location within AutoCVE: https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/adapters/AutoCVE/config/config.json

Here the IP address needs to be set to local host for debug purposes, change the entry **"grpc-server-address"** from **"0.0.0.0"** to **"127.0.0.1"**.

Info do not submit the **127.0.0.1** address, always submit the **0.0.0.0**.
The address **0.0.0.0** is required by docker but won´t work for local debugging.

Switching to the Debug menu in VS Code, the adapter can be debugged:
![image](https://user-images.githubusercontent.com/79153884/174577866-87ae665d-5f12-4fec-89d5-9ef81fb589db.png)

Info: Every backend component has a preconfigured debug profile for VS Code. When opening the debug menu in VS Code, the component name should be recognized automatically.

### AutoCVE Info

When setting up AutoCVE, you must manually install NumPy before installing the requirements.txt, by executing the command **pip install numpy**.

# Multiple debugging

Debugging the entire OMA-ML project can be accomplished by executing the Frontend within Visual Studio, and every Backend component with a separate instance of Visual Studio Code opened in their respective folder.
It is important to note that debugging all AutoML Adapters at the same time might require a lot of resources, therefore only recommended for strong multicore systems.

If that is not possible, it is also viable to only execute one AutoML solution. The frontend will display every AutoML Adapter as failed in such a case, but the running AutoML will not be influenced by that.