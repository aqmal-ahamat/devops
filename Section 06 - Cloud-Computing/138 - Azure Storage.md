# Azure Storage - Lecture Notes

## SUMMARY
Azure Storage provides high-scale, durable storage services for unstructured data including Blob, File, Queue, and Table storage with global accessibility.

## TOPICS AND DEFINITIONS

### Azure Storage Service
**Definition:** Massive scale storage service for storing unstructured data with high availability and global accessibility.
- Supports petabyte-scale data storage
- Replicates data across multiple availability zones
- Highly available and secure by default
- Accessible from anywhere via HTTP/HTTPS or REST API
- Similar to AWS S3 functionality

### Data Types in Azure Storage
**Definition:** Different categories of data structures supported by Azure Storage service.
- Blob: Object storage for unstructured data (images, videos, files, logs)
- File: File sharing service with SMB and NFS protocol support
- Queue: Messaging service for application decoupling
- Table: NoSQL key-value database service
- Each optimized for specific use cases

### Azure Blob Storage
**Definition:** Object storage service similar to AWS S3 for unstructured data storage.
- Store any type of unstructured data
- Perfect for images, videos, backups, and log files
- Container-based organization similar to S3 buckets
- Global CDN integration capabilities
- Version control and lifecycle management

### Azure File Storage
**Definition:** Managed file sharing service similar to AWS EFS with SMB and NFS protocol support.
- Accessible from both Windows and Linux operating systems
- SMB protocol for Windows systems
- NFS protocol for Linux systems
- Enterprise file sharing capabilities
- Supports concurrent multiple users access

### Azure Queue Storage
**Definition:** Messaging service for application decoupling similar to AWS SQS.
- Store and retrieve messages between application components
- Enables asynchronous communication patterns
- Supports scalable message processing
- Reliable message delivery guarantees
- Essential for microservices architecture

### Azure Table Storage
**Definition:** NoSQL key-value database service for fast, scalable structured data storage.
- Optimized for key-based queries
- High performance and low-latency access
- Cost-effective for large-scale applications
- Scales automatically with demand
- No complex schema requirements

### Storage Account Creation
**Definition:** Logical container for organizing different Azure Storage services and configurations.
- Required before creating any storage services
- Contains containers, file shares, queues, and tables
- Manages access policies and permissions
- Provides billing and usage tracking
- Resource group level organization

### Storage Account Configuration
**Definition:** Process of setting up Azure Storage account with specific settings and constraints.
- Name restrictions: lowercase, numbers, hyphens only
- Length requirements: 3-24 characters
- Region selection based on latency and compliance
- Primary service type designation
- Performance tier selection (Standard vs Premium)
- Redundancy options (local, geo, zone)

### Performance Tiers
**Definition:** Different performance levels for Azure Storage with varying costs and access patterns.
- Hot Tier: Frequent access with higher storage cost, lower access cost
- Cool Tier: Infrequent access with lower storage cost, higher access cost
- Cold Tier: Rare access with lowest storage cost, highest access cost
- Optimized based on access frequency patterns

### Redundancy Options
**Definition:** Data protection and availability features for Azure Storage accounts.
- Local Redundancy: Multiple devices within same data center
- Geo Redundancy: Multiple geographical locations
- Zone Redundancy: Multiple availability zones within region
- Automatic failover and recovery capabilities

### Access Tiers
**Definition:** Security and connectivity settings for Azure Storage accounts.
- Public: Internet accessible from anywhere
- Private: Restricted to specific networks
- Selected endpoints and firewall rules
- Integration with Virtual Networks
- Secure by default with Microsoft keys

### Encryption Settings
**Definition:** Data protection features for Azure Storage at rest and in transit.
- Encryption at rest enabled by default
- Microsoft managed keys available
- Customer-provided keys supported
- HTTPS for secure data in transit
- Compliance with security standards

### Container Management
**Definition:** Logical organization within Blob storage for grouping related objects.
- Similar to S3 buckets
- Hierarchical structure with directories
- Access control at container level
- Version control and lifecycle policies
- Support for massive object counts

## TOOLS

### Azure Management Console
- Primary interface for storage account creation and management
- Provides container, file share, and queue configuration
- Shows storage usage and billing information
- Enables access policy configuration

### Storage Accounts
- Organizational units for Azure Storage services
- Required foundation for all storage operations
- Resource group level management
- Billing consolidation and tracking

### Azure Storage Explorer
- Tool for browsing and managing storage contents
- Upload and download capabilities
- Container and file management interface
- Support for multiple storage types

### REST API
- Programmatic access to Azure Storage services
- HTTP/HTTPS endpoints for integration
- Standard CRUD operations (Create, Read, Update, Delete)
- Authentication via shared access signatures
- SDK support for multiple programming languages

## ONE-SENTENCE TAKEAWAY
Azure Storage provides comprehensive, scalable data storage solutions with multiple service types and global accessibility for modern applications.

## KEY CONCEPTS

### Storage Planning Strategy
- Choose appropriate storage type based on data characteristics
- Plan capacity requirements and growth projections
- Consider access patterns for tier selection
- Design for geographical distribution needs
- Plan redundancy based on availability requirements

### Cost Optimization
- Select appropriate access tiers (hot, cool, cold)
- Monitor storage usage regularly
- Implement lifecycle policies for data aging
- Choose standard vs premium based on performance needs
- Clean up unused containers and data

### Security Implementation
- Use private endpoints for sensitive data
- Implement proper access control and permissions
- Enable encryption with customer-managed keys when required
- Use SAS tokens for temporary access
- Regular security audits and compliance checks

### Performance Optimization
- Use appropriate storage type for workload patterns
- Consider CDN integration for global content delivery
- Implement caching strategies for frequently accessed data
- Choose premium tier for low-latency requirements
- Monitor access patterns and optimize accordingly

### Data Architecture Patterns
- Object storage for unstructured data (Blob)
- File sharing for collaborative access (File)
- Messaging for asynchronous processing (Queue)
- Key-value storage for fast queries (Table)
- Hybrid approaches combining multiple storage types

### Integration Strategies
- Connect storage with Azure Virtual Networks
- Use storage with Azure Compute services
- Implement proper access control and networking
- Design for disaster recovery scenarios
- Consider multi-region deployment patterns

### Monitoring and Management
- Track storage usage and costs effectively
- Implement logging and audit trails
- Set up alerts for unusual access patterns
- Regular backup and verification processes
- Document storage configurations and architectures

### Migration and Compatibility
- Plan migration from AWS S3 to Azure Blob
- Consider API differences and compatibility
- Plan for data transfer and synchronization
- Test performance characteristics thoroughly
- Implement gradual migration strategies