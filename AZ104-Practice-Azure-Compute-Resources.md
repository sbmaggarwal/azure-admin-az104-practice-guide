# AZ-104 Practice Questions: Azure Compute Resources (20-25%)

## Overview
This section covers ARM templates/Bicep files, virtual machines, containers, and Azure App Service.

---

## Question 1 - Basic (Virtual Machine Creation)
**Scenario**: A development team needs a Windows virtual machine to test their application. They require a cost-effective solution that can be easily started and stopped based on business hours.

**Task**: Create and configure a Windows virtual machine with the following specifications:
- VM Size: Standard_B2s (2 vCPUs, 4GB RAM)
- Operating System: Windows Server 2022 Datacenter
- Authentication: Password-based (use strong password)
- Create a new resource group named "dev-vm-rg"
- Configure auto-shutdown at 7 PM daily
- Connect via RDP and install IIS web server

**Expected Outcome**: VM created successfully, accessible via RDP, and auto-shutdown configured.

---

## Question 2 - Intermediate (ARM Template Deployment)
**Scenario**: Your company wants to standardize VM deployments using Infrastructure as Code. You need to create and deploy an ARM template that provisions a complete VM environment.

**Task**: Create and deploy an ARM template with the following resources:
- Virtual Network with subnet (10.0.0.0/16, subnet: 10.0.1.0/24)
- Network Security Group with RDP rule
- Public IP address
- Network Interface
- Storage account for boot diagnostics
- Virtual machine (Windows or Linux)
- Export the template after manual creation first
- Modify the template to include parameters for VM size and admin password
- Deploy the template using Azure portal or Azure CLI

**Expected Outcome**: Complete environment deployed using ARM template with parameterized values.

---

## Question 3 - Intermediate (Container Services) 💰
**Scenario**: A microservices application needs to be containerized and deployed in Azure. The application consists of a web frontend and an API backend that should scale independently.

**Task**: Deploy containerized applications using multiple Azure container services:
- Create an Azure Container Registry (ACR)
- Build and push a sample web application container image to ACR
- Deploy the container using Azure Container Instances (ACI) for testing
- Create an Azure Container Apps environment
- Deploy the same application to Container Apps with:
  - Environment variables for configuration
  - Scaling rules based on HTTP traffic
  - Ingress configuration for external access
- Configure container health probes and logging

**Expected Outcome**: Application running on both ACI and Container Apps with proper scaling and monitoring.

---

## Question 4 - Advanced (Virtual Machine Scale Sets & Availability) 💰
**Scenario**: An e-commerce website experiences variable traffic patterns and needs auto-scaling capabilities with high availability across multiple zones. The solution should handle traffic spikes automatically.

**Task**: Implement a highly available and scalable solution:
- Create a Virtual Machine Scale Set (VMSS) with:
  - Minimum 2 instances, maximum 10 instances
  - Deploy across 3 availability zones
  - Use custom script extension to install and configure web server
- Configure autoscaling rules:
  - Scale out when CPU > 75% for 5 minutes
  - Scale in when CPU < 25% for 10 minutes
- Set up Azure Load Balancer with:
  - Health probes for HTTP endpoint
  - Load balancing rules for web traffic
  - Backend pool connected to VMSS
- Configure update domains and fault domains
- Implement rolling updates for application deployment
- Set up monitoring and alerting for scale events

**Expected Outcome**: Auto-scaling web application that maintains availability during updates and traffic variations.

---

## Question 5 - Expert (App Service with Advanced Configuration) 💰
**Scenario**: Enterprise Corp needs to deploy a multi-tier web application with staging environments, custom domains, SSL certificates, and integration with various Azure services. The application requires blue-green deployment capability.

**Task**: Design and implement a comprehensive App Service solution:
- Create App Service Plan with appropriate tier for production workloads
- Deploy a web application with multiple deployment slots:
  - Production slot
  - Staging slot
  - Development slot
- Configure custom domain and SSL certificate (use App Service Managed Certificate)
- Implement application settings and connection strings for each slot
- Set up slot swapping with pre-swap validation
- Configure VNet integration for secure backend communication
- Implement:
  - Application Insights for monitoring
  - Azure Key Vault integration for secrets
  - Backup and restore policies
  - Diagnostic logging to Log Analytics workspace
- Set up CI/CD pipeline integration (simulate deployment)
- Configure Traffic Manager for multi-region deployment
- Implement Web Application Firewall (WAF) protection

**Expected Outcome**: Production-ready App Service with complete DevOps integration, security, and monitoring.

---

## Hints and Solutions

### Question 1 Hints:
- Choose the correct region to minimize costs
- B-series VMs are burstable and cost-effective for dev/test
- Auto-shutdown is under "Operations" in VM settings
- IIS can be installed via Server Manager or PowerShell: `Install-WindowsFeature -name Web-Server`
- Consider using Spot VMs for additional cost savings in development

### Question 2 Hints:
- Export template from existing deployment: Resource Group → Automation → Export template
- Parameters make templates reusable across environments
- Use Azure Resource Manager Tools extension in VS Code for template editing
- Validate templates before deployment using `az deployment group validate`
- Common parameter types: string, int, bool, array, object

### Question 3 Hints:
- ACR names must be globally unique
- Use `az acr build` to build images directly in ACR
- Container Apps provide better scaling options than Container Instances
- Environment variables can be configured during container creation
- Health probes prevent traffic to unhealthy containers

### Question 4 Hints:
- VMSS instances should use identical configurations
- Custom Script Extension can install software during VM creation
- Availability zones provide better SLA than availability sets
- Load balancer health probes determine instance health
- Planned maintenance uses update domains for zero-downtime updates

### Question 5 Hints:
- Production App Service Plans support deployment slots and custom domains
- Slot settings can be "sticky" or "swappable"
- VNet integration allows outbound connectivity to private resources
- Application Insights automatic instrumentation works with many frameworks
- Key Vault references in app settings are resolved at runtime
- WAF can be configured at Application Gateway or Front Door level
- Consider using Azure Front Door for global load balancing