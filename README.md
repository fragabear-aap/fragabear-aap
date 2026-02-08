# Ansible Automation Lab – Patch Compliance, Drift Remediation, and Security Hardening

[![Ansible](https://img.shields.io/badge/Ansible-2.9+-red.svg)](https://www.ansible.com/)
[![Linux](https://img.shields.io/badge/Platform-Linux-blue.svg)](https://www.linux.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Security](https://img.shields.io/badge/Focus-Security%20%26%20Compliance-orange.svg)](https://github.com)

## Overview

This repository contains an **enterprise-style automation lab** designed to validate secure infrastructure operations using Ansible and Git-based workflows. The project focuses on **patch governance**, **configuration compliance**, and **drift mitigation** — core capabilities required in modern Security, DevOps, and Infrastructure Engineering teams.

It simulates real-world server environments to ensure automation behaves predictably under production-like conditions, including operating system updates, service management, and system reboots.

---

## Professional Focus

This lab demonstrates practical, hands-on experience in:

### Security & Compliance
- ✅ **Security compliance automation** – Enforce CIS benchmarks and hardening standards
- 🔒 **Vulnerability remediation** – Automated CVE detection and patching workflows
- 🛡️ **Patch lifecycle management** – Controlled rollout and validation of system updates
- 📊 **Configuration drift detection and correction** – Maintain secure baseline states

### DevOps & Infrastructure Engineering
- ⚙️ **Infrastructure as Code (IaC)** – Version-controlled, repeatable deployments
- 🔄 **DevOps workflows with GitHub** – CI/CD principles and source control
- 🐧 **Linux system administration** – RHEL, CentOS, Ubuntu expertise
- ✔️ **Control testing and operational governance** – Auditable, policy-driven automation

**Goal:** Enforce repeatable, auditable, and secure system states at scale.

---

## Architecture

### Virtual Machine Environment
Provisioned using **Vagrant** to replicate production servers:
- Ubuntu and RHEL-based systems
- systemd service management
- Full package management (apt/yum/dnf)
- Kernel updates and reboot workflows
- Realistic compliance testing scenarios

### Container Environment
Used for rapid development and testing:
- Fast playbook and role validation
- CI-style iteration
- Lightweight development environment

---

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Ansible** | Configuration management and remediation engine |
| **Vagrant + VirtualBox** | Reproducible infrastructure environments |
| **Docker Desktop** | Lightweight development testing |
| **GitHub** | Source control and workflow automation |
| **Linux (RHEL/Ubuntu)** | Enterprise server platforms |

---

## Core Capabilities Implemented

### 🔧 Patch Compliance
Automated operating system updates with verification of installed versions and security patches.

### 📋 Configuration Baselines
Defined desired-state configurations applied consistently across all managed systems.

### 🔍 Drift Remediation
Automated detection and correction of unauthorized or manual configuration changes.

### 🔁 Idempotent Automation
Playbooks designed to be safely re-run without unintended side effects or drift.

### 🔐 Secure Hardening
Implementation of system controls aligned with security best practices and CIS-style baselines.

### 📊 Vulnerability Scanning
Automated CVE/Qualys ID checking with HTML reporting for security assessments.

---

## Repository Structure

```
.
├── ansible/
│   ├── inventories/          # Server inventory files
│   ├── playbooks/            # Automation playbooks
│   │   ├── vulnerability_check.yml
│   │   ├── vulnerability_check_advanced.yml
│   │   └── site.yml
│   └── roles/                # Reusable automation roles
│
├── vagrant/
│   └── Vagrantfile           # VM infrastructure definition
│
├── docker/
│   └── Dockerfiles           # Container images for testing
│
├── templates/
│   ├── vulnerability_report.html.j2
│   └── vulnerability_report.csv.j2
│
└── README.md
```

---

## Quick Start

### Prerequisites
- Ansible 2.9+
- Vagrant + VirtualBox (for VM testing)
- Docker Desktop (for container testing)
- SSH access to target systems

### Clone and Run

```bash
# Clone the repository
git clone https://github.com/<username>/ansible-security-automation.git
cd ansible-security-automation

# Provision virtual infrastructure
cd vagrant
vagrant up

# Run vulnerability scan
cd ../ansible
ansible-playbook -i inventories/lab.ini playbooks/vulnerability_check.yml

# Apply configuration baseline
ansible-playbook -i inventories/lab.ini playbooks/site.yml
```

### Quick Scan with Interactive Script

```bash
./run_scan.sh
```

---

## Key Features

### 🎯 Vulnerability Management
- **CVE/Qualys ID Scanning** – Check servers against specific vulnerability databases
- **Automated Remediation** – Apply security patches based on scan results
- **HTML & CSV Reporting** – Professional reports for compliance teams
- **Multi-OS Support** – Works across RHEL, CentOS, and Ubuntu platforms

### 📈 Compliance Reporting
- Beautiful HTML dashboards with vulnerability status
- Exportable CSV data for executive reporting
- Per-server detail views with OS and patch information
- Color-coded status indicators for quick assessment

### 🚀 Production-Ready Design
- Idempotent playbooks safe for repeated execution
- Comprehensive error handling and validation
- Rollback capabilities for failed updates
- Extensive logging for audit trails

---

## Skills Demonstrated

This project highlights professional competency in:

### Technical Skills
- **Infrastructure as Code (IaC)** – Ansible playbooks, roles, and inventories
- **Configuration Management** – Automated baseline enforcement
- **Security Engineering** – Vulnerability scanning, patch management, hardening
- **DevOps Practices** – Git workflows, CI/CD principles, automation testing
- **Linux Administration** – Package management, systemd, kernel updates
- **Scripting & Automation** – Bash, Python, YAML
- **Compliance & Governance** – CIS benchmarks, audit readiness

### Professional Competencies
- Risk reduction through automation
- Change control and version management
- Documentation and knowledge transfer
- Cross-functional collaboration (Security, Operations, Engineering)
- Problem-solving and troubleshooting
- Continuous improvement mindset

---

## Design Principles

✅ **Reproducible Environments** – Infrastructure defined as code  
✅ **Secure-by-Default Configurations** – Hardened baselines from the start  
✅ **Idempotent Playbooks** – Safe to run multiple times  
✅ **Minimal Manual Intervention** – Fully automated workflows  
✅ **Production Parity Testing** – Validate before deployment  
✅ **Version-Controlled Infrastructure** – Complete audit trail

---

## Use Cases

### Security Operations
- ✔️ Test patch deployment before production rollout
- ✔️ Validate remediation for security findings (Qualys, Nessus, etc.)
- ✔️ Enforce baseline configurations across server fleet
- ✔️ Demonstrate compliance controls to auditors

### DevOps & SRE
- ✔️ Train and validate automation workflows
- ✔️ Test infrastructure changes in isolated environments
- ✔️ Implement configuration management best practices
- ✔️ Reduce manual toil through intelligent automation

### Continuous Improvement
- ✔️ Measure before/after states of remediation
- ✔️ Track drift over time
- ✔️ Optimize playbook performance
- ✔️ Build institutional knowledge through documentation

---

## Sample Output

### Vulnerability Report Dashboard
The automated scanner generates professional HTML reports showing:
- Total servers scanned and vulnerability counts
- Per-server CVE check results
- Missing security updates highlighted
- OS, kernel, and system information
- Exportable CSV data for spreadsheet analysis

**Example Report Features:**
- 📊 Summary dashboard with metrics
- 🖥️ Server-by-server breakdown
- 🔍 CVE-specific findings
- ⏱️ Scan timestamps and versioning
- 🎨 Color-coded status indicators

---

## Continuous Integration

This repository follows DevOps best practices:

- **Version Control** – All changes tracked in Git
- **Code Review** – Pull request workflow
- **Testing** – Validation in VM and container environments
- **Documentation** – Comprehensive README and inline comments
- **Modularity** – Reusable roles and playbooks

---

## Professional Development Focus

Built as part of ongoing professional development in:

**Security Engineering** • **Compliance & Governance** • **DevOps Automation** • **Infrastructure Reliability**

This project reflects real-world scenarios encountered in enterprise environments and demonstrates the ability to:
- Translate security requirements into automated controls
- Bridge the gap between Security and Operations teams
- Deliver measurable risk reduction through automation
- Communicate technical concepts to both technical and business audiences

---

## Future Enhancements

Planned improvements to expand capabilities:

- [ ] Integration with Qualys API for real-time vulnerability data
- [ ] Ansible Tower/AWX workflow templates
- [ ] CVSS score integration and risk prioritization
- [ ] Automated patch scheduling with maintenance windows
- [ ] Slack/Teams notifications for critical findings
- [ ] Compliance framework mapping (PCI-DSS, HIPAA, SOC 2)
- [ ] Terraform integration for infrastructure provisioning
- [ ] Prometheus/Grafana monitoring integration

---

## Author

**Security & Infrastructure Automation Specialist**

Focused on building reliable, secure, and scalable infrastructure through automation and DevOps practices.

**Core Competencies:**
- Security Operations & Vulnerability Management
- Infrastructure as Code & Configuration Management
- DevOps & CI/CD Pipeline Engineering
- Linux System Administration
- Compliance & Risk Mitigation

---

## Contributing

This is a personal professional development project, but feedback and suggestions are welcome! Feel free to open an issue or submit a pull request.

---

## License

MIT License - See [LICENSE](LICENSE) file for details

---

## Acknowledgments

Built with industry best practices from:
- Ansible documentation and community
- CIS Benchmarks
- NIST Cybersecurity Framework
- DevOps and SRE methodologies

---

**⭐ If you find this project useful for learning Ansible automation or security practices, please consider starring the repository!**
