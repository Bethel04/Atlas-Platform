# PROJECT ATLAS
## WEEK 10: DOCKER COMPOSE FUNDAMENTALS

**Student:** DevOps Engineering Training  
**Project:** Atlas  
**Practical Directory:** `~/Atlas-Platform1/compose-learning-lab`  
**Technology:** Docker, Docker Compose, Nginx, Alpine Linux and PostgreSQL 18

---

## 1. Introduction

Docker Compose is a tool used to define and manage multiple Docker containers through a single YAML configuration file.

Instead of creating and managing containers individually, Docker Compose allows multiple services, networks, volumes and environment variables to be configured in one place.

The objective of this practical was to understand how multiple containers work together in an application environment.

## 2. Learning Objectives

- Understand Docker Compose fundamentals.
- Configure multiple services using `compose.yaml`.
- Understand service-name DNS and container communication.
- Manage environment variables using `.env`.
- Configure PostgreSQL as a separate service.
- Understand persistent storage using named volumes.
- Validate and manage Docker Compose configurations.

## 3. Practical Environment

A separate learning directory was created to avoid interfering with existing Atlas application infrastructure.

```bash
mkdir -p ~/Atlas-Platform1/compose-learning-lab
cd ~/Atlas-Platform1/compose-learning-lab
```

The following services were configured:

| Service | Image | Purpose |
|---|---|---|
| web | nginx:alpine | Web server |
| client | alpine | Testing container communication |
| db | postgres:18 | Database service |

## 4. Docker Compose Configuration

The `compose.yaml` file was created to define the services.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  client:
    image: alpine
    command: ["sleep", "infinity"]
    environment:
      APP_NAME: ${APP_NAME}
      APP_ENV: ${APP_ENV}

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql

volumes:
  postgres_data:
```

### Explanation

- `services`: Defines the containers managed by Compose.
- `image`: Specifies the Docker image used by each service.
- `ports`: Maps a host port to a container port.
- `command`: Specifies the command executed inside a container.
- `environment`: Supplies environment variables to a service.
- `volumes`: Defines persistent storage.
- `postgres_data`: A named Docker volume used by PostgreSQL.

## 5. Environment Variables

A `.env` file was created to store configuration values separately from the Compose file.

Example:

```env
APP_NAME=AtlasLearning
APP_ENV=development

POSTGRES_DB=atlas_learning
POSTGRES_USER=atlas_user
POSTGRES_PASSWORD=[practice password stored locally]
```

The `.env` file was added to `.gitignore` to prevent accidental Git commits.

The ignore rule was verified using:

```bash
git check-ignore -v .env
```

## 6. Configuration Validation

Before starting the services, the configuration was validated:

```bash
docker compose config
```

The command successfully displayed the resolved configuration, confirming that Compose could interpret the YAML file and load the environment variables.

## 7. Starting and Managing Services

The Nginx and Alpine services were started using:

```bash
docker compose up -d
```

The running services were inspected with:

```bash
docker compose ps
```

The PostgreSQL service was subsequently started with:

```bash
docker compose up -d db
```

The PostgreSQL container was confirmed running.

## 8. Container Communication

The Alpine client successfully communicated with the Nginx service using:

```bash
docker compose exec client sh
```

Inside the client container:

```bash
wget -qO- http://web:80
```

The command returned the Nginx welcome page.

This demonstrated that services within the Compose network can communicate using their service names.

## 9. PostgreSQL Configuration and Storage

PostgreSQL was configured as an independent service.

The database configuration included:

- Database name: `atlas_learning`
- Database user: `atlas_user`
- Internal PostgreSQL port: `5432`
- Image: `postgres:18`

A named volume called `postgres_data` was configured to preserve database files beyond the lifetime of the database container.

The PostgreSQL readiness check was performed using:

```bash
docker compose exec db pg_isready -U atlas_user -d atlas_learning
```

The database was also accessed using:

```bash
docker compose exec db psql -U atlas_user -d atlas_learning
```

Inside PostgreSQL:

```sql
\conninfo
```

To exit:

```sql
\q
```

## 10. Challenges Encountered

During the practical, the following challenges occurred:

1. YAML indentation and configuration errors.
2. Incorrect use of `volume` instead of `volumes`.
3. Temporary Docker Hub DNS resolution failure.
4. Attempting to use `bash` inside Alpine, which does not include Bash by default.
5. Understanding the difference between host localhost and container service-name communication.

These challenges were resolved through troubleshooting and configuration corrections where verified.

## 11. Commands Practised

```bash
docker compose config
docker compose up -d
docker compose up -d db
docker compose ps
docker compose exec client sh
docker compose exec db pg_isready -U atlas_user -d atlas_learning
docker compose exec db psql -U atlas_user -d atlas_learning
docker compose down
docker images
```

## 12. Current Progress and Outstanding Work

**Completed and verified:**
- Created an isolated Docker Compose learning directory.
- Configured Nginx and Alpine services.
- Tested Nginx access through the client container.
- Configured environment variables.
- Added `.env` to `.gitignore`.
- Validated the Compose configuration.
- Configured PostgreSQL 18.
- Declared a named PostgreSQL volume.
- Started PostgreSQL and verified database readiness.
- Accessed the PostgreSQL database.
