# Cloud-and-Network-Security-Lab-reports

This repository shows a comprehensive collection of my 12 weeks of cloud and network security lab reports and hands-on projects including cloud architecture, network defense, identity management, database encryption, and hands-on enterprise security configurations.

* **Program:** Cloud and Network Security

---

## Course Outline & Lab Reports

Below is an overview of the weekly topics and lab report submissions:

| Week        | Topic / Focus Area                                                             | Lab Report Link                                 |
| :---------- | :----------------------------------------------------------------------------- | :---------------------------------------------- |
| **Intro**   | Introduction to Packet Tracer                                                  | [View Folder](./Introduction_to_packet_tracer/) |
| **Week 01** | TCP/IP & OSI Models & Wireshark Traffic Analysis                               | [View Folder](./Week_01/)                       |
| **Week 02** | HTB Network Traffic & Packet Tracer Switch/Router Build                        | [View Folder](./Week_02/)                       |
| **Week 03** | HTB Web Requests & TryHackMe DNS In Detail                                     | [View Folder](./Week_03/)                       |
| **Week 04** | Packet Tracer WLAN Configuration & VLAN Switch Hardening                       | [View Folder](./Week_04/)                       |
| **Week 05** | Intro to Web Applications & Site-to-Site VPNs                                  | [View Folder](./Week_05/)                       |
| **Week 07** | CloudGoat IAM Privilege Escalation                                             | [View Folder](./Week_07/)                       |
| **Week 08** | Azure Firewall, NSGs & Application Security Groups                             | [View Folder](./Week_08/)                       |
| **Week 09** | Azure Key Vault & Data Encryption                                              | [View Folder](./Week_09/)                       |
| **Week 10** | CloudGoat vulnerable_lambda                                                    | [View Folder](./Week_10/)                       |
| **Week 11** | Azure Monitor, Microsoft Defender for cloud, Enable Just-In Time Access in VMs | [View Folder](./Week_11/)                       |
| **Week 12** | Flaws AWS                                                                      | [View Folder](./Week_12/)                       |

---

## Detailed Lab Breakdown

### Intro: Packet Tracer Fundamentals

* **Simulated Network Setup:** Configured basic host connectivity, tested ICMP requests via command-line interfaces, and verified layer 2/3 traffic flows.

### Week 01: Protocol Models & Packet Capture

* **TCP/IP & OSI Architecture:** Analyzed network protocol layers, data encapsulation, and decapsulation concepts in action.
* **Wireshark Analysis:** Captured and analyzed live network traffic using **Wireshark** to inspect frame structures, Layer 2/3 headers, and ICMP handshake mechanisms.

### Week 02: Network Topologies & Traffic Analysis

* **Network Infrastructure:** Built, cabled, and secured multi-segment dual-stack (IPv4/IPv6) router and switch topologies using **Cisco Packet Tracer**.
* **Traffic Analysis:** Completed **Hack The Box (HTB) Academy** modules utilizing `tcpdump` and Wireshark for CLI filtering, TCP stream reconstruction, HTTP file extraction, and decrypted session analysis.

### Week 03: Web Requests & Domain Resolution

* **Web Protocol Fundamentals:** Explored HTTP/HTTPS request/response cycles, header inspection, cookie sessions, and RESTful API CRUD operations using cURL and DevTools via **HTB Academy**.
* **Domain Name System:** Completed **TryHackMe** DNS modules detailing domain hierarchy, record types (A, AAAA, MX, CNAME, TXT), TTL mechanisms, and recursive/authoritative query workflows.

### Week 04: Wireless LAN & VLAN Switch Hardening

* **Enterprise WLAN Deployment:** Configured WPA2-Enterprise wireless networks, SSID broadcasts, and Wireless LAN Controllers (WLC) via **Cisco Packet Tracer**.
* **VLAN Hardening:** Implemented IEEE 802.1Q trunking, Native VLAN reassignment, Port Security rules, and disabled unused interfaces to mitigate VLAN hopping attacks.

### Week 05: Web Applications & Site-to-Site VPNs

* **Web Application Security:** Analyzed front-end/back-end architectures, discovered client-side vulnerabilities via source inspection, tested HTML/Reflected XSS injections, and assessed CVE security risks using **HTB Academy**.
* **IPsec VPN Configuration:** Configured and validated an IPsec site-to-site VPN tunnel between Cisco ISR routers using **Cisco Packet Tracer**, managing ISAKMP Phase 1/2 policies, crypto maps, and traffic ACLs.

### Week 07: Cloud Security & IAM Privilege Escalation

* **AWS IAM Exploitation:** Initialized **CloudGoat** scenarios targeting misconfigured AWS IAM policies, performing policy enumeration, rollbacks, and policy attachment manipulation to achieve administrative rights.

### Week 08: Azure Firewall, NSGs & ASGs

* **Azure Firewall:** Deployed and configured Azure Firewall with custom route tables, application rules, and network rules to control outbound traffic.
* **NSGs & ASGs:** Created Network Security Groups and Application Security Groups to segment web and management workloads and control inbound traffic.
* **Traffic Filtering:** Configured HTTP/HTTPS, RDP, and DNS rules and verified allowed and blocked traffic across Azure virtual machines.
* **Web Server Deployment:** Deployed Windows Server VMs, configured IIS, and tested web accessibility through the configured security controls.

