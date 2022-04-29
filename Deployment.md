# [WIP] InfluenceMap

## Kongisberg and WebApp

## [ElasticSearch](https://www.elastic.co/) 

## [Kibana](https://www.elastic.co/kibana/) 

## UpdateTask

# Management

## [Portainer](https://www.portainer.io/)

Portainer is a Universal Container Management System for Kubernetes, Docker/Swarm, and Nomad that simplifies container operations so you can deliver software to more places, faster

### Steps

```shell
sudo docker run -d \
    -p 8010:9000 \
    --restart=unless-stopped \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    --name portainer \
    portainer/portainer-ce
```

## [WatchTower](https://github.com/containrrr/watchtower)

With watchtower you can update the running version of your containerized app simply by pushing a new image to the Docker Hub or your own image registry.

Watchtower will pull down your new image, gracefully shut down your existing container and restart it with the same options that were used when it was deployed initially.

### Steps

```shell
sudo docker run -d \
    --name watchtower \
    -v /var/run/docker.sock:/var/run/docker.sock \
    --restart=unless-stopped \
    containrrr/watchtower \
    --cleanup \
    --interval 86400 \
    netdata portainer umami uptime-kuma watchtower
```

- **--cleanup**: Cleanup old containers and images
- **--interval**: Interval in seconds to check for new images, 86400 = 1 day
- **netdata portainer umami uptime-kuma watchtower**: List of container names to watch

### One-time run

```shell
sudo docker run --rm \
    -v /var/run/docker.sock:/var/run/docker.sock \
    containrrr/watchtower \
    --run-once \
    --cleanup \
    netdata portainer umami uptime-kuma watchtower
```

- **--rm**: Remove container after run
- **--run-once**: Run once and exit

# Monitoring

## [NetData](https://www.netdata.cloud/)

Architected for speed.
Automated for easy.
Monitoring and troubleshooting, transformed.
Slash your time to detect, troubleshoot and resolve infrastructure performance problems. With the permanently free, zero-configuration tool that makes infrastructure monitoring and troubleshooting dramatically easier for both experts and beginners.

### Steps

```shell
sudo docker run -d \
    --name=netdata \
    --restart=unless-stopped \
    -p 8011:19999 \
    -v /var/run/docker.sock:/var/run/docker.sock:ro \
    -v /etc/passwd:/host/etc/passwd:ro \
    -v /etc/group:/host/etc/group:ro \
    -v /proc:/host/proc:ro \
    -v /sys:/host/sys:ro \
    -v /etc/os-release:/host/etc/os-release:ro \
    --cap-add SYS_PTRACE \
    --security-opt apparmor=unconfined \
    netdata/netdata
```

## [Uptime-Kuma](https://github.com/louislam/uptime-kuma)

It is a self-hosted monitoring tool like "Uptime Robot".

### Steps

```shell
sudo docker run -d \
    --name uptime-kuma \
    --restart=unless-stopped \
    -p 8012:3001 \
    -v kuma_data:/app/data \
    louislam/uptime-kuma:1
```

## [Umami](https://github.com/mikecao/umami)

Umami is a simple, fast, privacy-focused alternative to Google Analytics.

### Steps

**Create a folder**

```shell
mkdir umami
cd umami
```

**Get init SQL script**

```bash
wget https://raw.githubusercontent.com/mikecao/umami/master/sql/schema.postgresql.sql
```

**Create an .env file**

```env
HASH_SALT=replace-me-with-a-random-string
POSTGRES_PASSWORD=replace-me-with-a-password
```

**Create a docker-compose.yaml file**

```yaml
version: "3"
services:
  umami:
    image: ghcr.io/mikecao/umami:postgresql-latest
    ports:
      - "8013:3000"
    environment:
      DATABASE_URL: postgresql://umami:${POSTGRES_PASSWORD}@db:5432/umami
      DATABASE_TYPE: postgresql
    depends_on:
      - db
    restart: unless-stopped
  db:
    image: postgres:12-alpine
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - ./schema.postgresql.sql:/docker-entrypoint-initdb.d/schema.postgresql.sql:ro
      - db_data:/var/lib/postgresql/data
    restart: unless-stopped
volumes:
  db_data:
```

**Run**

```shell
sudo docker compose -p umami up -d
```

### Tips

|          |       |
| :------: | :---: |
| username | admin |
| password | umami |
