<div align="center">
<img src="./banner.svg" alt="Dalla Samuel (CyberJKD): Cloud Support Engineer, Azure, Terraform" width="100%" />
</div>

<div align="center">

Final-year B.Sc. Cybersecurity student · Remote on US Central hours · Every lab documented in public with the commands, failures, and fixes.

<a href="mailto:dallasamuel233@gmail.com"><img src="https://img.shields.io/badge/Email-dallasamuel233@gmail.com-0078D4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/dallasamuel"><img src="https://img.shields.io/badge/LinkedIn-dallasamuel-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://calendly.com/dallasamuel/intro-call"><img src="https://img.shields.io/badge/Book_a_call-Calendly-006BFF?style=for-the-badge&logo=calendly&logoColor=white" alt="Book a call" /></a>
<a href="https://dallasamuel.github.io/CyberJKD-Roadmap"><img src="https://img.shields.io/badge/Roadmap-CyberJKD-2EA043?style=for-the-badge" alt="Roadmap" /></a>
<a href="https://github.com/DallaSamuel/CyberJKD-Labs"><img src="https://img.shields.io/badge/Lab_Portfolio-CyberJKD--Labs-8250DF?style=for-the-badge&logo=github&logoColor=white" alt="Lab portfolio" /></a>

</div>

---

## Open to roles in

**Cloud Support Engineer (Azure)** first, and **IT Support / Help Desk** and **Windows systems administration** roles alongside it.

### What I can do from day one

- Deploy and tear down Azure infrastructure with **Terraform**, and troubleshoot the failures along the way (quota, SKU capacity, state drift)
- Lock down Azure environments: **NSGs**, **NAT Gateway**, **Key Vault**, and IaC scanned clean with **Checkov**
- Give people the right access and no more: **Entra ID** users and **Azure RBAC** roles scoped to a single resource
- Reset passwords, unlock accounts, and run onboarding and offboarding in **Active Directory** (GUI and PowerShell)
- Apply **Group Policy** (screen lock, USB blocking) and know where password policy actually takes effect (domain root vs. Fine-Grained Password Policy)
- Set up shared folders with correct **NTFS permissions**, quotas, and access auditing
- Log, prioritize, and resolve incidents in **ServiceNow** with CVSS-to-priority mapping
- Capture and read network traffic to explain what actually happened (**Wireshark**)

<div align="center">

| **31 / 0** | **5 OUs · 4 groups** | **9 in 1 apply** | **3 real IPs** | **0 vs. 2** |
| :---: | :---: | :---: | :---: | :---: |
| Checkov passed / failed after hardening (from 19 / 17) | Active Directory built with GPO and full account lifecycle | Azure resources provisioned in a single `terraform apply` | Internet scanners caught probing SSH by my Splunk monitoring | Critical CVEs: unauthenticated vs. credentialed Nessus scan |

</div>

---

## Full lab portfolio

