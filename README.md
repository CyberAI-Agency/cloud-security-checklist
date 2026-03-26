# Cloud Security Checklist ✅

> A comprehensive, community-maintained security hardening checklist for
> **OCI, AWS, Azure, and GCP** — covering IAM, Networking, Compute, Storage,
> Logging, and Compliance across all major cloud providers.

[![Maintained](https://img.shields.io/badge/Maintained-yes-green.svg)](https://github.com/CyberAI-Agency/cloud-security-checklist)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CyberAI Agency](https://img.shields.io/badge/By-CyberAI_Agency-4D148C?style=flat-square)](https://github.com/CyberAI-Agency)

Maintained by [@nvsaigeetham](https://github.com/nvsaigeetham) · [CyberAI Agency](https://github.com/CyberAI-Agency)

> 💡 **Automate this checklist** using [CyberAI Agency tools](#automate-with-cyberai-agency-tools) —
> free, open-source, and built from real enterprise multi-cloud security work.

---

## 📁 Structure

```
cloud-security-checklist/
├── README.md      ← You are here — overview and navigation
├── oci.md         ← Oracle Cloud Infrastructure checklist
├── aws.md         ← Amazon Web Services checklist
├── azure.md       ← Microsoft Azure checklist
└── gcp.md         ← Google Cloud Platform checklist
```

---

## 🗺️ Quick Navigation

| Cloud | Checklist | Key Areas |
|---|---|---|
| ☁️ [OCI](./oci.md) | Oracle Cloud Infrastructure | IAM · IDCS · VCN · Compute · Object Storage · Cloud Guard · Vault |
| ☁️ [AWS](./aws.md) | Amazon Web Services | IAM · EC2 · S3 · VPC · CloudTrail · GuardDuty · KMS |
| ☁️ [Azure](./azure.md) | Microsoft Azure | Entra ID · RBAC · VNet · Storage · Defender · Key Vault · Monitor |
| ☁️ [GCP](./gcp.md) | Google Cloud Platform | IAM · VPC · GCS · Compute · Audit Logs · SCC · KMS |

---

## 📋 Legend

| Symbol | Meaning |
|---|---|
| 🔴 | Critical — must implement, high risk if missed |
| ✅ | Recommended — implement for all environments |
| ⚠️ | Situational — evaluate based on your risk profile |
| 📋 | Audit — verify this periodically |

---

## ⚡ Automate With CyberAI Agency Tools

> All tools are **free, open-source**, and built from real enterprise
> multi-cloud security work across OCI, AWS, Azure, and GCP.

| Cloud | Checklist Area | Tool | What It Automates |
|---|---|---|---|
| OCI | IAM · Users · MFA | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | Detects non-federated users, MFA gaps, stale credentials, overpermissioned policies |
| OCI | IAM · MFA | [MFAWatch](https://github.com/CyberAI-Agency/MFAWatch) | Flags users without MFA — Classic IAM + IDCS — AI remediation emails |
| OCI | IAM · Policies | [PolicyScorer](https://github.com/CyberAI-Agency/PolicyScorer) | Scores every IAM policy for risk — wildcards, privesc paths, cross-tenancy trust |
| OCI | IAM · Privesc | [OCIAttackGraph](https://github.com/CyberAI-Agency/OCIAttackGraph) | Neo4j graph of all OCI IAM — finds shortest path to admin |
| OCI | PAR · IDCS | [OCI-PAR-Tracker](https://github.com/CyberAI-Agency/OCI-PAR-Tracker) | Automates Privileged Access Reviews across Classic IAM and IDCS |
| OCI | VCN · NSG | [VCN-SecurityAudit](https://github.com/CyberAI-Agency/VCN-SecurityAudit) | Audits all security lists and NSGs — flags open rules, Terraform fixes |
| OCI | Object Storage | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Scans OCI Object Storage for hardcoded credentials with AI validation |
| OCI | Cloud Guard | [CloudGuardExporter](https://github.com/CyberAI-Agency/CloudGuardExporter) | Exports Cloud Guard findings with AI executive summaries and trend analysis |
| Multi | Logging · SIEM | [SIEMForge](https://github.com/CyberAI-Agency/SIEMForge) | Normalises OCI · AWS · Azure logs to ECS format for any SIEM |
| Multi | CSPM | [CSPMlite](https://github.com/CyberAI-Agency/CSPMlite) | Lightweight CSPM dashboard combining findings across all cloud checks |
| Multi | IAM | [CloudSentinel](https://github.com/CyberAI-Agency/CloudSentinel) | Multi-cloud IAM auditor — OCI · AWS · Azure · GCP |
| Multi | Secrets | [SecretScannerAI](https://github.com/CyberAI-Agency/SecretScannerAI) | Cloud storage secret scanner — OCI · S3 · Azure Blob |
| Multi | Compliance | [CyberPolicyAI](https://github.com/nvsaigeetham/CyberPolicyAI) | NIST 800-53 policy generator — maps controls to all cloud providers |
| Multi | Compliance | [ComplianceCopilotAI](https://github.com/CyberAI-Agency/ComplianceCopilotAI) | AI GRC copilot for NIST · CIS · ISO 27001 · FedRAMP |
| Multi | Threat Hunting | [ThreatHunterAI](https://github.com/CyberAI-Agency/ThreatHunterAI) | AI-driven threat hunting over cloud audit logs — MITRE ATT&CK mapped |
| Multi | Red Team Practice | [CloudGoat-OCI](https://github.com/CyberAI-Agency/CloudGoat-OCI) | Vulnerable-by-design OCI CTF lab — test your defences before attackers do |
| Multi | Monitoring | [CloudGuardianAI](https://github.com/CyberAI-Agency/CloudGuardianAI) | Autonomous 24/7 cloud posture monitoring agent across all clouds |

---

## 🤝 Contributing

Contributions are welcome! To add or improve a checklist item:

1. Fork this repo
2. Edit the relevant cloud file (`oci.md`, `aws.md`, `azure.md`, `gcp.md`)
3. Add your item with the appropriate symbol (🔴 / ✅ / ⚠️ / 📋)
4. Reference the official documentation or CIS benchmark control where applicable
5. Submit a PR with a brief explanation

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## 📚 Related Resources

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Security configuration guidelines for all major cloud platforms
- [NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — Security and privacy controls framework
- [MITRE ATT&CK Cloud Matrix](https://attack.mitre.org/matrices/enterprise/cloud/) — Cloud attack technique framework
- [Awesome Cloud Security](https://github.com/CyberAI-Agency/awesome-cloud-sec) ⚡ — Curated cloud security resources

---

## License

MIT License · © 2026 [CyberAI Agency](https://github.com/CyberAI-Agency)
