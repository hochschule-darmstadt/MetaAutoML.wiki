# Introduction

This page shall give you an overview of the architecture of this project as well as of the repositories.  
Having read this you should have a solid basis to understand and contribute to this project.  
As a supplementary resource you can also read [this publication](https://books.google.de/books?id=fVw0EAAAQBAJ&pg=PA126&lpg=PA126&dq=omaml+zender+humm&source=bl&ots=QN-3nLIEdp&sig=ACfU3U336uCEdC9G-IqBmdCn-zKT9SlAdA&hl=de&sa=X&ved=2ahUKEwjYkuL9udH1AhV_g_0HHZv2CNQQ6AF6BAgCEAM#v=onepage&q=omaml%20zender%20humm&f=false). Most of the screenshots are also taken from here.

# Architecture Overview

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig5.png|Fig. 5 in OMA-ML Paper]]

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig7.png|Fig. 7 in OMA-ML Paper]]

# Repository Structure

IMPORTANT: The current structure is considered one of the main downsides of the project and shall therefore be refactored as soon as possible.

## Current Repository Structure

As of right now the Project consists of a repository for the frontend, a repository for the controller, the diverse repository and a separate repository for each adapter. Furthermore, this meta-repository exists, which references all these sub-repositories.  
As the code for the adapters is identical for each adapter for the most part, there is an extremely large amount of code duplication along the adapter repositories. As long as this code duplication remains, any changes to one of the duplicated adapter files must be done in each and every of the repositories multiplying the workload by 7 (as there are 7 adapters so far). Furthermore the Diverse repository contains files that are central to the project and therefore should rather be located in the meta-repository itself. Examples for those files are the .proto files for the gRPC interface.

## Desired Repository Structure

### Option 1:
- Merge the Meta Repository and the Diverse Repository, delete all deprecated trash that is currently located in the Diverse repository.
- Merge all adapter repositories into one adapter repositories. All adapters should then be able to share the same code. Then there should be a folder for each adapter in this repository containing the adapter-specific code. Adapter specific files are: StructuredDataAutoML.py, Adapter***.py, kubernetes-deployment.yml, kubernetes-service.yml, requirements.txt, Dockerfile.
- One repository for the Frontend
- One repository for the Controller.

### Option 2:
This has the following further advantages:
- All PRs are in one repository, which is much more intuitive and clear.
- No updating of the references in the meta repo is needed, which saves time.
- One issue might influence e.g. the controller and the adapters. If we have one repository, only one PR must created and approved, which is much clearer than having PRs in multiple repositories.
- All repositories have the same push and merge rules
- We can prevent developers from having checked out incompatible versions of repositories e.g. frontend with a newer version than controller, which would not work. We actually had this issue many times during development already.
- All developers only need access to one repository. We had the issue that some developers only had access to some repositories. Then it took days to request the required rights and slowed down our productivity.

NOTE: option 2 might actually be the much better option. But Alexander Zender had some concerns regarding this. Therefore the team refactoring the repository structure should first talk to Alexander Zender if this is possible and prefer Option 2.

# Containerization

In the MetaAutoML project all components (Frontend, Controller, Adapters) shall eventually run in separate docker containers. The docker containers can then be deployed to a kubernetes cluster. This allows us to have an unlimited amount of adapters running if there is a cluster with the necessary power available. However, for local tests we also use docker-compose, which will start the system just like it would be started in the kubernetes cluster, but locally. Having this setup we want to be able to test the application locally and verifying it works correctly. The advantage over a local setup is that if the system is running correctly in docker-compose, it will also run correctly in kubernetes (the target platform). However, if it runs correctly in a local installation without docker, we have no guarantee that is will also work in the kubernetes cluster, because the outcome is then dependent on e.g. the OS and configuration on the developers machine. The downside of using the docker-compose setup is, however, that debugging is quite tedious. Therefore some developers prefer having a local setup for what they are working on, which can be debugged more easily and then before opening the PR use the docker-compose setup to verify everything works as expected.  

In the following we will give some more detailed information of how and where the containerization setup is defined.

Firstly, every component has a Dockerfile defining how the containers shall be built. You can find these in the root directories of the respective modules. An exception is the Frontend Dockerfile, which is located at `MetaAutoML-Frontend/src/Utils` .  

## docker-compose setup

The docker-compose setup is defined in the following files located in the root of the meta-repository:
* `docker-compose.yml`
* `docker-compose-frontend.yml`
* `docker-compose-dummy.yml`