**[github.com/DallaSamuel/CyberJKD-Labs](https://github.com/DallaSamuel/CyberJKD-Labs)** - 25+ documented labs across cloud & IaC, Windows & identity, monitoring, networking, and offensive security. Every one is written up in the same format: objective, architecture, step-by-step evidence, a troubleshooting log, and what I'd change for production. The highlights are below.

---

## Featured: Cloud & Infrastructure as Code

### [Azure RBAC with Terraform](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-06/cloud-tech-techniques/cloud-system-admin-accelerator/lab-04_azure-rbac)

- 3 built-in Azure roles assigned to 3 Entra ID test users with Terraform, **scoped to one VM** instead of the resource group
- Signed in as each user to prove every allow and deny: support could start and stop the VM but **could not make itself Owner**
- Checked the course SOP against Microsoft's role definitions and corrected 2 wrong permission claims

**Skills:** Microsoft Entra ID, Azure RBAC, Terraform, Azure CLI, PowerShell, MFA

### [Azure VM Hardening with Private Storage Access](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-03/project-01-azure-vm-hardening)

- Ubuntu 24.04 VM reachable on **1 port from 1 IP**, behind a subnet NSG, UFW and hardened SSH
- Read-only blob access through a **private endpoint** and **managed identity**, with public access and account keys disabled
- Used `nslookup` to catch the first storage test going over the public endpoint, then fixed the path and verified it

**Skills:** NSG, Private Endpoint, Private DNS, Managed Identity, Azure RBAC, UFW, SSH hardening

### [Terraform Active Directory Domain Controller](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-06/cloud-tech-techniques/cloud-system-admin-accelerator/lab-01_terraform-ad-dc)

- Azure network and a Windows Server 2022 domain controller in a **single `terraform apply`** (9 resources), then a clean `terraform destroy` with zero leftover cost
- Debugged real failures: SKU capacity, quota, state drift, and a Gen1/Gen2 image mismatch

**Skills:** Terraform (HCL), Azure VNet/NSG/NIC, Custom Script Extension, AD DS forest promotion

### [Hardened NTFS File Server on Azure](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-06/cloud-tech-techniques/cloud-system-admin-accelerator/lab-03_ntfs-file-server)

- 3-VM Windows environment deployed with Terraform, then hardened: per-user passwords in an RBAC-enabled **Key Vault**, NSG on the subnet, server public IPs removed behind a **NAT Gateway**
- Checkov results went from **19 passed / 17 failed to 31 passed / 0 failed** (7 documented exceptions)
- AGDLP NTFS permissions on 4 shares with Access-Based Enumeration, FSRM quotas, and audit logging that **captured a denied access attempt**

**Skills:** Terraform, Key Vault, NAT Gateway, Checkov, NTFS/AGDLP, FSRM, GPO, PowerShell

---

## Identity, Windows & IT Support

### [Active Directory Environment on Azure](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-03/project-02-active-directory)

- Built a Windows Server 2025 domain with **5 OUs and 4 role-based security groups**
- Group Policy: 15-minute screen lock and USB storage blocking; found in review that OU-linked password rules never reach domain users, and documented the Fine-Grained Password Policy fix
- Full account lifecycle in the AD GUI and PowerShell: forced-change resets, unlocks, offboarding disables, and a **90-day inactive-account audit**

**Skills:** Active Directory, Group Policy, PowerShell

### [ServiceNow Vulnerability Ticketing](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-02/project-03-servicenow-vulnerabiity-ticketing)

- Logged 6 findings as **parent/child incidents** with CVSS-to-priority mapping
- Registered the Azure VM as a **CMDB configuration item**
- Resolved 2 incidents with documented fixes

**Skills:** ServiceNow, incident management, CMDB

---

## Monitoring, Vulnerability Management & Analysis

- **[Splunk Enterprise SIEM on Azure](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-02/project-01-splunk-siem-lab):** live Linux auth logs, 3 SPL detections, and a High-severity **Brute Force SSH alert** and dashboard that surfaced probing from **3 real external IPs within hours**
- **[Nessus Vulnerability Scanning on Azure](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-02/project-02-nessus-vulnerability-scanning):** unauthenticated vs. credentialed scans across two regions (**0 vs. 2 Critical CVEs**, CVSS 9.8 and 9.1) and a 6-action remediation plan
- **[Malware Analysis & Reverse Engineering](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-04/cyb405-ethical_hacking_coursework_(miva)/cyb405_lab-05_malware-analysis-%26-reverse-engineering):** C2-simulation binary analyzed with strings, readelf, strace, tcpdump, and Ghidra; 5-row IOC table and a Suricata rule to detect the beaconing

---

## Networking & Foundations

- **[Wireshark & Network Analysis on Azure](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-03/project-03-wireshark-network-analysis):** traced DNS lookups and TCP/TLS handshakes on a Windows 11 VM with display filters and TCP stream reconstruction
- **[Network Segmentation with pfSense](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-01/project-02-network-segmentation):** WAN/LAN/DMZ with isolation verified by ping tests
- **[Ubuntu Server Hardening (VM)](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-01/project-01-linux-hardening):** root login disabled, SSH limited to 3 attempts, UFW default-deny with only port 22 open, locked-down file permissions, empty-password audit; verified with before/after port scans and an SSH check from Kali
- **[Linux Hardening Lab](https://github.com/DallaSamuel/linux-hardening-lab) + [Hardening Script](https://github.com/DallaSamuel/linux-hardening-script):** Kali (WSL2) audit that disabled 4 unnecessary services (closing exposed RDP ports 3389 and 3350), key-only SSH, UFW, and a Bash script that audits ports before and after
- **[Brute Force Simulation + Detection](https://github.com/DallaSamuel/CyberJKD-Labs/tree/main/phase-01/project-05-brute-force-simulation):** attacked with Hydra, detected with a Python log parser, blocked with UFW, verified the block

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=azure,terraform,powershell,bash,python,git,github,linux,windows" alt="Tools" />

</div>

- **Windows & Identity:** Active Directory, Microsoft Entra ID, Azure RBAC, Group Policy, NTFS/AGDLP, FSRM, PowerShell
- **Cloud & IaC:** Azure, Terraform, Key Vault, NSG, NAT Gateway, Private Endpoint, Managed Identity, Checkov, Azure CLI
- **ITSM & Scripting:** ServiceNow, Python 3, Bash, Git
- **Security & Monitoring:** Splunk, Nessus, Wireshark, Suricata, Ghidra, Hydra

---

## Live GitHub activity

<div align="center">
<img src="./profile/stats.svg" alt="Live terminal showing CyberJKD GitHub stats and latest commits, updated automatically" width="760" />
</div>

---

<div align="center">

**Becoming dangerous through fundamentals.**

[Lab portfolio](https://github.com/DallaSamuel/CyberJKD-Labs) · [Roadmap](https://dallasamuel.github.io/CyberJKD-Roadmap) · [LinkedIn](https://www.linkedin.com/in/dallasamuel) · [Book a call](https://calendly.com/dallasamuel/intro-call)

</div>
