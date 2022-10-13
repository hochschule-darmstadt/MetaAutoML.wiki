# Introduction

This is the installation guide to set up the development environment for OMA-ML locally. 
Including setting up the required development environment, the git workflow, and coding guidelines.

# Hardware requirements

The entire setup requires a lot of computation power to run the tools and OMA-ML at the same time in a developer setting. 
It is recommended to have at least a Quad-core (Physical cores) CPU and 16GB of RAM. 
Most components of OMA-ML can run on Windows 10/11, Mac OS, or Linux, but the frontend component is dependent on Visual Studio IDE which is currently only available for Windows or Mac OS.

# Required Tools

## IDE

### Frontend development:
- Visual Studio 2022 Community. Download link: https://visualstudio.microsoft.com/de/downloads/
When installing Visual Studio, the following "workload" packages are required:
- ASP.NET and web development
- Desktop development with C++ (installs C++ compiler for some Adapters) 

Within the **ASP.NET and web development** package, the localDB (MS SQL Database) will be installed. This is required by the frontend component.
In case the MS SQL Database does not install correctly using Windows 11 in combination with specific SSD types, manually install Microsoft SQL Server 2019 Express on another Hard drive. Download link: https://www.microsoft.com/de-de/download/details.aspx?id=101064

If you need to use the manually installed database, the connection string located here: frontend/src/Server/BlazorBoilerplate.Server/appsettings.json
must be changed from:
- (localdb)\\MSSQLLocalDB -> localhost\SQLEXPRESS
In such cases be aware not to submit the appsettings.json when making commits.

## Misc
The desktop versions are recommended, but the CLI-only version may also be used for docker and git:

- Docker Desktop. Download link: https://www.docker.com/products/docker-desktop/
- Github Desktop. Download link: https://desktop.github.com/
- Python, recommended version 3.9: Download link: https://www.python.org/downloads/
- Redis server. Download link: https://github.com/microsoftarchive/redis/releases

### Backend development
- Visual Studio Code. Download link: https://code.visualstudio.com/Download
- Extensions: Python, Pylance, Docker, autoDocstring, vscode-proto3, Stardog RDF Grammars
- MongoDB Community Server edition. Installation link: https://www.mongodb.com/try/download/community?tck=docs_server. Select **Complete** and Install MongoD as a Service and leave everything to default. The installer will also install MongoDBCompass, the client software to inspect MongoDB.

### Set up repository
After having installed the required tools, the MetaAutoML repository can be cloned locally. Open GitHub Desktop and select **Clone a repository from the Internet...**. Within the new dialog select the **URL** tab, and insert the repository URL: **https://github.com/hochschule-darmstadt/MetaAutoML.wiki.git**. It is recommended to select a short local path to avoid any issues with long paths within Python (clone the repository on your desktop for example).

### AutoCVE Info

When setting up AutoCVE, you must manually install NumPy before installing the requirements.txt. Do this by executing the command **pip install numpy**.

### AutoPytorch

You need to download **swig** ([download](https://swig.org/download.html)) and set the **PATH** variable accordingly before installing the dependencies.
(Info: currently auto Pytorch isn't supported by windows)

### AlphaD3M

Important, a Python 3.8.x env is required.

#### Windows debug not setup successfully yet 
On Windows, you must manually install SciPy: [download scipy‑1.4.1‑cp35‑cp35m‑win_amd64.whl](https://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy).
Depending on the venv, you might need to rename the tags. Check compatible tags using: pip debug --verbose. And rename the file appropriately.
Then execute it in the venv of AlphaD3M *pip install scipy-1.4.1-py35-none-win_amd64.whl*.

Using ubuntu, install *sudo apt-get install python3.x-dev* and python 3.8 and setup a venv in vscode and follow the dockfile installation.

# Git Workflow
## Clone
- git clone git@github.com:hochschule-darmstadt/MetaAutoML.git or open with Github Desktop

# How To Integrate
- working with issues
    - should be created in MetaAutoML-Repo
- Master Branches should be ALWAYS runnable
--> for this goal we work in feature branches until Issue/Feature is finished:
## Feature Branch
- A feature branch is related to one issue
- The target branch for this feature branch is the master. Therefore it is recommended to branch out from it
- In this feature branch we will do all of our changes
- Before we can make the changes visible on the master we need to make sure that all of our code is still runnable:
##  Testing
- Test framework still under development --> custom test
- After a successful check we can create a Pull-Request:
## Pull-Request (PR)
- The goals of a PR is to review the code changes, document them (PR should be also linked with the issue), and have an integration test 
- Please only create a PR when the feature is resolved in your opinion and you have made a short test if everything works as expected
- If one person has done the review for the feature branch the PR can be merged. This means the code changes will visible on the target branch (master)

# Coding Guidelines
In this project, we want to follow the [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)