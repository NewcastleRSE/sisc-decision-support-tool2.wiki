## Technical description
The client is built using [Angular 9](https://angular.io/). Styling is provided by [Angular Material Design](https://v9.material.angular.io/) and the map is built using [leaflet.js](https://leafletjs.com/plugins.html#printexport). 

## Getting started
### Prerequisites

Node.js 10.13 is needed at a minimum.

### Installation

Clone the repo and navigate to it. Run ```npm install``` to install all the required packages.

### Running Locally

To run: ```ng serve```,

### Running Tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

Run `cypress:open` to execute end to end tests using [Cypress](https://www.cypress.io/).

Tests are run using GitHub Actions on each push.

## Deployment

The client is deployed to Microsoft Azure using the Turing account. 

A Terraform file for the deployment exists [in the cloud-infrastructure repo](https://github.com/NewcastleRSE/cloud-infrastructure/tree/master/azure/sisc) and can be used to recreate the infrastructure on Azure.
 
Releases are created through the GitHub interface and pushed to the Azure Container Registry using a GitHub Actions workflow.


## Instructions for extending with additional Local Authorities

To extend the software by adding additional Local Authorities:
* Get data for each LA for all data layers in `.csv` form
* Get geometry shapefile for Ouput Areas in each LA and add to database. Calculate area for each
* Add density to each data table. Density is: percentage/Output Area are where percentage is: (number of people of that characteristic/ number of peope with that
characteristic in whole of LA)*100
* Add new tables to database
* Add geometry of each Output Area to each table
* Add new tables to GeoServer as layers (both data tables and geometry shapefiles. Add styles if required.
* Update client


