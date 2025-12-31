# Docker Introduction - Lecture 192

## SUMMARY
Docker is a containerization platform that packages applications with dependencies into portable images for universal deployment across environments.

## Main Topics

### Container Special Features
Containers are **lightweight, isolated, and portable packages** that include:
- **Application code** - the actual software that needs to be run
- **Application dependencies** - libraries, framework, and runtime environment required
- **Minimum operating system components** - just necessary system files
- **Host machine dependencies** - relies on host machine OS, kernel drivers, and resource control

### Container Lifecycle
The container creation process follows three main steps:
1. **Write container specification** - define how container should behave
2. **Build container image** - create self-contained image from specification
3. **Run container from image** - start container using container runtime

### Docker Definition
**Docker is a containerization platform** that helps us package applications with all dependencies into isolated environments called **container images**. Once the image is ready, applications can be deployed anywhere without worrying about compatibility issues.

> **Analogy**: Think Docker as a universal shipping container for applications - just like shipping containers transport goods anywhere, Docker containers transport applications anywhere and work out of the box.

### Docker Workflow
The Docker-specific workflow includes:
1. **Create Dockerfile** - write container specification in Docker file format
2. **Build Docker image** - use `docker build` command to create image
3. **Run container** - use `docker run` command to start container
![[Pasted image 20251226111356.png]]
### Docker Lifecycle
Detailed Docker container management process:
1. **Create Docker specification** - write Dockerfile
2. **Build image** - create Docker image from specification
3. **Create container** - use `docker create` command
4. **Start container** - use `docker start` command
5. **Pause/Unpause** - manage container state with `docker pause`/`docker unpause`
6. **Stop** - use `docker stop` command
7. **Delete** - use `docker rm` command to remove container

**Note**: `docker run` combines create and start steps in one command.

![[Pasted image 20251226112641.png]]

### Dockerfile Structure
A typical Dockerfile includes four key components:
```dockerfile
# 1. Base Image
FROM python:3.9

# 2. Working Directory
WORKDIR /app

# 3. Application Code
COPY . /app

# 4. Dependencies and Run Command
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

### Docker Commands
**Essential Docker commands:**
- `docker build` - creates Docker image from Dockerfile
- `docker run` - creates and starts container (combines create + start)
- `docker create` - creates container without starting
- `docker start` - starts existing container
- `docker stop` - stops running container
- `docker pause`/`docker unpause` - manages container execution state
- `docker rm` - deletes stopped container

## TOOLS
- **Docker Platform** - containerization platform for creating and managing containers
- **Dockerfile** - text document containing container specification and commands
- **docker build** - command to build Docker images from Dockerfile
- **docker run** - command to create and start Docker containers
- **docker create** - command to create containers without starting
- **docker start** - command to start existing containers
- **docker stop** - command to stop running containers
- **docker pause** - command to pause container execution
- **docker unpause** - command to resume paused containers
- **docker rm** - command to remove/delete containers

## ONE-SENTENCE TAKEAWAY
Docker creates universal shipping containers for applications that work anywhere without compatibility issues.