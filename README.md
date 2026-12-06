# Hi, I'm Michael Ayodele 👋

### Aspiring Tier 1 SOC Analyst | IAM Analyst | SIEM | Threat Detection | Identity Security

I'm an aspiring cybersecurity professional building hands-on labs to develop practical experience in security operations, identity and access management, threat detection, incident investigation, and Windows and network security.

I learn by building, testing, investigating, and documenting realistic security scenarios in my own lab environments.

🏅 **CompTIA Security+ certified**

---

## 🛡️ What I'm Building

My labs simulate an enterprise environment (the fictional company **Mocorperate**) where I manage identities and access, generate security events, collect telemetry, investigate alerts, and document findings.

### 🔐 Identity & Access Management
- Hybrid identity: on-prem Active Directory synchronized to Microsoft Entra ID with Entra Cloud Sync
- Role-based access control (RBAC) with AD security groups and NTFS/share permissions
- Delegated administration and privilege revocation
- Microsoft Entra Privileged Identity Management (PIM): just-in-time role activation, expiration, and MFA
- SAML 2.0 single sign-on from Okta to Salesforce (Federation ID mapping)
- Microsoft 365 user and license management
- Salesforce roles, profiles, and permission sets for least-privilege access

### 🔎 Security Operations & SIEM
- Wazuh and Microsoft Sentinel home labs
- Alert triage, investigation, and true/false positive analysis
- Log collection and correlation
- Custom detection rules and security dashboards
- Incident documentation

### 🏢 Windows & Active Directory Security
- Active Directory domain with Windows Server and client systems
- Group Policy security configuration
- Windows Security Event Logs and Sysmon telemetry
- Authentication monitoring and account lockout investigation
- User, group, and privileged group change monitoring
- Process creation and PowerShell activity analysis

### ☁️ Microsoft Cloud Security
- Azure Arc, Azure Monitor Agent, and Data Collection Rules
- Log Analytics and KQL queries for identity and access monitoring

### 🌐 Network Security
- pfSense firewall and rule configuration
- VLAN segmentation
- WireGuard VPN
- Syslog, traffic monitoring, and packet analysis

### 🧪 Security Testing & Investigation
- Kali Linux, Active Directory reconnaissance, BloodHound / SharpHound
- SSH security testing
- File and account activity analysis
- PE/MZ header analysis and phishing email analysis

---

## 🔬 Featured Projects

### Identity & Access Management

#### Hybrid IAM, PIM & Sentinel Identity Monitoring Lab
On-prem Active Directory synchronized to Microsoft Entra ID, delegated administration, group-based access control, Entra PIM just-in-time access with MFA, and Sentinel investigation of sign-in and PIM audit activity with KQL.

➡️ [View PIM/PAM Lab](https://github.com/MICKYSOFT101/Microsoft-Entra-ID-PIM-PAM-Hands-On-Lab)

#### Microsoft 365 & Salesforce SSO / RBAC
Okta-to-Salesforce SAML SSO with Federation ID mapping, Microsoft 365 licensing, and a Salesforce role hierarchy, profiles, and permission sets for HR users. Includes the SSO error I troubleshot and fixed.

➡️ [View M365 & Salesforce Project](https://github.com/MICKYSOFT101/Microsoft-365-Salesforce-Application-Deployment-and-SSO-configuration.)

#### Role-Based Access Control (RBAC) Lab
HR security groups in Active Directory, a shared HR folder with Modify access for managers and Read-only access for staff, permission testing, and synchronization to Microsoft Entra ID.

➡️ [View RBAC Lab](https://github.com/MICKYSOFT101/IAM-Role-Based-Access-Control-RBAC-Lab)

### Security Operations

#### Wazuh SOC Home Lab
SOC environment using Wazuh, Active Directory, Windows endpoints, Sysmon, Ubuntu Server, and pfSense. Includes a full investigation of a simulated brute-force attack that triggered an account lockout.

➡️ [View Wazuh SOC Lab](https://github.com/MICKYSOFT101/wazuh-soc-home-lab)

#### Detection Engineering in Microsoft Sentinel
Custom Sentinel analytics rules for brute-force and password-guessing attacks, attack simulation, incident triage, and investigation, mapped to MITRE ATT&CK.

➡️ [View Detection Engineering](https://github.com/MICKYSOFT101/Detection-Engineering)

#### Azure Arc Onboarding: On-Prem Logs to Sentinel
Group Policy deployment of the Azure Arc agent to domain-joined machines, Azure Monitor Agent and Data Collection Rules, and validation of Windows Security events in Sentinel. Includes the ingestion problems I hit and how I fixed them.

➡️ [View Azure Arc Project](https://github.com/MICKYSOFT101/Onboarding-On-Prem-Windows-Servers-to-Azure-Arc-at-Scale-Using-Group-Policy)

#### Phishing Email Analysis
Investigation of a real phishing sample impersonating Microsoft: header analysis, domain and link reputation checks, social engineering breakdown, and defensive recommendations.

➡️ [View Phishing Analysis](https://github.com/MICKYSOFT101/Phishing-email-analysis)

---

## 🧰 Technologies & Tools

**Certifications:** `CompTIA Security+` `Google Cybersecurity Professional Certificate`

**Identity:** `Active Directory` `Microsoft Entra ID` `Entra Cloud Sync` `Entra PIM` `MFA` `Okta` `SAML 2.0` `Salesforce` `Microsoft 365` `Group Policy`

**Security:** `Wazuh` `Microsoft Sentinel` `KQL` `Sysmon` `pfSense` `Kali Linux` `BloodHound` `SharpHound` `MITRE ATT&CK`

**Microsoft Cloud:** `Azure Arc` `Azure Monitor Agent` `Data Collection Rules` `Log Analytics` `PowerShell`

**Operating Systems:** `Windows 10/11` `Windows Server` `Ubuntu Server` `Kali Linux`

**Networking:** `TCP/IP` `DNS` `DHCP` `VLANs` `VPN` `WireGuard` `Firewall` `Syslog` `Wireshark`

---

## 📊 SOC Investigation Methodology

```text
Alert → Triage → Who / What / Where / When / Why → Correlate Related Events
      → True / False Positive? → Document Findings → Recommend Response
```

---

## 🎯 Career Goal

I'm building practical experience toward a role in **IAM / Tier 1 SOC / Security Operations**. My portfolio focuses on demonstrating real skills through labs, investigations, documentation, and security monitoring. I hold the CompTIA Security+ certification.

---

## 📫 Connect With Me

- [LinkedIn](https://www.linkedin.com/in/michael-ayodele-430523335)
- [GitHub](https://github.com/MICKYSOFT101)

> **Build it. Break it. Investigate it. Document it.**
