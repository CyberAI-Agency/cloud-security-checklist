# GCP Security Checklist ☁️

> Security hardening checklist for **Google Cloud Platform (GCP)**.
> Covers IAM, VPC, GCS, Compute Engine, Cloud SQL, Audit Logs, Security Command Center, and KMS.

[![CyberAI Agency](https://img.shields.io/badge/By-CyberAI_Agency-4D148C?style=flat-square)](https://github.com/CyberAI-Agency)

> 💡 Automate this checklist with [CyberAI Agency multi-cloud tools](#automate-this-checklist).

*[← Back to Main Checklist](./README.md)*

---

## Contents

- [Identity & Access Management (IAM)](#identity--access-management-iam)
- [Organization Policies](#organization-policies)
- [Networking (VPC)](#networking-vpc)
- [Compute Engine](#compute-engine)
- [Cloud Storage (GCS)](#cloud-storage-gcs)
- [Cloud SQL & Databases](#cloud-sql--databases)
- [Logging & Monitoring](#logging--monitoring)
- [Security Command Center (SCC)](#security-command-center-scc)
- [Key Management (Cloud KMS)](#key-management-cloud-kms)
- [Containers (GKE)](#containers-gke)
- [Compliance & Governance](#compliance--governance)
- [Incident Response Readiness](#incident-response-readiness)
- [Automate This Checklist](#automate-this-checklist)

---

## Identity & Access Management (IAM)

### Users & Service Accounts

- 🔴 Never use the organization Super Admin account for day-to-day operations
- 🔴 Enable 2-Step Verification (2SV) for all Google Workspace / Cloud Identity users
- 🔴 Never create or use service account keys if a workload identity federation or attached service account can be used instead
- ✅ Follow least-privilege — assign the most restrictive predefined role that meets requirements
- ✅ Use Workload Identity Federation for external workloads instead of service account keys
- ✅ Attach service accounts directly to Compute Engine instances — never store key files on VMs
- ✅ Avoid granting `roles/owner` or `roles/editor` at project level — use granular roles
- ✅ Disable and delete service account keys older than 90 days
- ✅ Use separate service accounts per application and per environment
- 📋 Audit service account key usage quarterly — delete keys with no recent usage
- 📋 Review IAM bindings quarterly — remove users and service accounts no longer in use
- 📋 Check for service accounts with `roles/owner` or `roles/editor` — downgrade to least privilege
- ⚠️ Enable IAM Recommender and act on over-provisioned permission recommendations

### IAM Policies

- 🔴 Avoid granting primitive roles (Owner, Editor, Viewer) — use predefined or custom roles
- ✅ Use IAM conditions to restrict access by resource type, time, and IP address
- ✅ Create custom IAM roles when predefined roles are too broad for your use case
- ✅ Use resource hierarchy — assign roles at the most restrictive scope (resource > project > folder > org)
- ✅ Enable domain restriction via Organization Policy to prevent sharing with external Google accounts
- 📋 Audit all IAM policies with primitive roles at project or organization level quarterly
- ⚠️ Use Access Approval to require explicit approval for Google support access to your data

---

## Organization Policies

- 🔴 Enable the `constraints/compute.requireShieldedVm` organization policy for all projects
- 🔴 Enable `constraints/compute.vmExternalIpAccess` to restrict external IPs to approved VMs only
- ✅ Enable `constraints/iam.disableServiceAccountKeyCreation` to prevent key file creation
- ✅ Enable `constraints/storage.uniformBucketLevelAccess` to enforce uniform IAM on GCS buckets
- ✅ Enable `constraints/compute.restrictCloudSQLInstances` to prevent public Cloud SQL exposure
- ✅ Enable `constraints/iam.allowedPolicyMemberDomains` to restrict IAM to your organisation's domain
- ✅ Enable `constraints/gcp.resourceLocations` to restrict resources to approved regions
- 📋 Review organization policy compliance across all projects quarterly
- ⚠️ Use Policy Analyzer to understand the impact of organization policy changes before applying

---

## Networking (VPC)

### Firewall Rules

- 🔴 Delete or disable the default `allow-ssh` and `allow-rdp` rules that allow `0.0.0.0/0`
- 🔴 Never allow ingress from `0.0.0.0/0` on SSH (22), RDP (3389), or database ports
- ✅ Use network tags or service accounts in firewall rules instead of IP ranges where possible
- ✅ Enable firewall rule logging for all allow rules on sensitive networks
- ✅ Create deny-all ingress and deny-all egress rules as the default — allow only what is required
- ✅ Use hierarchical firewall policies to enforce rules at the organization and folder level
- 📋 Audit firewall rules quarterly — remove unused and overly permissive rules
- ⚠️ Use Cloud Armor for DDoS protection and WAF rules on internet-facing load balancers

### VPC Architecture

- ✅ Use Shared VPC for centralised network management across projects
- ✅ Place all databases and backend services in private subnets with no public IPs
- ✅ Use Private Google Access to allow VMs without external IPs to reach Google APIs
- ✅ Use VPC Service Controls to create security perimeters around sensitive APIs and data
- ✅ Enable VPC Flow Logs for all subnets — send to Cloud Logging
- ✅ Use Cloud NAT for outbound internet access from private instances
- 📋 Review VPC peering connections quarterly — validate all peerings are intentional
- ⚠️ Implement Cloud IDS for threat detection on east-west and north-south traffic

---

## Compute Engine

### Instance Security

- 🔴 Disable the legacy Compute Engine default service account's editor role on all projects
- 🔴 Apply OS patches within 30 days of a critical patch release — use OS Patch Management
- ✅ Enable Shielded VMs (Secure Boot, vTPM, Integrity Monitoring) on all instances
- ✅ Disable public IP addresses on instances unless explicitly required
- ✅ Use Identity-Aware Proxy (IAP) for SSH and RDP access — eliminate direct SSH/RDP exposure
- ✅ Attach service accounts to instances instead of storing key files on disk
- ✅ Enable serial port logging for forensic visibility on production instances
- ✅ Use OS Login to manage SSH keys via IAM — disables project-wide SSH key management
- ✅ Block project-wide SSH keys via the `block-project-ssh-keys` metadata flag
- 📋 Review running instances monthly — delete or stop unused instances
- 📋 Audit instances with external IP addresses quarterly
- ⚠️ Use VM Manager for patch management, inventory, and configuration compliance

### Instance Metadata

- 🔴 Restrict access to the GCP metadata server from applications using network-level controls
- ✅ Use workload identity or attached service accounts — never query metadata for credentials in application code
- ⚠️ Monitor for unusual metadata service access patterns in VPC flow logs

---

## Cloud Storage (GCS)

- 🔴 Disable `allUsers` and `allAuthenticatedUsers` ACL entries on all buckets
- 🔴 Enable uniform bucket-level access on all buckets — disable legacy ACLs
- 🔴 Never store unencrypted credentials or private keys in GCS buckets
- ✅ Enable default encryption using customer-managed encryption keys (CMEK) from Cloud KMS
- ✅ Enable Object Versioning on all buckets storing critical data
- ✅ Enable Cloud Audit Logs for GCS — data read and data write events
- ✅ Apply bucket-level IAM conditions to restrict access by time or IP where appropriate
- ✅ Use VPC Service Controls to restrict GCS access to authorised VPC networks
- ✅ Set retention policies and object holds for compliance-relevant data
- 📋 Audit bucket IAM bindings quarterly — flag any broad grants
- 📋 Review bucket lifecycle policies monthly — validate retention settings are appropriate
- ⚠️ Enable Google Cloud's sensitive data protection (formerly DLP) for GCS scanning

---

## Cloud SQL & Databases

- 🔴 Disable public IP on all Cloud SQL instances — use Private IP only
- 🔴 Disable the Cloud SQL `root` user or set a strong, rotated password
- ✅ Use Cloud SQL Auth Proxy or Private Service Connect for application connectivity
- ✅ Enable automated backups with a minimum 7-day retention period
- ✅ Enable Cloud SQL Audit Logging for all database operations
- ✅ Use CMEK from Cloud KMS for data at rest encryption
- ✅ Enable SSL enforcement for all connections to Cloud SQL instances
- ✅ Restrict authorized networks — never allow `0.0.0.0/0` in Cloud SQL authorised network list
- 📋 Review Cloud SQL authorised networks quarterly — remove stale IP allowlist entries
- 📋 Audit database user accounts quarterly — remove unused accounts
- ⚠️ Enable Database Flags for security hardening (e.g., `log_connections`, `log_disconnections` for PostgreSQL)

---

## Logging & Monitoring

- 🔴 Enable Cloud Audit Logs for all services in all projects — Admin Activity, Data Access, System Events
- 🔴 Configure log export to a centralised, locked-down Cloud Storage bucket in a dedicated security project
- ✅ Enable log sinks for all projects — export to BigQuery or Security Operations (SIEM) for analysis
- ✅ Create Cloud Monitoring alerting policies for: IAM changes, org policy violations, firewall rule changes, GCS public bucket creation
- ✅ Set log retention to minimum 365 days using log buckets with locked retention
- ✅ Enable Google Cloud's Security Operations (Chronicle) or export to your SIEM
- 📋 Review alerting policy thresholds monthly — tune to reduce false positives
- 📋 Audit log sink configurations quarterly — verify all projects are exporting
- ⚠️ Enable Data Access audit logs selectively — they generate high volume but are critical for sensitive data workloads

---

## Security Command Center (SCC)

- 🔴 Enable Security Command Center at the **Premium** tier at organization level
- ✅ Enable all built-in detectors — Web Security Scanner, Container Threat Detection, Event Threat Detection
- ✅ Configure SCC findings to export to your SIEM for correlation
- ✅ Enable SCC notifications for Critical and High severity findings
- ✅ Use SCC's Compliance dashboard to track CIS GCP Benchmark posture
- 📋 Review Critical and High SCC findings daily
- 📋 Track SCC vulnerability findings weekly — prioritise by exploitability
- ⚠️ Use SCC Attack Path Simulations to understand exploitable paths to your critical assets

---

## Key Management (Cloud KMS)

- ✅ Use CMEK from Cloud KMS for all sensitive data encryption across GCS, BigQuery, Cloud SQL, Compute
- ✅ Enable automatic key rotation — 90-day rotation period recommended
- ✅ Use separate key rings per project and per data sensitivity level
- ✅ Enable Cloud Audit Logs for all KMS key operations
- ✅ Restrict `cloudkms.cryptoKeyVersions.useToDecrypt` to only the service accounts that need it
- 📋 Audit KMS key IAM bindings quarterly — flag any overly broad grants
- 📋 Review key rotation status monthly — verify automatic rotation is working
- ⚠️ Use Cloud HSM for workloads requiring FIPS 140-2 Level 3 key protection

---

## Containers (GKE)

### Cluster Security

- 🔴 Enable Workload Identity on all GKE clusters — disable legacy service account token mounting
- 🔴 Enable GKE cluster master authorised networks — restrict API server access to known CIDRs
- ✅ Enable Binary Authorization to enforce container image signature verification
- ✅ Enable GKE Shielded Nodes on all node pools
- ✅ Enable VPC-native clusters (alias IP) — do not use routes-based networking
- ✅ Enable GKE audit logging — send to Cloud Logging
- ✅ Use private clusters with no public endpoint where possible
- 📋 Apply Node Auto-Upgrade to ensure nodes run supported, patched Kubernetes versions
- 📋 Audit RBAC roles and bindings quarterly — remove ClusterAdmin grants from workloads
- ⚠️ Enable GKE Autopilot for managed security hardening on new clusters

### Workload Security

- ✅ Apply Kubernetes Pod Security Standards (`restricted` profile) to production namespaces
- ✅ Run containers as non-root users with read-only root filesystems
- ✅ Use GKE Sandbox (gVisor) for workloads running untrusted code
- ✅ Scan container images in Artifact Registry with Container Analysis
- 📋 Audit namespace RBAC permissions monthly — follow least-privilege for service accounts

---

## Compliance & Governance

- ✅ Use Google Cloud's resource hierarchy (Org > Folder > Project) to enforce governance at scale
- ✅ Apply labels consistently to all resources — owner, environment, cost-center, application
- ✅ Enable Budget Alerts and quota limits per project to prevent cost anomalies
- ✅ Use Assured Workloads for workloads with compliance requirements (FedRAMP, HIPAA, PCI-DSS)
- 📋 Run CIS Google Cloud Foundations Benchmark assessment quarterly
- 📋 Review project IAM policies quarterly — identify over-permissioned bindings
- ⚠️ Use Google Cloud Policy Intelligence for continuous IAM recommendation and analysis

---

## Incident Response Readiness

- ✅ Document a GCP-specific incident response playbook
- ✅ Test IR procedures at least annually with a tabletop exercise
- ✅ Know how to isolate a compromised Compute Engine instance (firewall rule, snapshot)
- ✅ Know how to revoke a compromised service account immediately (disable key, remove IAM binding)
- ✅ Ensure Cloud Audit Logs are exported to a separate project with restricted access
- ✅ Pre-configure a break-glass project with emergency admin access isolated from standard operations
- 📋 Review and update the GCP IR playbook quarterly
- ⚠️ Subscribe to Google Cloud Security Bulletins for vulnerability notifications

---

## Automate This Checklist

| Checklist Area | Tool | What It Automates |
|---|---|---|
| IAM · Service Accounts | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | MFA gaps, stale service accounts, overpermissioned roles across GCP + multi-cloud |
| IAM · Privesc Paths | [IAMAnalyzerAI](https://github.com/CyberAI-Agency/IAMAnalyzerAI) | AI agent mapping GCP IAM privilege escalation paths |
| GCS · Secrets | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Scans GCS buckets for hardcoded credentials with AI validation |
| Logging · SIEM | [SIEMForge](https://github.com/CyberAI-Agency/SIEMForge) | Normalises GCP Audit logs to ECS format for any SIEM |
| CSPM | [CSPMlite](https://github.com/CyberAI-Agency/CSPMlite) | CSPM dashboard combining findings across all GCP security checks |
| Threat Hunting | [ThreatHunterAI](https://github.com/CyberAI-Agency/ThreatHunterAI) | AI threat hunting over GCP Audit logs — MITRE ATT&CK mapped |
| SOC Triage | [SOCAnalystAI](https://github.com/CyberAI-Agency/SOCAnalystAI) | AI L1 analyst — triages SCC findings automatically |
| Monitoring | [CloudGuardianAI](https://github.com/CyberAI-Agency/CloudGuardianAI) | Autonomous 24/7 posture monitoring agent for GCP |
| Compliance | [CyberPolicyAI](https://github.com/nvsaigeetham/CyberPolicyAI) | NIST 800-53 policy generator with GCP control mapping |
| Red Team Practice | [CloudRaider](https://github.com/CyberAI-Agency/CloudRaider) | MITRE ATT&CK mapped GCP attack simulation for purple team exercises |

---

*[← Back to Main Checklist](./README.md)*
