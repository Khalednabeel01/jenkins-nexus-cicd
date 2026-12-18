# DevOps Articles Platform

A containerized full-stack article management application with a Node.js API, Redis caching, MySQL persistence, Nginx routing, Jenkins CI/CD, and a Nexus Docker registry.

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D33833?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Cache-Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Jenkins CI/CD](#jenkins-cicd)
- [API Reference](#api-reference)
- [Docker Operations](#docker-operations)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This project demonstrates a practical DevOps workflow for deploying a small articles application. It separates the application into a frontend, API backend, database, cache, reverse proxy, and CI/CD infrastructure.

The backend reads articles from Redis when cached data is available. On a cache miss, it queries MySQL, stores the result in Redis for five minutes, and returns it to the frontend.

---

## Architecture

```text
Browser
   |
   | HTTP :80
   v
Nginx (reverse proxy)
   |
   +--> /             --> Frontend container
   |
   +--> /api/*        --> Backend container :3000
                              |
                              +--> Redis :6379
                              |
                              +--> MySQL :3306

Jenkins --> Docker Build --> Nexus Registry --> Docker Compose Deployment
```

The infrastructure services and application services run on Docker networks:

- `devops-net` connects Jenkins, Nexus, Nginx, and the application frontend.
- `app-net` connects the backend, MySQL, and Redis.
- The frontend connects to both networks so it can serve users and proxy API traffic.

---

## Features

- Arabic RTL article management interface
- REST API for article retrieval and creation
- Redis caching with automatic cache invalidation after article creation
- Persistent MySQL storage using a named Docker volume
- Automatic database initialization and seed article
- Nginx reverse proxy and static frontend serving
- Docker multi-container deployment
- Jenkins pipeline for build, push, deployment, and verification
- Docker image publishing through Nexus Registry
- Container health checks for MySQL and the backend

---

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js 20, Express |
| Database | MySQL 8.0 |
| Cache | Redis 7 |
| Web Server | Nginx Alpine |
| Containers | Docker, Docker Compose |
| CI/CD | Jenkins LTS with JDK 17 |
| Artifact Registry | Sonatype Nexus Repository |

---

## Project Structure

```text
.
├── backend/
│   ├── Dockerfile
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── nginx.conf
├── db/
│   ├── Dockerfile
│   └── init.sql
├── infra/
│   ├── docker-compose.yaml
│   └── jenkins/
│       └── Dockerfile
├── nginx/
│   └── conf.d/
│       └── app.conf
├── docker-compose.yaml
├── Jenkinsfile
├── .env.example
└── .gitignore
```

---

## Prerequisites

- Docker Engine 24 or newer
- Docker Compose v2
- A Linux host or WSL 2 environment
- Git
- Ports `80`, `8080`, `8081`, and `8083` available
- Jenkins and Nexus credentials for the CI/CD deployment

> The application Compose file uses a prebuilt image registry. The Jenkins pipeline is the intended deployment path. For local image development, build the three application images before starting the application stack.

---

## Quick Start

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd devops-assessment
```

### 2. Create the shared Docker network

The infrastructure stack creates this network automatically:

```bash
docker compose -f infra/docker-compose.yaml up -d --build
```

After startup, the infrastructure services are available at:

| Service | URL |
|---|---|
| Jenkins | http://localhost:8080 |
| Nexus | http://localhost:8081 |
| Docker Registry | http://localhost:8083 |
| Public Nginx entry point | http://localhost |

### 3. Configure environment variables

```bash
cp .env.example .env
```

Replace the example passwords before starting the application:

```dotenv
DB_NAME=articles_db
DB_USER=appuser
DB_PASSWORD=replace-with-a-strong-password
DB_ROOT_PASSWORD=replace-with-a-strong-root-password
REGISTRY=localhost:8083
IMAGE_TAG=latest
```

Docker Compose does not load `.env.example` automatically. Use `.env` or export the variables in the shell.

### 4. Build application images locally

```bash
docker build -t localhost:8083/myapp-db:latest ./db
docker build -t localhost:8083/myapp-backend:latest ./backend
docker build -t localhost:8083/myapp-frontend:latest ./frontend
```

If a local registry requires insecure HTTP access, configure Docker to trust `localhost:8083` according to your Docker installation. Registry authentication is not required for local image pulling unless Nexus is configured that way.

### 5. Start the application

```bash
docker compose up -d
```

Wait for the containers to become healthy, then open:

- Application: http://localhost
- Health check: http://localhost/api/health
- Articles API: http://localhost/api/articles

---

## Environment Variables

### Application database variables

| Variable | Required | Default | Description |
|---|---:|---|---|
| `DB_NAME` | No | `articles_db` | MySQL database name |
| `DB_USER` | No | `appuser` | Application database user |
| `DB_PASSWORD` | Yes | None | Application database password |
| `DB_ROOT_PASSWORD` | Yes | None | MySQL root password |
| `REGISTRY` | No | `localhost:8083` | Docker image registry |
| `IMAGE_TAG` | No | `latest` | Docker image tag |

### Backend runtime variables

| Variable | Required | Default | Description |
|---|---:|---|---|
| `PORT` | No | `3000` | Express listening port |
| `DB_HOST` | No | `localhost` | MySQL host |
| `DB_PORT` | No | `3306` | MySQL port |
| `DB_NAME` | No | `db` | MySQL database name |
| `DB_USER` | No | `user` | MySQL username |
| `DB_PASSWORD` | No | `pass` | MySQL password |
| `REDIS_HOST` | No | `localhost` | Redis host |
| `REDIS_PORT` | No | `6379` | Redis port |

---

## Jenkins CI/CD

The Jenkins pipeline performs:

1. Source checkout
2. Backend dependency installation and JavaScript syntax validation
3. Docker image builds for `db`, `backend`, and `frontend`
4. Docker login to Nexus
5. Image publication with the build number and `latest` tags
6. Docker Compose deployment
7. HTTP health and API verification

### Required Jenkins credentials

Configure these credentials in Jenkins:

| Jenkins credential ID | Type | Purpose |
|---|---|---|
| `nexus-creds` | Username with password | Docker registry login |
| `db-password` | Secret text | Application database password |
| `db-root-password` | Secret text | MySQL root password |

The pipeline uses `localhost:8083` as the registry and `myapp` as the Compose project name. Update `REGISTRY` in `Jenkinsfile` and `docker-compose.yaml` if your registry address differs.

### Docker access

The Jenkins container is started as `root`, includes the Docker CLI and Compose plugin, and mounts `/var/run/docker.sock`. Docker socket access grants Jenkins host-level privileges and should be restricted to trusted administrators.

---

## API Reference

Base path: `/api`

### Health check

```http
GET /api/health
```

Example response:

```json
{
  "status": "ok"
}
```

### List articles

```http
GET /api/articles
```

Example response:

```json
{
  "source": "mysql",
  "count": 1,
  "message": "Data from database (MySQL)",
  "data": [
    {
      "id": 1,
      "title": "Hello from CI/CD",
      "description": "This article was seeded by the database image built in Jenkins.",
      "created_at": "2026-01-01T00:00:00.000Z"
    }
  ]
}
```

The `source` field is `redis` when the response comes from cache and `mysql` when it comes from the database.

### Create an article

```http
POST /api/articles
Content-Type: application/json

{
  "title": "My article",
  "description": "Article description"
}
```

Successful response:

- Status: `201 Created`
- Redis cache key `articles:all` is invalidated after insertion

Validation error:

- Status: `400 Bad Request`
- Returned when `title` or `description` is missing

---

## Docker Operations

### Start infrastructure

```bash
docker compose -f infra/docker-compose.yaml up -d --build
```

### Start application

```bash
docker compose up -d
```

### View status

```bash
docker compose ps
docker compose -f infra/docker-compose.yaml ps
```

### View logs

```bash
docker compose logs -f
docker compose logs -f backend
docker compose logs -f mysql
docker compose logs -f redis
```

### Restart the application

```bash
docker compose restart
```

### Rebuild and replace containers

```bash
docker compose up -d --build --force-recreate
```

### Stop application containers

```bash
docker compose down
```

### Stop infrastructure containers

```bash
docker compose -f infra/docker-compose.yaml down
```

The `mysql_data` and Nexus/Jenkins named volumes preserve data across container recreation.

---

## Troubleshooting

### `network devops-net declared as external, but could not be found`

Start or recreate the infrastructure stack first:

```bash
docker compose -f infra/docker-compose.yaml up -d
```

### `DB_PASSWORD is required`

Create `.env` from `.env.example` and set `DB_PASSWORD` and `DB_ROOT_PASSWORD`.

### Backend keeps waiting for MySQL

Check database logs and health:

```bash
docker compose logs mysql
docker compose ps mysql
```

Confirm that the configured database user has access to `DB_NAME`.

### Articles are unavailable while Redis is down

Redis failures are non-fatal. The backend retries the Redis connection and continues querying MySQL with caching disabled.

### Nexus Registry connection fails

Confirm Nexus and Docker Registry ports are running, and configure Docker/Jenkins credentials for `localhost:8083` if Nexus requires authentication.

### Frontend cannot reach the API

Confirm that all containers are on `devops-net` and `app-net` as defined in `docker-compose.yaml`, and verify:

```bash
curl http://localhost/api/health
docker compose logs frontend backend
```

---

## Security Notes

- Never commit real database passwords or registry credentials.
- `.env` is excluded by `.gitignore`.
- Change the example passwords before deployment.
- Restrict access to Jenkins, Nexus, Docker socket, and the host port `80`.
- The current frontend sends an unused API-key header. There is no API-key validation in `server.js`.
- The current backend is not designed as a public, internet-facing service; add authentication, TLS, input validation, rate limiting, and managed secrets before production use.

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make your changes and test the Docker Compose stack.
4. Open a pull request describing the problem, implementation, and verification.

Please keep changes scoped, do not commit generated dependencies or secrets, and validate Compose files before opening a pull request.

---

## License

No license file is currently included in this repository. Add a `LICENSE` file before publishing if you want to grant reuse permissions; otherwise, contributors and users should assume that the source is subject to the repository owner's copyright.
