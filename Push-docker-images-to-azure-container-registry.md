Ref : [MS Docs](https://docs.microsoft.com/en-gb/azure/container-registry/container-registry-get-started-docker-cli "MS Docs")

### Login to Az Registry

```bash
docker login myregistry.azurecr.io
```

(Credencials are in Container Registry--> Access Keys)

### Pull from docker registry

```bash
docker pull jupyter/scipy-notebook:latest
```

### Run locally

```bash
docker run -it --rm -p 8080:8888 jupyter/scipy-notebook
```

(Reditects port from 8888 to 8080)

Browse to : http://hostname:8080 to test

#### To stop and remove the container, press Control+C.

### Create an alias(tag) for the image

```bash
docker tag jupyter/scipy-notebook myregistry.azurecr.io/samples/jupyter
```

### Push to container registry

```bash
docker push myregistry.azurecr.io/samples/jupyter
```

NOTES :

Clean Hyper-V unused sapce after prunnning images and containers

```bash
Optimize-VHD -Path "C:\ProgramData\DockerDesktop\vm-data\DockerDesktop.vhdx" -Mode Quick
```

Ref : <https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes>

#### Purging All Unused or Dangling Images, Containers, Volumes, and Networks

Docker provides a single command that will clean up any resources — images, containers, volumes, and networks — that are dangling (not associated with a container):

```bash
docker system prune
```

To additionally remove any stopped containers and all unused images (not just dangling images), add the -a flag to the command:

```bash
docker system prune -a
```

List docker images

```bash
docker images -a
```

List docker containers

```bash
docker ps -a
```