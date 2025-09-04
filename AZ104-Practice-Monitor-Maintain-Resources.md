# AZ-104 Practice Questions: Monitor and Maintain Azure Resources (10-15%)

## Overview
This section covers monitoring resources in Azure and implementing backup and recovery solutions.

---

## Question 1 - Basic (Azure Monitor Basics)
**Scenario**: Your development team has deployed a web application and needs basic monitoring to track performance metrics and set up simple alerts for when the application is down.

**Task**: Set up basic monitoring for a web application:
- Deploy a simple web application (App Service or VM with IIS)
- Configure Application Insights for the web application
- Set up basic metrics collection in Azure Monitor
- Create availability tests to monitor application uptime
- Configure a basic alert rule that sends email when the application is unavailable for more than 5 minutes
- View metrics in Azure Monitor dashboard
- Create a custom dashboard showing key metrics

**Expected Outcome**: Basic monitoring setup with alerts and dashboard for application health tracking.

---

## Question 2 - Intermediate (Log Analytics and KQL Queries)
**Scenario**: Your operations team needs centralized logging and wants to analyze performance patterns, security events, and troubleshoot issues across multiple resources using custom queries.

**Task**: Implement centralized logging and analysis:
- Create a Log Analytics workspace
- Configure diagnostic settings for multiple resources (VMs, storage accounts, App Service)
- Write KQL (Kusto Query Language) queries to:
  - Find all errors in the last 24 hours
  - Identify performance bottlenecks
  - Track resource usage trends
  - Monitor security events
- Create custom log searches and save them
- Set up log-based alerts with action groups
- Configure automated responses using Azure Automation or Logic Apps
- Create workbooks for custom reporting

**Expected Outcome**: Centralized logging with custom analytics and automated alerting based on log data.

---

## Question 3 - Intermediate (Backup and Recovery) 💰
**Scenario**: A financial services company needs to implement comprehensive backup and recovery for their critical VMs and databases. They require point-in-time recovery and cross-region backup capabilities.

**Task**: Implement comprehensive backup and recovery:
- Create Recovery Services vault in primary region
- Configure Azure Backup for Virtual Machines:
  - Set up daily backup policy with 30-day retention
  - Configure instant restore snapshots
  - Test VM restore to alternate location
- Set up Azure Backup for Azure Files
- Configure cross-region restore capability
- Create backup policy for SQL databases in Azure VMs
- Implement backup alerting and monitoring
- Perform disaster recovery drill with documented procedures
- Set up backup reporting and compliance monitoring

**Expected Outcome**: Complete backup solution with tested recovery procedures and compliance reporting.

---

## Question 4 - Advanced (Azure Site Recovery) 💰
**Scenario**: Enterprise Corp operates critical applications that require minimal downtime. They need disaster recovery with automated failover capabilities between Azure regions and want to test their DR procedures regularly.

**Task**: Implement Azure Site Recovery for disaster recovery:
- Set up Azure Site Recovery vault in secondary region
- Configure VM replication from primary to secondary region
- Create recovery plans with proper sequencing:
  - Database tier VMs start first
  - Application tier VMs start second
  - Web tier VMs start last
- Configure automated scripts for post-failover actions
- Set up network mapping for proper connectivity after failover
- Implement monitoring and alerting for replication health
- Perform test failover without affecting production
- Document and test planned failover procedures
- Configure failback procedures to primary region
- Set up Site Recovery monitoring dashboard

**Expected Outcome**: Complete disaster recovery solution with tested failover capabilities and minimal RTO/RPO.

---

## Question 5 - Expert (Comprehensive Monitoring and Automation) 💰
**Scenario**: Global Manufacturing Corp needs an enterprise-grade monitoring solution that provides end-to-end visibility, predictive analytics, automated remediation, and integration with ITSM systems. They want proactive monitoring that prevents issues before they impact users.

**Task**: Design and implement enterprise monitoring architecture:
- Create multi-workspace Log Analytics architecture for global scale
- Implement Azure Monitor at scale with:
  - Custom metrics from applications using Application Insights SDKs
  - Infrastructure monitoring with Azure Monitor for VMs
  - Container monitoring with Container Insights
  - Network monitoring with Network Insights
- Set up advanced alerting with:
  - Dynamic thresholds using machine learning
  - Multi-signal alerts combining metrics and logs
  - Alert processing rules for maintenance windows
  - Integration with ServiceNow or similar ITSM
- Configure automated remediation using:
  - Azure Automation runbooks
  - Azure Functions for complex logic
  - Logic Apps for workflow orchestration
- Implement predictive analytics:
  - Capacity planning alerts
  - Performance trending analysis
  - Anomaly detection for security events
- Create comprehensive dashboards and reporting:
  - Executive dashboards with business metrics
  - Operational dashboards for different teams
  - Compliance and security reports
- Set up cross-region monitoring and alerting
- Implement chaos engineering testing with automated recovery

**Expected Outcome**: Enterprise-grade monitoring platform with predictive capabilities, automated remediation, and comprehensive reporting.

---

## Hints and Solutions

### Question 1 Hints:
- Application Insights automatically instruments many application frameworks
- Availability tests can be configured for multi-step web tests
- Azure Monitor alert rules support multiple signal types (metrics, logs, activity log)
- Action groups define who gets notified and how (email, SMS, webhook)
- Custom dashboards can be shared with team members

### Question 2 Hints:
- Diagnostic settings send logs and metrics to Log Analytics workspace
- KQL is case-sensitive and uses pipe (|) operators
- Common KQL operators: where, summarize, top, join, extend
- Log-based alerts can use complex KQL queries
- Azure Automation runbooks can be triggered by alerts
- Workbooks use KQL queries and support parameters

### Question 3 Hints:
- Recovery Services vault supports both backup and Site Recovery
- Instant restore uses snapshots for faster recovery
- Cross-region restore requires GRS storage for Recovery Services vault
- SQL backup in Azure VMs requires SQL extension
- Backup policies define retention and frequency
- Use Azure Backup Reports workbook for compliance monitoring

### Question 4 Hints:
- Site Recovery requires different vault than backup in secondary region
- Network security groups and routes must be configured in target region
- Recovery plans support manual and automated actions
- Test failover creates isolated environment without affecting production
- Failback requires reverse replication from secondary to primary
- Monitor replication health using Site Recovery dashboard

### Question 5 Hints:
- Use resource-centric Log Analytics workspace design for large environments
- Dynamic thresholds adapt to application patterns automatically
- Alert processing rules can suppress alerts during maintenance
- Azure Automation supports Python and PowerShell runbooks
- Application Insights smart detection provides ML-based alerting
- Use Azure Resource Graph for cross-subscription resource queries
- Consider Azure Sentinel for security information and event management (SIEM)
- Chaos engineering tools include Azure Chaos Studio