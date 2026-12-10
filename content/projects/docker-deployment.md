---
title: "Sports Card API Deployment"
date: 2026-12-09
description: "Deploying my Sports Card API with Docker and NGINX"
draft: false
---

## About My Deployment

In Project 1, I deployed my Sports Card API using NGINX, PHP-FPM, and MySQL on Ubuntu. In Project 2, I use Docker to run all three services.

## The Three Containers

| Container | Purpose |
|---|---|
| nginx | Receives HTTP requests on port 8000 through port mapping |
| php | Runs the Laravel application using PHP-FPM |
| mysql | Stores player and card information |

My project uses Laravel 13, PHP 8.4, and MySQL 8.0.

## Starting the API

Docker and Docker Compose must be installed before running the setup script.

From the project folder, run:

```bash
cd code
bash setup.sh
```

## What setup.sh Does

1. Checks that Docker and Docker Compose are installed.
2. Creates the environment file using env.example.
3. Builds the Docker images and creates the Laravel project.
4. Configures the Laravel database settings.
5. Installs Sanctum and copies my API files.
6. Starts the three containers and waits for MySQL.
7. Runs the migrations and seeders.
8. Checks that the API responds.

The script can also be run again on the running containers.

## Checking the Deployment

```bash
docker compose ps

curl -H "Accept: application/json" http://localhost:8000/api/players

curl -H "Accept: application/json" http://localhost:8000/api/cards
```

## Deployment Screenshot

![Running Docker containers and Sports Card API responses](/images/docker-ps.png)

The screenshot shows all three containers running and MySQL marked as healthy. Both API requests return JSON responses through NGINX.

## Testing the API

Run the command line tests from the code folder:

```bash
bash test_curl.sh
```

The browser test client is available at:

http://localhost:8000/test_client.html

Both test clients finished with 28 passed and 0 failed.

## Stopping the Containers

```bash
docker compose down
```

This stops the containers but keeps the database.

## Resetting the Database

```bash
docker compose down -v
bash setup.sh
```

The -v option removes the database volume and deletes its saved data.

## Course References

- [Module 3 Docker Examples](https://github.com/nkuase/ase230/tree/main/module3/code/1_Docker)
- [Module 2 Laravel Examples](https://github.com/nkuase/ase230/tree/main/module2/code/1_Laravel)

I adapted the course examples to work with my Sports Card API.