`docker-compose.yml` is the base docker-compose file, which is used in all different docker setups. It defines how to start the controller, the adapters and how to create the volumes. The most interesting part here are the port mappings and the environment variables. The controller is the only container that needs a port mapping to the host machine. This is because it needs to communicate with the frontend, if the developer decides to start the frontend with a local C# installation. The controller and the adapters communicate via the automatically created docker-compose internal network with each other and therefore need not connection to the host machine. Each container gets assigned a hostname by setting the attribute `container_name` . The DNS server of docker-compose will take care of the resolution of these names to the IP-addresses of the containers inside the local network. For the controller we have to specify all those hostnames and the ports that the adapters listen on.  
Next let us take a look at the volumes.  
Each adapter gets a separate `output-*` volume. Furthermore, there is one volume created which is names `output` . And finally there is one volume `datasets` .  
If we take a look at the volume mappings of the individual containers we can see that all `output-*` volumes are mapped inside of the `output` directory of the controller. But the adapters themselves have their respective `output-*` volume mapped into a directory called `output` . This means every adapter only sees one output directory. But the controller has access to all of those directories. Finally, each controller and the adapters have access to the `datasets` volume. This way they can transfer the datasets for training.

## kubernetes setup

The kubernetes setup is defined by the following files located in the root directories of each module:
* `*-deployment.yaml`
* `*-service.yaml`

The setup in kubernetes is essentially equivalent to the one with docker-compose. However, there are two main differences compared to the docker-compose setup:

Firstly, the file transfer, which is achieved using volumes when using docker-compose is achieved using an NFS-server when using kubernetes. But the nice thing is, that this is only a thing defined in the setup. The modules themselves do not know about this difference, because the directories are mapped to the same locations in both cases. The mapped directories are defined in the `*-deployment.yml` files of the respective modules.  

Secondly, the environment variables `<SERVICE_NAME>_SERVICE_HOST` and `<SERVICE_NAME>_SERVICE_PORT` which have been defined in the `docker-compose.yml` file manually are set by kubernetes dynamically without any possibility for configuration. In explanation, in the `*-service.yml` files the pods are given a name. That name is used by kubernetes as the hostname of the pod. Kubernetes will then set environment variables called `<SERVICE_NAME>_SERVICE_HOST` and `<SERVICE_NAME>_SERVICE_PORT` on a newly created service for all so far running services. This means that we cannot set the names arbitrarily. It also means that all adapters have to be deployed to the cluster before the controller, so that the environment variables corresponding to each adapter already exist at the creation time of the controller and then are set on the controller correctly.


# Frontend

## WebApp
The Presentation-Layer for "AutoML" project has been written using
C# Blazor with [Blazorboilerplate template](https://blazor-boilerplate.readthedocs.io/en/latest/index.html)
as a base.
The Application focuses on following functionalities:
- Uploading datasets
- Editing and configuring training models for uploaded datasets
- Comparing results between models and downloading model pipelines

Visual studio is highly recommend for developing (especially for local debugging).

## Pages
[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/sitemap.png|Sitemap for Frontend]]

Following pages are implemented:
- Datasets
- Dataset
- Training
- Model
- Help & Support
- Imprint
- Privacy

All pages have same main layout, which consists of:
- MatDrawerContainer: OMA ML app name and
  "Datasets" entry, which will navigate to the datasets page.
- MatAppBarContainer: Contains user and general dropdown menu with link to "About", "Imprint" and "Privacy".

### Datasets
The default entrypoint of the website after the login. It consists of:
- "Add Dataset" button: Whenever user click this button, a dialog will be shown, where user can upload a new dataset.
- DatasetTable: This table shows all uploaded datasets with details about them.
  The user can click on the menu button to train oder delete the dataset. Otherwise, the user can also
  click on the dataset name and directly go to its trained models.

### Dataset
The dataset page contains the name of the current dataset and two separate tabs.

#### Train tab
Here the user can see example rows of the dataset and manually change the datatype of columns if he  wants to. By default, they are assumed by the controller.  
By clicking next the user reaches step 2, the configuration. The configuration includes essential options and advanced settings.
Essential option are the desired machine learning task and the target column.
Under advanced options the user can decide which AutoML solution he wants to use and set a time limit.
After starting the training he is redirected to the training page for the current training.

