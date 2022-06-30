# Introduction

This is a step-by-step guide on how to set up and run the whole MetaAutoML project on Windows using Docker.  
For Linux, things should be essentially the same but you only have to install docker, make and docker-compose.  
Note that running all Containers simultaneously in docker-compose takes a lot of RAM (up to 32GB!). You can still do this if you have less RAM because your OS will swap some memory to disk, but that obviously costs performance. If you run this inside a VM with limited RAM and disc space you may run into issues. Another option for developers is to comment out non-needed containers in the docker-compose.yml file to reduce RAM and CPU usage.

# Quick Start Guide

## 1. Install required frameworks
This project depends on Docker desktop and uses **make** to execute the necessary docker-compose files. While **make** is not essential for running MetaAutoML it makes things much easier.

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

**Hint:** On Windows there are occasionally problems using git@github.com as it is a ssh connection and, if not set up properly, will produce errors.
If these errors occur you can exchange `git@github.com:` in the URL with `https://github.com/` for example: 

`git clone git@github.com:hochschule-darmstadt/MetaAutoML.git` 

becomes 

`git clone https://github.com/hochschule-darmstadt/MetaAutoML.git`.

Alternatively you can use Github Desktop to clone the repository.

## 3. Run the project
After the project is successfully cloned it can be run via Makefile or by running the docker-compose files.

### Makefile
Run (in the WSL2 shell).

`make compose-up-rebuild-with-frontend` 

For a quick start. This command will build and start both the frontend and backend.
After the build is finished the output of the AutoML's can be viewed in the console. 
The frontend is reachable through the browser on: 

[http://host.docker.internal:53415/](http://host.docker.internal:53415/) 

username: **user**, password: **user123**

Here you can try out MetaAutoML either with the provided sample dataset or upload your own.

### Without make
This project can be run without make. The makefile simply executes a series of commands to ensure the docker containers (containing the AutoML adapters and the frontend) start smoothly. 
Therefore, in order to run this project without make run. 

`docker-compose -f docker-compose.yml -f docker-compose-frontend.yml up` 

The frontend is reachable through the browser on:

[http://host.docker.internal:53415/](http://host.docker.internal:53415/) 

username: **user**, password: **user123**


### Frontend dummy
For quick and easy testing there is a frontend dummy.
This is a python script from which GRPC commands can be sent to the backend to quickly run configurations. This dummy is located [here](https://github.com/hochschule-darmstadt/MetaAutoML-Diverse/tree/5c34679a1167ec979ac1c5230886059108d3849a/Helper/frontend_dummy) within the \util\MetaAutoML-Diverse\Helper\frontend_dummy\ folder. This dummy can be run either within a docker container or locally.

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

Alternatively, you can run the dummy.py file with the `help` argument to show additional commands.

# Error handling

While trying to build docker compose some docker errors might occur, following errors have been observed with their respective workarounds:

## ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE

![image](https://user-images.githubusercontent.com/79153884/176607802-5e199fbf-b013-4fcc-9e82-582d73764e31.png)

The above error has been observed with several adapters. It implies a downloaded package is not intact as their SHA do not match.

Workaround: just restart the docker compose build process.

## failed to solve: executor failed running ....

![image](https://user-images.githubusercontent.com/79153884/176608268-fe4c2745-e7cf-40e0-bc1b-b6cdb115806b.png)

The above error has been observed with the AutoPytorch adapter. It implies that the fetching of additional packages did not work.

Workaround: just restart the docker compose build process.

## Error response from daemon: Ports are not available: exposing port TCP

![image](https://user-images.githubusercontent.com/79153884/176608693-6b4fed97-d2c0-471b-8b5d-06849fc6902a.png)

The above error has been observed with the frontend. It implies while starting the docker container the predetermined port within docker compose could not be bound in the local system (port already in use, most likely).

Workaround: Change both assigned ports required by the frontend to different ports in the docker-compose-frontent.yml file

Example:
![image](https://user-images.githubusercontent.com/79153884/176608977-6712e79a-bfdf-4103-8d11-1b6833415c95.png)
