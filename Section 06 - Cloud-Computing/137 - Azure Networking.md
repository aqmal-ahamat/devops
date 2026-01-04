# Azure Networking - Lecture Notes

## SUMMARY
Azure Networking provides services that connect different resources together including VNet, Load Balancer, and network security for building scalable architectures.

## TOPICS AND DEFINITIONS

### Azure Networking Services
**Definition:** Azure services that help connect different services and resources together within cloud infrastructure.
- Virtual Network (VNet): Core networking foundation
- Load Balancer: Traffic distribution to backend services
- Application Gateway: Layer 7 load balancer
- Traffic Manager: Global load balancer across regions
- Virtual Network Gateway: Connect on-premises to cloud
- DNS Services: Domain name resolution

### Virtual Network (VNet)
**Definition:** Private network foundation in Azure that provides isolation and segmentation for cloud resources.
- Core networking component for Azure deployments
- Requires CIDR block and subnet configurations
- Acts as network boundary for resource groups
- Enables private network communication
- Foundation for three-tier architecture design
- Requires IP address range planning and allocation

### Three-Tier Architecture
**Definition:** Network design pattern separating web, application, and database layers for security and scalability.
- Web Tier: User-facing, internet accessible layer
- App Tier: Business logic, processing layer
- Database Tier: Data storage and retrieval layer
- Each tier isolated in separate subnets
- Load balancer distributes traffic between tiers
- Enhanced security through network segmentation

### Subnets
**Definition:** Smaller network segments within VNet that provide isolation and IP address management.
- IP address ranges are subsets of VNet CIDR
- Web Subnet: Internet-facing resources
- App Subnet: Application server placement
- DB Subnet: Database server isolation
- Private Subnet: Requires Bastion Host for access
- Support different IP address allocation strategies

### Network Security Groups (NSG)
**Definition:** Azure service for controlling inbound and outbound network traffic to resources.
- Similar to AWS Security Groups
- Controls port access for VMs and services
- Essential for network security implementation
- Supports inbound and outbound rule configuration
- Critical for protecting backend resources

### Bastion Host
**Definition:** Managed jump server that provides secure administrative access to private network resources.
- Public IP address for admin connectivity
- Secure access to private VMs
- Higher cost service for convenience
- Eliminates need for public admin access
- Automatically created when Bastion subnet selected

### NAT Gateway
**Definition:** Network service that enables private resources to access internet for software updates and downloads.
- Required for private subnet internet connectivity
- Costlier service but essential for private networks
- Enables outbound internet access from isolated resources
- Similar to AWS NAT Gateway functionality

### Azure Load Balancer Types
**Definition:** Different load balancing services for various traffic distribution needs.
- Public Load Balancer: Internet-facing traffic distribution
- Internal Load Balancer: Internal traffic management
- Application Gateway: Layer 7 load balancing
- Traffic Manager: Global traffic distribution across regions
- Each serves specific architectural requirements

### Load Balancer Configuration
**Definition:** Process of setting up traffic distribution rules and health monitoring for backend services.
- Backend Pool: Group of target servers
- Inbound Rules: External traffic access configuration
- Health Probes: Monitor server availability and health
- Frontend IP: Public access point
- Port Mapping: Traffic routing between frontend and backend

### Health Probes
**Definition:** Load balancer feature that monitors backend server availability and health status.
- Checks if backend VMs are responding on specified ports
- Configurable check intervals (e.g., every 5 seconds)
- Prevents traffic routing to unhealthy servers
- Essential for high availability architectures
- Protocol and port specific configuration

## TOOLS

### Azure Management Console
- Primary interface for creating and managing network resources
- Provides VNet, subnet, and load balancer configuration
- Shows resource deployment status and progress
- Enables resource group and subscription management

### Resource Groups
- Organizational container for network resources
- Required for all Azure deployments
- Provides lifecycle management for all contained resources
- Essential for cost tracking and cleanup

### SSH Client
- Secure shell access to Azure virtual machines
- Used for server administration and software installation
- Supports both key and password authentication
- Essential for VM management and troubleshooting

### NGINX
- Web server software for testing load balancer functionality
- Used for demonstration of web tier deployment
- Runs on port 80 for HTTP traffic
- Demonstrates successful network connectivity

## ONE-SENTENCE TAKEAWAY
Azure Networking enables secure, scalable three-tier architectures through VNet segmentation, load balancing, and controlled access patterns.

## KEY CONCEPTS

### Network Design Principles
- Plan IP address ranges carefully for VNet and subnets
- Separate tiers using different subnets for security
- Consider future expansion when designing CIDR blocks
- Use private subnets for backend resources
- Implement public subnets for internet-facing services

### Security Implementation
- Use Network Security Groups for port control
- Implement Bastion Host for secure admin access
- Use NAT Gateway for private subnet internet access
- Apply principle of least privilege for network access
- Regular security group rule reviews and audits

### High Availability Strategies
- Distribute resources across multiple availability zones
- Use load balancers with proper health probe configuration
- Implement proper backend pool management
- Design for automatic failover scenarios
- Monitor health probe responses and alerts

### Load Balancer Best Practices
- Configure appropriate frontend IP allocation (public vs private)
- Set up health probes for backend monitoring
- Use proper backend pool configuration
- Implement correct port mapping (80 TCP to 80)
- Consider SSL/TLS termination requirements

### Cost Optimization
- Delete unused resources promptly to avoid charges
- Use appropriate load balancer SKUs (Standard vs Basic)
- Consider Bastion Host cost vs. self-managed access
- Monitor network resource utilization
- Plan for NAT Gateway requirements vs. public IP usage

### Troubleshooting Network Issues
- Verify security group rules allow required ports
- Check health probe configurations and responses
- Validate subnet associations and IP assignments
- Test load balancer backend pool connectivity
- Monitor DNS resolution and name configurations

### Resource Management Strategy
- Use descriptive naming conventions for resources
- Group related resources in appropriate resource groups
- Apply tags for cost tracking and organization
- Regular cleanup of demo and temporary resources
- Document network architecture for future reference