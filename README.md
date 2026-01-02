# Detection Lab Test

## Objective

The Detection Lab Test project was designed to simulate real-world enterprise cybersecurity environments with a focus on threat detection, log ingestion, alerting, and incident analysis. This project establishes a controlled lab where network traffic, endpoint events, and security telemetry are generated, collected, and analyzed using industry-standard SIEM and security tools.

The goal of this lab is to demonstrate hands-on experience with Security Operations Center (SOC) workflows, defensive security controls, and threat visibility across endpoints, networks, and cloud resources. This lab reflects practical skills aligned with entry- to mid-level cybersecurity analyst, SOC analyst, and IT security roles.

---

## Skills Learned

- Practical understanding of SIEM architecture and log ingestion pipelines  
- Log analysis and correlation across endpoint, network, and system events  
- Detection of malicious activity using rules, signatures, and behavioral indicators  
- Hands-on experience with IDS/IPS, firewall logs, and network telemetry  
- Understanding of attack patterns and threat modeling concepts  
- Experience generating test telemetry to simulate real-world attack scenarios  
- Strengthened troubleshooting, analytical thinking, and incident response skills  
- Exposure to enterprise networking concepts (NAT, DHCP, DNS, VLANs)  

---

## Tools Used

### SIEM & Detection
- Wazuh  
- Splunk (Bootcamp exposure)

### Network Security & Monitoring
- Wireshark  
- Snort  
- Suricata  
- pfSense  
- Nessus  

### Endpoint & Threat Tools
- LimaCharlie  
- Honeypot (lab-based)

### Virtualization & Lab Environment
- UTM (Apple Silicon)  
- Windows Server (Active Directory, DNS, DHCP)  
- Windows 11 Pro  
- Linux (Ubuntu)

### Cloud Platforms
- Oracle Cloud Infrastructure (OCI)  
- Microsoft Azure / Entra ID  
- AWS (Foundational exposure)

---

## Lab Environment Overview

- **Host OS:** macOS (Apple Silicon)  
- **Virtualization:** UTM  
- **Network Topology:** NAT-based segmented lab network  
- **Directory Services:** Active Directory with DNS & DHCP  
- **Endpoints:** Windows 11 and Linux clients  
- **Security Stack:** SIEM, IDS/IPS, Firewall, EDR, Vulnerability Scanner  

This environment mirrors a small-to-mid enterprise network with centralized logging and layered security controls.

---

## Steps

> Drag & drop screenshots directly into GitHub  
> or upload them to Imgur and reference using image links.

Each screenshot should include a short explanation of what is being shown.

---

### Ref 1: Network Diagram

**Description:**  
High-level network topology showing pfSense firewall, internal LAN, Active Directory server, endpoints, and SIEM components. This diagram illustrates traffic flow, NAT boundaries, and monitoring points.

![Network Diagram](imgsrc)

---

### Ref 2: Virtual Machine Configuration (UTM)

**Description:**  
UTM virtual machine settings for Windows Server, Windows 11, and Linux systems, including network adapters and resource allocation.

![UTM VM Configuration](imgsrc)

---

### Ref 3: Active Directory & DNS Setup

**Description:**  
Windows Server configured as a domain controller with DNS and DHCP services, providing centralized identity management and name resolution for lab endpoints.

![Active Directory Setup](imgsrc)

---

### Ref 4: Endpoint Log Generation

**Description:**  
Windows 11 endpoint generating security and system events used as telemetry for SIEM ingestion.

![Windows Event Logs](imgsrc)

---

### Ref 5: SIEM Log Ingestion (Wazuh)

**Description:**  
Wazuh dashboard displaying ingested logs from endpoints and servers, including alerts and agent status.

![Wazuh Dashboard](imgsrc)

---

### Ref 6: Network Traffic Analysis (Wireshark)

**Description:**  
Captured network traffic showing DNS, TCP, and application-level packets for traffic analysis.

![Wireshark Capture](imgsrc)

---

### Ref 7: IDS/IPS Alerts (Snort / Suricata)

**Description:**  
Detection alerts triggered by simulated malicious traffic using IDS rules.

![IDS Alerts](imgsrc)

---

### Ref 8: Vulnerability Scanning (Nessus)

**Description:**  
Nessus scan results identifying vulnerabilities and misconfigurations within the lab environment.

![Nessus Scan Results](imgsrc)

---

## Why This Project Matters

This lab demonstrates real, hands-on cybersecurity experience, including:

- Building and securing environments from scratch  
- Monitoring and analyzing real security telemetry  
- Applying defensive security concepts in practice  
- Documenting technical work clearly and professionally  

This project supports roles such as:
- SOC Analyst  
- Cybersecurity Analyst  
- IT Security Analyst  
- Network Security Technician  
- Security Operations Associate  
