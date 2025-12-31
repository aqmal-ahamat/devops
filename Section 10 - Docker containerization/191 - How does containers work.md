# How does containers work - DevOps Course Study Notes

## SUMMARY
Instructor explains containerization fundamentals, how containers solve VM problems by sharing host OS kernel, and the differences between VMs and containers including deployment options.

## EVOLUTION FROM PHYSICAL SERVERS TO CONTAINERS

![[Pasted image 20251225210708.png]]

### Physical Server Era
**Problems:**
- One application per physical server (expensive)
- Resource wastage (90-95% idle)
- Dependency conflicts when running multiple applications

### Virtualization Solution
**How VMs Work:**
- Physical hardware → Hypervisor → Virtual machines
- Each VM has own guest OS (Linux, Windows, etc.)
- Solved dependency issues with multiple OS options

**VM Problems (Recap):**
- Slow startup (2-5 minutes)
- Large OS overhead (2GB OS vs 200MB app)
- Inefficient resource utilization
- Portability issues between environments

## CONTAINERIZATION FUNDAMENTALS

### How Containers Work
**Architecture:**
- Physical server → Host OS → Container engine → Containers
- Container engine uses host OS kernel, drivers, and resource control
- Containers only include: system libraries, application code, file system

**Key Components:**
- **Container Engine:** Docker, Podman, containerd, cri-o
- **Host OS Kernel:** Shared by all containers (heavy lifting)
- **Container Contents:** Lightweight components only

### Container Definition
Container is a lightweight, isolated, and portable environment where applications run, sharing host OS kernel but remaining isolated from each other.

## CONTAINER FEATURES

### 1. Lightweight
**Why Lightweight:**
- No separate operating system per container
- Only required system libraries and dependencies
- Heavy lifting done by host OS kernel
- Example: 200MB app + libraries vs 2GB full OS

### 2. Isolated
**Types of Isolation:**
- **Process Isolation:** Each container runs own process independently
- **Network Isolation:** Each container has own IP address and networking
- **File System Isolation:** Each container has own file system (container image)

### 3. Portable
**Why Portable:**
- Prepackaged snapshot of application and dependencies
- Everything needed to run application included
- Can move container anywhere and run application consistently

## CONTAINER VS VIRTUAL MACHINE COMPARISON

### Virtual Machines
- Include full operating system per instance
- Heavier and slower due to OS overhead
- Each VM has own kernel, drivers, resource control
- Startup time: 2-5 minutes

### Containers
- Share host operating system kernel
- Faster and lightweight
- Own file system, process, network (but shared kernel)
- Startup time: seconds

### Container Image
Prepackaged snapshot of application and its dependencies that includes everything needed to run the application.

## CONTAINER DEPLOYMENT OPTIONS

### 1. Bare Metal Deployment
**Architecture:**
- Physical machine → Host OS → Container engine → Containers
- Direct deployment on physical hardware
- Less overhead but less flexible scaling

### 2. VM-Based Deployment (Industry Standard)
**Architecture:**
- Physical server → Host OS → Hypervisor → Virtual machines → Container engine → Containers

**Why VM-Based is Preferred:**
- **Scalability:** Easy to create/destroy virtual machines vs physical servers
- **Security:** Extra layer of isolation and security
- **Maintenance:** Reduced maintenance costs with cloud providers

## CONTAINER ENGINES

### Available Options
- **Docker:** Most famous and widely used
- **Podman:** Daemonless container engine
- **containerd:** Industry-standard container runtime
- **cri-o:** Kubernetes-focused container runtime

### Container Engine Function
Creates containers by using host OS kernel, drivers, and resource control while packaging only necessary components into containers.

## KEY DEFINITIONS

### Container Engine
Software that creates and manages containers by utilizing host OS resources and packaging applications with dependencies.

### Container Image
Prepackaged snapshot containing application code, system libraries, and file system needed to run the application.

### Process Isolation
Each container runs its own process independently as if it were the only application on the machine.

### Network Isolation
Each container has its own IP address and networking stack, separating it from other containers.

### Resource Control
Host OS function that manages which resources (CPU, memory, storage) are allocated to which container.

## TOOLS AND TECHNOLOGIES

### Container Engines
- **Docker:** Primary focus for upcoming sections
- **Podman:** Alternative daemonless option
- **containerd:** Industry standard runtime
- **cri-o:** Kubernetes optimized runtime

### Virtualization Tools
- **Hypervisor:** Creates virtual machines from physical hardware
- **Virtual Machines:** Provide isolation but with overhead

## ONE-SENTENCE TAKEAWAY
Containers solve VM problems by sharing host OS kernel while maintaining isolation through separate file systems, processes, and networking.

## STUDY QUESTIONS

### For Self-Testing
1. What are the three main features of containers?
2. How does container architecture differ from virtual machine architecture?
3. Why are containers lightweight compared to VMs?
4. What components does a container engine use from the host OS?
5. What are the two deployment options for containers and which is industry standard?
6. Why is VM-based container deployment preferred in industry?
7. What is a container image and what does it contain?
8. How do containers achieve isolation without separate operating systems?
9. Name four different container engines mentioned in the lecture.
10. What will be the focus of the upcoming sessions in this Docker section?