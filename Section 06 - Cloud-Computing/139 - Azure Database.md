# Azure Database - Lecture Notes

## SUMMARY
Azure Database provides comprehensive managed database services including SQL, NoSQL, and relational databases with built-in high availability and scalability.

	## TOPICS AND DEFINITIONS

![[Pasted image 20260104111506.png]]

### Azure Database Services
**Definition:** Managed database services for storing structured and semi-structured data in Microsoft Azure.
- Azure SQL: Microsoft SQL Server in the cloud
- Azure Cosmos DB: Global NoSQL database service
- Azure Database for MySQL: Managed MySQL service
- Azure Database for PostgreSQL: Managed PostgreSQL service
- Multiple options for relational and NoSQL requirements

### Azure SQL Family
**Definition:** Complete suite of Microsoft SQL database services available in Azure.
- Azure SQL Database: Fully managed PaaS service
- Azure SQL Managed Instance: Platform with more control
- SQL Server on Azure VM: Infrastructure as a Service
- Azure SQL Edge: Optimized for edge computing devices

### Azure SQL Database
**Definition:** Fully managed Platform as a Service for Microsoft SQL Server workloads.
- Fully managed by Microsoft Azure
- Built-in high availability with zone redundancy
- Automatic backups and updates handled by Azure
- Compatible with existing SQL Server applications
- No OS or infrastructure management required
- Pay-as-you-go pricing with predictable costs
- Ideal for cloud-native applications

### Azure SQL Managed Instance
**Definition:** SQL database service with more control and flexibility compared to Azure SQL Database.
- Near 100% SQL Server compatibility
- More instance control and configuration options
- Private VNet integration support
- Custom maintenance windows available
- Higher cost than Azure SQL Database
- Suitable for applications requiring specific SQL features

### SQL Server on Azure VM
**Definition:** Traditional SQL Server deployment on Azure Virtual Machine with full administrative control.
- Complete control over SQL Server instance
- Responsible for all maintenance and updates
- Can choose specific SQL Server version
- Infrastructure as a Service model
- Higher management overhead than managed services
- Suitable for legacy application migration
- Custom security and compliance configurations

### Azure SQL Edge
**Definition:** Optimized SQL database service for edge and IoT computing scenarios.
- Small footprint optimized for edge devices
- Data synchronization capabilities
- Offline processing capabilities
- Stream processing for IoT workloads
- Reduced latency for edge computing needs

### Azure Cosmos DB
**Definition:** Globally distributed NoSQL database service for modern applications.
- Multi-model support (document, key-value, graph, table)
- Global distribution with low latency access
- Automatic indexing and query optimization
- Multiple consistency levels for different use cases
- Integrated with other Azure services
- Scales automatically with demand

### Azure Database for MySQL
**Definition:** Managed MySQL database service compatible with existing MySQL applications.
- Fully managed by Microsoft Azure
- Automatic backups and high availability
- Compatible with standard MySQL protocols
- Built-in security and monitoring
- Migration support from existing MySQL deployments
- Cost-effective alternative to self-managed MySQL

### Azure Database for PostgreSQL
**Definition:** Managed PostgreSQL database service for open-source relational database requirements.
- Fully managed PostgreSQL deployment
- Automatic updates and maintenance
- High availability with read replicas
- Compatible with existing PostgreSQL applications
- Extension support for additional functionality
- Enterprise-grade security and compliance

![[Pasted image 20260104111903.png]]
## TOOLS

### Azure Management Console
- Primary interface for creating and managing database services
- Provides database configuration and monitoring
- Shows performance metrics and usage statistics
- Enables backup and restore operations

### Database Query Editors
- Tools for connecting and managing databases
- Azure Data Studio for SQL databases
- pgAdmin for PostgreSQL
- MySQL Workbench for MySQL databases
- Cloud Shell for command-line database access

### Connection Strings
- Secure database access credentials
- Contains server name, database name, credentials
- Configurable security settings
- Integration with application frameworks
- Support for multiple authentication methods

### Monitoring Tools
- Performance metrics and query analysis
- Built-in Azure monitoring capabilities
- Query performance insights
- Resource utilization tracking
- Alert configuration for anomalies

## ONE-SENTENCE TAKEAWAY
Azure Database provides comprehensive managed database solutions from traditional SQL to modern NoSQL with global scale and built-in intelligence.

## KEY CONCEPTS

### Database Selection Criteria
- Choose based on data model (relational vs NoSQL)
- Consider scalability and performance requirements
- Evaluate consistency needs (strong vs eventual)
- Plan for global distribution requirements
- Assess existing application compatibility

### High Availability Strategies
- Use built-in availability zones for managed databases
- Configure read replicas for geographic distribution
- Implement automatic failover capabilities
- Plan for disaster recovery scenarios
- Monitor performance across multiple regions

### Performance Optimization
- Choose appropriate service tier and compute size
- Implement proper indexing strategies
- Use caching mechanisms for frequently accessed data
- Monitor query performance regularly
- Optimize connection pooling and scaling

### Security Implementation
- Use Azure Active Directory integration for authentication
- Implement network security groups for database access
- Enable data encryption at rest and in transit
- Use private endpoints for sensitive databases
- Regular security audits and compliance checks

### Migration Strategies
- Plan migration from on-premises databases
- Use Azure Database Migration Service for SQL databases
- Consider data validation and testing phases
- Plan for minimal downtime during transition
- Implement gradual cutover strategies

### Cost Management
- Choose appropriate pricing tiers and sizing
- Monitor usage patterns and optimize accordingly
- Use serverless options when possible
- Implement auto-pause features for development environments
- Regular cleanup of test databases

### Integration Patterns
- Connect databases with Azure Virtual Networks
- Use Virtual Network service endpoints for secure access
- Integrate with Azure Compute services
- Implement proper firewall rules and access control
- Design for microservices and distributed applications

### Backup and Recovery
- Enable automatic backups for all databases
- Configure point-in-time recovery capabilities
- Test restore procedures regularly
- Document recovery time objectives (RTO/RPO)
- Implement geo-redundancy for critical applications

### Monitoring and Maintenance
- Set up performance alerts and notifications
- Regular query performance analysis
- Plan for maintenance windows and updates
- Monitor resource utilization and capacity planning
- Implement logging and audit trails for compliance