# AZ-104 Practice: Infrastructure Diagram Scenarios

## Overview
Creating infrastructure diagrams is a crucial skill for Azure Administrators. This practice file provides scenarios where you'll design complete Azure architectures, helping you understand how different services work together and prepare for architecture-related exam questions.

## How to Use This Guide
1. **Read each scenario carefully** - understand the business requirements
2. **Design the architecture** - sketch on paper or use digital tools
3. **Document your decisions** - explain why you chose specific services
4. **Validate your design** - check against Azure best practices
5. **Cost considerations** - estimate and optimize costs

## Recommended Diagramming Tools
- **Free**: Draw.io (diagrams.net), Visio Online, Azure Icons (official)
- **Paid**: Lucidchart, Microsoft Visio, Creately
- **Paper**: Sometimes the best way to start thinking through architectures

---

## Scenario 1 - Basic (Small Business Website)
**Business Context**: 
TechStart Inc. is a small software company with 20 employees. They need to migrate their existing on-premises website and small database to Azure. They want a cost-effective solution with basic high availability.

**Requirements**:
- Public-facing website (ASP.NET application)
- SQL Server database with <10GB data
- Support for 100-500 concurrent users
- 99.9% uptime requirement
- Development and production environments
- Basic monitoring and backup
- Budget: $500-800/month

**Your Task**: Create an infrastructure diagram that includes:
- Compute resources for web application
- Database solution
- Network architecture with security
- Backup and monitoring strategy
- Development/Production separation

**Key Design Decisions to Consider**:
- App Service vs. Virtual Machines
- Azure SQL Database vs. SQL on VMs
- Single region vs. multi-region deployment
- Cost optimization strategies

---

## Scenario 2 - Intermediate (Multi-Tier E-commerce Platform)
**Business Context**: 
RetailCorp operates an e-commerce platform that experiences seasonal traffic spikes (Black Friday, holidays). They need a scalable, secure solution that can handle traffic variations while maintaining performance.

**Requirements**:
- Web tier: Handle 1,000-10,000 concurrent users
- Application tier: Microservices architecture
- Database tier: Product catalog, user data, order processing
- File storage: Product images, user uploads
- Global user base with primary market in US and Europe
- PCI DSS compliance requirements
- Auto-scaling capabilities
- CDN for static content
- 99.95% uptime SLA

**Your Task**: Create an infrastructure diagram showing:
- Multi-tier architecture with proper segmentation
- Load balancing and auto-scaling configuration
- Database architecture for different data types
- Content delivery and caching strategy
- Security controls and compliance measures
- Monitoring and alerting setup

**Advanced Considerations**:
- Microservices container strategy
- Data replication and backup across regions
- Security zones and network isolation
- Performance optimization techniques

---

## Scenario 3 - Advanced (Hybrid Cloud Manufacturing)
**Business Context**: 
GlobalManufacturing Corp has production facilities worldwide with existing on-premises infrastructure. They want to extend to Azure for analytics, backup, and new applications while maintaining on-premises production systems.

**Requirements**:
- 5 production facilities with on-premises servers
- Real-time IoT data from manufacturing equipment
- Big data analytics for predictive maintenance
- ERP system integration (on-premises)
- Disaster recovery for critical systems
- Compliance with industry regulations (GDPR, SOX)
- Global workforce requiring secure remote access
- Hybrid identity management
- Network latency <50ms for critical applications

**Your Task**: Design a comprehensive hybrid architecture including:
- Hybrid connectivity solutions
- Identity and access management strategy
- IoT data ingestion and processing pipeline
- Analytics and machine learning components
- Disaster recovery architecture
- Security and compliance framework
- Network optimization for global access

**Expert-Level Considerations**:
- ExpressRoute vs. VPN connectivity design
- Data sovereignty and residency requirements
- Edge computing scenarios
- Multi-cloud considerations

---

## Scenario 4 - Expert (Financial Services Platform) 💰
**Business Context**: 
SecureBank provides online banking services to 2 million customers. They're migrating to Azure while meeting strict regulatory requirements. The platform handles sensitive financial data and requires maximum security, availability, and performance.

