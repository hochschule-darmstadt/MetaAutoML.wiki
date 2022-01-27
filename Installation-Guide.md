# Introduction

This is a step by step guide how to set up and run the whole MetaAutoML project on Windows.  
For Linux things should be essentially the same but you only have to install docker, make and docker-compose.  
Note that running all Containers simultaneously in docker-compose takes a lot of RAM (up to 32GB!). You can still do this if you have less RAM because your OS will swap some memory to disk, but that obviously costs performance. If you run this inside a VM with limited RAM and disc space you may run into issues. Another option for developers is to comment out non-needed containers in the docker-compose.yml file to reduce RAM and CPU usage.

# Quick Start Guide

## 1. Install required frameworks
This project depends on Docker desktop and uses make to execute the necessary docker-compose files. While make is not essential for running MetaAutoML it makes things much easier.

### 1.1 Install docker desktop
Get the latest version on their [website.](https://www.docker.com/products/docker-desktop)

### 1.2 (Optional) install make
This step is optional but will make execution easier. Any option to install make on windows goes. This guide will use the Windows Subsystem for Linux 2 (WSL2) which will provide a Linux shell on Windows.

#### 1.2.1 Install WSL2
Follow [this guide](https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10) on how to install WSL2 on Windows (10). And install Ubuntu as a distro (Step 4).

#### 1.2.2 Install make
Open the command line on the freshly installed ubuntu distro and [install make](https://linuxhint.com/install-make-ubuntu/).

## 2. Clone the project
Clone the [MetaAutoML](https://github.com/hochschule-darmstadt/MetaAutoML) repository:

`git clone git@github.com:hochschule-darmstadt/MetaAutoML.git`

Clone its submodules recursively:

`git submodule update --init --recursive`

The submodules are now initialized to a specific commit that the MetaAutoML meta repository points to. This MIGHT NOT BE THE LATEST COMMIT of the submodules. If you like to pull the latest commit of submodules you must first check out an already existing branch in the submodule, because it will initially be in detached state.
To start check out the main branch:

`git checkout main`

Then you need to pull the latest changes of that branch:

`git pull origin main`

**Hint:** On Windows there are occasionally problems using git@github.com as it is a ssh connection and, if not set up properly, will produce errors.
If these errors occur you can exchange `git@github.com:` in the URL with `https://github.com/` for example: 

`git clone git@github.com:hochschule-darmstadt/MetaAutoML.git` 

becomes 

`git clone https://github.com/hochschule-darmstadt/MetaAutoML.git`.

This can be done on the git clone call as well as for the submodules. The submodule URL's are stored in the [.gitmodules](https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/.gitmodules) file.

## 3. Run the project
After the project is successfully cloned it can be run via Makefile or by running the docker-compose files.

### Makefile
Run (in the WSL2 shell) 

`make compose-up-rebuild-with-frontend` 

for a quick start. This command will build and start both the front- and backend.
After the build is finished the output of the AutoML's can be viewed in the console. 
The frontend is reachable through the browser on 

[http://host.docker.internal:53415/](http://host.docker.internal:53415/) 

username: **user**, password: **user123**

Here you can try out MetaAutoML either with the provided sample dataset or upload your own.

### Without make
This project can be run without make. The makefile simply executes a series of commands to ensure the docker containers (containing the AutoML adapters and the frontend) start smoothly. 
Therefore, in order to run this project without make run 

`docker-compose -f docker-compose.yml -f docker-compose-frontend.yml up` 

for quickly starting the front- and backend.
Alternatively you can look into the makefile for the executed commands in order to replicate them.

### Frontend dummy
For quick and easy testing there is a frontend dummy.
This is a python script from which grpc commands can be sent to the backend to quickly run configurations. This dummy is located [here](https://github.com/hochschule-darmstadt/MetaAutoML-Diverse/tree/5c34679a1167ec979ac1c5230886059108d3849a/Helper/frontend_dummy) within the \util\MetaAutoML-Diverse\Helper\frontend_dummy\ folder. This dummy can be run either within a docker container or locally.

**Within a docker container**: 

    run `make compose-up-rebuild-with-dummy`

    A shell will open. Within that shell run:

    `python dummy.py start-automl`

    This will start a classification task with all AutoML adapters on the titanic dataset.

**Run locally**

    run `make compose-up-rebuild-backend`

    This will start the controller and all the AutoML adapters.
    Then, whithin the \util\MetaAutoML-Diverse\Helper\frontend_dummy\ folder run 

    `python dummy.py start-automl`

    This will start a classification task with all AutoML adapters on the titanic dataset.

Alternatively you can run the dummy.py file with the `help` argument to show additional commands.