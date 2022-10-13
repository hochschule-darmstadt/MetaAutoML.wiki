# Introduction

This is a step-by-step guide on how to set up and run the whole MetaAutoML project on Windows using Docker.
For Linux, things should be essentially the same but you only have to install docker, make and docker-compose.
Note that running all Containers simultaneously in docker-compose takes a lot of RAM (up to 32GB!). You can still do this if you have less RAM because your OS will swap some memory to disk, but that obviously costs performance. If you run this inside a VM with limited RAM and disc space you may run into issues. Another option for developers is to comment out non-needed containers in the docker-compose.yml file to reduce RAM and CPU usage.

# Quick Start Guide

## 1\. Install docker desktop

This project depends on Docker desktop, get the latest version on their [website.](https://www.docker.com/products/docker-desktop)
<span class="colour" style="color:rgb(212, 212, 212)">Optinally install Github Desktop to clone the repository. Download link: [https://desktop.github.com/](https://desktop.github.com/)</span>

## 2\. Clone the project

<span class="colour" style="color:rgb(212, 212, 212)">Open GitHub Desktop and select </span><span class="colour" style="color:rgb(86, 156, 214)">**\*\*Clone a repository from the Internet...\*\***</span><span class="colour" style="color:rgb(212, 212, 212)">. Within the new dialog select the </span><span class="colour" style="color:rgb(86, 156, 214)">**\*\*URL\*\***</span><span class="colour" style="color:rgb(212, 212, 212)"> tab, and insert the repository URL: </span><span class="colour" style="color:rgb(86, 156, 214)">**\*\*[https://github.com/hochschule-darmstadt/MetaAutoML.wiki.git\*\*](https://github.com/hochschule-darmstadt/MetaAutoML.wiki.git**)**</span><span class="colour" style="color:rgb(212, 212, 212)">. It is recommended to select a short local path to avoid any issues with long paths within Python (clone the repository on your desktop for example).</span>

<span class="colour" style="color:rgb(212, 212, 212)">Alternatively you can use the git CLI tool</span>:

`git clone git@github.com:hochschule-darmstadt/MetaAutoML.git`

**Hint:** On Windows there are occasionally problems using git@github.com as it is a ssh connection and, if not set up properly, will produce errors.
If these errors occur you can exchange `git@github.com:` in the URL with `https://github.com/` for example:

`git clone https://github.com/hochschule-darmstadt/MetaAutoML.git`.

## 3\. Run the project

After the project is successfully cloned it can be run via the docker-compose files. Open a new command line inside the root folder of the repository (MetaAutoML) and enter:

`docker-compose -f docker-compose.yml -f docker-compose-frontend.yml up`

Note: make sure that docker is running first!

The frontend is reachable through the browser on:

[http://host.docker.internal:53415/](http://host.docker.internal:53415/)

username: **user**, password: **user123**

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

When changing the frontend ports, the URL on which it can be accessed change to your new port number: [http://host.docker.internal:](http://host.docker.internal:53415/)NEW\_PORT\_NUMBER/