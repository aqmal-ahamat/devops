# Docker Terminology - Lecture 194

## SUMMARY
Docker terminology covers CLI, daemon, image, container, registry, Docker file, and Hub - all essential components for container management.

## Main Topics

### Docker CLI
**Docker CLI is the command line tool that acts as a remote control for Docker**. Users interact with Docker through CLI commands which send requests to the Docker daemon.

**Key Points:**
- **Doesn't directly handle images or containers** - only sends commands
- **Common commands**: docker build, docker pull, docker run, docker ps, docker push
- **Acts as interface** between user and Docker daemon
- **Example**: `docker build` sends build request to daemon

### Docker Daemon
**Docker Daemon is the brain of Docker and background service that manages everything Docker-related**. Continuously listens to CLI commands and executes them.

**Key Points:**
- **Manages containers, images, network, and storage**
- **Like factory assembly line** - does all the real work
- **Critical component**: If daemon stops, everything stops
- **Background service** that runs continuously

> **Important**: Docker daemon is the most critical component - if it stops, all running containers shut down.

### Docker Image
**Docker Image is the blueprint of container and read-only template**. Immutable snapshot that contains everything needed to run a container.

**Components of Docker Image:**
- **Base operating system** (Ubuntu, Alpine, etc.)
- **Application code and dependencies** (Python, Node.js, etc.)
- **Runtime configuration** (third-party libraries, tools)
- **Environment variables** and settings
- **Startup commands** (how to run the application)

**Key Properties:**
- **Immutable** - cannot modify directly
- **Read-only template** for creating containers
- **Required** to create containers

### Docker Container
**Docker Container is the running instance of Docker image**. Live instance in isolated environment where applications run.

**Key Points:**
- **Running instance of image** - not the image itself
- **Isolated environment** with own networking and processes
- **Multiple containers** can run on same VM while isolated
- **Created from images** using docker run command

### Docker Registry
**Docker Registry is central storage location for storing and distributing Docker images**. Online platform for image management.

**Types of Registries:**
- **Docker Hub** - default and widely used public registry
- **Google Container Registry** - Google's private registry
- **AWS Elastic Container Registry** - Amazon's registry
- **Azure Container Registry** - Microsoft's registry

**Operations:**
- **docker pull** - download images from registry
- **docker push** - upload images to registry

### Docker File
**Docker File is container specification and recipe for building images**. Text file with step-by-step instructions for creating Docker images.

**Common Docker File Instructions:**
```dockerfile
FROM node:18          # Base image
WORKDIR /app          # Working directory
COPY . /app           # Copy application code
RUN npm install       # Install dependencies
EXPOSE 3000           # Expose port
CMD ["node", "server.js"]  # Startup command
```

**Key Points:**
- **Defines image building process**
- **Contains all specifications** for container
- **Used by docker build command**

### Docker Hub
**Docker Hub is default and widely used public registry for Docker images**. Most popular platform for sharing and downloading Docker images.

**Features:**
- **Public registry** with millions of images
- **Free tier** for public repositories
- **Private repositories** available with paid plans
- **Integration** with Docker CLI

### Docker Commands - Practical Examples
**Essential Docker commands with practical usage:**

#### docker build
```bash
docker build .
```
**Purpose**: Creates image from Dockerfile specification

#### docker pull
```bash
docker pull nginx
```
**Purpose**: Fetches nginx image from Docker Hub registry

#### docker run (with options)
```bash
docker run -d -p 8080:80 --name my-nginx nginx
```
**Breakdown**:
- `-d` - detached mode (run in background)
- `-p 8080:80` - port mapping (host:container)
- `--name my-nginx` - custom container name
- `nginx` - image to use

#### docker ps
```bash
docker ps
```
**Purpose**: Lists all running containers

#### docker push
```bash
docker push username/repository:tag
```
**Purpose**: Publishes images to registry

## TOOLS
- **Docker CLI** - command-line interface for Docker
- **Docker Daemon** - background service managing Docker objects
- **docker build** - command to build images from Dockerfile
- **docker pull** - command to download images from registry
- **docker run** - command to create and start containers
- **docker ps** - command to list running containers
- **docker push** - command to upload images to registry
- **Docker Hub** - public registry for Docker images
- **Docker File** - specification file for building images
- **Docker Registry** - storage system for Docker images

## ONE-SENTENCE TAKEAWAY
Docker daemon is the brain that executes all CLI commands for container management.