# Docker & Docker Compose Cheat Sheet

## Docker Compose — Lifecycle Commands

### Start All Services
```bash
docker compose up -d                    # Start all services in detached mode
docker compose up -d --build            # Rebuild images before starting
docker compose up -d --force-recreate   # Force recreate containers even if config unchanged
```

### Stop All Services
```bash
docker compose down                     # Stop and remove containers + networks
docker compose down -v                  # Also remove named volumes
docker compose down --rmi all           # Also remove all images used by services
docker compose stop                     # Stop containers without removing them
```

### Start / Stop / Remove Specific Service
> **Important:** Use the **service name** (the key under `services:` in your `docker-compose.yml`), not the **container name** (set via `container_name:`).

```bash
# List all service names from your compose file
docker compose config --services

# Start a specific service
docker compose up -d <service_name>

# Stop and remove a specific service
docker compose down <service_name>

# Alternative: stop + remove in one command
docker compose rm -sf <service_name>         # -s = stop first, -f = no confirmation
docker compose rm -sf -v <service_name>      # also remove associated anonymous volumes

# Rebuild and recreate a specific service from scratch
docker compose up -d --build --force-recreate <service_name>
```

### Restart Services
```bash
docker compose restart                       # Restart all services
docker compose restart <service_name>        # Restart a specific service (no rebuild)
```

---

## Docker Compose — Inspection & Debugging

```bash
docker compose ps                            # List running compose services
docker compose ps -a                         # Include stopped services
docker compose logs                          # View logs from all services
docker compose logs -f <service_name>        # Follow (tail) logs for specific service
docker compose logs --tail=100 <service_name> # Last 100 lines
docker compose config                        # Validate and display resolved compose file
docker compose top                           # Display running processes per service
```

---

## Docker Containers

### List Containers
```bash
docker ps                                    # Running containers
docker ps -a                                 # All containers (including stopped)
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"  # Custom format
```

### Start / Stop / Remove
```bash
docker start <container>                     # Start a stopped container
docker stop <container>                      # Gracefully stop a running container
docker kill <container>                      # Force stop
docker rm <container>                        # Remove a stopped container
docker rm -f <container>                     # Force remove (stop + remove)
```

### Execute Commands Inside Container
```bash
docker exec -it <container> bash             # Interactive shell (bash)
docker exec -it <container> sh               # Interactive shell (sh — for Alpine images)
docker exec <container> <command>            # Run a single command
```

### Inspect & Debug
```bash
docker inspect <container>                   # Full JSON details
docker inspect -f '{{.State.Status}}' <container>  # Specific field
docker logs <container>                      # View logs
docker logs -f <container>                   # Follow logs
docker stats                                 # Live CPU/memory/network stats
docker top <container>                       # Running processes inside container
docker port <container>                      # List port mappings
docker diff <container>                      # Files changed since container started
```

### Copy Files
```bash
docker cp <container>:/path/to/file ./local  # Container → host
docker cp ./local/file <container>:/path/    # Host → container
```

---

## Docker Images

```bash
docker images                                # List local images
docker images -a                             # Include intermediate images
docker pull <image>:<tag>                    # Download an image
docker build -t <name>:<tag> .               # Build from Dockerfile
docker build --no-cache -t <name>:<tag> .    # Build without cache
docker tag <image> <new_name>:<tag>          # Tag an image
docker push <registry>/<image>:<tag>         # Push to registry
docker rmi <image>                           # Remove an image
docker image prune                           # Remove dangling images
docker image prune -a                        # Remove all unused images
docker history <image>                       # Show image layer history
```

---

## Docker Volumes

```bash
docker volume ls                             # List volumes
docker volume create <name>                  # Create a named volume
docker volume inspect <name>                 # Volume details
docker volume rm <name>                      # Remove a volume
docker volume prune                          # Remove all unused volumes
```

---

## Docker Networks

```bash
docker network ls                            # List networks
docker network create <name>                 # Create a network
docker network inspect <name>                # Network details & connected containers
docker network connect <network> <container> # Attach container to network
docker network disconnect <network> <container>
docker network rm <name>                     # Remove a network
docker network prune                         # Remove unused networks
```

---

## Cleanup & Maintenance

```bash
# Nuclear option — remove everything unused
docker system prune                          # Remove stopped containers, unused networks, dangling images
docker system prune -a                       # Also remove unused images (not just dangling)
docker system prune -a --volumes             # Also remove unused volumes

# Targeted cleanup
docker container prune                       # Remove all stopped containers
docker image prune -a                        # Remove all unused images
docker volume prune                          # Remove all unused volumes
docker network prune                         # Remove all unused networks

# Disk usage
docker system df                             # Show Docker disk usage
docker system df -v                          # Verbose — per-image/container/volume breakdown
```

---

## Useful Patterns

### Rebuild a single service from scratch (full reset)
```bash
docker compose rm -sf <service>              # Stop and remove
docker compose build --no-cache <service>    # Rebuild image without cache
docker compose up -d <service>               # Start fresh
```

### View environment variables inside a container
```bash
docker exec <container> env
```

### Wait for a container to be healthy
```bash
docker inspect --format='{{.State.Health.Status}}' <container>
```

### Export / Import containers and images
```bash
docker save -o image.tar <image>             # Save image to tar
docker load -i image.tar                     # Load image from tar
docker export <container> > container.tar    # Export container filesystem
docker import container.tar <new_image>      # Import as new image
```

### Run a one-off container
```bash
docker run --rm -it <image> bash             # Run, get shell, auto-remove on exit
docker run --rm -it -v $(pwd):/app <image> bash  # Mount current dir
```

---

## Quick Reference: Service Name vs Container Name

```yaml
# docker-compose.yml
services:
  kafka:                          # ← SERVICE NAME (use this with docker compose commands)
    image: confluentinc/cp-kafka
    container_name: kafka-ai-customer  # ← CONTAINER NAME (use with plain docker commands)
```

| Command | Uses |
|---------|------|
| `docker compose up/down/restart/logs` | **Service name** (`kafka`) |
| `docker exec/stop/logs/inspect` | **Container name** (`kafka-ai-customer`) |
