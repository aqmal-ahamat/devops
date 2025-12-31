# Azure Architecture & Resource Management - Lecture Notes

## SUMMARY
Azure Resource Management provides hierarchical organization through resource groups, subscriptions, and management groups for better control, billing, and governance.

## TOPICS AND DEFINITIONS

![[Pasted image 20251231125346.png]]
### Azure Resources
**Definition:** Individual Azure services that can be created and managed within the Azure platform.
- Examples include virtual machines, storage accounts, networks, functions, databases, and app services
- Building blocks for cloud infrastructure and applications
- Require proper organization for effective management
- Created within resource groups for lifecycle management

### Resource Group
**Definition:** Container used to manage and aggregate related Azure resources in a single unit.
- Mandatory requirement for creating any Azure resources
- Provides flexible management of resources as a collection
- Enables permission assignment at group level
- All resources within share the same lifecycle
- Deleting resource group deletes all contained resources
- Improves billing visibility and resource organization
- Essential for managing resources across multiple regions

### Subscription
**Definition:** Container for resource groups that provides billing separation and access control beyond basic resource management.
- Required to create resource groups and deploy resources
- Contains credit/debit card information for billing
- Enables billing separation for different portfolios or environments
- Provides access control at subscription level
- Can deny specific services across all resource groups
- Useful for development, test, and production environment separation
- Supports resource isolation within organization

### Management Group
**Definition:** Hierarchical organization container for subscriptions primarily used by enterprise customers for centralized governance.
- Enables organization of multiple subscriptions into hierarchical structure
- Used for different departments or portfolios within large organizations
- Provides policy enforcement across all subscriptions
- Supports centralized governance and security control
- Applies policies at scale across entire organization
- Essential for enterprise-level security and compliance management
- Optional for smaller deployments but crucial for large enterprises

### Azure Resource Management Hierarchy
**Definition:** Organizational structure from top to bottom: Management Group → Subscription → Resource Group → Resources.
- Management Group (optional) contains multiple subscriptions
- Subscriptions contain multiple resource groups
- Resource groups contain individual resources
- Each level provides different management capabilities
- Hierarchy enables granular control and organization
- Supports enterprise-level governance requirements

## TOOLS

### Azure Portal
- Web interface for creating and managing Azure resources
- Used for resource group and subscription management
- Provides hierarchical view of resources and services
- Enables billing and access control configuration

### Resource Groups
- Logical containers for organizing and managing related resources
- Essential for resource lifecycle management
- Provides foundation for permission and billing management

### Management Groups
- Enterprise-level organizational tool for subscription management
- Enables policy enforcement and centralized governance
- Critical for large-scale Azure deployments

## ONE-SENTENCE TAKEAWAY
Azure Resource Management hierarchy enables scalable governance through management groups, subscriptions, and resource groups for enterprise control.

## KEY CONCEPTS

### Lifecycle Management
- Resources inherit lifecycle from their containing resource group
- Deleting resource group removes all contained resources
- Essential for cost management and cleanup
- Prevents orphaned resources and unexpected charges

### Permission Model
- Permissions can be assigned at management group, subscription, or resource group level
- Hierarchical permissions flow down through organization
- Denial policies at higher levels affect all lower levels
- Enables granular access control for different user roles

### Billing Strategy
- Use separate subscriptions for different environments (dev/test/prod)
- Management groups enable enterprise billing separation
- Resource groups provide cost visibility for specific applications
- Essential for budget management and chargeback

### Enterprise Architecture
- Management groups organize subscriptions by department or portfolio
- Policies applied at management group level affect all subscriptions
- Centralized governance through policy enforcement
- Scalable for large organizations with complex requirements

### Resource Organization Best Practices
- Group related resources by application or project
- Use descriptive naming conventions for resource groups
- Separate environments using different subscriptions
- Implement management groups for departmental organization
- Regular cleanup of unused resource groups

### Governance Implementation
- Apply security policies at appropriate hierarchy level
- Use management groups for organization-wide compliance
- Control service availability through subscription policies
- Monitor resource usage across all organizational levels