# AZ-104 Practice Questions: Azure Identities and Governance (20-25%)

## Overview
This section covers managing Microsoft Entra users and groups, access to Azure resources, and Azure subscriptions and governance.

---

## Question 1 - Basic (Microsoft Entra ID Users)
**Scenario**: Your organization is onboarding 50 new employees across different departments. As an Azure Administrator, you need to create user accounts for these employees in Microsoft Entra ID.

**Task**: Create a new user account in Microsoft Entra ID with the following requirements:
- Username: `john.doe@yourcompany.onmicrosoft.com`
- Display Name: John Doe
- Job Title: Marketing Specialist
- Department: Marketing
- Usage Location: United States
- Assign a temporary password and require password change on first sign-in

**Expected Outcome**: User should be created successfully and appear in the Microsoft Entra ID users list.

---

## Question 2 - Intermediate (RBAC and Role Assignments)
**Scenario**: Contoso Ltd has a development team that needs specific access to Azure resources. The team lead needs to manage virtual machines in the Development resource group, while team members should only have read access to the same resources.

**Task**: Configure role-based access control with the following requirements:
- Create a custom security group called "Development Team"
- Add 2 test users to this group
- Assign the "Virtual Machine Contributor" role to the team lead at the Development resource group scope
- Assign the "Reader" role to the Development Team group at the same scope
- Verify the role assignments are working correctly

**Expected Outcome**: Team lead can start/stop VMs, team members can only view VMs.

---

## Question 3 - Intermediate (Azure Policy Implementation)
**Scenario**: Your company has a compliance requirement that all storage accounts must use HTTPS traffic only, and no storage accounts should allow public blob access. You need to implement governance controls to enforce this policy.

**Task**: Implement Azure Policy with the following requirements:
- Create a policy that denies creation of storage accounts without "Secure transfer required" enabled
- Create a policy that denies storage accounts with public blob access
- Assign these policies to a test resource group
- Test the policy by attempting to create non-compliant storage accounts

**Expected Outcome**: Non-compliant storage accounts should be denied creation with policy violation messages.

---

## Question 4 - Advanced (Self-Service Password Reset Configuration)
**Scenario**: Your organization wants to reduce helpdesk calls related to password resets. You need to implement Self-Service Password Reset (SSPR) for all users with specific authentication methods and customization.

**Task**: Configure SSPR with the following requirements:
- Enable SSPR for all users in the organization
- Require 2 authentication methods for reset
- Configure available methods: Mobile phone, Email, and Security questions
- Set up 3 custom security questions
- Configure password writeback to on-premises AD (simulate if no on-premises)
- Customize the SSPR portal with company branding
- Test SSPR functionality with a test user

**Expected Outcome**: Users can successfully reset their passwords using the configured methods.

---

## Question 5 - Expert (Complex Governance with Management Groups) 💰
**Scenario**: Fabrikam Corporation has multiple Azure subscriptions for different business units (Production, Development, HR, Finance). They need a hierarchical governance structure with different policies and RBAC assignments for each business unit, with some corporate-wide policies that apply to all subscriptions.

**Task**: Design and implement a comprehensive governance solution:
- Create a management group hierarchy: Root → Corporate → Business Units (Prod, Dev, HR, Finance)
- Move existing subscriptions to appropriate management groups
- Create and assign corporate-wide policies at the Corporate level:
  - Require specific tags (Environment, Owner, CostCenter)
  - Restrict VM SKUs to standard sizes only
  - Enforce diagnostic settings for all resources
- Create business unit-specific policies:
  - Production: Deny deletion of resources
  - Development: Allow all VM sizes but require approval workflow
- Configure RBAC at different levels with custom roles
- Set up budget alerts at subscription level
- Implement resource locks on critical Production resources

**Expected Outcome**: A complete governance framework where policies cascade down and business units have appropriate access controls.

---

## Hints and Solutions

### Question 1 Hints:
- Navigate to Microsoft Entra ID → Users → New User
- Don't forget to set the Usage Location for license assignment
- The temporary password can be auto-generated
- Consider bulk user creation for 50+ users in real scenarios

### Question 2 Hints:
- Use Microsoft Entra ID → Groups to create security groups
- RBAC assignments are done at the resource group level via Access Control (IAM)
- Use "Check Access" feature to verify permissions
- Remember that permissions are additive in RBAC

### Question 3 Hints:
- Look for built-in policies first before creating custom ones
- Use "Secure transfer required should be enabled on storage accounts" built-in policy
- Policy effects: Deny prevents resource creation, DeployIfNotExists can auto-configure
- Test policies on a small scope first

### Question 4 Hints:
- SSPR is configured in Microsoft Entra ID → Password reset
- Mobile phone requires Azure MFA to be configured
- Security questions should be localized for your region
- Test with an incognito browser window

### Question 5 Hints:
- Management Groups can be nested up to 6 levels deep
- Policies assigned at higher levels inherit to lower levels
- Use Azure Policy initiative (policy sets) for multiple related policies
- Resource locks prevent accidental deletion but don't stop authorized changes
- Consider using Azure Blueprints for complex deployments
- Budget alerts are configured in Cost Management + Billing