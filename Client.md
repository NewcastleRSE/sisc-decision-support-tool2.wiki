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

## Instructions for extending with additional data layers

