# AWS Security Checklist ☁️

> Security hardening checklist for **Amazon Web Services (AWS)**.
> Covers IAM, EC2, S3, VPC, RDS, CloudTrail, GuardDuty, KMS, and Compliance.

[![CyberAI Agency](https://img.shields.io/badge/By-CyberAI_Agency-4D148C?style=flat-square)](https://github.com/CyberAI-Agency)

> 💡 Automate this checklist with [CyberAI Agency multi-cloud tools](#automate-this-checklist).

*[← Back to Main Checklist](./README.md)*

---

## Contents

- [Identity & Access Management (IAM)](#identity--access-management-iam)
- [Networking (VPC)](#networking-vpc)
- [Compute (EC2)](#compute-ec2)
- [Object Storage (S3)](#object-storage-s3)
- [Database (RDS)](#database-rds)
- [Logging & Monitoring](#logging--monitoring)
- [Threat Detection (GuardDuty)](#threat-detection-guardduty)
- [Key Management (KMS)](#key-management-kms)
- [Serverless & Containers](#serverless--containers)
- [Compliance & Governance](#compliance--governance)
- [Incident Response Readiness](#incident-response-readiness)
- [Automate This Checklist](#automate-this-checklist)

---

## Identity & Access Management (IAM)

### Root Account

- 🔴 Enable MFA on the root account immediately — use a hardware MFA device
- 🔴 Delete all root account access keys — never use root for programmatic access
- 🔴 Never use the root account for day-to-day operations
- ✅ Set up account-level contact information and security challenge questions
- 📋 Review root account activity in CloudTrail quarterly — any usage is a red flag

### Users, Groups & Roles

- 🔴 Enable MFA for all IAM users with console access
- ✅ Create individual named IAM users — never share credentials
- ✅ Use IAM groups to assign permissions — never attach policies directly to users
- ✅ Follow least-privilege — start with minimum permissions and expand only when needed
- ✅ Use IAM roles for EC2, Lambda, and cross-account access instead of long-term keys
- ✅ Set password policy — minimum 14 characters, complexity, 90-day rotation, no reuse of last 24
- ✅ Remove unused IAM users and access keys on a 30-day review cycle
- ✅ Rotate access keys every 90 days — disable keys older than 90 days
- 📋 Use IAM Access Analyzer to identify resources shared with external principals
- 📋 Review all admin-level users and roles quarterly
- ⚠️ Enforce IAM permission boundaries on developer roles to limit blast radius

### Policies

- 🔴 Never attach the `AdministratorAccess` managed policy to users or roles unless absolutely required
- ✅ Use AWS managed policies as a starting point — scope down with customer-managed policies
- ✅ Avoid inline policies — use managed policies for auditability and reuse
- ✅ Use resource-level restrictions in policies where supported — never `"Resource": "*"` on sensitive actions
- ✅ Use IAM conditions to restrict access by IP, time, MFA status, and request region
- 📋 Audit all policies with `"Effect": "Allow"` on `"Action": "*"` quarterly
- ⚠️ Audit dangerous permission combinations that enable privilege escalation (PassRole + CreateFunction etc.)

### Service Control Policies (Organizations)

- ✅ Use AWS Organizations with SCPs to enforce guardrails across all accounts
- ✅ Create a dedicated security account in your AWS Organization
- ✅ Use SCPs to deny root account usage, restrict regions, and prevent CloudTrail disablement
- ✅ Apply deny SCPs for services and regions not in use
- 📋 Review SCP policies quarterly — validate guardrails remain appropriate

---

## Networking (VPC)

### Security Groups

- 🔴 Remove all `0.0.0.0/0` ingress rules on SSH (22), RDP (3389), and database ports
- 🔴 Never allow unrestricted ingress on database ports (3306, 5432, 1433, 27017)
- ✅ Follow least-privilege for security groups — allow only required ports from required sources
- ✅ Use security group references instead of IP ranges for inter-service communication
- ✅ Regularly audit and remove unused security groups
- 📋 Review security group rules quarterly — flag any `0.0.0.0/0` or `::/0` ingress rules
- ⚠️ Use VPC flow logs to monitor and alert on unexpected traffic patterns

### VPC Architecture

- ✅ Use separate VPCs or subnets for different environments (dev, staging, prod)
- ✅ Place databases and application servers in private subnets with no public IPs
- ✅ Use NAT Gateways for outbound internet access from private subnets
- ✅ Use VPC Endpoints for AWS service traffic — avoid routing through the internet
- ✅ Enable VPC Flow Logs for all VPCs — send to CloudWatch or S3
- ✅ Use AWS PrivateLink for private connectivity to AWS services
- 📋 Review route tables quarterly — investigate unexpected routes
- ⚠️ Implement AWS WAF for all internet-facing load balancers and CloudFront distributions
- ⚠️ Consider AWS Network Firewall for centralised east-west and egress traffic inspection

---

## Compute (EC2)

### Instance Security

- 🔴 Disable IMDSv1 — enforce IMDSv2 (`HttpTokens: required`) on all EC2 instances
- 🔴 Never store credentials or secrets in EC2 user data scripts
- 🔴 Apply OS patches within 30 days of a critical patch release
- ✅ Assign IAM roles to EC2 instances instead of storing access keys on the instance
- ✅ Disable public IP addresses unless explicitly required
- ✅ Use AWS Systems Manager Session Manager for shell access — avoid exposing SSH
- ✅ Enable detailed monitoring on all production instances
- ✅ Use Amazon Inspector for continuous vulnerability assessment
- 📋 Terminate stopped instances that have been idle for 30+ days
- 📋 Audit security groups attached to instances quarterly
- ⚠️ Enable EC2 Instance Connect as an alternative to SSH key management

### AMIs & Images

- ✅ Use AWS-provided or hardened AMIs from the Marketplace as your base
- ✅ Scan custom AMIs with Amazon Inspector before deployment
- ✅ Remove unused AMIs and associated snapshots regularly
- ⚠️ Restrict `ec2:CreateImage` and `ec2:CopyImage` to authorised build pipelines only

---

## Object Storage (S3)

- 🔴 Enable S3 Block Public Access at the **account level** — prevent any bucket from being public
- 🔴 Audit all bucket policies and ACLs — remove any public read/write grants
- 🔴 Never store unencrypted credentials, private keys, or secrets in S3
- ✅ Enable default server-side encryption on all buckets (SSE-S3 or SSE-KMS)
- ✅ Enable S3 Versioning on all buckets storing critical data
- ✅ Enable S3 Access Logging and send to a centralised security bucket
- ✅ Use S3 Object Lock (WORM) for audit logs and compliance records
- ✅ Configure lifecycle policies to transition or expire objects per retention requirements
- ✅ Use bucket policies over ACLs — ACLs are legacy and harder to audit
- ✅ Enable Amazon Macie for sensitive data discovery across S3 buckets
- 📋 Review S3 bucket policies quarterly — flag any cross-account or public access grants
- 📋 Audit pre-signed URL expiry settings — revoke any with excessively long or no expiry
- ⚠️ Enable S3 Replication to a separate account for critical backup data

---

## Database (RDS)

- 🔴 Never expose RDS endpoints to the public internet — set `PubliclyAccessible: false`
- 🔴 Rotate database master passwords every 90 days using AWS Secrets Manager
- ✅ Use AWS Secrets Manager or Parameter Store for all database credentials
- ✅ Enable encryption at rest for all RDS instances using KMS CMK
- ✅ Enable encryption in transit — enforce SSL/TLS connections
- ✅ Enable RDS Enhanced Monitoring and Performance Insights
- ✅ Enable automated backups with a minimum 7-day retention period
- ✅ Place RDS instances in private subnets with no public accessibility
- ✅ Use database security groups to restrict access to known application server IPs only
- 📋 Review RDS snapshot permissions quarterly — flag any public snapshots immediately
- 📋 Audit database user accounts and permissions quarterly
- ⚠️ Enable AWS CloudTrail for RDS API calls and Database Activity Streams for query logging

---

## Logging & Monitoring

- 🔴 Enable AWS CloudTrail in all regions — including global service events
- 🔴 Enable CloudTrail log file validation to detect tampering
- 🔴 Send CloudTrail logs to a dedicated, locked-down S3 bucket in a security account
- ✅ Enable AWS Config in all regions to track resource configuration changes
- ✅ Enable Amazon CloudWatch for infrastructure metrics and alarms
- ✅ Create CloudWatch alarms for: root account usage, unauthorised API calls, MFA disablement, security group changes
- ✅ Enable AWS Security Hub for centralised security findings aggregation
- ✅ Forward all security findings to your SIEM for correlation and analysis
- ✅ Retain CloudTrail logs for a minimum of 365 days
- 📋 Review CloudWatch alarm thresholds monthly — reduce false positives
- 📋 Audit who has `s3:DeleteObject` on CloudTrail log bucket — restrict aggressively
- ⚠️ Enable VPC Flow Logs for all VPCs and send to CloudWatch Logs or S3

---

## Threat Detection (GuardDuty)

- 🔴 Enable Amazon GuardDuty in all regions and all accounts in your Organization
- ✅ Enable GuardDuty S3 protection for detecting malicious S3 activity
- ✅ Enable GuardDuty EKS protection if running Kubernetes workloads
- ✅ Enable GuardDuty Malware Protection for EC2 instance scanning
- ✅ Configure GuardDuty findings to flow into Security Hub and your SIEM
- ✅ Set up EventBridge rules to auto-remediate low-risk GuardDuty findings
- 📋 Review GuardDuty High and Critical findings daily
- 📋 Tune suppression rules monthly to reduce false positives
- ⚠️ Use GuardDuty threat intelligence feeds to enrich your threat hunting

---

## Key Management (KMS)

- ✅ Use customer-managed KMS keys (CMK) for all sensitive data encryption
- ✅ Enable automatic key rotation on all customer-managed KMS keys
- ✅ Restrict `kms:Decrypt` and `kms:GenerateDataKey` to only the services and roles that need them
- ✅ Enable CloudTrail logging for all KMS key usage
- ✅ Use separate KMS keys per application and per environment
- 📋 Audit KMS key policies quarterly — flag any overly broad `Principal: "*"` grants
- 📋 Review key usage metrics — identify and disable keys with no recent usage
- ⚠️ Use AWS CloudHSM for workloads requiring dedicated hardware key storage

---

## Serverless & Containers

### Lambda

- ✅ Assign least-privilege IAM execution roles to all Lambda functions
- ✅ Never hardcode credentials in Lambda function code or environment variables — use Secrets Manager
- ✅ Enable Lambda function URL authentication when using function URLs
- ✅ Set appropriate function timeouts and memory limits
- 📋 Audit Lambda function permissions quarterly — check resource policies
- ⚠️ Use Lambda Layers for dependency management — scan layers for vulnerabilities

### ECS / EKS

- ✅ Use IAM roles for ECS tasks and EKS service accounts — never store credentials in containers
- ✅ Run containers as non-root users with read-only root filesystems
- ✅ Enable Amazon Inspector for container image vulnerability scanning
- ✅ Use ECR image scanning on push for all container repositories
- ✅ Enable Kubernetes audit logging for EKS clusters
- ✅ Apply Pod Security Standards (`restricted` profile) to production namespaces
- 📋 Audit ECS task and EKS service account permissions quarterly

---

## Compliance & Governance

- ✅ Enable AWS Config rules aligned to CIS AWS Benchmark
- ✅ Use AWS Organizations Tag Policies to enforce consistent resource tagging
- ✅ Set AWS Budgets and Cost Anomaly Detection alerts per account and service
- ✅ Use AWS Artifact to access compliance reports (SOC 2, ISO 27001, PCI-DSS)
- 📋 Run CIS AWS Foundations Benchmark assessment quarterly
- 📋 Review all AWS Config non-compliant resources weekly
- ⚠️ Use AWS Audit Manager to automate evidence collection for compliance frameworks

---

## Incident Response Readiness

- ✅ Document an AWS-specific incident response playbook
- ✅ Test IR procedures at least annually with a tabletop exercise
- ✅ Know how to isolate a compromised EC2 instance (security group change, snapshot)
- ✅ Know how to revoke compromised IAM credentials immediately
- ✅ Ensure CloudTrail logs are in a separate account inaccessible to the compromised account
- ✅ Pre-create an IAM break-glass role for emergency access
- 📋 Review and update the AWS IR playbook quarterly
- ⚠️ Subscribe to AWS Security Bulletins for service vulnerability notifications

---

## Automate This Checklist

| Checklist Area | Tool | What It Automates |
|---|---|---|
| IAM · Users · MFA | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | MFA gaps, stale credentials, overpermissioned policies across AWS + multi-cloud |
| IAM · Privesc Paths | [IAMAnalyzerAI](https://github.com/CyberAI-Agency/IAMAnalyzerAI) | AI agent finding privilege escalation paths via Neo4j graph analysis |
| S3 · Secrets | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Scans S3 buckets for hardcoded credentials with AI validation |
| CSPM | [CSPMlite](https://github.com/CyberAI-Agency/CSPMlite) | CSPM dashboard combining findings across all AWS security checks |
| Logging · SIEM | [SIEMForge](https://github.com/CyberAI-Agency/SIEMForge) | Normalises AWS CloudTrail logs to ECS format for any SIEM |
| Threat Hunting | [ThreatHunterAI](https://github.com/CyberAI-Agency/ThreatHunterAI) | AI threat hunting over CloudTrail logs — MITRE ATT&CK mapped |
| SOC Triage | [SOCAnalystAI](https://github.com/CyberAI-Agency/SOCAnalystAI) | AI L1 analyst — triages GuardDuty and Security Hub findings automatically |
| Monitoring | [CloudGuardianAI](https://github.com/CyberAI-Agency/CloudGuardianAI) | Autonomous 24/7 posture monitoring agent for AWS |
| Compliance | [CyberPolicyAI](https://github.com/nvsaigeetham/CyberPolicyAI) | NIST 800-53 policy generator with AWS control mapping |
| Red Team Practice | [CloudRaider](https://github.com/CyberAI-Agency/CloudRaider) | MITRE ATT&CK mapped AWS attack simulation for purple team exercises |

---

*[← Back to Main Checklist](./README.md)*
