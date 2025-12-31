# Docker Architecture - Lecture 193

## SUMMARY
Docker architecture follows client-server model with Docker client, host, and registry components working together to manage containers through the Docker daemon.

## Main Topics

### Docker Architecture Overview

![[Pasted image 20251227222702.png]]

Docker follows **client-server model** where three main components work together to manage containers:
- **Docker Client** - user interaction point
- **Docker Host** - where containers run
- **Docker Registry** - for storing and sharing images

> **Key Purpose**: Understanding Docker architecture is crucial for debugging when something doesn't work - you need to know which component isn't working.

### Docker Client
**Docker Client is where users interact with Docker** using CLI commands. Think of it as a **remote control for Docker**.

**Common Docker CLI Commands:**
- `docker build` - build images from Dockerfile
- `docker run` - create and run containers
- `docker pull` - download images from registry

**How it works**: When you run any docker command, the client sends the request to the Docker daemon on the Docker host.

### Docker Registry
**Docker Registry is an online platform for storing and sharing Docker images**. Think of it as an **app store for Docker images**.

**Key Features:**
- **Hub.docker.com** - most popular public registry
- **docker pull** - download images from registry
- **docker push** - upload images to registry
- **Repository** - collection of related images

**Example**: `docker pull nginx` downloads nginx image from Docker Hub registry.

### Docker Host
**Docker Host is the actual machine where Docker Engine runs and containers get created**. This can be:
- **Local machine** - your development computer
- **Remote machine** - server or cloud instance

**Key Point**: All Docker operations happen on the Docker host through the Docker daemon.

### Docker Daemon
**Docker Daemon is the brain of Docker that controls everything on the Docker host**. Also called:
- **docker d** - the daemon process
- **Docker Engine** - the complete Docker system

**Responsibilities**: Performs all heavy lifting operations including building images, creating containers, starting containers, stopping containers, and removing containers.

### Docker Daemon - Image Building
When users run `docker build` command:
1. **Docker daemon receives the request** from Docker client
2. **Creates immutable snapshot images** from Dockerfile specification
3. **Stores images locally** on the Docker host
4. **Images are read-only** - cannot be modified directly

> **Important**: Docker images are immutable snapshots. To update an image, you must modify the Dockerfile and rebuild.

### Docker Daemon - Container Management
When users run `docker run` command:
1. **Docker daemon creates container** from the specified image
2. **Uses host OS kernel** for container operation
3. **Isolates containers completely** using namespace and cgroup technologies
4. **Manages container lifecycle** (start, stop, pause, remove)

**Isolation Technologies**:
- **Namespace** - isolates resources like processes, networks
- **cgroup** - controls resource allocation and limits

## TOOLS
- **Docker CLI** - command-line interface for interacting with Docker
- **docker build** - command to build Docker images from Dockerfile
- **docker run** - command to create and start Docker containers
- **docker pull** - command to download images from Docker registry
- **docker push** - command to upload images to Docker registry
- **Docker Daemon (docker d)** - background service that manages Docker objects
- **Docker Engine** - complete Docker system including daemon, CLI, and API
- **Docker Hub** - cloud-based registry service for Docker images
- **Namespace** - Linux kernel feature for resource isolation
- **cgroup** - Linux kernel feature for resource control and limiting

## ONE-SENTENCE TAKEAWAY
Docker daemon is the brain that controls all container operations through client-server architecture.