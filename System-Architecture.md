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
- MatDrawerContainer:OMA ML app name and
  Datasets button with icon, when click user will be navigated
  to datasets page.
- MatAppBarContainer: There are our project claim and 2 dropdown menu buttons. One
  for user and another for project information.

### Datasets
The default entrypoint of the website after the login. It consists of:
- Add-Dataset button: Whenever user click this button, a UploadTabularDataset
  dialog will be shown, where user can add a new dataset.
- DatasetTable: A Table show all uploaded datasets with its information.
  User can click on menu button to train oder delete it. Otherwise user can also
  click on dataset name to directly go to its models.
- UploadTabularDataset: a Dialog for uploading dataset.

### Dataset

### Training

### Model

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

# Controller

## Overview

[[https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/docs/images/OMA-ML-publication-fig6.png|Fig. 6 in OMA-ML Paper]]

## GRPC
## Managers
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