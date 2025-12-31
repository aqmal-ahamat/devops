# Azure Compute - Lecture Notes

## SUMMARY
Azure Compute provides on-demand computing resources including processor, memory, disk, networking, and operating systems through various services like VMs, App Services, and Container options.

## TOPICS AND DEFINITIONS

![[Pasted image 20251231180907.png]]
### Azure Compute Services
**Definition:** On-demand services that provide computing resources like processor, memory, disk, networking, and operating systems.
- Virtual Machines (IaaS - Infrastructure as a Service)
- App Service (PaaS - Platform as a Service)
- Azure Container Instances (Managed Container Platform)
- Azure Kubernetes Service (AKS - Container Orchestration)
- Virtual Desktop (Remote workstation solution)

### Virtual Machine (VM)
**Definition:** Scalable on-demand virtual machine in Azure acting as Infrastructure as a Service with full user responsibility.
- Similar to physical computer with customizable operating systems and software
- User responsible for everything on the virtual machine
- Ideal for hosting web apps, custom enterprise applications
- Supports multiple operating systems (Linux, Windows)
- Configurable compute power (CPU, memory, storage)
- Integrated with other Azure services (Backup, Monitoring)
- Perfect for production workloads requiring control

### App Service
**Definition:** Platform as a Service where operating system is managed by Microsoft Azure, users only provide application requirements.
- OS management handled by Microsoft Azure
- Users specify RAM, memory, disk, application runtime
- Best for small test and production applications
- Suitable when complex infrastructure not needed
- Reduced management overhead compared to VMs

### Azure Container Instances
**Definition:** Azure Managed Container Platform for running small container workloads.
- Managed container platform service
- Ideal for containerized applications
- Simplifies container deployment and management

### Azure Kubernetes Service (AKS)
**Definition:** Container orchestration service where containers are managed by Kubernetes in Azure.
- Managed Kubernetes orchestration
- Suitable for complex container workloads
- Enterprise-grade container management
- Scalable container infrastructure

### Virtual Desktop
**Definition:** Virtual laptop/desktop solution for remote workstation access.
- Provides remote desktop experience
- Alternative to physical laptops
- Managed desktop environment in Azure

### VM Size Families
**Definition:** Different categories of virtual machine configurations optimized for specific workloads.
- B Series: Used for bursting workloads
- D Series: General purpose computing
- F Series: Compute optimized
- E Series: Memory optimized
- Each family contains multiple size options

### Azure Pricing Models
**Definition:** Different cost structures for Azure compute resources.
- Pay-as-you-go model (default usage)
- Spot instances (discounted pricing)
- Reserved instances (committed usage)
- Flexible options based on workload requirements

### OS Disk and Storage
**Definition:** Storage components for Azure virtual machines with different performance characteristics.
- OS Disk: Mandatory disk for operating system
- Data Disk: Optional additional storage
- HDD: Traditional hard disk drives
- SSD: Solid state drives for better performance
- Default 30GB for OS disk in most cases

### Authentication Methods
**Definition:** Different ways to securely access Azure virtual machines.
- SSH Key-based authentication
- Password-based authentication
- Native SSH client integration
- Azure Bastion Host for secure access

### Network Security Groups (NSG)
**Definition:** Azure service for controlling network traffic to and from virtual machines.
- Similar to AWS Security Groups
- Controls inbound and outbound port access
- Essential for VM security
- Customizable rule configuration

### High Availability Options
**Definition:** Methods to ensure Azure virtual machines remain operational during failures.
- Availability Zones: Distribute VMs across different zones
- Availability Sets: Group VMs across fault/update domains
- VM Scale Sets: Auto-scaling similar to AWS Auto Scaling
- Multiple approaches for different scenarios

## TOOLS

### Azure Management Console
- Web interface for creating and managing Azure resources
- Provides resource group and VM configuration options
- Enables VM size selection and networking setup
- Shows deployment progress and resource status

### Resource Groups
- Logical containers for organizing related Azure resources
- Required for all Azure resource deployments
- Provides billing and management boundaries

### Network Security Groups (NSG)
- Firewall service for controlling VM network access
- Manages inbound and outbound port rules
- Essential for security configuration

### SSH Client
- Secure shell access to Azure virtual machines
- Supports both key and password authentication
- Standard Linux/Windows administration tool

### NGINX
- Web server software installed on demo VM
- Used for testing VM connectivity and web service deployment
- Demonstrates application hosting capabilities

## ONE-SENTENCE TAKEAWAY
Azure Compute provides flexible infrastructure options from full-control VMs to managed platforms for diverse application requirements.

## KEY CONCEPTS

### VM Creation Process
- Create resource group first (mandatory requirement)
- Select appropriate VM size based on workload needs
- Choose operating system and image configuration
- Configure authentication method (SSH key or password)
- Set up network security group rules
- Assign availability zone for high availability
- Review and validate all configurations

### Resource Management Strategy
- Use meaningful resource names for identification
- Group related resources in appropriate resource groups
- Apply tags for better organization and cost tracking
- Monitor resource usage across subscriptions

### Network Security Configuration
- Open only necessary ports for application access
- Use inbound rules for external access (SSH port 22)
- Configure outbound rules for application communication
- Test connectivity after security group changes

### Performance Optimization
- Select VM size based on application requirements
- Choose general purpose vs. optimized families appropriately
- Consider cost implications of VM sizing
- Monitor resource utilization regularly

### High Availability Architecture
- Use availability zones for critical applications
- Implement availability sets for fault tolerance
- Consider scale sets for auto-scaling requirements
- Design for regional failure scenarios

### Cost Management Best Practices
- Select appropriate VM size to avoid over-provisioning
- Use spot instances for non-critical workloads
- Consider reserved instances for long-term commitments
- Regular cleanup of unused resources

### Access and Security
- Store SSH keys securely for key-based authentication
- Use strong passwords for password-based access
- Regularly update VM security patches
- Monitor network security group effectiveness