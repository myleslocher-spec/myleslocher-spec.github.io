---
title: "Deploying the API with Docker and NGINX"
date: 2026-12-11
description: "One command builds and starts Laravel, NGINX, and MySQL in Docker"
draft: false
---

In Project 1, my Events and Venues REST API ran behind NGINX on one computer, and every step was typed by hand.
In Project 2, one command builds and starts the whole stack in Docker.

## The Three Containers

```
Browser :8000 -> nginx :80 -> php (PHP-FPM) :9000 -> mysql :3306
```

| Service | Role |
|---|---|
| `nginx` | Web server; serves the Laravel `public/` folder and forwards PHP requests |
| `php` | PHP-FPM; runs the Laravel application |
| `mysql` | Database; its data is kept in a named volume |

## Start Everything with One Command

Requirements: Docker Desktop. Windows: run the commands from WSL2.

```bash
cd code
bash setup.sh
```

## What `setup.sh` Does

1. Checks that Docker and Docker Compose are available.
2. Copies `env.example` to `code/.env` if it does not already exist so Docker Compose can read the MySQL settings.
3. Builds the images and creates the Laravel project.
4. Writes the Laravel `.env` file, installs dependencies, and generates the app key if needed.
5. Installs Sanctum if needed and copies my own files from `api-src/`.
6. Starts the three containers and waits until MySQL is healthy and nginx and php are running.
7. Runs the migrations and seeders.
8. Prints the API URL and how to stop the stack.

The script can be run again safely. It stops with an error if any step fails.

## Check That It Works

```bash
docker compose ps
curl -i -H "Accept: application/json" http://localhost:8000/api/venues
```

![Running containers and an API response](/images/docker-deployment.png)

## Stop and Reset

```bash
docker compose down        # stop; the database is kept
docker compose down -v     # stop and DELETE the database
```

## Common Problems

| Symptom | Check |
|---|---|
| Port 8000 already in use | Stop the other service using port 8000 |
| Containers do not become healthy | `docker compose logs mysql php nginx` |
| `502 Bad Gateway` | Check whether the `php` container is running and check its logs |
| Start over completely | `docker compose down -v`, delete `code/laravel/`, run `bash setup.sh` |
