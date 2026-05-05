# cybersecurity-it-infrastructure-labs
Hands-on cybersecurity and IT infrastructure labs covering vulnerability assessment, encryption, monitoring, logging, backup and recovery, security policies, and incident response.

# Cybersecurity & IT Security Labs Portfolio

## About This Repository

This repository showcases hands-on cybersecurity and information systems security labs completed as part of my technical coursework. These labs helped me gain practical experience in network security, encryption, attack analysis, security monitoring, backup and recovery, policy enforcement, and incident response.

The purpose of this portfolio is to demonstrate my ability to apply security concepts in realistic lab environments, document technical work, analyze security events, and explain how different security controls support confidentiality, integrity, availability, and overall system protection.

---

## Skills Demonstrated

- Network security monitoring
- Log analysis
- Windows Event Viewer analysis
- Linux authentication log review
- Snort IDS/IPS monitoring
- pfSense security monitoring
- File integrity monitoring with Tripwire
- Backup and recovery planning
- Windows Server Backup configuration
- System state backup and restore
- Security policy implementation
- Password and account lockout policy configuration
- Antivirus and real-time protection policy enforcement
- Encryption and digital signature verification
- Symmetric, asymmetric, and hybrid cryptography
- Attack vector analysis
- XSS and injection attack awareness
- Malware attack analysis
- DDoS and social engineering awareness
- Incident response reporting
- PCAP and disk image analysis
- Forensic evidence review

---

## Labs Completed

### 1. Encryption, Confidentiality, and Integrity

In this lab, I worked with encryption techniques used to protect sensitive information. I created and exchanged asymmetric encryption keys, reviewed key fingerprints, encrypted and decrypted files, and verified digital signatures.

**Key tasks completed:**

- Created asymmetric key pairs
- Reviewed public key fingerprints
- Exchanged public keys
- Encrypted files using asymmetric encryption
- Decrypted encrypted files
- Used symmetric encryption
- Worked with hybrid cryptography
- Verified digital signatures

**What I learned:**

This lab helped me understand how encryption protects confidentiality and how digital signatures support integrity and trust. I also learned the difference between symmetric encryption, asymmetric encryption, and hybrid cryptography.

**Tools / Concepts Used:**

- Public and private keys
- Key fingerprints
- Encryption and decryption
- Digital signatures
- Certificate cache
- Symmetric encryption
- Asymmetric encryption
- Hybrid cryptography

---

### 2. Assessing Common Attack Vectors

In this lab, I explored common attack methods used against applications and systems. The lab included injection attacks, cross-site scripting, malware behavior, distributed denial-of-service concepts, and social engineering techniques.

**Key tasks completed:**

- Performed an injection attack in a controlled lab environment
- Demonstrated DOM-based XSS
- Demonstrated reflected XSS
- Reviewed successful admin login behavior after exploitation
- Examined malware payload behavior in a lab setting
- Observed DDoS-related activity
- Reviewed social engineering and phishing concepts

**What I learned:**

This lab helped me understand how attackers exploit weak input validation, insecure web applications, user trust, and vulnerable systems. It also helped me better understand why secure coding, filtering, patching, user awareness, and monitoring are important.

**Tools / Concepts Used:**

- OWASP Juice Shop
- DOM XSS
- Reflected XSS
- Injection attacks
- Malware payload concepts
- DDoS concepts
- Social engineering
- Phishing email composition

---

### 3. Implementing an IT Security Policy

In this lab, I configured security policies in a Windows domain environment. I worked with password policies, account protection, antivirus settings, and Windows security baselines.

**Key tasks completed:**

- Configured domain password policy settings
- Tested password change enforcement
- Verified logged-in user accounts
- Configured real-time antivirus protection policies
- Reviewed grayed-out settings controlled by policy
- Applied Microsoft-recommended password and account lockout policies
- Reviewed device security settings

**What I learned:**

This lab helped me understand how centralized policies improve security and reduce manual configuration errors. I learned how organizations can enforce password complexity, account lockout rules, and antivirus protections across multiple systems.

**Tools / Concepts Used:**

- Group Policy Management
- Domain password policy
- Account lockout policy
- Real-time antivirus protection
- Windows Security Baseline
- Microsoft Defender settings
- Policy enforcement

---

### 4. Security Monitoring and Logging

In this lab, I worked with security logs and network monitoring tools to detect suspicious activity. I reviewed failed logon attempts, configured Snort monitoring, generated traffic, and examined IDS alerts.

