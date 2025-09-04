# AZ-104 Practice Questions: Storage Management (15-20%)

## Overview
This section covers configuring access to storage, managing storage accounts, and configuring Azure Files and Blob Storage.

---

## Question 1 - Basic (Storage Account Creation)
**Scenario**: A small startup needs to store their application data and static website files. They require a cost-effective solution with standard performance for their initial deployment.

**Task**: Create a storage account with the following specifications:
- Name: `yourstartupstg001` (replace with unique name)
- Performance: Standard
- Redundancy: Locally Redundant Storage (LRS)
- Access Tier: Hot
- Enable static website hosting
- Create a container named "data" with private access
- Upload a sample HTML file to test static website

**Expected Outcome**: Storage account created with static website accessible via the provided URL.

---

## Question 2 - Intermediate (Shared Access Signatures & Access Control)
**Scenario**: Your company needs to provide temporary access to external partners to upload files to a specific container. The access should be limited to upload permissions only and expire after 7 days.

**Task**: Configure secure access with the following requirements:
- Create a storage account with a container named "partner-uploads"
- Generate a Shared Access Signature (SAS) token with:
  - Upload permissions only (Write, Add, Create)
  - 7-day expiration
  - Restrict to specific IP range (simulate your current IP)
- Test the SAS token by uploading a file using Azure Storage Explorer
- Configure a stored access policy for future management
- Create a service SAS URL for the container

**Expected Outcome**: External partners can upload files using the SAS URL but cannot read or delete existing files.

---

## Question 3 - Intermediate (Azure Files Share Configuration) 💰
**Scenario**: Contoso Corporation needs a shared file system that can be accessed by both on-premises servers and Azure VMs. The solution should support SMB protocol and integrate with Active Directory for authentication.

**Task**: Set up Azure Files with the following requirements:
- Create a premium storage account for better performance
- Create a file share named "corporate-files" with 100 GB quota
- Configure identity-based authentication (simulate if no AD)
- Set up appropriate RBAC permissions for different user groups
- Mount the file share on a Windows Azure VM using PowerShell
- Configure file share snapshots for point-in-time recovery
- Set up access tiers for cost optimization

**Expected Outcome**: File share mounted successfully on VM with proper authentication and snapshot capability.

---

## Question 4 - Advanced (Storage Security & Lifecycle Management)
**Scenario**: A media company stores large amounts of video files that are frequently accessed initially but become archive material over time. They need a comprehensive storage solution with security and cost optimization.

**Task**: Implement a complete storage security and lifecycle solution:
- Create a storage account with hierarchical namespace enabled (Data Lake Storage Gen2)
- Configure storage firewall to allow access from specific VNets only
- Set up private endpoints for secure connectivity
- Implement blob lifecycle management with rules:
  - Move to Cool tier after 30 days
  - Move to Archive tier after 90 days
  - Delete after 7 years
- Enable soft delete for blobs (7 days retention)
- Configure blob versioning
- Set up object replication to another region
- Implement customer-managed encryption keys using Azure Key Vault

**Expected Outcome**: A secure, cost-optimized storage solution with automated lifecycle management.

---

## Question 5 - Expert (Multi-Region Storage with Disaster Recovery) 💰
**Scenario**: Global Enterprise Corp requires a robust storage architecture across multiple regions with disaster recovery, compliance, and automated data management. They handle sensitive financial data requiring encryption at rest and in transit.

**Task**: Design and implement enterprise-grade storage architecture:
- Create storage accounts in two regions (primary and secondary)
- Configure Geo-Redundant Storage (GRS) with read access (RA-GRS)
- Set up cross-region replication for critical containers
- Implement Advanced Threat Protection for storage accounts
- Configure diagnostic settings and monitoring alerts
- Create automation using Azure PowerShell/CLI for:
  - Automated backup of blob containers
  - Daily compliance reports
  - Cost optimization recommendations
- Set up immutable blob storage for compliance
- Configure network routing preferences for optimal performance
- Implement data classification and protection policies
- Create disaster recovery runbook with RTO/RPO objectives

**Expected Outcome**: Enterprise-ready storage infrastructure with automated DR, compliance, and monitoring.

---

## Hints and Solutions

### Question 1 Hints:
- Storage account names must be globally unique and lowercase
- Static website hosting is found under "Data management" in storage account settings
- Default documents can be set to "index.html"
- LRS provides 3 copies within a single datacenter

### Question 2 Hints:
- SAS tokens can be generated from Azure portal or programmatically
- IP restrictions are under "Allowed IP addresses" in SAS generation
- Storage Explorer can connect using SAS URL directly
- Stored access policies allow you to revoke access even after SAS distribution

### Question 3 Hints:
- Premium file shares require FileStorage account type
- Identity-based auth requires domain-joined storage account
- Use `net use` command in Windows or PowerShell `New-PSDrive`
- File share snapshots are different from blob snapshots
- Consider Azure File Sync for hybrid scenarios

### Question 4 Hints:
- Data Lake Storage Gen2 requires "hierarchical namespace" enabled during creation
- Private endpoints are created in the Virtual Network section
- Lifecycle management uses JSON rules with conditions and actions
- Soft delete is configured per storage service (blob, files, etc.)
- Object replication requires versioning to be enabled on both source and destination

### Question 5 Hints:
- RA-GRS provides read access to secondary region during outages
- Advanced Threat Protection is available under Security + networking
- Use Azure Monitor for diagnostic settings and alerts
- Immutable storage requires container-level policies
- Consider using Azure Storage SDKs for automation
- Network routing can be optimized for performance or cost
- Document RTO (Recovery Time Objective) and RPO (Recovery Point Objective) requirements