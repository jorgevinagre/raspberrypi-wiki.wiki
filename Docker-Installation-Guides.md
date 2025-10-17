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

> Another example with Redis Insights [Set up Redis with RedisInsight using Docker](https://medium.com/@mahmud.ibrahim021/set-up-redis-with-redisinsight-using-docker-for-local-development-64b0c2aad4a7) is the original article

```yaml
services:
  redis:
    image: redis:latest
    container_name: redis
    restart: always
    ports:
      - '6379:6379'
    command: redis-server --save 60 1 --loglevel warning --requirepass pimylifeup
    volumes: 
      - ./redis-data:/data
    networks:
      - redis-network
    healthcheck:
          test:
            - CMD
            - redis-cli
            - ping
          retries: 3
          timeout: 5s
  redis-insight:
      image: redis/redisinsight:latest
      container_name: redis-insight
      restart: unless-stopped
      ports:
        - "5540:5540"
      volumes:
        - redis-insight-data:/data
      networks:
        - redis-network
      depends_on:
        - redis
volumes:
  redis-data:
    driver: local
  redis-insight-data:
    driver: local
networks:
  redis-network:
    driver: bridge
```

## Prometheus monitoring stack

[Prometheus monitoring stack setup guide](https://last9.io/blog/prometheus-with-docker-compose/) is the original article, it´s extensive but it works very well.

It sets up Prometheus, Grafana, cAdvisor and Alertmanager as a complete monitoring solution.

To also monitor RabbitMQ a few changes have to be made to Prometheus configuration file. We have to setup RabbitMQ as datasource.

[As stated in this article](https://blog.devops.dev/rabbitmq-monitoring-setup-with-prometheus-and-grafana-980f1f02bbe1) we have to add a new scrape job to prometheus.yaml

```yaml
scrape_configs:
  - job_name: 'rabbitmq'
    static_configs:
      - targets: ['<rabbitmq-service>:15692']
```

### The `<rabbitmq-service>`

Since RabbitMQ is on another container we have to find it´s IP address so that one container that speak to another.
To find de ip address of the container running RabbitMQ type

```bash
docker inspect container_ID
```

where container_ID is the RabbitMQ container ID that can be obtained in Portainer.

The output of this command is in json format. The value of the Gateway field is the container IP address.