### Week 09: Key Vault & Encryption

* **Azure Infrastructure:** Deployed an Azure VM and Azure SQL Database using a pre-configured ARM template.
* **Key Vault Management:** Provisioned Azure Key Vault and managed cryptographic keys, secrets, and access permissions.
* **Database Access:** Configured application access controls and permissions for Azure SQL Database.

### Week 10: CloudGoat — Vulnerable Lambda

* **Scenario Deployment:** Deployed the CloudGoat `vulnerable_lambda` scenario using Terraform with a low-privileged IAM user and AWS Lambda function.
* **Vulnerability Analysis:** Analyzed the Lambda source code and identified a SQL injection vulnerability.
* **Privilege Escalation:** Exploited the vulnerability to escalate the IAM user's permissions to `AdministratorAccess`.
* **Secrets Retrieval:** Accessed AWS Secrets Manager to retrieve the simulation flag.

### Week 11: Azure Monitoring & Cloud Security

* **Monitoring & Logging:** Configured Azure Monitor, Log Analytics, and Data Collection Rules (DCR) for VM monitoring.
* **Microsoft Defender:** Enabled Microsoft Defender for Servers Plan 2 for advanced threat protection and vulnerability assessment.
* **Just-In-Time Access:** Configured JIT access for VM RDP (port 3389) to reduce unauthorized access risks.
* **Security Operations:** Deployed Microsoft Sentinel, configured analytics rules, and automated incident response using a Logic App.

### Week 12: flAWS.cloud

* **S3 Enumeration:** Performed DNS reconnaissance and investigated publicly exposed S3 buckets using `dig`, `nslookup`, AWS CLI, and `curl`.
* **Git Metadata Exposure:** Recovered exposed `.git` metadata and extracted historical credentials from commit history.
* **SSRF & Metadata:** Explored SSRF against an EC2 instance to access instance metadata and temporary IAM credentials.
* **AWS Service Chaining:** Investigated IAM policies and exposed API Gateway/Lambda resources to complete the final challenge.

---

## Key Skills & Technologies Demonstrated

| Category                           | Technologies & Tools                                                                                                                           | Key Concepts Covered                                                                                                                         |
| :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloud Platforms & Management**   | Azure (ARM, Key Vault, Azure SQL, VNet, NSG, ASG, Azure Firewall), AWS (Lambda, S3, IAM, CloudTrail, EC2 IMDSv1), Azure PowerShell Cloud Shell | Cloud Infrastructure Automation, Infrastructure as Code (IaC), Multi-Cloud Architecture, Dynamic Resource Provisioning                       |
| **Security Monitoring & Defense**  | Microsoft Sentinel, Microsoft Defender for Cloud (Plan 2), Azure Log Analytics, Data Collection Rules (DCR), Azure Monitor Agent (AMA)         | Cloud-Native SIEM, Threat Detection, Automated Incident Response (Logic App Playbooks), Just-In-Time (JIT) VM Access                         |
| **Network Security & Traffic**     | Nginx Proxy/Load Balancer, Cisco ISR Routers, Cisco Packet Tracer, Wireshark, `tcpdump`                                                        | Network Segmentation, SSL/TLS Termination, Packet & Flow Analysis, Dual-Stack (IPv4/IPv6) Topologies, IPsec Site-to-Site VPN, VLAN Hardening |
| **Data Protection & Cryptography** | Azure SQL Always Encrypted, Column Master Keys (CMKs), Key Vault Access Policies, Host Encryption                                              | Data-at-Rest Encryption (Deterministic & Randomized), Cryptographic Key Management Lifecycle, RBAC Access Policies                           |
| **Offensive Security & Auditing**  | CloudGoat, flAWS.cloud, Hack The Box Academy, TryHackMe, AWS CLI Profiles, cURL, Browser DevTools                                              | Web Application Auditing, SSRF (Instance Metadata), SQL Injection (SQLi), IAM Privilege Escalation, `.git` Reconnaissance                    |
| **Development & IDE Environments** | Visual Studio, SQL Server Management Studio (SSMS), .NET Framework Console Applications, Python (`main.py`)                                    | Database Connection Encryption, Custom C#/.NET SDK Integration, Parameterized Query Remediation                                              |

---

## Lab & Development Environments

* **Emulated Environments:** Cisco Packet Tracer (Enterprise Topologies, Switches, ISR Routers, WLAN)
* **Cloud Environments:** Azure Subscription (ARM Automation, Defender, Sentinel), AWS Sandbox Account (CloudGoat Deployment)
* **Analysis & IDE Tools:** Wireshark, SQL Server Management Studio (SSMS), Visual Studio 2022, Azure PowerShell CLI, AWS CLI v2
* **Testing Platforms:** Hack The Box Academy (Modules: Traffic Analysis, Web Requests), TryHackMe (DNS), flAWS.cloud

