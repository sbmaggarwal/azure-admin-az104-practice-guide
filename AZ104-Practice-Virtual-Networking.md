# AZ-104 Practice Questions: Virtual Networking (15-20%)

## Overview
This section covers virtual networks configuration, secure access, and name resolution/load balancing.

---

## Question 1 - Basic (Virtual Network and Subnets)
**Scenario**: A startup company needs to create a basic Azure network infrastructure for their web application. They need separate subnets for web servers and database servers with proper segmentation.

**Task**: Create a virtual network infrastructure with the following requirements:
- Virtual Network: "startup-vnet" with address space 10.1.0.0/16
- Subnets:
  - Web tier: 10.1.1.0/24
  - Database tier: 10.1.2.0/24
- Create a Network Security Group (NSG) for web subnet allowing HTTP (80) and HTTPS (443)
- Create an NSG for database subnet allowing SQL Server (1433) only from web subnet
- Deploy a VM in each subnet to test connectivity

**Expected Outcome**: VNet created with proper subnet segmentation and NSG rules controlling traffic flow.

---

## Question 2 - Intermediate (VNet Peering and Connectivity)
**Scenario**: Two business divisions in your organization have separate Azure subscriptions and VNets. The HR division needs to access shared services hosted in the IT division's network while maintaining security boundaries.

**Task**: Configure cross-subscription VNet peering:
- Create two VNets in different resource groups (simulate different subscriptions):
  - IT-VNet: 10.10.0.0/16 with subnet 10.10.1.0/24
  - HR-VNet: 10.20.0.0/16 with subnet 10.20.1.0/24
- Configure bidirectional VNet peering
- Set up custom DNS resolution between VNets
- Create VMs in each VNet and test connectivity
- Configure route tables to control traffic flow
- Implement NSGs to allow only specific services between VNets

**Expected Outcome**: VMs in different VNets can communicate through peering with controlled access.

---

## Question 3 - Intermediate (Azure Bastion and Secure Access) 💰
**Scenario**: Your company has strict security requirements and wants to eliminate public IP addresses on VMs while maintaining secure administrative access. All VM management should go through a secure, centralized solution.

**Task**: Implement Azure Bastion for secure VM access:
- Create a VNet with AzureBastionSubnet (minimum /26)
- Deploy Azure Bastion service
- Create VMs without public IP addresses
- Configure Network Security Groups to block direct SSH/RDP
- Test secure access to VMs through Azure Bastion
- Configure Just-in-Time (JIT) access for additional security
- Set up conditional access policies for Bastion access
- Enable Bastion diagnostic logging

**Expected Outcome**: Secure access to VMs without public IPs using Azure Bastion with comprehensive logging.

---

## Question 4 - Advanced (Load Balancer and Application Gateway) 💰
**Scenario**: An e-commerce company needs to deploy a high-availability web application with SSL termination, path-based routing, and backend health monitoring across multiple regions.

**Task**: Implement a comprehensive load balancing solution:
- Deploy Application Gateway with:
  - WAF (Web Application Firewall) enabled
  - SSL certificate for custom domain
  - Path-based routing rules (/api → backend, /* → frontend)
  - Backend health probes
- Create VM Scale Set as backend pool
- Configure Azure Load Balancer for internal traffic:
  - Health probes for database tier
  - Load balancing rules for SQL traffic
- Set up Public IP with DDoS protection
- Configure Traffic Manager for multi-region failover:
  - Primary region: East US
  - Secondary region: West US
  - Health monitoring for automatic failover
- Implement Connection Monitor for end-to-end connectivity testing

**Expected Outcome**: Multi-tier application with comprehensive load balancing, security, and monitoring.

---

## Question 5 - Expert (Complex Network Architecture with Hub-Spoke) 💰
**Scenario**: Global Corporation needs a hub-spoke network architecture across multiple Azure regions with on-premises connectivity, centralized services, and micro-segmentation for different business units.

**Task**: Design and implement enterprise network architecture:
- Create Hub-Spoke topology:
  - Hub VNet with shared services (DNS, NTP, monitoring)
  - Spoke VNets for different business units (Finance, HR, Development)
  - Azure Firewall in hub for centralized security
- Configure VPN Gateway or ExpressRoute (simulate on-premises)
- Implement Network Virtual Appliances (simulate with VMs)
- Set up Azure DNS private zones with auto-registration
- Configure User Defined Routes (UDRs) for traffic control
- Implement Azure Private DNS Resolver
- Set up service endpoints and private endpoints for PaaS services
- Configure network monitoring with:
  - Network Watcher
  - Connection Monitor
  - Flow logs and traffic analytics
  - Azure Monitor Network Insights
- Implement Azure Virtual WAN (optional advanced scenario)
- Set up cross-region connectivity with Global VNet Peering

**Expected Outcome**: Enterprise-grade network architecture with centralized security, monitoring, and optimized routing.

---

## Hints and Solutions

### Question 1 Hints:
- VNet address spaces cannot overlap if you plan to peer them later
- NSG rules are processed by priority (lower number = higher priority)
- Default NSG rules allow inbound traffic within VNet
- Use "Any" for protocol when allowing multiple ports
- Test connectivity using ping, telnet, or PowerShell Test-NetConnection

### Question 2 Hints:
- VNet peering is not transitive by default
- Custom DNS should point to Azure-provided DNS (168.63.129.16) for Azure name resolution
- Route tables override system routes
- Use effective routes view to troubleshoot routing issues
- NSG flow logs help troubleshoot connectivity problems

### Question 3 Hints:
- AzureBastionSubnet is a reserved name and cannot be changed
- Bastion requires a Standard SKU public IP
- JIT access requires Microsoft Defender for Cloud
- Conditional access policies are configured in Entra ID
- Bastion supports copy/paste for RDP sessions

### Question 4 Hints:
- Application Gateway requires its own subnet (minimum /28)
- WAF has different rule sets (OWASP, Microsoft_BotManagerRuleSet)
- SSL certificates can be managed through Key Vault integration
- Traffic Manager uses DNS for load balancing (not proxy)
- Connection Monitor requires Network Watcher extension on VMs

### Question 5 Hints:
- Hub-spoke reduces VNet peering complexity compared to full mesh
- Azure Firewall requires AzureFirewallSubnet (/26 recommended)
- ExpressRoute provides predictable bandwidth and lower latency
- Private DNS zones resolve names within VNet automatically
- Service endpoints keep traffic on Azure backbone
- Private endpoints provide private IP for PaaS services
- Virtual WAN simplifies complex networking scenarios
- Flow logs require storage account and Network Watcher