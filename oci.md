# OCI Security Checklist ☁️

> Security hardening checklist for **Oracle Cloud Infrastructure (OCI)**.
> Covers IAM, IDCS, VCN, Compute, Storage, Logging, Cloud Guard, and Compliance.

[![CyberAI Agency](https://img.shields.io/badge/By-CyberAI_Agency-4D148C?style=flat-square)](https://github.com/CyberAI-Agency)

> 💡 Automate this checklist with [CyberAI Agency OCI tools](#automate-this-checklist).

*[← Back to Main Checklist](./README.md)*

---

## Contents

- [Identity & Access Management](#identity--access-management)
- [IDCS & Identity Domains](#idcs--identity-domains)
- [Networking (VCN)](#networking-vcn)
- [Compute](#compute)
- [Object Storage](#object-storage)
- [Block & File Storage](#block--file-storage)
- [Database Security](#database-security)
- [Logging & Monitoring](#logging--monitoring)
- [Cloud Guard](#cloud-guard)
- [Security Zones & Security Advisor](#security-zones--security-advisor)
- [Key Management (Vault)](#key-management-vault)
- [Compliance & Governance](#compliance--governance)
- [Incident Response Readiness](#incident-response-readiness)
- [Automate This Checklist](#automate-this-checklist)

---

## Identity & Access Management

### Users & Groups

- 🔴 Enable MFA for all IAM users — especially those with admin privileges
- 🔴 Delete or disable the default tenancy administrator account after initial setup
- ✅ Create named user accounts — never share credentials between users
- ✅ Use groups to assign policies — never assign policies directly to individual users
- ✅ Remove unused IAM users promptly — review on a 30-day cycle
- ✅ Rotate API signing keys every 90 days
- ✅ Audit API keys — flag and rotate any keys older than 90 days
- ✅ Disable password-based console access for service and automation accounts
- ✅ Use instance principals for compute-to-OCI-service authentication instead of stored keys
- 📋 Review all IAM users quarterly — identify non-federated accounts
- 📋 Verify all human users authenticate via federation (IDCS / Entra ID / Okta)

### Policies

- 🔴 Follow least-privilege — grant minimum permissions required for each role
- 🔴 Avoid `manage all-resources in tenancy` unless absolutely necessary
- ✅ Scope policies to compartments rather than tenancy-wide where possible
- ✅ Use conditions to restrict access by tag, IP, or time where supported
- ✅ Document the business justification for every admin-level policy statement
- ✅ Audit all policies for wildcard verbs — `manage all-resources` in particular
- ✅ Remove unused and orphaned policies regularly
- 📋 Review all `manage all-resources` policies quarterly
- 📋 Verify no policies grant permissions beyond operational need
- ⚠️ Restrict `manage domains` to a dedicated identity admin group only

### Compartments

- ✅ Use compartments to isolate workloads, environments, and business units
- ✅ Apply consistent tagging — owner, environment, cost center, application
- ✅ Set compartment-level quotas to prevent resource sprawl
- ✅ Never place production and non-production workloads in the same compartment
- 📋 Review compartment structure quarterly for alignment with current org structure

---

## IDCS & Identity Domains

- 🔴 Enable MFA for all IDCS users — admin accounts in particular
- 🔴 Disable self-registration in IDCS unless explicitly required
- ✅ Integrate IDCS with your corporate identity provider (Entra ID / Okta / SAML)
- ✅ Enable sign-on policies requiring MFA for all sensitive applications
- ✅ Configure password policy — minimum 12 characters, complexity enabled, 90-day expiry
- ✅ Audit IDCS admin roles — limit membership to named, accountable individuals
- ✅ Enable IDCS audit logging and forward events to a central SIEM
- ✅ Review IDCS application grants — remove access for applications no longer in use
- ✅ Disable legacy authentication protocols where possible
- 📋 Review IDCS users quarterly — flag accounts inactive for 60+ days
- 📋 Audit IDCS group memberships — verify no unexpected additions to privileged groups
- ⚠️ Enable adaptive authentication if available in your IDCS tier

---

## Networking (VCN)

### Security Lists & NSGs

- 🔴 Remove all `0.0.0.0/0` ingress rules on SSH (22) and RDP (3389)
- 🔴 Never allow unrestricted ingress on database ports (1521, 3306, 5432, 27017)
- 🔴 Audit and remove all `0.0.0.0/0` ingress rules — restrict to known CIDRs
- ✅ Prefer Network Security Groups (NSGs) over Security Lists for workload-level control
- ✅ Apply NSGs at the VNIC level for granular isolation
- ✅ Implement separate security lists and NSGs per application tier (web, app, DB)
- ✅ Enable egress filtering — do not permit unrestricted outbound traffic
- ✅ Use OCI Bastion service for administrative access instead of public IPs
- 📋 Audit security list rules quarterly for stale or overly permissive entries
- 📋 Review NSG associations — identify orphaned NSGs with permissive rules
- ⚠️ Block ICMP from internet-facing subnets unless required for path MTU discovery

### VCN Architecture

- ✅ Separate public and private subnets — databases and app servers in private subnets
- ✅ Deploy internet-facing resources behind a Load Balancer — no public IPs on compute directly
- ✅ Use a NAT Gateway for outbound internet access from private subnets
- ✅ Use a Service Gateway for OCI service traffic — avoid routing through the internet
- ✅ Enable VCN Flow Logs for all subnets — send to Object Storage or SIEM
- ✅ Use FastConnect or VPN for on-premises connectivity
- 📋 Review route tables quarterly — investigate any unexpected routes
- ⚠️ Implement WAF for all internet-facing applications
- ⚠️ Consider OCI Network Firewall for east-west traffic inspection

---

## Compute

### Instance Security

- 🔴 Disable public IP addresses on instances unless explicitly required
- 🔴 Apply OS and software patches within 30 days of a critical patch release
- ✅ Use instance principals instead of API key files on compute instances
- ✅ Enable Secure Boot and Measured Boot on supported shapes
- ✅ Enable OCI Vulnerability Scanning Service on all compute instances
- ✅ Disable unused OS services and daemons
- ✅ Configure OS-level firewall rules in addition to NSG rules
- ✅ Use OCI Bastion for secure SSH access — never expose port 22 to the internet
- ✅ Never store credentials or API keys in instance user data scripts
- 📋 Review running instances monthly — terminate unused instances
- 📋 Audit instance metadata for accidentally exposed credentials
- ⚠️ Enable Instance Agent for OS management and vulnerability scanning

### Images

- ✅ Use Oracle-provided platform images or CIS-hardened images
- ✅ Maintain an approved custom image library with security baselines included
- ✅ Scan custom images for vulnerabilities before deploying to production
- ⚠️ Restrict who can create and share custom images in your tenancy

---

## Object Storage

- 🔴 Ensure no buckets are set to **Public** unless required for static website hosting
- 🔴 Audit Pre-Authenticated Requests (PARs) regularly — revoke unused or expired PARs
- 🔴 Never store credentials, private keys, or secrets in Object Storage buckets
- ✅ Enable server-side encryption for all buckets
- ✅ Enable Object Storage access logs and forward to SIEM
- ✅ Set bucket retention policies aligned with compliance requirements
- ✅ Use PARs with minimum necessary scope and short expiry times
- ✅ Restrict bucket access using IAM policies — never rely solely on bucket visibility
- 📋 Audit bucket visibility settings monthly — flag any unexpectedly public buckets
- 📋 Review PARs quarterly — revoke any with no expiry or overly broad scope
- ⚠️ Enable Object Versioning for critical data buckets
- ⚠️ Consider immutable storage (WORM) for audit logs and compliance records

---

## Block & File Storage

- ✅ Enable in-transit encryption for all block volumes
- ✅ Enable at-rest encryption using customer-managed keys from OCI Vault
- ✅ Restrict block volume attachment to authorized instances via IAM
- ✅ Enable volume backups with appropriate retention periods
- 📋 Audit orphaned block volumes (detached, unattached) monthly
- ⚠️ Avoid attaching a single block volume to multiple instances unless clustering requires it

---

## Database Security

- 🔴 Never expose database endpoints to the public internet
- 🔴 Rotate database admin passwords and service account credentials every 90 days
- ✅ Use OCI Vault to store all database credentials
- ✅ Enable Transparent Data Encryption (TDE) for Oracle databases
- ✅ Enable database audit logging and forward to SIEM
- ✅ Use private endpoints for all database access
- ✅ Implement IP allowlisting at the database network level
- ✅ Apply least privilege for all database user accounts
- 📋 Review database user accounts quarterly — remove unused accounts
- 📋 Audit database access logs monthly for anomalous queries
- ⚠️ Enable Data Safe for sensitive data discovery and activity monitoring

---

## Logging & Monitoring

- 🔴 Enable OCI Audit Logs for all compartments — minimum 365-day retention
- 🔴 Enable VCN Flow Logs for all subnets
- ✅ Send all audit and flow logs to a centralised location or SIEM
- ✅ Enable Service Logs for Load Balancer, API Gateway, WAF, and Object Storage
- ✅ Configure Alarms for auth failures, policy changes, and resource creation in sensitive compartments
- ✅ Enable Notifications for critical events — integrate with PagerDuty, Slack, or email
- ✅ Use the Events service to trigger automated responses to security events
- 📋 Review alarm thresholds monthly — reduce false positives and alert fatigue
- 📋 Audit who has access to audit logs — restrict modification and deletion rights
- ⚠️ Forward OCI logs to a SIEM for cross-service correlation and threat hunting

---

## Cloud Guard

- 🔴 Enable Cloud Guard in the home region with tenancy-wide scope
- 🔴 Remediate Critical and High problems within 24-48 hours
- ✅ Enable all Oracle-managed detector recipes
- ✅ Configure responder recipes for automated remediation of low-risk findings
- ✅ Set up Notifications for all new Critical and High problems
- ✅ Integrate Cloud Guard findings with your SIEM or ticketing system
- 📋 Review the Cloud Guard problem list weekly
- 📋 Audit disabled detector rules quarterly
- ⚠️ Create custom detector rules for organisation-specific policies

---

## Security Zones & Security Advisor

- ✅ Enable Security Zones for all compartments holding production workloads
- ✅ Apply Maximum Security Zone for compartments with compliance requirements
- ✅ Run OCI Security Advisor periodically to get a posture score
- 📋 Review Security Zone violations weekly — investigate and remediate promptly
- ⚠️ Document all Security Zone policy exceptions with business justification

---

## Key Management (Vault)

- ✅ Use OCI Vault for all cryptographic keys — never store keys in code or config
- ✅ Use customer-managed keys (CMK) for encryption of all sensitive data at rest
- ✅ Rotate encryption keys annually or per compliance requirements
- ✅ Enable Vault audit logs — monitor for unexpected key usage
- ✅ Restrict `manage vaults` and `manage keys` to a dedicated security group
- 📋 Audit key usage logs quarterly — flag keys unused for 90+ days
- 📋 Review and purge expired and unused secrets stored in Vault
- ⚠️ Use HSM-backed keys for highest sensitivity workloads

---

## Compliance & Governance

- ✅ Apply consistent resource tagging — owner, environment, cost-center, application, data-classification
- ✅ Use Tag Defaults to automatically apply required tags on resource creation
- ✅ Configure Tag Namespaces and enforce tagging via IAM policies
- ✅ Set compartment-level budgets and configure cost alerts
- 📋 Run CIS OCI Benchmark assessment quarterly
- 📋 Review tagging compliance monthly — remediate untagged resources
- ⚠️ Map OCI controls to your compliance framework (ISO 27001, PCI-DSS, SOC2, FedRAMP)

---

## Incident Response Readiness

- ✅ Document an OCI-specific incident response playbook
- ✅ Test IR procedures at least annually with a tabletop exercise
- ✅ Know how to capture forensic snapshots of compute instances and block volumes
- ✅ Verify your team can isolate a compromised instance quickly via NSG and route table changes
- ✅ Ensure audit logs are shipped to an immutable, separate location
- 📋 Review and update the OCI IR playbook quarterly
- 📋 Verify break-glass admin access procedure is documented and tested
- ⚠️ Subscribe to Oracle Security Alerts for OCI vulnerability notifications

---

## Automate This Checklist

| Checklist Area | Tool | What It Automates |
|---|---|---|
| IAM · Users · MFA | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | Non-federated users, MFA gaps, stale credentials, overpermissioned policies |
| IAM · MFA | [MFAWatch](https://github.com/CyberAI-Agency/MFAWatch) | Flags users without MFA — Classic IAM + IDCS |
| IAM · Policies | [PolicyScorer](https://github.com/CyberAI-Agency/PolicyScorer) | Scores every IAM policy for risk — wildcards, privesc paths |
| IAM · Privesc | [OCIAttackGraph](https://github.com/CyberAI-Agency/OCIAttackGraph) | Neo4j graph — finds shortest privilege escalation path to admin |
| IDCS · PAR | [OCI-PAR-Tracker](https://github.com/CyberAI-Agency/OCI-PAR-Tracker) | Automates Privileged Access Reviews across Classic IAM and IDCS |
| VCN · NSG | [VCN-SecurityAudit](https://github.com/CyberAI-Agency/VCN-SecurityAudit) | Audits all security lists and NSGs — flags open rules, Terraform fixes |
| Object Storage | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Scans buckets for hardcoded credentials with AI false-positive reduction |
| Cloud Guard | [CloudGuardExporter](https://github.com/CyberAI-Agency/CloudGuardExporter) | Exports findings with AI executive summaries and trend analysis |
| Logging | [SIEMForge](https://github.com/CyberAI-Agency/SIEMForge) | Normalises OCI Audit logs to ECS format for any SIEM |
| Posture (all) | [CSPMlite](https://github.com/CyberAI-Agency/CSPMlite) | CSPM dashboard combining findings across all OCI security checks |
| Compliance | [CyberPolicyAI](https://github.com/nvsaigeetham/CyberPolicyAI) | NIST 800-53 policy generator mapping OCI controls to frameworks |
| Threat Hunting | [ThreatHunterAI](https://github.com/CyberAI-Agency/ThreatHunterAI) | AI threat hunting over OCI audit logs — MITRE ATT&CK mapped |
| Red Team Practice | [CloudGoat-OCI](https://github.com/CyberAI-Agency/CloudGoat-OCI) | Vulnerable-by-design OCI CTF lab — test your defences |

---

*[← Back to Main Checklist](./README.md)*
