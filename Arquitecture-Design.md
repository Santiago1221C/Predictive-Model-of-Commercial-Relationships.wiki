# Architecture Design

## Project Scope

The Predictive Model for the evaluation of commercial relationships seeks to provide companies with the ability to strengthen client-to-customer relations, proactively minimizing the risk of losing important sales. The platform benefits commercial managers and teams as guidance as to what actions would benefit the company the most in an established commercial scene.

The project seeks to avoid 100% of the loss of key commercial relationships for a given company. This avoidance is accomplished by analyzing historical customer order data (tons/month) over an extended period where a learning algorithm/model will predict the state of the latest client orders and generate a risk factor. The platform will also provide graphs and charts for the commercial manager/team to evaluate. An entry form section will allow for monthly data input as well as the client orders database. 

The given repository includes the web platform, the predictive model, data analysis, and feature controllers. It does not include the used databases, as they may contain sensitive/confidential client information.

## System Dimensions

The project may be used by the following users:
* National Sales Manager
* Regional Sales Manager
* Commercial Manager
* Commercial team

The project usage is completely for business operations evaluation. The commercial clients/customers do not interact with the project.

## Domain Modeling

### A. Layer Diagram
<img width="841" height="1532" alt="ArquitecturacapasP2 drawio" src="https://github.com/user-attachments/assets/b191b640-6128-4e0f-9536-94fd3c30389e" />

### B. Entity relationship diagram

<img width="1966" height="551" alt="Diagrama entidad-relacion-p2 drawio" src="https://github.com/user-attachments/assets/2729d2f0-75bc-4d6b-90fb-50c8e597766e" />


## Non-Functional Requirements



## Component Diagram

<img width="819" height="672" alt="componentesP2 drawio" src="https://github.com/user-attachments/assets/0658349d-812d-4979-b84a-b105d1ee346d" />


## Component Description

### Components

* Statistics: View of the graphs and charts of the client order history and data.

* Entry Forms: View for order data entry.

* Risk Panel: View of the risk factors of clients.

* Prediction Model: Data processing model for commercial relationships risk status sent to the risk panel.

* Form Controller: Controller and Form model for new data entry processing.

* Chart/Graph Builder: Backend data processing for developing desired graphs and charts sent to the statistics view.

* Order Database: Data persistence of historic client orders.

* Prediction Database: Data persistence of prediction model results and calculations.

### Interfaces

* HTTP

* SQL

