# Introduction

This is meant to be a guide on how to participate to this project in terms of setting up the required development environment as well as the git-workflow and coding guidelines.

# Required Tools

## IDE

### Frontend development:
- Visual Studio 2019 or 2022 Community. Download link: https://visualstudio.microsoft.com/de/downloads/
When installing Visual Studio, the following "workload" packages need to be installed:
- ASP.NET and Web development
- Dektop development with C++ (installs C++ compiler for AutoCVE) only required to debug AutoCVE locally
- Change tabs to Individual components and install package .NET 5.0 Runtime

Within the ASP.NET and web development package the localDB will be installed that the frontend requires.
In case the SQL Database does not install correctly using Windows 11 in combination with specific SSD types, manually install Microsoft SQL Server 2019 Express on another Hard drive. Download link: https://www.microsoft.com/de-de/download/details.aspx?id=101064

## Misc
We recommend the desktop versions, but the CLI only version may also be used:

- Docker Desktop. Download link: https://www.docker.com/products/docker-desktop/
- Github Desktop. Download link: https://desktop.github.com/
- Python, recommended version 3.9: Download link: https://www.python.org/downloads/
If you need to use the manually installed database, the connection string located here: frontend/src/Server/BlazorBoilerplate.Server/appsettings.json
must be changed from:
- (localdb)\\MSSQLLocalDB -> localhost\SQLEXPRESS
In such cases be aware not to submit the appsettings.json when making commits.

### Backend development
- Visual Studio Code. Download link: https://code.visualstudio.com/Download
- Recommended extensions: Python, Pylance, Docker


# Git Workflow
## Clone
- git clone git@github.com:hochschule-darmstadt/MetaAutoML.git

# How To Integrate
- working with issues
    - should be created in MetaAutoML-Repo
- Master Branches should be ALWAYS runable
--> for this goal we work in feature branches until Issue/Feature is finished:
## Feature Branch
- A feature-branch is related to one issue
- the target branch for this feature-branch is the master, therefore it is recommended to branch out from it
- In this feature-branch we will do all of our changes
- Before we can make the changes visible on the master we need to make sure that all of our code is still runable:
##  Testing
- test framework still under development --> custom test
- After a successful check we can create a Pull-Request:
## Pull-Request (PR)
- Goal of a PR is to review the codechanges, document them (PR should be also linked with issue) and have an integration test 
- Please only create a PR when the feature is resolved in your opinion and you have made a short test if everything works as expected
- If one person has done the review for the feature-branch the PR can be merged --> means the code changes will visible on the target branch (master)

# Coding Guidelines
In this project we want to follow the [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)


# Setup Visual Studio Code with Pylance
Per default Visual Studio and Pylance will not be able to find local dependencies from the project. To fix this a bit of help is needed in setting the PYTHONPATH variable. It is recommended to use a virtual environment for all components of the project each, e.g. a single adapter. To set the PYTHONPATH for the environment, it is recommended to add the necessary setup to the activation script of the virtual environment.
With linux environment this can be done like this:
```
$ printf "\nexport PYTHONPATH=\"`readlink -f ../GRPC/Adapter/`:`readlink -f ../Utils/Utils`:`readlink -f ../Utils/AutoMLs`\"" >> .venv/bin/activate
```
(In this example the virtual environment is located in a ".venv" folder)

Sadly this is not enough so that Pylance can resolve the import of local dependencies. For this to work it is necessary to add a ".env" file containing this PYTHONPATH variable. This can be done with this command:
```
$ printf "PYTHONPATH=\"`readlink -f ../GRPC/Adapter/`:`readlink -f ../Utils/Utils`:`readlink -f ../Utils/AutoMLs`\"" > .env
```