# GeoServer

## About
SISC-GeoServer for the Spatial Inequality and the Smart City Turing Institute project. GeoServer is an open source server for processing and sharing geospatial data. In this project it is used to share data stored in an Azure PostgreSQL database. This GeoServer is packaged in a docker container which already has all the set up required to serve the correct data, as long as the client and database use the correct table names etc.

## Built with
[GeoServer](http://geoserver.org/)

## Getting started

### Prerequisites
[Docker](https://docs.docker.com/get-started/) or [GeoServer](http://geoserver.org/) to make changes

### Instllation
Either run using a local instance of GeoServer (to be able to add data to the docker container) or through docker (changes are possible but they won't persist).

If you want to make changes to the file system (to eventually deploy):
1. Install GeoServer and set  the `GEOSERVER_HOME` environment variable.
2. Set environment variable `GEOSERVER_DATA_DIR` to the `data` directory in this repo and [start GeoServer](https://docs.geoserver.org/latest/en/user/gettingstarted/web-admin-quickstart/index.html).
3. Login using the username `admin` and same password as for the deployed database.

### Running locally using GeoServer
1. Navigate to the `bin` directory where Geoserver is installed
2. Run `startup.bat`
3. Open `http://localhost:8080/geoserver`

### Running locally using Docker
Note, here I have used the container name required for deploying to Azure out of convenience, but you can call it whatever you like.
`docker build -t siscdatacr.azurecr.io/geoserver .`    
`docker run -p 8080:8080 siscdatacr.azurecr.io/geoserver`

## Deployment
To push to Azure container registry, navigate to this repo and run:
`az acr login -n siscdatacr`     
`docker login azure`    
`docker build -t siscdatacr.azurecr.io/geoserver .`    
`docker push siscdatacr.azurecr.io/geoserver`

In the Azure portal, restart the GeoServer web app.

See [here](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli) for reference. 