**Requirements**:
- 24/7 availability (99.99% uptime)
- Handle 50,000+ concurrent transactions
- Multi-region active-active deployment
- Zero-tolerance for data loss
- Regulatory compliance (PCI DSS, SOX, local banking regulations)
- Real-time fraud detection
- Encrypted data at rest and in transit
- Audit logging for all transactions
- Disaster recovery with <1 minute RTO, <5 seconds RPO
- Integration with existing mainframe systems

**Your Task**: Create an enterprise-grade architecture diagram covering:
- High-availability multi-region architecture
- Security architecture with defense-in-depth
- Data architecture for different data classifications
- Real-time processing and analytics pipeline
- Compliance and auditing framework
- Disaster recovery and business continuity
- Performance optimization and monitoring
- Integration patterns for legacy systems

**Critical Design Elements**:
- Network micro-segmentation
- Advanced threat protection
- Data classification and protection
- Regulatory compliance mapping
- Performance at scale considerations

---

## Scenario 5 - Complex (Global SaaS Platform) 💰
**Business Context**: 
CloudSoft Inc. provides a SaaS platform used by 10,000+ enterprise customers worldwide. They need a scalable, multi-tenant architecture that can support millions of users while providing isolation, customization, and high performance for each tenant.

**Requirements**:
- Multi-tenant SaaS architecture
- Global deployment across 6 regions
- Support for 5M+ end users across all tenants
- Tenant isolation and customization capabilities
- Real-time analytics and reporting
- API-first architecture with rate limiting
- DevOps pipeline with blue-green deployments
- Cost optimization with tenant-based chargeback
- 99.99% availability per region
- Auto-scaling based on tenant usage patterns
- Data residency compliance for different countries

**Your Task**: Design a comprehensive SaaS platform architecture including:
- Multi-tenant architecture patterns
- Global load balancing and traffic routing
- Container orchestration strategy
- Data architecture with tenant isolation
- API management and security
- Analytics and monitoring per tenant
- Cost management and chargeback systems
- CI/CD pipeline architecture
- Backup and disaster recovery per tenant

**Advanced Architecture Patterns**:
- Tenant isolation strategies (shared, siloed, pooled)
- Global data distribution and synchronization
- Event-driven architecture patterns
- Serverless computing integration
- Cost allocation and optimization algorithms

---

## Validation Checklist

After creating each diagram, validate your design against these criteria:

### Technical Validation
- [ ] All components are connected properly
- [ ] Security boundaries are clearly defined
- [ ] Data flow is logical and efficient
- [ ] Backup and recovery strategies are included
- [ ] Monitoring and alerting are comprehensive
- [ ] Network design supports the application architecture

### Business Validation
- [ ] Solution meets all stated requirements
- [ ] Design supports business growth and scale
- [ ] Cost estimates align with budget constraints
- [ ] Compliance requirements are addressed
- [ ] Performance requirements can be met
- [ ] Operational complexity is manageable

### Azure Best Practices
- [ ] Follows Azure Well-Architected Framework principles
- [ ] Uses appropriate Azure services for each requirement
- [ ] Implements proper resource organization (subscriptions, resource groups)
- [ ] Security follows defense-in-depth principles
- [ ] High availability and disaster recovery are properly designed
- [ ] Cost optimization opportunities are identified

---

## Study Tips for Infrastructure Design

### Understanding Service Relationships
- Learn how different Azure services integrate
- Understand data flow between services
- Know the networking requirements for each service
- Practice identifying single points of failure

### Common Architecture Patterns
- **N-Tier Applications**: Web, App, Database tiers
- **Microservices**: Container-based, loosely coupled services
- **Event-Driven**: Asynchronous processing patterns
- **Hub-Spoke**: Centralized networking model
- **Serverless**: Function-based computing

### Cost Optimization Strategies
- Use appropriate service tiers for workload requirements
- Consider Reserved Instances for predictable workloads
- Implement auto-scaling to match demand
- Use storage tiers for different data access patterns
- Plan for data transfer costs between regions

### Security Design Principles
- Implement defense-in-depth
- Use network segmentation
- Apply principle of least privilege
- Enable logging and monitoring
- Plan for compliance requirements

### Performance Considerations
- Design for scalability from the beginning
- Consider data locality and latency
- Plan for peak load scenarios
- Use caching strategies effectively
- Optimize database design and queries

Remember: The goal isn't just to pass the exam, but to develop real-world architecture skills that will make you an effective Azure Administrator!