#### Models tab
The models tab shows a table of all trained models for the currently selected dataset. The user can click on a model or the menu to get redirected to this models page.
By clicking on the first column, training, he gets to the trainings page.
### Training
The training page consists of two tabs, a leaderboard tab and a configuration tab. The latter displays all settings with witch the training was started.
The leaderboard tab shows all AutoMLs used in the current training, their status and other metrics. A click on a model or under menu on "More" leads to the model page.

### Model
The model page consists of four tabs, overview, configuration, details and predict.
The first tab shows a short overview of the model like the AutoML, ML library, score. There is also a download button with which a user can download the model pipeline. 
The second tab, configuration, shows the settings used to start the training to which this model belongs. 
The third tab displays the output which the AutoML returned. 
Under the fourth tab, predict, a user can choose ot upload a new file to use the current model. The result of the prediction can also be downloaded.

### Help & Support
Here the abstract of the underlying paper "An Ontology-Based Concept for Meta AutoML" is displayed.
A link to the full paper is given as well.

### Imprint
A page where legal texts are shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.

### Privacy
A page where information about the privacy policy is being shown. [e-recht24](https://www.e-recht24.de/) was used to create the page.

## Handling data from backend.
For communication between frontend and backend, we use gRPC. Here are some important information about that and how to work with it.
### DTOs
We use Dto (Data Transfer Objects) for any object moved between frontend and backend. That means:
- All messages from proto file need to be implemented as Dto and store in [MetaAutoML-Frontend/src/Shared/BlazorBoilerplate.Shared/Dto](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/abad6bb89e48c5ea24ec11851bb10bebdb985b6a/src/Shared/BlazorBoilerplate.Shared/Dto) .
- [Frontend/src/Shared/BlazorBoilerplate.Shared/Services](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/abad6bb89e48c5ea24ec11851bb10bebdb985b6a/src/Shared/BlazorBoilerplate.Shared/Services): the ApiClient can be found here, requires expansion for new API calls
### BlazorBoilerplate.Server
- [MetaAutoML-Frontend/src/Server/BlazorBoilerplate.Server/](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/abad6bb89e48c5ea24ec11851bb10bebdb985b6a/src/Server)
    - Controllers: containing the API controllers which are used by the frontend itself
    - Managers: called by the controllers to execute specific actions
    - Startup.cs: add new manager services here
- [MetaAutoML-Frontend/src/Shared/BlazorBoilerplate.Infrastructure/Server/](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/abad6bb89e48c5ea24ec11851bb10bebdb985b6a/src/Shared/BlazorBoilerplate.Infrastructure/Server)
    - Interface definitions for the managers are saved here
# Controller

## Overview

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig6.png|Fig. 6 in OMA-ML Paper]]

