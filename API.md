# Flask API
Our API has been implemented using the *Flask* library along with *sqlalchemy* to communicate with our database

## Setup
To have the API running and available we used an Azure student account to setup a container registry, then using that registry, deployed a docker container instance that contains the flask api code and runs it. This involved setup both within the Azure portal as well as installing the Azure CLI on a local machine to run various commands.

### Docker Container
A Dockerfile was created and is visible here: [https://github.com/var2019/mod_9_data_persistence/blob/master/Dockerfile](https://github.com/var2019/mod_9_data_persistence/blob/master/Dockerfile)
It is fairly simple, but getting a working container was harder than expected. The SQLAlchemy library with our connect to SQL Server required pyodbc, but getting that library installed in a slim python docker image was less than successful. I was able to locate the base image being used now on [https://hub.docker.com](https://hub.docker.com) which has pyodbc already installed and working, making it an ideal choice for this deployment. With the image selected, it was simply a matter of copying in the api script and telling it to run. Locally the commands are, from within the root directory:

To build: `docker build -t mis5400:latest .`

To run: `docker run -p 5000:5000 -it mis5400:latest`

Once the build and run were successful, then the registry work was needed.

### Azure
A registry was created following the guidelines here:
[https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli)

With a registry created, I needed to locally connect to it, which was done so via the Azure CLI which needed to be installed. With it installed, a connection was established:

`docker login --username simiskey --password MYPASSWORDHERE simiskey.azurecr.io`

A tag was generated for the docker container:

``` 
docker commit 84ae63dfed9e mis5400
docker tag mis5400 simiskey.azurecr.io:5000/mis5400
```

Finally the container itself was created:
```az container create --resource-group Default-Storage-WestUS --name mis5400 --image simiskey.azurecr.io/mis5400 --dns-name-label mis5400 --ports 5000```

With it created, the default state is to run, which it is now at:
[mis5400.westus.azurecontainer.io](mis5400.westus.azurecontainer.io)
