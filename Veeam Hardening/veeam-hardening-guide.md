# Veeam Backup & Infrastructure Zero-Trust Hardening Guide

A comprehensive Zero-Trust security operational guide and production implementation for securing an All-In-One (AIO) Veeam Backup & Replication environment, local secondary storage repositories (QNAP NAS), and immutable cloud offsite targets against ransomware campaigns and lateral movement tactics.

---

## 📌 Infrastructure Architecture & Components

| Component Role | Specification / Platform | Deployment Mode | Primary Security Function |
| :--- | :--- | :--- | :--- |
| **Primary Backup Server** | Veeam Backup & Replication v13 (AIO) | Workgroup Isolated | Backup management, orchestration, AES-256 job encryption, MFA enforcement |
| **Secondary Repository** | QNAP NAS Dedicated Array | On-Premises Subnet | Local backup copy repository, `Balance-alb` link aggregation, QuFirewall IP whitelisting |
| **Offsite Storage Tier** | Cloud Object Storage | Immutable Cloud Target | S3 Object Lock (WORM enforcement) against deletion/tampering |
| **Perimeter Security** | FortiGate Firewall Cluster | Network Perimeter | Backup VLAN segmentation, Explicit Deny-All egress policy |
| **Proactive Monitoring** | Veeam ONE Monitoring Suite | Management Subnet | Real-time CPU/Disk Write anomaly detection & SNMP trap forwarding |
| **Alerting Mechanism** | Gmail SMTP Service | TCP 587 (TLS Enabled) | Automated external alerting for job status and critical alarms |

---

## 🔒 Key Hardening Controls Executed

### 1. Veeam Backup Server (Host Level)
- **Domain Isolation:** Maintained as a standalone Workgroup host to eliminate Active Directory credential compromise propagation.
- **Access & MFA:** Removed default `Builtin\Administrators` group from console roles, assigned explicit operators, and enforced TOTP Multi-Factor Authentication.
- **Service Minimization:** Disabled Remote PowerShell (WinRM), Remote Registry, SSL 2.0/3.0, TLS 1.0/1.1, and SMB v1.
- **Encryption:** Applied AES-256 password protection on configuration backups and all active job metadata/VMD/VBK files.

### 2. Secondary Repository (QNAP NAS)
- **Network Air-Gapping:** Removed default gateway setting to block all outbound WAN/internet paths.
- **Interface Redundancy:** Configured `Balance-alb` link aggregation across physical interfaces.
- **QuFirewall Enforcement:** Configured strict IP whitelist rules allowing access exclusively from the Veeam Server IP.
- **Service Lockdown:** Completely disabled myQNAPcloud, Cloud Link, Telnet, SSH, FTP, Web Server, and legacy SMB protocols.

### 3. Firewall & Traffic Rules (FortiGate)
- **Explicit Deny-All:** Default blocking for all inbound and outbound traffic targeting or originating from the backup VLAN subnet.
- **Whitelisted Services:** Outbound access limited strictly to DNS (53), NTP (123), Veeam Licensing (443), Kaspersky Updates (443/80), and Gmail SMTP (587).

### 4. Behavioral Threat Detection (Veeam ONE)
- **Ransomware Alarm Thresholds:** Triggers immediate high-priority alerts upon observing CPU spikes (>80%) combined with anomalous Datastore Write Rates (>60 MB/s).
- **SNMP Integration:** Automatic alarm forwarding to centralized SOC monitoring servers.

---

## 📊 Alignment with the 3-2-1-1-0 Backup Rule

1. **3 Copies of Data:** Production VMs, Primary local Veeam repository, Secondary QNAP backup copy.
2. **2 Different Media Types:** Production Enterprise SAN, Dedicated QNAP NAS array.
3. **1 Offsite Location:** Cloud Object Storage repository.
4. **1 Immutable Copy:** S3 Object Lock (WORM enforcement) on offsite cloud backups.
5. **0 Errors:** Verified via regular scheduled SureBackup automated recovery sandbox tests.