## GRPC
### What is gRPC?
[GRPC](https://en.wikipedia.org/wiki/GRPC) is a protocol for remotely calling functions in distributed computer systems over HTTP and protocol buffers. 
MetaAutoML uses gRPC for the communication between its components (Docker containers) so e.g. the frontend, the controller and the adapters.
Which functions can be called as well as their parameters is specified in a interface description language. These scripts can be found in the controllers and adapters and are named like

`<Controller/Adapter>_pb2.py` and `<Controller/Adapter>_pb2_grpc.py.`

**THESE FILES ARE AUTOMATICALLY GENERATED AND SHOULD NEVER BE CHANGED MANUALLY**

How this interface can be changed is described under "Change interface description".

### Example request:
Described here is the communication between the frontend (or the frontend dummy) and the controller and the controller and its adapters when a new training run is started. It details the gRPC request sent by the frontend to the contoller and the run configuration for the adapter sent from the controller to a AutoML adapter (in this case Auto-PyTorch).
The data sent from frontend to controller consists among other things of information about the dataset to train or which adapters to use. All relevant information for the adapters then get processed by the controller and formatted into a .json format. This json data is detailed below, it gets sent by another gRPC request from the controller to the adapters which then start a run based on this job data.

The parameters which can be sent by gRPC can be either standard data types (like string or int) or custom datatypes (messages) which have to be specified separately both are detailed below.

**Note:** These are **not** all gRPC requests used by MetaAutoML. This is just an example of the gRPC specification.

#### Frontend -> Controller
The StartAutoMLProcessRequest is sent by the frontend (or the dummy.py) to the controller. This specification stems from the `Controller.proto` file.
```
message StartAutoMLprocessRequest {
  string dataset = 1;                                  //Name of the dataset to use
  MachineLearningTask task = 2;                        //Which task should be done (1 = classification, 2 = regression)
  AutoMLConfigurationTabularData tabularConfig = 3;    //Custom object, see below
  repeated string requiredAutoMLs = 4;                 //Names of the AutoMLs to use. repeated string represents a string array
  AutoMLRuntimeConstraints runtimeConstraints = 5;     //Custom object, see below
  map<string, string> fileConfiguration = 6;           //Configuration for panda's read_csv
  TestConfiguration testConfig = 7;                    //Custom object, see below
  string metric = 8;                                   //Which metric shall be optimized (e.g. "accuracy")
}

// Configuration of the train/test split
message TestConfiguration {
  float split_ratio = 1;
  SplitMethod method = 2;
  int32 random_state = 3;
}

// Runtime constraints, either iterations or time limit
message AutoMLRuntimeConstraints {
    int32 runtime_limit = 1;
    int32 max_iter = 2;
}

// Configuration which column should be trained aswell as a map of all columns and their data types
message AutoMLConfigurationTabularData {
	AutoMLTarget target = 1;
	map<string, DataType> features = 2;
}

// Detailed configuration of the target and its datatype. Used by AutoMLConfigurationTabularData
message AutoMLTarget {
    string target = 1;
    DataType type = 2;
}
```

#### Controller -> Adapter
After the controller recieves the StartAutoMLProcessRequest gRPC call it processes the contained information and sends it to the specified Adapters.
This is done using another gRPC call. This call **contains** the following json configuration:
This configurations contains all parameters needed by the adapter.

```json
{
	"file_name": "titanic_train_1.csv", 
	"session_id": 2, 
	"file_location": "/app/app-data/datasets", 
	"task": 1, 
	"test_configuration": {
		"split_ratio": 0.800000011920929, 
		"method": 0, 
		"random_state": 42
	}, 
	"tabular_configuration": {
		"target": {
			"target": "Survived", 
			"type": 5
		}, 
		"features": {
			"Age": 3, 
			"PassengerId": 7, 
			"Pclass": 4, 
			"Parch": 2, 
			"Sex": 4, 
			"Name": 7, 
			"SibSp": 2, 
			"Embarked": 4, 
			"Ticket": 7, 
			"Cabin": 7, 
			"Fare": 3
		}
	}, 
	"file_configuration": {
		"sep": ","
	}, 
	"runtime_constraints": {
		"runtime_limit": 30, 
		"max_iter": 0
	}, 
	"metric": ""
}
```

### Change interface description
To change this interface or add new parameters the `*_pb2_*` files have to be regenerated and replaced. 
This is done as follows:

#### 1 Change the proto files
Firstly the `.proto` files have to be changed with the desired adjustments. These files can be found in [/util/MetaAutoML-Diverse/Helper/RPC](https://github.com/hochschule-darmstadt/MetaAutoML-Diverse/tree/main/Helper/RPC). `Controller.proto` contains the communication specification between the frontend and the controller. `Adapter.proto` contains the communication between the controller and the adapters.

These files are easily readable (the code example under Frontend -> Controller is an excerpt of the Controller.proto file) and can be changed.

#### 2 Regenerate the gRPC files
After changing the proto files run the `GenerateRPC.cmd` batch file.
This file executes two commands (one for the controller files one for the adapters) to generate the gRPC files and places them into the /adapter and /controller subfolders. 

#### 3 Replace the old gRPC files
Copy the generated files into their locations within the adapters, the controller and the frontend dummy and replace the old files with them.

#### 4 Provide the proto file to the frontend
The BlazorBoilderplate frontend does not use the generated gRPC files but instead uses its own copy of the Controller.proto.
Therefore, to make the frontend use the changed configuration copy the Controller.proto file to [MetaAutoML-Frontend/src/Shared/BlazorBoilerplate.Constants/Protos](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/master/src/Shared/BlazorBoilerplate.Constants/Protos).



## Managers
Implement the core functionality of the Controller. Following is an overview of the methods and interactions between the Managers:

[[https://raw.githubusercontent.com/hochschule-darmstadt/MetaAutoML-Controller/main/docs/images/ControllerManager.drawio.png|ControllerManager Structure]]
### ControllerManager
Has a Method for every GRPC request. Upon receiving a request this class generates the Response Object and either starts the Managers needed to fill the response or if there is no manager for the requests performs it itself. 

Creates the RdfManager and StructuredDataManager (also starts CsvManger methods but they are all static). Has a Sessions Dictionary with all the Sessions created in the current runtime.

### StructuredDataManager
This class is responsible for executing structured data AutoML sessions. It starts a new Session by creating AutoMLManagers for every AutoML specified in the request. It creates and returns the AutomlSession Object which is added to the Sessions Dictionary in the ControllerManager.

### AutoMLManager
Starts new AutoMl runs or tests an existing AutoMl via GRPC Requests to the Adapter. We have subclasses for every AutoMl we support with specific configuration. Right now the only difference between the AutoMLManagers is the automl_service_host and automl_service_port.

### CsvManager
Csv Manager is a static class, which implements reading a dataset(in csv format), reading the column names, and identifying the datatype and possible conversions of a column.

### RdfManager
The RdfManager is used to interact with the ML Ontology. It Implements the queries used to retrieve information of the ontology. The current implemented queries can be seen in the Controller Manager Overview.

## AutoMLSession
Implements the Session of an AutoMl run. Including the configuration and results of all run AutoMls. Right now this Object only resides in memory. In the future we want to persist this into our database.

## app-data
This folder represents the point of exchange between the controller and the adapters. The datasets used by the AutoML run are saved here (in the /datasets subfolder) as well as the output files of the AutoML adapters (within the /output/<AutoML> subfolders). This is done so that these (potentially large) files don't have to be transferred in a gRPC request.
For the adapters this folder contains two more subfolders: the /templates folder containing the jinja2 templates to generate an executable test file for a trained AutoML solution as well as the /jobs folder containing the run configuration of a job in json format.

In practice this folder is mounted as a volume for shared use between the controller and the adapters.

# AutoML Adapters
The adapters contain the implementations of the used AutoML solutions. They provide an interface for the gRPC requests sent by the controller in order to start their AutoML solution with the provided configuration.

## Overview
Currently each adapter is integrated as a git submodule and is saved as a standalone git repository. This is not optimal and should be refactored in the future as it makes issue tracking harder and it means that each adapter consists mostly of duplicate code. Ideally a future structure would collect all code shared by all adapters and only have individual code where necessary.

The current structure is as follows: The adapter is contained in a Docker container exposing a specific port unique to this autoML. Which port each adapter uses is specified within its Dockerfile and should not be changed (as the controller has to know the port and cannot search for it).

A typical training run consists of several steps:

* The adapter receives a run configuration (refer section GRPC) from the controller and saves it as a job.json file.
* This -job.json file is then loaded and the training run is started based on the config.
* After finishing the training the trained model is saved and the output files to run the model are generated from the jinja 2 templates.
* Finally the adapter sends a gRPC message back to the controller indicating finished training.

For this two scripts are the most significant, these are also the scripts differing the most between the different adapters.

`Adapter_<autoML>.py` This file implements the gRPC calls. While the generated gRPC code is contained whithin the Adapter_pb2.. files this file handles what to do when such an request arrives.

`AutoMLs/StructuredDateAutoML.py` Contains the actual implementation of the AutoML solution. This script is structurally identical between adapters (concerning functions) but the code within the functions is very specific to each AutoML.

## App Data
This folder represents the point of exchange between the adapter and the controller. The datasets used by the Adapter run are saved here (in the /datasets subfolder) as well as the output files of the adapter (within the /output/ subfolders). This is done so that these (potentially large) files don't have to be transferred in a gRPC request. For the adapters this folder contains two more subfolders: the /templates folder containing the jinja2 templates to generate an executable test file for a trained AutoML solution as well as the /jobs folder containing the run configuration of a job in json format.

In practice this folder is mounted as a volume for shared use between the controller and the adapters.

## Prediction
After finishing training each AutoML adapter saves the trained model to the app-data/output folder. But since every AutoML solution produces different models requiring different libraries and commands to execute these models can not be used in a general execution script.

Therefore each autoML adapter generates an executable python script which loads and does a prediction with the trained model and the trained dataset. This is done with jinja2 templates which are stored within the app-data/templates folder and are assembled by the `TemplateGenerator.py` script in the /Utils folder in the AutoML adapter.

The `TemplateGenerator.py` script assembles a .py file which loads the exported model and the dataset, preprocesses the data where necessary, predicts on the test data of the dataset and saves said predictions to a prediction.csv file. Additionally a `requirements.txt` file containing necessary libraries for execution of the prediction script is generated.

# Data Layer
## Data Model
[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/datamodel.png|Data model]]
## ML Ontology
[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig4.png|Fig. 4 in OMA-ML Paper]]