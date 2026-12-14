# Docker Compose and Swarm deployment for a seven-service application

[Русская версия](README.ru.md)

A seven-service Java application deployed with local Docker Compose and on a three-node Docker Swarm with nginx and Portainer.

The Java source is School 21 starter material; the Docker, Compose, Swarm and nginx configuration is the implementation here. See [NOTICE](NOTICE).

Security note: the original public `elinorco/session-service:v3.0` image contains a leaked JWT private key. Do not use it; rotate the key and build your own images.

## Overview

Services: `session-service` 8081, `hotel-service` 8082, `booking-service` 8083, `payment-service` 8084, `loyalty-service` 8085, `report-service` 8086, `gateway-service` 8087.

| | Docker Compose | Docker Swarm |
|---|---|---|
| Hosts | One Docker host | `manager01`, `worker01`, `worker02` |
| Images | Built from `src/services` | Built and pushed from `src/services` |
| API entry point | Direct service ports | nginx on `:8000` |
| Additional UI | — | Portainer on `:8001` |
| Direct 8081/8087 | Open | Closed, ports are not published |

## Stack

| Layer | Components |
|---|---|
| Containers | Docker, Docker Compose, multi-stage Dockerfiles |
| Orchestration | Docker Swarm, three Debian VMs |
| Application | 7 Java services, PostgreSQL 15.1, RabbitMQ 3 |
| Proxy and UI | nginx, Portainer |
| Provisioning | Vagrant, libvirt/QEMU |
| Tests | newman/Postman end-to-end integration |

## Results

- Seven service images build from multi-stage Dockerfiles.
- session-service: 304 MB runtime image, 654 MB builder stage.
- Compose builds and starts the full stack; authentication requires a valid JWT pair.
- Swarm runs one manager and two workers, all `Ready`.
- nginx exposes the API on `:8000`; 8081 and 8087 are closed.
- Portainer runs on `manager01`; containers are distributed across all three nodes.
- newman: 5 requests, 5 assertions, 0 failures in the original Swarm run.

## Repository layout

```text
.
├── Vagrantfile
├── LICENSE
├── NOTICE
└── src
    ├── services
    ├── nginx
    ├── scripts
    ├── screenshots
    ├── docker-compose.yml
    ├── docker-compose.swarm.yml
    ├── application_tests.postman_collection.json
    └── REPORT.MD
```

## Quick start

### Prerequisites

- Docker with Compose for the local path.
- Linux host with `/dev/kvm` for the Swarm path.
- Vagrant and `vagrant-libvirt`.
- 6 CPU threads and 8 GB RAM: 2 vCPU each, `manager01` 2 GB, workers 3 GB each.
- A container registry for your own images.
- newman.

### Configure

- Replace `CHANGE_ME` JWT keys in `src/services/*/src/main/resources/application.properties` with a valid RSA pair.
- Set `IMAGE_REGISTRY` for the Swarm path.
- Set `VAGRANT_DOTFILE_PATH` if Vagrant stores dotfiles outside the project directory.

### Deploy with Docker Compose

```bash
cd src
docker compose up -d --build
docker compose ps
```

Run the collection:

```bash
newman run application_tests.postman_collection.json \
  --env-var API_HOST=http://localhost \
  --env-var USERS_PORT=8081 \
  --env-var GATEWAY_PORT=8087
```

### Deploy with Docker Swarm

Start the VMs:

```bash
vagrant up --no-parallel
vagrant status
vagrant ssh manager01 -c 'docker node ls'
```

Build and push your images:

```bash
export IMAGE_REGISTRY=registry.example.com/you
for svc in booking-service gateway-service hotel-service loyalty-service payment-service report-service session-service; do
  docker build -t "$IMAGE_REGISTRY/$svc:v3.0" "src/services/$svc"
  docker push "$IMAGE_REGISTRY/$svc:v3.0"
done
```

Upload the stack files:

```bash
vagrant ssh manager01 -c 'mkdir -p /vagrant/nginx /vagrant/services/database'
vagrant upload src/docker-compose.swarm.yml /vagrant/docker-compose.swarm.yml manager01
vagrant upload src/nginx/nginx.conf /vagrant/nginx/nginx.conf manager01
vagrant upload src/services/database/init.sql /vagrant/services/database/init.sql manager01
```

Deploy and test:

```bash
vagrant ssh manager01 -c 'cd /vagrant && IMAGE_REGISTRY=registry.example.com/you docker stack deploy -c docker-compose.swarm.yml do7'
newman run src/application_tests.postman_collection.json \
  --env-var API_HOST=http://localhost \
  --env-var USERS_PORT=8000 \
  --env-var GATEWAY_PORT=8000
```

The API is at `http://localhost:8000`; Portainer is at `http://localhost:8001`.

### Verify

```bash
docker compose ps
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/api/v1/gateway/hotels
vagrant ssh manager01 -c 'docker node ls'
vagrant ssh manager01 -c 'docker stack services do7'
```

### Reset

```bash
docker compose down
vagrant ssh manager01 -c 'docker stack rm do7'
vagrant destroy -f
```

## What was implemented

- Multi-stage Dockerfiles for seven Java services.
- Compose stack with application, PostgreSQL and RabbitMQ.
- Swarm stack with application, PostgreSQL, RabbitMQ, nginx and Portainer.
- nginx with two routes and Docker DNS resolution.
- Vagrantfile for three Debian VMs and idempotent Docker/Swarm scripts.
- Portainer pinned to `manager01` because its volume is node-local.

## Problems and solutions

| Problem | Cause | Fix |
|---|---|---|
| Docker warned about a secret in the image layer | `POSTGRES_PASSWORD` is set with `ENV` in the Dockerfile | Demo-only; pass database credentials at runtime in production |
| First newman run after deploy returned 502 and 500 | JVM services were still starting; Swarm ignores `depends_on` | Wait for readiness and rerun; the second run passed 5/5 |
| Worker provisioning could not find the manager SSH key | Vagrant dotfiles were outside the project directory | Set `VAGRANT_DOTFILE_PATH` to the actual dotfile directory |
| The stack needed `init.sql` on the manager | Compose configs resolve relative to the deployed stack file | Upload `init.sql` to `/vagrant/services/database/` before deploy |

## Screenshots

| | |
|---|---|
| ![Image build](src/screenshots/Pt1_build-1.png) | ![Image size](src/screenshots/Pt1_img-size.png) |
| ![Local stack](src/screenshots/Pt1_ps.png) | ![Local newman](src/screenshots/Pt1_postman2.png) |
| ![Swarm cluster](src/screenshots/Pt3_swarm-cluster.png) | ![nginx proxy](src/screenshots/Pt3_proxy.png) |
| ![Container distribution](src/screenshots/Pt3_distribution.png) | ![Portainer](src/screenshots/Pt3_portainer.png) |
| ![Swarm newman](src/screenshots/Pt3_newman.png) | |

The screenshots are from the original lab environment; image tags, paths and VM names there are historical.

## Limitations

- The Java source is School 21 starter material.
- Database and JWT values in the repository are placeholders or demo values.
- The public `elinorco/session-service:v3.0` image is unsafe; build your own.
- The Swarm stack expects `init.sql` at a fixed path on `manager01`.
- Portainer uses the `latest` tag.
- Lab environment, not a production deployment.

## Documentation

Detailed build log: [`src/REPORT.MD`](src/REPORT.MD) (Russian).

## License

MIT for the Docker, Compose, Swarm and nginx configuration. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
