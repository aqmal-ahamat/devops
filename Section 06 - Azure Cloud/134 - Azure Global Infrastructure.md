# Azure Global Infrastructure - Lecture Notes

## SUMMARY
Azure Global Infrastructure provides worldwide presence with data centers, enabling highly available, fault-tolerant applications with low latency and regulatory compliance.

## TOPICS AND DEFINITIONS

### Azure Global Infrastructure Overview
**Definition:** Global presence with data centers spread across the world designed for scalability, resilience, and compliance.
- Provides global infrastructure for building highly available applications
- Ensures data residency and regulatory compliance requirements
- Enables low latency access for end users worldwide

### Data Center
**Definition:** Physical facility where Azure houses IT infrastructure including servers, storage, networking, and other services.
- Basic building block for Azure regions and availability zones
- Built for high security, redundancy, and continuous power supply
- Strategically located worldwide for optimal performance and compliance
- Contains servers, storage accounts, networking equipment, and Azure services

### Azure Region
**Definition:** Geographical location where Azure has one or more data centers containing Azure resources.
- Contains physical data centers with Azure infrastructure
- Selected when deploying Azure resources and services
- Factors for region selection include latency, compliance, service availability, and cost
- Not all services are available in all regions

### Availability Zone
**Definition:** Physical data centers within an Azure region, separated by at least 50 miles with optimized fiber connections.
- Cluster of data centers that are geographically separated
- Each zone has independent power, cooling, and networking infrastructure
- Enables high availability by spreading resources across multiple zones
- Relatively new concept in Azure, not available in all regions
- Different from AWS which has broader availability zone coverage

### Region Pairs
**Definition:** Two Azure regions located within the same geographical area designed for disaster recovery and resilience.
- Alternative to availability zones in traditional Azure architecture
- Enables disaster recovery across regions rather than within regions
- Designed for data residency, sequential updates, and geo-redundancy
- Example pairs: North Central US with South Central US, India South with India Central
- Used for storage replication and business continuity planning

### Compliance Considerations
**Definition:** Regulatory and industry requirements that dictate where data can be stored and processed.
- GDPR restrictions prevent EU user data from leaving European Union
- Data residency requirements vary by industry and geography
- Multiple regions available to meet diverse compliance needs
- Critical factor in region selection for enterprise applications

### Infrastructure Selection Factors
**Definition:** Key considerations when choosing Azure regions and deployment strategies.
- Latency: Proximity to end users for optimal performance
- Compliance: Regulatory requirements for data location and processing
- Service Availability: Not all Azure services available in all regions
- Cost: Pricing varies by geographic region and continent

## TOOLS

### Azure Portal
- Web interface for creating and managing Azure resources
- Used for resource group and virtual machine creation
- Provides region selection interface during resource deployment

### Resource Groups
- Logical containers for organizing Azure resources
- Require region selection during creation
- Essential for Azure resource management and organization

## ONE-SENTENCE TAKEAWAY
Azure Global Infrastructure enables highly available, compliant applications through strategic region placement and resilient architecture patterns.

## KEY CONCEPTS

### High Availability Architecture
- Spread resources across multiple availability zones when available
- Use region pairs for disaster recovery in regions without zones
- Design for fault tolerance at infrastructure level
- Consider both zone and region-level redundancy

### Compliance-First Design
- Identify data residency requirements before deployment
- Choose regions that satisfy regulatory constraints
- Implement geo-replication where compliance permits
- Document compliance decisions for audit purposes

### Performance Optimization
- Select regions closest to end users
- Consider network latency in architecture decisions
- Balance cost versus performance requirements
- Monitor performance metrics across regions

### Migration Strategy
- Availability zones available in limited Azure regions
- Region pairs provide traditional disaster recovery approach
- Consider service availability in target regions
- Plan for gradual migration to zone-based architecture