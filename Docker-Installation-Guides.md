# Docker Installation Guides

## Portainer

[Portainer installation guide for Raspberry Pi](https://pimylifeup.com/raspberry-pi-portainer/) is the original article

### TLDR - Portainer

#### Update package list and packages

```bash
sudo apt update
sudo apt upgrade
```

#### Install Portainer

```bash
docker pull portainer/portainer-ce:latest
```

#### Create Volume

```bash
docker volume create portainer_data
```

#### Start Container

```bash
docker run -d -p 8000:8000 -p 9443:9443 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

_**Portainer is accessible at https://[PIIPADDRESS]:9443**_

## RabbitMQ

[RabbitMQ installation guide for Raspberry Pi](https://pimylifeup.com/docker-rabbitmq/) is the original article

### TLDR - RabbitMQ

#### Create rabbitmq directory

```bash
sudo mkdir -p /opt/stacks/rabbitmq
```

#### Cd into rabbitmq dir

```bash
cd /opt/stacks/rabbitmq
```

#### Create rabbitmq yaml file

```bash
sudo nano compose.yaml
```

#### RabbitMQ compose file

```yaml
services:
  rabbitmq:
    container_name: rabbitmq
    image: rabbitmq:management
    ports: 
      - 5672:5672
      - 15672:15672 #Remove if not using management
    volumes:
      - ./data/:/var/lib/rabbitmq/
      - ./log/:/var/log/rabbitmq
    restart: unless-stopped
```

#### Starting up the RabbitMQ Docker Container

```bash
docker compose up -d
```

_**RabbitMQ is accessible at https://[PIIPADDRESS]:15672**_

### Prometheus Support

Enable Prometheus metrics support [as stated in this article](https://medium.com/redbus-in/application-monitoring-of-rabbitmq-with-prometheus-and-grafana-72cd6b1c6caf)

#### Container bash

```bash
sudo docker exec -it rabbitmq bash
```

#### Enable Prometheus plugin

```bash
rabbitmq-plugins enable rabbitmq_prometheus
```

#### Confirm metrics endpoint

```bash
curl -s localhost:15692/metrics | head -n 3
```

#### Changes to compose file

Since RabbitMQ exposes metrics on a dedicated port **15692** we have expose it in the compose.yaml file, ports section.

```yaml
services:
  rabbitmq:
    container_name: rabbitmq
    image: rabbitmq:management
    ports: 
      - 5672:5672
      - 15672:15672 # Remove if not using management
      - 15692:15692 # Metrics
    volumes:
      - ./data/:/var/lib/rabbitmq/
      - ./log/:/var/log/rabbitmq
    restart: unless-stopped
```

## Redis

[Redis installation guide for Raspberry Pi](https://pimylifeup.com/redis-docker/) is the original article

### TLDR - Redis

#### Create redis directory

```bash
sudo mkdir -p /opt/stacks/redis
```

#### Cd into redis dir

```bash
cd /opt/stacks/redis
```

#### Create redis yaml file

```bash
sudo nano compose.yaml
```

#### Redis compose file

```yaml
services:
  redis:
    image: redis:<VERSION>
    restart: always
    ports:
      - '6379:6379'
    command: redis-server --save <SECONDS> 1 --loglevel warning --requirepass <PASSWORD>
    volumes: 
      - ./data:/data
```

Example

```yaml
services:
  redis:
    image: redis:7.4
    restart: always
    ports:
      - '6379:6379'
    command: redis-server --save 60 1 --loglevel warning --requirepass pimylifeup
    volumes: 
      - ./data:/data
```

#### Starting up the Redis Docker Container

```bash
docker compose up -d
```
