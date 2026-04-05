# High Availability
Governance policies for High Availability

**Domain:** `reliability`

### Patterns

| Name | Description |
| ---- | ----------- |
| Health endpoint pattern | Implement a /healthz endpoint in every service that checks all downstream dependencies (database connectivity, cache availability, external API reachability) and returns structured health status. |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Deploying all resources in a single availability zone without zone redundancy | Spread resources across availability zones 1, 2, and 3 for datacenter-level fault tolerance |
| Using TCP health probes that only check port availability | Use HTTP/HTTPS health probes with /healthz endpoint that validates application and dependency health |
| Relying on single-region deployment for production workloads | Deploy to at least two regions with Front Door or Traffic Manager for automatic failover |
| Using Standard_LRS storage for production data | Use Standard_ZRS (zone-redundant) or Standard_GZRS (geo-zone-redundant) for production storage |
| Deploying databases without geo-replication | Configure SQL failover groups, Cosmos DB multi-region, or PostgreSQL read replicas for DR |

### References

- [Azure Well-Architected Framework — Reliability pillar](https://learn.microsoft.com/azure/well-architected/reliability/)
- [Availability zones and regions](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Azure Front Door — origins and origin groups](https://learn.microsoft.com/azure/frontdoor/origin)
- [SQL Database auto-failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview)
- [Health endpoint monitoring pattern](https://learn.microsoft.com/azure/architecture/patterns/health-endpoint-monitoring)

<hr />

### Checks (75)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-001](#WAF-REL-HA-001)</span> | Recommended | Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-002](#WAF-REL-HA-002)</span> | Recommended | Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-003](#WAF-REL-HA-003)</span> | Required | Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-004](#WAF-REL-HA-004)</span> | Required | Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |
| <span style="text-wrap:nowrap;">[WAF-REL-HA-005](#WAF-REL-HA-005)</span> | Recommended | Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery. |

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.Storage/storageAccounts
- Microsoft.ContainerService/managedClusters
- Microsoft.App/managedEnvironments
- Microsoft.Cache/redis
- Microsoft.ServiceBus/namespaces
- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

<hr />

## WAF-REL-HA-001
Enable zone redundancy for ALL production PaaS services.  Every service that supports availability zones MUST be configured with zone-redundant deployment.  This is the single most impactful reliability control — it protects against datacenter-level failures with zero application changes.  Configure the exact zone properties per service type: zoneRedundant for Container Apps and Service Bus Premium; zones for AKS node pools, VMs, and Public IPs; ZRS replication for Storage; zone-redundant HA for SQL and PostgreSQL Flexible; multi-AZ writes for Cosmos DB; zone redundancy for Redis Enterprise.

**Severity:** Recommended  
**Rationale:** Azure availability zones are physically separated datacenters within a region.  Zone-redundant deployments survive a full datacenter failure (power, cooling, networking).  Without zone redundancy, a single datacenter outage takes down the entire service.  Azure SLA improves from 99.9% to 99.95%-99.99% with zone redundancy.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cdn/profiles
- Microsoft.Cdn/profiles/afdEndpoints
- Microsoft.Cdn/profiles/originGroups
- Microsoft.Cdn/profiles/originGroups/origins
- Microsoft.Cdn/profiles/afdEndpoints/routes
- Microsoft.Network/trafficmanagerprofiles
- Microsoft.Network/trafficmanagerprofiles/azureEndpoints

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-002
Deploy critical workloads across multiple Azure regions using Azure Front Door or Traffic Manager for active-active or active-passive failover.  Front Door is preferred for HTTP workloads (global load balancing with WAF, SSL offload, and sub-second failover).  Traffic Manager is for non-HTTP protocols (DNS-based routing, 30-60s failover).  Each region must be independently deployable with its own data tier.

**Severity:** Recommended  
**Rationale:** Multi-region deployment protects against region-wide outages (natural disasters, regional Azure incidents).  Azure SLA for multi-region architectures can reach 99.99%+.  Without multi- region, a regional outage causes complete service unavailability.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Cdn/profiles/securityPolicies</span> | <span style="text-wrap:nowrap;">waf-security-policy</span> | WAF policy attached to Front Door endpoint for DDoS and bot protection |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateLinkServices</span> | <span style="text-wrap:nowrap;">pls-origin</span> | Private Link service for Front Door to origin connectivity (Private Link origin) |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-frontdoor</span> | Diagnostic settings for Front Door access logs and health probe logs |

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines
- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

<hr />

## WAF-REL-HA-003
Deploy production VMs and VM Scale Sets across availability zones. Single VMs MUST specify a zones property.  VM Scale Sets MUST use zones = ["1", "2", "3"] with max spreading (platformFaultDomainCount = 1) for optimal zone distribution.  Availability sets are legacy — use zones instead for new deployments.

**Severity:** Required  
**Rationale:** VMs without zone placement risk co-location in a single datacenter. Availability zones provide 99.99% SLA vs 99.95% for availability sets. Zone-redundant VMSS automatically balances instances across zones.  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Sql/servers/databases

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DocumentDB/databaseAccounts

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/loadBalancers/probes
- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ContainerService/managedClusters

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.App/containerApps

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Cache/redis

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.ServiceBus/namespaces

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Web/sites

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Compute/virtualMachines

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/loadBalancers

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/applicationGateways

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/frontDoors

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Network/trafficManagerProfiles

<hr />

## WAF-REL-HA-004
Configure health probes for ALL load-balanced services.  Every Load Balancer, Application Gateway, and Front Door MUST have health probes that check application-level health (not just TCP connectivity).  Use HTTP/HTTPS probes with a dedicated /healthz endpoint that validates downstream dependencies.  Probes must have appropriate intervals and thresholds to balance detection speed with false-positive avoidance.

**Severity:** Required  
**Rationale:** Health probes are the foundation of automatic failover.  Without application-level health checks, traffic continues flowing to unhealthy backends.  TCP-only probes miss application-level failures (database down, disk full, deadlock).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/databases

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DocumentDB/databaseAccounts

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Sql/servers/failoverGroups
- Microsoft.DocumentDB/databaseAccounts
- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ContainerService/managedClusters

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.App/containerApps

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Cache/redis

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.ServiceBus/namespaces

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Web/sites

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachines

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Compute/virtualMachineScaleSets

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/loadBalancers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/applicationGateways

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/frontDoors

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Network/trafficManagerProfiles

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />

## WAF-REL-HA-005
Configure geo-replication for all production databases.  SQL Database must have active geo-replication or auto-failover groups to a paired region.  Cosmos DB must have multi-region writes enabled with automatic failover.  PostgreSQL Flexible must have read replicas in a secondary region.  Geo-replication provides both read scaling and disaster recovery.

**Severity:** Recommended  
**Rationale:** Geo-replication protects against region-wide outages and reduces read latency for geographically distributed users.  Without geo- replication, a regional outage causes complete data unavailability with potential data loss up to the last backup (RPO of hours).  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.DBforPostgreSQL/flexibleServers

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Sql/servers</span> | <span style="text-wrap:nowrap;">sql-server</span> | Secondary SQL Server in paired region for failover group partner |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-resource</span> | Private endpoints for secondary region database servers |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-resource</span> | Diagnostic settings for replication lag monitoring and failover events |

<hr />
