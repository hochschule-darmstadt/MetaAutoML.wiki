# Introduction

This is meant to be a guide on how to participate to this project in terms of git-workflow and coding guidelines.

# Git Workflow
## Clone
### Recursive Clone
- git clone --recurse-submodules -j8 git@github.com:hochschule-darmstadt/MetaAutoML.git
### Init Submodules after "normal" clone
- cd {MetaAutoML-Path}
- git submodule init
- git submodule update --init --recursive

## Pull submodules
- git pull --recurse-submodules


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