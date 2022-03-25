# Push your first image to a private Docker container registry using the Docker CLI

[Source][1]

## Log in to a registry

```bash
az acr login --name myregistry
```

or

```bash
docker login myregistry.azurecr.io
```

## Pull the official Nginx image

```bash
docker pull nginx
```

## Run the container locally

```bash
docker run -it --rm -p 8080:80 nginx
```

## Create an alias of the image

```bash
docker tag nginx myregistry.azurecr.io/samples/nginx
```

## Push the image to your registry

```bash
docker push myregistry.azurecr.io/samples/nginx
```

## Start the Nginx container

```bash
docker run -it --rm -p 8080:80 myregistry.azurecr.io/samples/nginx
```

## Remove the image (optional)

If you no longer need the Nginx image, you can delete it locally with the docker rmi command.

```bash
docker rmi myregistry.azurecr.io/samples/nginx
```

To remove images from your Azure container registry, you can use the Azure CLI command az acr repository delete. For example, the following command deletes the manifest referenced by the samples/nginx:latest tag, any unique layer data, and all other tags referencing the manifest.

```bash
az acr repository delete --name myregistry --image samples/nginx:latest
```

Purge disk space after deleting containers in docker for windows

```bash
Optimize-VHD -Path "C:\ProgramData\DockerDesktop\vm-data\DockerDesktop.vhdx" -Mode Quick
```

Prune images

```bash
docker image prune
```

Prune containers

```bash
docker container prune
```

Prune docker

```bash
docker system prune
```

  [1]: https://docs.microsoft.com/en-gb/azure/container-registry/container-registry-get-started-docker-cli?source=docs
