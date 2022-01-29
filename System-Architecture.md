# Introduction

This page shall give you an overview of the architecture of this project as well as of the repositories.  
Having read this you should have a solid basis to understand and contribute to this project.  
As a supplementary resource you can also read [this publication](https://books.google.de/books?id=fVw0EAAAQBAJ&pg=PA126&lpg=PA126&dq=omaml+zender+humm&source=bl&ots=QN-3nLIEdp&sig=ACfU3U336uCEdC9G-IqBmdCn-zKT9SlAdA&hl=de&sa=X&ved=2ahUKEwjYkuL9udH1AhV_g_0HHZv2CNQQ6AF6BAgCEAM#v=onepage&q=omaml%20zender%20humm&f=false). Most of the screenshots are also taken from here.

# Architecture Overview

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig5.png|Fig. 5 in OMA-ML Paper]]

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig7.png|Fig. 7 in OMA-ML Paper]]

# Repository Structure

    -> current structure, Refactoring 

# Containerization

    -> Docker, Docker compose, Kybernetes 

# Frontend

## WebApp
The Presentation-Layer for "AutoML" project has been written using
C# Blazor with [Blazorboilerplate template](https://blazor-boilerplate.readthedocs.io/en/latest/index.html)
as a base.
The Application focuses on following functionalities:
- Uploading datasets
- Editing and configuring training models for uploaded datasets
- Comparing results between models and downloading model pipelines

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

## Components

### DisplayTabularDataset

### TaskConfiguration 

(maybe some of these: DTOs, Managers, Controllers, ApiClient)
## Handling data from backend.
For communication between frontend and backend, we use gRPC. Here are some important information about that and how to work with it.
### DTOs
We use Dto (Data Transfer Objects) for any object moved between frontend and backend. That means:
- All messages from proto file need to be implemented as Dto and store in MetaAutoML-Frontend/src/Shared/BlazorBoilerplate.Shared/Dto .
- Frontend/src/Shared/BlazorBoilerplate.Shared/Services: the ApiClient can be found here, requires expansion for new API calls
### BlazorBoilerplate.Server
- MetaAutoML-Frontend/src/Server/BlazorBoilerplate.Server/
    - Controllers: containing the API controllers which are used by the frontend itself
    - Managers: called by the controllers to execute specific actions
    - Startup.cs: add new manager services here
- MetaAutoML-Frontend/src/Shared/BlazorBoilerplate.Infrastructure/Server/
    - .: Interface definitions for the managers are saved here
# Controller

## Overview

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig6.png|Fig. 6 in OMA-ML Paper]]

## GRPC
Is used as a communication Method... controller.proto + adapter.proto GRPC GUide von David verlinken?

## Managers
Implement the core functionality of the Controller. Following is an overview of the methods and interactions between the Managers:
[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/ControllerManager.drawio.png|ControllerManager Structure]]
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

# AutoML Adapters

## Overview
## App Data
## Prediction 

# Data Layer
## Data Model
        -> aus Wireframes Dokument 
## ML Ontology
[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig4.png|Fig. 4 in OMA-ML Paper]]