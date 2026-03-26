# Azure Security Checklist ☁️

> Security hardening checklist for **Microsoft Azure**.
> Covers Entra ID, RBAC, VNet, Storage, Defender for Cloud, Key Vault, and Compliance.

[![CyberAI Agency](https://img.shields.io/badge/By-CyberAI_Agency-4D148C?style=flat-square)](https://github.com/CyberAI-Agency)

> 💡 Automate this checklist with [CyberAI Agency multi-cloud tools](#automate-this-checklist).

*[← Back to Main Checklist](./README.md)*

---

## Contents

- [Entra ID (Azure AD)](#entra-id-azure-ad)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [Networking (VNet)](#networking-vnet)
- [Compute (VMs)](#compute-vms)
- [Storage Accounts](#storage-accounts)
- [Databases](#databases)
- [Logging & Monitoring](#logging--monitoring)
- [Microsoft Defender for Cloud](#microsoft-defender-for-cloud)
- [Key Vault](#key-vault)
- [App Registrations & OAuth](#app-registrations--oauth)
- [Compliance & Governance](#compliance--governance)
- [Incident Response Readiness](#incident-response-readiness)
- [Automate This Checklist](#automate-this-checklist)

---

## Entra ID (Azure AD)

### Users & Authentication

- 🔴 Enforce MFA for all users — no exceptions for admin accounts
- 🔴 Block legacy authentication protocols (Basic Auth, SMTP AUTH) via Conditional Access
- 🔴 Enable Entra ID Identity Protection and act on high-risk sign-in alerts immediately
- ✅ Require password complexity — minimum 12 characters, ban common passwords
- ✅ Disable user ability to consent to third-party app permissions without admin approval
- ✅ Enable Self-Service Password Reset (SSPR) with MFA verification
- ✅ Use passwordless authentication (FIDO2, Windows Hello) for high-value accounts
- ✅ Enable Entra ID audit logs and forward to a central SIEM
- 📋 Review inactive users quarterly — disable accounts with 60+ days of no sign-in
- 📋 Audit guest (B2B) accounts monthly — remove guests with no recent activity
- ⚠️ Enable continuous access evaluation to revoke tokens in near real-time on risk events

### Privileged Identity Management (PIM)

- 🔴 Enable PIM for all privileged roles — no permanently active admin assignments
- ✅ Require MFA and justification for privileged role activation
- ✅ Set maximum activation duration — Global Admin activation should not exceed 8 hours
- ✅ Enable PIM approval workflows for the most sensitive roles (Global Admin, Security Admin)
- ✅ Configure PIM alerts for suspicious privileged activity
- 📋 Conduct quarterly access reviews for all privileged roles using Entra ID Access Reviews
- 📋 Review PIM activation history monthly — flag unusual patterns

### Conditional Access

- 🔴 Create a baseline Conditional Access policy requiring MFA for all users on all apps
- 🔴 Block access from legacy authentication protocols — create an explicit block policy
- ✅ Require compliant or hybrid Azure AD-joined devices for access to sensitive applications
- ✅ Block sign-ins from high-risk countries not relevant to your business
- ✅ Create a break-glass emergency access account excluded from all Conditional Access policies
- ✅ Require re-authentication for high-risk sign-ins detected by Identity Protection
- 📋 Review Conditional Access policies quarterly — check for gaps and conflicts
- ⚠️ Implement named locations to improve accuracy of geographic-based policies

---

## Role-Based Access Control (RBAC)

- 🔴 Follow least-privilege — never assign Owner or Contributor at subscription scope unless required
- 🔴 Remove all direct role assignments to users — use groups for all RBAC assignments
- ✅ Use built-in roles where they meet requirements — create custom roles only when necessary
- ✅ Scope role assignments as narrowly as possible — resource group or resource level preferred
- ✅ Use Managed Identities for service-to-service authentication — no stored credentials
- ✅ Avoid assigning User Access Administrator role — it enables privilege escalation
- ✅ Review and remove classic administrator (co-administrator) assignments
- 📋 Conduct quarterly access reviews for all subscription-level role assignments
- 📋 Audit cross-subscription role assignments monthly
- ⚠️ Use Azure Blueprint or Policy to enforce RBAC guardrails at management group level

---

## Networking (VNet)

### Network Security Groups (NSGs)

- 🔴 Remove all inbound rules allowing SSH (22) or RDP (3389) from `0.0.0.0/0`
- 🔴 Never allow unrestricted inbound access on database ports (1433, 3306, 5432)
- ✅ Apply NSGs at both the subnet and NIC level for defence in depth
- ✅ Use Application Security Groups to simplify NSG rules for multi-tier applications
- ✅ Enable NSG Flow Logs and send to Storage Account or Log Analytics
- ✅ Use Azure Bastion for secure VM access — eliminate public RDP/SSH exposure
- 📋 Audit NSG rules quarterly — remove stale and overly permissive rules
- ⚠️ Use Azure Firewall for centralised egress control and threat intelligence filtering

### VNet Architecture

- ✅ Use separate VNets or subnets per environment and workload tier
- ✅ Place databases and backend services in private subnets with no public endpoints
- ✅ Use Private Endpoints for PaaS services (Storage, Key Vault, SQL) to avoid public internet
- ✅ Use VNet Service Endpoints as a minimum when Private Endpoints are not feasible
- ✅ Enable Azure DDoS Protection Standard for production VNets
- 📋 Review VNet peering connections quarterly — validate all peerings are intentional
- ⚠️ Implement Azure Web Application Firewall (WAF) for all internet-facing applications

---

## Compute (VMs)

### Virtual Machine Security

- 🔴 Disable RDP and SSH public exposure — use Azure Bastion exclusively
- 🔴 Apply OS updates and patches within 30 days of a critical patch release
- ✅ Enable Microsoft Defender for Servers on all VMs
- ✅ Use managed identities for VM-to-Azure-service authentication — no stored credentials
- ✅ Enable Azure Disk Encryption using customer-managed keys in Key Vault
- ✅ Use Just-In-Time (JIT) VM access for emergency admin access requirements
- ✅ Enable Azure Monitor Agent on all VMs for log collection
- ✅ Disable public IP addresses on VMs unless explicitly required
- 📋 Review running VMs monthly — deallocate or delete unused VMs
- 📋 Audit VMs without Defender for Servers enabled quarterly
- ⚠️ Use Trusted Launch to enable Secure Boot and vTPM on supported VM sizes

### VM Images

- ✅ Use Azure Marketplace images from verified publishers as your base
- ✅ Use Azure Image Builder to create hardened, pre-validated custom images
- ✅ Scan custom images with Defender for Cloud before deployment
- ⚠️ Restrict shared image gallery access to authorised teams only

---

## Storage Accounts

- 🔴 Disable anonymous public access on all storage accounts
- 🔴 Disable shared key access where possible — use Entra ID authentication instead
- 🔴 Require secure transfer (HTTPS) on all storage accounts
- ✅ Enable soft delete for blobs and containers on all storage accounts
- ✅ Use customer-managed keys (CMK) from Key Vault for storage encryption
- ✅ Enable storage account logging — Blob, Queue, and Table read/write/delete operations
- ✅ Use Private Endpoints for storage — eliminate public internet exposure
- ✅ Apply storage account resource locks to prevent accidental deletion
- ✅ Configure network rules — restrict access to known VNets and IP ranges
- ✅ Enable Microsoft Defender for Storage for malware detection and anomaly alerts
- 📋 Audit SAS token expiry quarterly — revoke tokens with no expiry or excessive scope
- 📋 Review storage account network rules monthly — validate allowed IP ranges
- ⚠️ Enable immutable storage (WORM) for audit logs and compliance records

---

## Databases

- 🔴 Disable public network access on all Azure SQL, Cosmos DB, and PostgreSQL instances
- 🔴 Rotate database admin credentials every 90 days using Key Vault secrets rotation
- ✅ Use Private Endpoints for all database services
- ✅ Enable Transparent Data Encryption (TDE) with customer-managed keys
- ✅ Enable Microsoft Defender for SQL for threat detection and vulnerability assessment
- ✅ Enable Advanced Threat Protection — alerts on SQL injection, anomalous access, brute force
- ✅ Enable SQL Auditing and send audit logs to Log Analytics or Storage
- ✅ Use Azure AD authentication for databases — disable SQL authentication where possible
- 📋 Run SQL Vulnerability Assessment monthly — remediate findings promptly
- 📋 Review database firewall rules quarterly — remove stale IP allowlist entries
- ⚠️ Enable Long-Term Backup Retention aligned to your compliance requirements

---

## Logging & Monitoring

- 🔴 Enable Azure Activity Log collection and retain for minimum 365 days
- 🔴 Send Entra ID sign-in logs and audit logs to Log Analytics
- ✅ Enable diagnostic settings on all critical Azure resources — send to Log Analytics
- ✅ Create Azure Monitor alerts for: Entra ID admin role changes, subscription RBAC changes, Key Vault access, NSG modifications
- ✅ Enable Microsoft Sentinel (or equivalent SIEM) for correlation and threat detection
- ✅ Use Azure Workbooks for security dashboard visualisation
- 📋 Review alert rules monthly — tune thresholds to reduce false positives
- 📋 Audit Log Analytics workspace access — restrict who can delete or export logs
- ⚠️ Configure diagnostic settings using Azure Policy to auto-enable on new resources

---

## Microsoft Defender for Cloud

- 🔴 Enable Defender for Cloud across all subscriptions at the Standard tier
- 🔴 Achieve and maintain a Secure Score of 70%+ as a baseline target
- ✅ Enable all Defender plans relevant to your workloads (Servers, Storage, SQL, Containers, Key Vault)
- ✅ Configure regulatory compliance assessment aligned to your framework (CIS, PCI-DSS, ISO 27001)
- ✅ Set up email notifications for High and Critical security alerts
- ✅ Integrate Defender for Cloud findings with your SIEM
- ✅ Use the Attack Path Analysis feature to understand exploitable paths
- 📋 Review Secure Score recommendations weekly — prioritise High severity items
- 📋 Review and act on all Critical security alerts within 24 hours
- ⚠️ Enable Defender for DevOps to scan IaC templates and code repositories

---

## Key Vault

- ✅ Use Key Vault for all cryptographic keys, secrets, and certificates — never in code
- ✅ Use customer-managed keys from Key Vault for Azure service encryption
- ✅ Enable soft delete and purge protection on all Key Vaults
- ✅ Use Azure RBAC for Key Vault access control — migrate away from legacy access policies
- ✅ Enable Key Vault diagnostic logging — forward to Log Analytics
- ✅ Enable Microsoft Defender for Key Vault for anomaly detection
- ✅ Restrict Key Vault network access — use Private Endpoints or VNet service endpoints
- ✅ Rotate secrets and keys automatically using Key Vault rotation policies
- 📋 Audit Key Vault access logs quarterly — flag unusual secret access patterns
- 📋 Review certificate expiry dates monthly — renew certificates before expiry
- ⚠️ Use HSM-backed keys (Azure Managed HSM) for highest-sensitivity workloads

---

## App Registrations & OAuth

- 🔴 Disable OAuth implicit grant flow on all app registrations — use Authorization Code + PKCE
- 🔴 Remove wildcard or overly broad redirect URIs — use exact URIs only
- ✅ Audit app registration API permissions — remove permissions not actively used
- ✅ Require admin consent for high-privilege API permissions (User.ReadWrite.All etc.)
- ✅ Set application credential (client secret) expiry — maximum 12 months
- ✅ Use managed identities or certificate credentials instead of client secrets where possible
- ✅ Enable Entra ID app governance policies to detect overprivileged apps
- 📋 Audit all app registrations with client secrets older than 90 days
- 📋 Review third-party app consent grants quarterly — revoke unused permissions
- ⚠️ Implement app-level Conditional Access policies for sensitive applications

---

## Compliance & Governance

- ✅ Apply Azure Policy to enforce security baselines across all subscriptions
- ✅ Use Management Groups to apply governance policies hierarchically
- ✅ Tag all resources consistently — owner, environment, cost-center, data-classification
- ✅ Use Azure Blueprints or Bicep/Terraform to deploy environments with security baked in
- ✅ Set Azure Budgets and Cost Anomaly Detection alerts per subscription
- 📋 Run CIS Azure Foundations Benchmark assessment quarterly
- 📋 Review Azure Policy compliance dashboard weekly — remediate non-compliant resources
- ⚠️ Use Microsoft Purview for data governance and sensitive data classification

---

## Incident Response Readiness

- ✅ Document an Azure-specific incident response playbook
- ✅ Test IR procedures at least annually with a tabletop exercise
- ✅ Know how to isolate a compromised VM (NSG change, disable NIC, capture disk snapshot)
- ✅ Know how to revoke a compromised managed identity or service principal immediately
- ✅ Ensure Activity Logs are in a dedicated storage account with delete locks applied
- ✅ Pre-configure break-glass emergency access accounts excluded from Conditional Access
- 📋 Review and update the Azure IR playbook quarterly
- ⚠️ Subscribe to Azure Service Health alerts for security advisories

---

## Automate This Checklist

| Checklist Area | Tool | What It Automates |
|---|---|---|
| Entra ID · RBAC · MFA | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | MFA gaps, stale credentials, overpermissioned roles across Azure + multi-cloud |
| IAM · Privesc Paths | [IAMAnalyzerAI](https://github.com/CyberAI-Agency/IAMAnalyzerAI) | AI agent mapping Azure RBAC privilege escalation paths |
| JWT · OAuth Tokens | [JWTAnalyzer](https://github.com/CyberAI-Agency/JWTAnalyzer) | Azure AD JWT weakness detection — algorithm confusion, missing claims |
| Storage · Secrets | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Scans Azure Blob Storage for hardcoded credentials with AI validation |
| Logging · SIEM | [SIEMForge](https://github.com/CyberAI-Agency/SIEMForge) | Normalises Azure Monitor logs to ECS format for any SIEM |
| CSPM | [CSPMlite](https://github.com/CyberAI-Agency/CSPMlite) | CSPM dashboard combining findings across all Azure security checks |
| Threat Hunting | [ThreatHunterAI](https://github.com/CyberAI-Agency/ThreatHunterAI) | AI threat hunting over Azure Monitor and Entra ID logs |
| SOC Triage | [SOCAnalystAI](https://github.com/CyberAI-Agency/SOCAnalystAI) | AI L1 analyst — triages Defender for Cloud alerts automatically |
| Monitoring | [CloudGuardianAI](https://github.com/CyberAI-Agency/CloudGuardianAI) | Autonomous 24/7 posture monitoring agent for Azure |
| Compliance | [ComplianceCopilotAI](https://github.com/CyberAI-Agency/ComplianceCopilotAI) | AI GRC copilot for CIS Azure · NIST · ISO 27001 |
| Red Team Practice | [CloudRaider](https://github.com/CyberAI-Agency/CloudRaider) | MITRE ATT&CK mapped Azure attack simulation for purple team exercises |

---

*[← Back to Main Checklist](./README.md)*
