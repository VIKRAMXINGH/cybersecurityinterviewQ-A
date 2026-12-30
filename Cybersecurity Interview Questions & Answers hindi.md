
# Cybersecurity Interview Questions & Answers

**Topics:** Cybersecurity Fundamentals | Networking | SOC | VAPT | Web Application Security

**Target Roles:** SOC Analyst L1, VAPT Analyst, Cybersecurity Analyst, Ethical Hacker

---

## 1. What is the CIA Triad?

The CIA Triad is a fundamental cybersecurity model designed to protect data and information.

CIA stands for:


## CIA Triad – Information Security

```mermaid
flowchart TB
    A["Confidentiality"] --- B["Integrity"]
    B --- C["Availability"]
    C --- A

    style A fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    style B fill:#16a34a,color:#ffffff,stroke:#15803d
    style C fill:#dc2626,color:#ffffff,stroke:#b91c1c
```

### Three Core Principles

- **Confidentiality:** Protects information from unauthorized access.
- **Integrity:** Ensures information remains accurate and unchanged.
- **Availability:** Ensures information is accessible when required.
```

### 1. Confidentiality
Confidentiality ensures that sensitive information can only be accessed by authorized users.

**Examples:** Password protection, encryption, and access control.

### 2. Integrity
Integrity ensures that data remains accurate and unchanged. Unauthorized individuals should not be able to modify or delete information.

**Examples:** Hashing, digital signatures, and file integrity monitoring.

### 3. Availability
Availability ensures that systems, applications, and data remain accessible to authorized users whenever required.

**Examples:** Backups, redundancy, disaster recovery, and DDoS protection.

**Interview Answer:**

The CIA Triad is a security model that ensures Confidentiality, Integrity, and Availability. These are the three fundamental principles of information security.

---

## 2. What is AAA?

AAA is a security framework used to manage and monitor user access.

AAA stands for:

### 1. Authentication
Authentication verifies the identity of a user.

**Examples:** Username and password, OTP, and biometric authentication.

### 2. Authorization
Authorization determines what an authenticated user is allowed to access.

**Example:** A regular employee may read company files, while an administrator can modify system settings.

### 3. Accounting
Accounting records and tracks user activities.

**Examples:** Login time, logout time, accessed resources, and performed actions.

**Interview Answer:**

AAA stands for Authentication, Authorization, and Accounting. Authentication verifies identity, Authorization determines access permissions, and Accounting tracks user activities.

---

## 3. Difference Between Stateful and Stateless Firewall

A firewall is a network security device or software that allows or blocks incoming and outgoing network traffic according to predefined security rules.

| Stateful Firewall | Stateless Firewall |
|---|---|
| Maintains the state of active connections. | Inspects individual packets independently. |
| Tracks connection context. | Does not track previous packet information. |
| Uses TCP session information. | Mainly uses source IP, destination IP, ports, and protocol rules. |
| Provides context-aware filtering. | Provides simple and fast packet filtering. |
| Example: Connection-tracking firewall. | Example: Basic stateless ACL filtering. |

**Example:**

A stateful firewall can recognize returning traffic associated with an established TCP connection.

A stateless firewall evaluates each packet independently according to its configured rules.

---

## 4. What is a DDoS Attack?

DDoS stands for Distributed Denial of Service.

A DDoS attack occurs when multiple compromised devices or systems send excessive traffic to a target server, website, or network.

Its primary purpose is to make a service unavailable to legitimate users.

### Types of DDoS Attacks

1. **Volumetric Attack:** Consumes network bandwidth with excessive traffic.
2. **Protocol Attack:** Exhausts network protocol resources.
3. **Application Layer Attack:** Overloads web applications or application services with excessive requests.

### Example

If a website normally handles 1,000 users but suddenly receives an unusually large number of malicious requests, the server may become overloaded, preventing legitimate users from accessing the website.

### DDoS Protection

- Web Application Firewall (WAF)
- Content Delivery Network (CDN)
- Rate Limiting
- Traffic Filtering
- DDoS Protection Services

**Interview Answer:**

A DDoS attack is a cyberattack in which multiple compromised systems send excessive traffic to a target server or network, making services unavailable to legitimate users.

---

## 5. Vulnerability Assessment vs. Penetration Testing (VAPT)

Vulnerability Assessment and Penetration Testing are two important security testing methodologies.

| Vulnerability Assessment | Penetration Testing |
|---|---|
| Identifies security weaknesses. | Validates security weaknesses in a controlled manner. |
| Discovers and classifies vulnerabilities. | Demonstrates exploitability and potential impact. |
| Can provide broad security coverage. | Performs deeper testing of selected vulnerabilities. |
| Automated tools are commonly used. | Both manual testing and automated tools are used. |
| Usually identifies potential risks. | Can demonstrate actual security impact. |

### Vulnerability Assessment Tools

- Nessus
- OpenVAS
- Qualys
- Nmap

### Penetration Testing Tools

- Burp Suite
- Metasploit
- Nmap
- SQLmap

**Example:**

During a Vulnerability Assessment, a tester may identify that a website could be vulnerable to SQL Injection.

During Penetration Testing, the tester validates whether the vulnerability is exploitable in an authorized environment and determines its actual impact.

**Interview Answer:**

Vulnerability Assessment identifies and prioritizes security weaknesses, whereas Penetration Testing validates those weaknesses through controlled security testing to understand their actual impact.

---

## 6. Common Types of Cybersecurity Attacks

Some common types of cybersecurity attacks include:

| Attack | Description |
|---|---|
| Phishing | Stealing sensitive information through fake emails or websites. |
| Spear Phishing | Targeting a specific individual or organization through customized phishing attempts. |
| Malware | Malicious software that can damage, compromise, or monitor systems. |
| Ransomware | Malware that encrypts data and demands a ransom. |
| DDoS | Making a service unavailable through excessive malicious traffic. |
| SQL Injection | Manipulating database queries through malicious SQL input. |
| Cross-Site Scripting (XSS) | Injecting malicious scripts into a web application for execution in users' browsers. |
| Man-in-the-Middle (MITM) | Unauthorized interception of communication between two parties. |
| Brute Force | Attempting multiple password combinations to gain account access. |
| Password Spraying | Trying commonly used passwords against multiple accounts. |
| DNS Spoofing | Manipulating DNS responses to redirect users to incorrect destinations. |
| Insider Threat | Creating security risks through an authorized or unauthorized person within an organization. |

---

## 7. Difference Between Hashing and Encryption

Hashing and Encryption are cryptographic techniques, but they serve different purposes.

| Hashing | Encryption |
|---|---|
| It is generally a one-way process. | It is a reversible process. |
| Original data cannot normally be recovered from the hash. | Original data can be recovered using the correct decryption key. |
| Used to verify data integrity. | Used to protect data confidentiality. |
| Normally does not require a key. | Requires an encryption key. |
| Examples: SHA-256, SHA-512. | Examples: AES, RSA. |

**Example:**

Hashing: Storing a password as a secure password hash.

Encryption: Encrypting a sensitive file so that its contents cannot be read without the authorized key.

**Important:** Dedicated password hashing algorithms such as bcrypt, scrypt, or Argon2 should be used for password storage. SHA-256 alone is not an ideal password storage method.

---

## 8. What is the OSI Model?

OSI stands for Open Systems Interconnection.

The OSI Model is a conceptual framework that divides network communication into seven layers.

### Seven Layers of the OSI Model

| Layer | Name | Function | Examples |
|---|---|---|---|
| 7 | Application | Provides user-facing network services. | HTTP, FTP, DNS, SMTP |
| 6 | Presentation | Handles data formatting, encryption, and compression. | TLS, JPEG, ASCII |
| 5 | Session | Establishes, manages, and terminates communication sessions. | Session management |
| 4 | Transport | Handles end-to-end data delivery and transport protocols. | TCP, UDP |
| 3 | Network | Handles logical addressing and routing. | IP, ICMP, Routers |
| 2 | Data Link | Handles frames and MAC addressing. | Ethernet, Switches |
| 1 | Physical | Handles the physical transmission of bits. | Cables, Hubs, Signals |

### OSI Layers Memory Trick

**All People Seem To Need Data Processing**

- A – Application
- P – Presentation
- S – Session
- T – Transport
- N – Network
- D – Data Link
- P – Physical

**Interview Answer:**

The OSI Model is a seven-layer conceptual framework that explains how data is transmitted between network devices.

---

## 9. What is TCP 3-Way Handshake?

The TCP 3-Way Handshake is a process through which a client and server establish a TCP connection.

It consists of three steps:

### Step 1: SYN
The client sends a SYN packet to the server to request a connection.

### Step 2: SYN-ACK
The server responds with a SYN-ACK packet, acknowledging the client's request.

### Step 3: ACK
The client sends an ACK packet to the server. After this, the TCP connection is established.

### Example

Client → Server: SYN

Server → Client: SYN-ACK

Client → Server: ACK

**Interview Answer:**

The TCP 3-Way Handshake is a connection establishment process involving SYN, SYN-ACK, and ACK packets exchanged between a client and server.

---

## 10. White Box vs. Black Box Testing

White Box and Black Box Testing are different approaches to penetration testing.

| White Box Testing | Black Box Testing |
|---|---|
| The tester has access to internal system information. | The tester initially has no internal system information. |
| Source code, architecture, and credentials may be available. | Testing is performed from an external attacker's perspective. |
| Detailed security testing is possible. | Focuses on the external attack surface. |
| Requires internal knowledge. | Does not require prior internal knowledge. |

### Example

**White Box:** The tester is provided with source code and test credentials.

**Black Box:** The tester is provided only with the target website URL.

**Interview Answer:**

White Box Testing involves testing an application with internal knowledge, while Black Box Testing evaluates the application without prior knowledge of its internal implementation.

---

## 11. Difference Between Risk and Threat

Risk and Threat are important cybersecurity concepts.

### Threat

A threat is a potential danger or event that can cause harm to a system, network, or data.

**Examples:** Hackers, malware, ransomware, and insider threats.

### Risk

Risk refers to the possibility and potential impact of a threat exploiting a vulnerability.

**Example:** If an organization's server has an unpatched vulnerability that an attacker could exploit, the organization faces a security risk.

| Threat | Risk |
|---|---|
| Represents a potential danger. | Represents the possibility of potential loss or impact. |
| Can be an attacker or malicious event. | Is assessed in the context of threats and vulnerabilities. |
| Example: Ransomware. | Example: Risk of business data loss due to ransomware. |

**Remember:**

- Threat = What can cause harm?
- Vulnerability = What weakness can be exploited?
- Risk = What is the likelihood and impact of harm?

---

## 12. What are HIDS and NIDS?

IDS stands for Intrusion Detection System.

An IDS monitors system or network activities and generates alerts when suspicious activity is detected.

### HIDS – Host-Based Intrusion Detection System

HIDS is installed on an individual computer or server and monitors its activities.

**Monitors:**
- System logs
- File integrity
- Running processes
- Configuration changes
- Suspicious host activity

**Examples:** OSSEC, Wazuh Agent.

### NIDS – Network-Based Intrusion Detection System

NIDS monitors network traffic and detects suspicious packets or network activities.

**Monitors:**
- Network packets
- Suspicious connections
- Port scanning
- Network attack patterns
- Unusual traffic

**Examples:** Snort, Suricata, Zeek (network monitoring and analysis platform).

| HIDS | NIDS |
|---|---|
| Monitors individual hosts. | Monitors network traffic. |
| Inspects host logs and file changes. | Inspects network packets and traffic patterns. |
| Provides endpoint visibility. | Provides network-level visibility. |

**Interview Answer:**

HIDS monitors activities on individual hosts, while NIDS monitors network traffic to identify suspicious activities and potential intrusions.

---

## 13. What is an Indicator of Compromise (IOC)?

IOC stands for Indicator of Compromise.

An IOC is a piece of digital evidence or an artifact that indicates a system may have been compromised.

### Common Types of IOCs

1. **File Hash:** MD5 or SHA-256 hash of a malicious file.
2. **IP Address:** A known malicious IP address.
3. **Domain Name:** A suspicious or malicious domain.
4. **File Path:** A suspicious file location.
5. **Registry Key:** An unauthorized registry modification.
6. **Email Indicator:** A malicious sender address or phishing URL.

### Example

If a SOC Analyst discovers a connection to a known malicious IP address in endpoint logs, it may be considered an IOC.

**IOC Investigation Tools:**

- VirusTotal
- AbuseIPDB
- AlienVault OTX
- SIEM Platforms

**Interview Answer:**

An Indicator of Compromise is a piece of digital evidence that suggests a system or network may have been compromised.

---

## 14. What are the OWASP Top 10 Vulnerabilities?

OWASP stands for Open Worldwide Application Security Project.

The OWASP Top 10 is an awareness document highlighting critical risk categories in web application security.

### OWASP Top 10 – 2025

| No. | Category | Description |
|---|---|---|
| A01 | Broken Access Control | Users are not properly restricted from accessing unauthorized resources. |
| A02 | Security Misconfiguration | Incorrect security settings or default configurations make applications vulnerable. |
| A03 | Software Supply Chain Failures | Security failures involving third-party dependencies, build systems, or the software supply chain. |
| A04 | Cryptographic Failures | Sensitive data is not properly encrypted or protected. |
| A05 | Injection | Malicious input is used to manipulate SQL, commands, or interpreters. |
| A06 | Insecure Design | Security controls and threat modeling are missing from application design. |
| A07 | Authentication Failures | Weak authentication mechanisms may allow unauthorized access. |
| A08 | Software or Data Integrity Failures | The integrity of software updates, code, or data is not properly verified. |
| A09 | Security Logging and Alerting Failures | Important security events are not properly logged or alerted on. |
| A10 | Mishandling of Exceptional Conditions | Errors and exceptional situations are handled insecurely. |

**Interview Answer:**

The OWASP Top 10 is a globally recognized awareness document that highlights critical web application security risks and helps developers and security testers improve application security.

**Note:** The OWASP Top 10 is a risk-category awareness list, not a ranking of ten individual vulnerabilities.

---

## 15. What is an SSL/TLS Handshake?

SSL stands for Secure Sockets Layer, and TLS stands for Transport Layer Security.

The SSL/TLS Handshake is a process through which a client and server establish secure communication.

Modern systems use TLS because SSL is deprecated and insecure.

### Basic TLS 1.2 Handshake Flow

1. **Client Hello:** The client sends supported TLS versions, cipher suites, and a random value to the server.
2. **Server Hello:** The server selects supported security parameters and provides its certificate.
3. **Certificate Validation:** The client verifies the server certificate and hostname.
4. **Key Exchange:** The client and server establish shared session keys.
5. **Finished Messages:** Both sides verify that the handshake is complete.
6. **Secure Communication:** Encrypted communication begins.

**Example:** When you open an HTTPS website, the browser and server use TLS to establish a secure connection.

**Interview Answer:**

The TLS Handshake is a process through which a client and server authenticate the server, negotiate security parameters, and establish shared keys for encrypted communication.

---

## 16. What is the Cyber Kill Chain?

The Cyber Kill Chain is a cybersecurity framework that explains the different stages of a cyberattack.

It was developed by Lockheed Martin.

### Seven Stages of the Cyber Kill Chain

| Stage | Name | Description |
|---|---|---|
| 1 | Reconnaissance | The attacker collects information about the target. |
| 2 | Weaponization | An exploit and malicious payload are prepared. |
| 3 | Delivery | The malicious payload is delivered to the target. |
| 4 | Exploitation | A vulnerability is exploited in an attempt to compromise the system. |
| 5 | Installation | Malware or malicious tools are installed on the target system. |
| 6 | Command and Control (C2) | The attacker establishes communication with the compromised system. |
| 7 | Actions on Objectives | The attacker attempts to achieve the final objective, such as data theft or disruption. |

**Example:**

Phishing email → Malicious attachment → System compromise → Malware installation → C2 communication → Data theft.

**Interview Answer:**

The Cyber Kill Chain is a seven-stage framework developed by Lockheed Martin that describes the stages of a cyberattack and helps security teams identify opportunities to detect and stop attacks.

---

## 17. What is Traceroute?

Traceroute is a network diagnostic tool that identifies the network path between a source device and a destination.

It displays the intermediate routers or hops that packets pass through to reach the destination.

### Commands

**Windows:**
```cmd
tracert google.com
```

**Linux:**
```bash
traceroute google.com
```

### How It Works

Traceroute uses the TTL (Time To Live) mechanism.

1. The source device sends probe packets.
2. Each router decrements the TTL value.
3. When the TTL reaches zero, the router generally sends an ICMP Time Exceeded response.
4. This process helps identify intermediate network hops.

### Uses

- Network troubleshooting
- Routing path identification
- Network latency investigation
- Identifying connectivity issues

**Interview Answer:**

Traceroute is a network diagnostic utility used to identify the path and intermediate hops that packets take to reach a destination.

---

## 18. What is Incident Response?

Incident Response is a structured process through which an organization detects, investigates, contains, and recovers from cybersecurity incidents.

### Six Phases of Incident Response

According to the traditional incident response lifecycle in NIST SP 800-61 Rev. 2:

1. **Preparation:** Keeping tools, policies, and response teams ready to handle incidents.
2. **Detection and Analysis:** Identifying and investigating suspicious activities.
3. **Containment:** Preventing the incident from spreading.
4. **Eradication:** Removing malware, attacker access, and the root cause.
5. **Recovery:** Restoring systems to normal and secure operation.
6. **Post-Incident Activity:** Documenting lessons learned and improving security.

### Example

If a SOC Analyst detects ransomware on an endpoint:

- Investigate the alert.
- Isolate the affected endpoint.
- Support the removal of malware and persistence mechanisms.
- Help restore the system.
- Prepare an incident report.

**Interview Answer:**

Incident Response is a structured approach used to detect, analyze, contain, eradicate, and recover from cybersecurity incidents while reducing business impact.

---

## 19. What is PKI?

PKI stands for Public Key Infrastructure.

PKI is a framework that enables secure communication and identity verification through digital certificates, public keys, and private keys.

### Main Components of PKI

1. **Public Key:** Can be shared publicly.
2. **Private Key:** Must remain secret and under the control of its authorized owner.
3. **Digital Certificate:** Binds a public key to an identity.
4. **Certificate Authority (CA):** Issues and signs digital certificates.
5. **Registration Authority (RA):** Helps the CA verify the identity of certificate applicants.
6. **CRL/OCSP:** Mechanisms used to check certificate revocation status.

### Example

When you visit an HTTPS website, your browser verifies the server's digital certificate.

**Interview Answer:**

PKI is a framework that manages digital certificates and public-private key pairs to establish trust, verify identities, and secure digital communication.

---

## 20. What is SQL Injection?

SQL Injection is a web application vulnerability in which an attacker attempts to manipulate database queries by providing malicious SQL input.

### Types of SQL Injection

1. **In-band SQL Injection:** The attacker obtains results through the same communication channel.
2. **Error-Based SQL Injection:** Information is revealed through database error messages.
3. **Union-Based SQL Injection:** The UNION SQL operator is used to retrieve additional query results.
4. **Blind SQL Injection:** Direct database output is not visible, so the attacker infers information from application behavior or response differences.
5. **Time-Based SQL Injection:** Information is inferred from differences in response times.

### Impact

- Unauthorized data access
- Sensitive information exposure
- Authentication bypass
- Database modification
- Data deletion

### Prevention

- Parameterized queries
- Prepared statements
- Input validation
- Least-privilege database accounts
- Secure error handling
- Regular security testing

### Tools

- Burp Suite
- SQLmap
- OWASP ZAP

**Interview Answer:**

SQL Injection is a web application vulnerability that allows attackers to manipulate database queries through malicious input, potentially resulting in unauthorized data access or modification.

---

## 21. What is a Zero-Day Attack?

A Zero-Day Attack occurs when an attacker exploits a previously unknown or unpatched vulnerability before defenders have an effective fix available.

### Important Terms

- **Zero-Day Vulnerability:** A security weakness for which an effective patch is not available.
- **Zero-Day Exploit:** A technique or code used to exploit the vulnerability.
- **Zero-Day Attack:** A real-world attack that exploits a zero-day vulnerability.

### Example

If software contains an unknown security vulnerability and an attacker exploits it before a security patch becomes available, it may be considered a zero-day attack.

### Prevention and Mitigation

- EDR and antivirus monitoring
- Network segmentation
- Application allowlisting
- Security monitoring
- Vendor security updates
- Attack surface reduction

**Interview Answer:**

A Zero-Day Attack exploits a software vulnerability before an effective security patch or fix is available.

---

## 22. What is the Principle of Least Privilege (PoLP)?

The Principle of Least Privilege means that a user, application, or process should receive only the permissions necessary to perform its assigned tasks.

### Example

If an employee only needs to read documents, there is no need to provide administrator access.

### Benefits

- Reduces unauthorized access.
- Reduces the risk of privilege escalation.
- Minimizes the attack surface.
- Reduces the impact of insider threats.

**Interview Answer:**

The Principle of Least Privilege ensures that users and processes receive only the minimum permissions required to perform their tasks.

---

## 23. What is the MITRE ATT&CK Framework?

MITRE ATT&CK stands for Adversarial Tactics, Techniques, and Common Knowledge.

It is a globally recognized knowledge base that documents attacker behaviors observed in real-world cyberattacks.

### Important Concepts

**Tactics:** What is the attacker's objective?

**Techniques:** How does the attacker achieve that objective?

**Sub-Techniques:** More specific behaviors associated with a technique.

**Procedures:** How an attacker has practically used a technique in real-world scenarios.

### Example

| Tactic | Example Technique |
|---|---|
| Initial Access | Phishing |
| Execution | Command and Scripting Interpreter |
| Persistence | Scheduled Task/Job |
| Privilege Escalation | Exploitation for Privilege Escalation |
| Defense Evasion | Obfuscated Files or Information |
| Credential Access | OS Credential Dumping |
| Discovery | System Information Discovery |
| Lateral Movement | Remote Services |
| Command and Control | Application Layer Protocol |
| Exfiltration | Exfiltration Over C2 Channel |
| Impact | Data Encrypted for Impact |

### Uses

- Threat detection
- SOC alert investigation
- Threat hunting
- Red Team exercises
- Blue Team defense
- Security control gap analysis

**Interview Answer:**

MITRE ATT&CK is a knowledge base of real-world adversary tactics and techniques. SOC Analysts use it to understand attacker behavior, investigate alerts, and improve detection capabilities.

---

## 24. What are Common Threat Vectors?

A Threat Vector is a path or method through which an attacker attempts to target or compromise an organization, system, or network.

### Common Threat Vectors

1. **Email:** Phishing emails and malicious attachments.
2. **Web Applications:** SQL Injection, XSS, and authentication vulnerabilities.
3. **Network:** Exposed services, insecure protocols, and vulnerable devices.
4. **Removable Media:** Infected USB drives and external storage devices.
5. **Social Engineering:** Obtaining sensitive information through human manipulation.
6. **Weak Passwords:** Exploitation of weak or reused passwords.
7. **Third-Party Vendors:** Compromised software or vendor access.
8. **Cloud Misconfiguration:** Publicly exposed storage or incorrectly configured cloud resources.
9. **Insider Threats:** Security risks caused by employees or contractors.
10. **Remote Access:** Insecure VPN, RDP, or remote administration services.

**Interview Answer:**

Threat Vectors are the different paths or methods attackers use to gain unauthorized access to systems, networks, or sensitive information.

---

## 25. What is ARP?

ARP stands for Address Resolution Protocol.

ARP is used in local IPv4 networks to map an IP address to its corresponding MAC address.

### How ARP Works

1. A host knows the destination device's IPv4 address.
2. It checks its ARP cache for the corresponding MAC address.
3. If the MAC address is unavailable, it broadcasts an ARP Request.
4. The device with the matching IP address sends an ARP Reply.
5. The sender stores the IP-to-MAC mapping in its ARP cache.

### Example

If Device A needs to send data to `192.168.1.10`, it can discover the MAC address associated with that IP address on the local network.

### Common ARP Attacks

**ARP Spoofing / ARP Poisoning:** An attacker attempts to introduce incorrect IP-to-MAC mappings through fake ARP messages.

**Prevention:**

- Dynamic ARP Inspection (DAI)
- Network segmentation
- Static ARP entries where appropriate
- Network monitoring

**Interview Answer:**

ARP is a protocol used in IPv4 local networks to resolve an IP address into its corresponding MAC address.

---

## 26. What is DLP (Data Loss Prevention)?

DLP stands for Data Loss Prevention.

DLP is a security technology or solution that protects sensitive information against unauthorized access, sharing, transfer, or leakage.

### Types of DLP

1. **Endpoint DLP:** Monitors data movement on laptops and desktops.
2. **Network DLP:** Monitors sensitive data transfers through network traffic.
3. **Cloud DLP:** Protects sensitive information in cloud applications and cloud storage.

### Example

If an employee attempts to copy a confidential company file to an unauthorized USB drive, a DLP policy may block the action or generate an alert.

### Benefits

- Sensitive data protection
- Data leakage prevention
- Compliance support
- Insider threat monitoring
- Unauthorized file transfer control

**Interview Answer:**

DLP is a security solution that identifies, monitors, and protects sensitive data against unauthorized access, sharing, or transfer.

---

## 27. What are HTTP Response Codes?

HTTP Status Codes are returned by a server to indicate the result of an HTTP request sent by a client.

### 1xx – Informational

| Code | Meaning | Description |
|---|---|---|
| 100 | Continue | The server has received the initial request information; the client can continue. |
| 101 | Switching Protocols | The server accepts the requested protocol switch. |

### 2xx – Success

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request was successfully processed. |
| 201 | Created | The request was successfully processed and a new resource was created. |
| 202 | Accepted | The request was accepted, but processing is not complete. |
| 204 | No Content | The request was successful, but there is no response body. |

### 3xx – Redirection

| Code | Meaning | Description |
|---|---|---|
| 301 | Moved Permanently | The resource has permanently moved to a new URL. |
| 302 | Found | The resource is temporarily available at a different URL. |
| 304 | Not Modified | The resource has not changed; a cached version can be used. |

### 4xx – Client Errors

| Code | Meaning | Description |
|---|---|---|
| 400 | Bad Request | The client's request is invalid or malformed. |
| 401 | Unauthorized | Valid authentication credentials are required. |
| 403 | Forbidden | The server understands the request but denies access. |
| 404 | Not Found | The requested resource was not found on the server. |
| 405 | Method Not Allowed | The requested HTTP method is not allowed for the resource. |
| 408 | Request Timeout | The server timed out while waiting for the request. |
| 429 | Too Many Requests | The client exceeded the defined rate limit. |

### 5xx – Server Errors

| Code | Meaning | Description |
|---|---|---|
| 500 | Internal Server Error | An unexpected error occurred inside the server. |
| 501 | Not Implemented | The server does not support the requested functionality. |
| 502 | Bad Gateway | A gateway or proxy received an invalid response from an upstream server. |
| 503 | Service Unavailable | The server is temporarily unable to handle requests. |
| 504 | Gateway Timeout | A gateway did not receive a timely response from an upstream server. |

**Interview Answer:**

HTTP Status Codes are three-digit numbers returned by a server to indicate the result of an HTTP request. They are divided into five categories: 1xx, 2xx, 3xx, 4xx, and 5xx.

---

## 28. What is a Web Application Firewall (WAF)?

WAF stands for Web Application Firewall.

A WAF is a security solution that inspects HTTP and HTTPS traffic to protect web applications against application-layer attacks.

### Common Attacks a WAF Can Help Detect or Block

- SQL Injection
- Cross-Site Scripting (XSS)
- Malicious HTTP requests
- Common application-layer attack patterns
- Some forms of malicious bots

### How a WAF Works

1. A user sends an HTTP/HTTPS request to a web application.
2. The request passes through the WAF.
3. The WAF inspects the request according to configured rules and policies.
4. A legitimate request is forwarded to the application.
5. A suspicious request may be blocked or logged.

### Types of WAF

1. **Network-Based WAF:** Deployed within network infrastructure.
2. **Host-Based WAF:** Integrated with the application server.
3. **Cloud-Based WAF:** Protects web applications through a cloud service.

### Examples

- Cloudflare WAF
- AWS WAF
- Azure Web Application Firewall
- F5 Advanced WAF
- ModSecurity

**Interview Answer:**

A Web Application Firewall is a security solution that monitors and filters HTTP/HTTPS traffic to protect web applications against common application-layer attacks such as SQL Injection and Cross-Site Scripting.

---

# Quick Interview Revision – Important Full Forms

| Term | Full Form |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| AAA | Authentication, Authorization, Accounting |
| DDoS | Distributed Denial of Service |
| VAPT | Vulnerability Assessment and Penetration Testing |
| OSI | Open Systems Interconnection |
| TCP | Transmission Control Protocol |
| IDS | Intrusion Detection System |
| HIDS | Host-Based Intrusion Detection System |
| NIDS | Network-Based Intrusion Detection System |
| IOC | Indicator of Compromise |
| OWASP | Open Worldwide Application Security Project |
| SSL | Secure Sockets Layer |
| TLS | Transport Layer Security |
| MITRE ATT&CK | Adversarial Tactics, Techniques, and Common Knowledge |
| PKI | Public Key Infrastructure |
| SQL | Structured Query Language |
| ARP | Address Resolution Protocol |
| DLP | Data Loss Prevention |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| WAF | Web Application Firewall |
| DNS | Domain Name System |
| SIEM | Security Information and Event Management |
| EDR | Endpoint Detection and Response |
| XSS | Cross-Site Scripting |
| MITM | Man-in-the-Middle |
| MFA | Multi-Factor Authentication |
| VPN | Virtual Private Network |
| C2 | Command and Control |

---

# Final Interview Preparation Tips

1. Learn to explain every concept clearly and confidently.
2. Prepare at least one practical example for every topic.
3. Revise networking fundamentals such as TCP/IP, DNS, HTTP, the OSI Model, and common ports.
4. Understand Windows Event IDs and Linux logs through practical exercises.
5. Learn the basic workflows of Burp Suite, Nmap, Wireshark, and SIEM tools.
6. Understand the differences between Vulnerability, Threat, Risk, and Exploit.
7. Practice answering technical questions with a definition followed by a real-world example.

**Remember:**

Understanding concepts is more important than memorizing definitions.

**Keep Learning, Keep Practicing, and Stay Ethical!**

— VikramXploit
