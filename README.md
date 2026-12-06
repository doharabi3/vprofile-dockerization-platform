# Enterprise Docker Infrastructure

A containerized multi-tier application infrastructure built with Docker Compose, focusing on service isolation, persistent storage, reverse proxy configuration, and container security.

## Architecture

```mermaid
flowchart TB
    User[Client / Browser]
    Nginx[Nginx Reverse Proxy]
    Tomcat[Tomcat Application]

    DB[(MariaDB)]
    Cache[(Memcached)]
    RabbitMQ[RabbitMQ]

    User -->|HTTP :80| Nginx
    Nginx -->|Application Requests| Tomcat

    Tomcat -->|Database Connection| DB
    Tomcat -->|Cache Requests| Cache
    Tomcat -->|Messaging| RabbitMQ
```

## Docker Services

| Service | Technology | Responsibility |
|---|---|---|
| Nginx | Nginx | Reverse proxy and external entry point |
| Tomcat | Apache Tomcat | Runs the Java web application |
| MariaDB | MariaDB | Relational database |
| Memcached | Memcached | In-memory caching |
| RabbitMQ | RabbitMQ | Message broker |

## Infrastructure Design

### Docker Networking

The infrastructure uses two separate Docker networks:

- **Frontend network:** Handles communication between the reverse proxy and application tier.
- **Backend network:** Provides internal communication between the application and supporting services.

This segmentation helps isolate backend services from direct external access.

### Persistent Storage

Named Docker volumes preserve important data across container recreation:

- `db_data` — MariaDB database files.
- `rabbitmq_data` — RabbitMQ persistent data.
- `uploads` — Application uploaded files.

### Security Configuration

The deployment includes container security and resource-control measures:

- Non-root container users where configured.
- Dropped Linux capabilities.
- Read-only root filesystems where configured.
- `no-new-privileges` security option.
- Resource limits.
- Health checks.
- Restart policies.
- Internal backend networking.
- Environment-based configuration.

## Prerequisites

- Linux environment.
- Docker Engine.
- Docker Compose V2 (2.20 or later).
- At least 4 GB RAM recommended.
- Available host port 80 (or configure another port).
- Internet connection for the initial image builds.

## Deployment

### 1. Clone the repository

```bash
git clone https://github.com/doharabi3/vprofile-dockerization-platform.git
cd vprofile-dockerization-platform
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and replace all placeholder passwords with strong values.

Do not commit `.env` to Git.

### 3. Build and start the infrastructure

```bash
docker compose up -d --build
```

### 4. Check container status

```bash
docker compose ps
```

### 5. Inspect application logs

```bash
docker compose logs --tail=100 tomcat
```

### 6. Access the application

Open the following URL in your browser:

```text
http://<SERVER-IP>/login
```

Registration page:

```text
http://<SERVER-IP>/registration
```

## Verification

Check service health:

```bash
docker compose ps
```

Inspect service logs:

```bash
docker compose logs --tail=100
```

Check Docker networks:

```bash
docker network ls
```

Check persistent volumes:

```bash
docker volume ls
```

## Stopping the Infrastructure

Stop and remove containers and Compose networks while preserving named volumes:

```bash
docker compose down
```

Start the infrastructure again:

```bash
docker compose up -d
```

**Warning:** The following command removes named volumes and permanently deletes their stored data:

```bash
docker compose down -v
```

Use it only when you intentionally want to remove persistent application data.

## Important Notes

- The application is exposed through Nginx; backend services are not intended to be accessed directly from outside the Docker networks.
- The deployment uses HTTP. HTTPS/TLS termination is not configured.
- Use strong credentials and keep `.env` private.
- Changing credentials in `.env` does not automatically update accounts in already-initialized database or RabbitMQ volumes.
- Built with a security-first approach, following containerization best practices for service isolation, access control, persistent storage, and runtime protection. The infrastructure can be further extended to meet production deployment requirements.