**Key tasks completed:**

- Identified failed Windows logon attempts
- Reviewed Windows Security Event Properties
- Configured Snort pass lists
- Enabled Snort on the LAN interface
- Generated ping traffic
- Reviewed ICMP alerts in the Snort Active Log
- Reviewed Linux failed login attempts
- Edited `rsyslog.conf`
- Reviewed recent log messages
- Used Tripwire for file integrity monitoring

**What I learned:**

This lab helped me understand how monitoring and logging support detection and response. I learned how logs can show authentication failures, how Snort can detect network activity, and how file integrity monitoring can help identify unauthorized system changes.

**Tools / Concepts Used:**

- Windows Event Viewer
- Snort
- pfSense
- ICMP alerts
- Linux authentication logs
- rsyslog
- Tripwire
- File integrity monitoring
- IDS/IPS concepts

---

### 5. Backup and Recovery Functions

In this lab, I configured backup and recovery features to support system availability and disaster recovery. I installed Windows Server Backup, configured scheduled backups, restored from a system state backup, and worked with NFS shares and load balancing.

**Key tasks completed:**

- Installed Windows Server Backup
- Configured scheduled system state backups
- Verified backup destination and backup time
- Restored from a system state backup
- Configured an NFS share
- Performed DNS queries
- Updated web server home pages
- Configured load balancing
- Verified backend web server activity

**What I learned:**

This lab helped me understand why backups are critical for business continuity. I learned that scheduled backups reduce manual effort, improve reliability, and allow systems to be restored after failures or incidents.

**Tools / Concepts Used:**

- Windows Server Backup
- System state backup
- Recovery Wizard
- NFS shares
- DNS queries
- Web server updates
- Load balancing
- Backend server pools

---

### 6. Incident Response and Forensic Analysis

In this lab, I investigated a simulated security incident using forensic analysis techniques. I analyzed PCAP data, reviewed a disk image, identified email evidence, examined FTP credential exposure, and documented the incident in a response report.

**Key tasks completed:**

- Analyzed a PCAP file for forensic evidence
- Reviewed time graphs and session details
- Analyzed a disk image
- Identified email evidence containing FTP credentials
- Reviewed timestamps related to suspicious activity
- Investigated evidence related to spyware/keylogger activity
- Documented an incident response report
- Classified the incident as high priority
- Identified the incident as a compromised system and data theft case

**What I learned:**

This lab helped me understand the incident response process, including evidence collection, timeline creation, scope identification, and reporting. I learned how forensic evidence can be used to determine what happened, when it happened, and which systems or users may have been involved.

**Tools / Concepts Used:**

- PCAP analysis
- Disk image analysis
- Timeline analysis
- Email evidence review
- FTP credential exposure
- Keylogger investigation
- Incident response reporting
- Forensic evidence handling

---

## Key Takeaways

These labs gave me practical experience with both offensive and defensive cybersecurity concepts. I learned how attacks can occur, how systems can be protected, how logs and monitoring tools support detection, and how backups and incident response help organizations recover.

The biggest lesson I learned is that cybersecurity is not just one tool or one process. It requires multiple layers of defense, including secure configurations, monitoring, logging, encryption, backups, access control, user awareness, and incident response.

---

## How These Labs Connect to IT and Network Engineering

These labs are directly connected to IT support, cybersecurity, and network engineering roles. They helped me build a foundation in:

- Troubleshooting network and system issues
- Monitoring logs and alerts
- Understanding attack behavior
- Protecting systems with security policies
- Maintaining backups and recovery options
- Supporting incident response investigations
- Using security tools to detect suspicious activity
- Documenting technical findings clearly

For a network engineering role, these skills are valuable because networks must be secure, monitored, reliable, and recoverable.

---

## Tools and Technologies Mentioned

- Windows Server
- Windows Server Backup
- Group Policy Management
- Microsoft Defender
- Windows Event Viewer
- Linux logs
- rsyslog
- Snort
- pfSense
- Tripwire
- OWASP Juice Shop
- Encryption tools
- Digital signatures
- PCAP analysis tools
- Forensic disk image analysis tools
- DNS
- NFS
- Load balancing

---

## Portfolio Summary

Through these labs, I gained hands-on experience in security monitoring, encryption, backup and recovery, policy enforcement, attack analysis, and incident response. This portfolio demonstrates my ability to work through technical labs, analyze security events, document evidence, and connect cybersecurity concepts to real-world IT and network environments.
