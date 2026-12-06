# Week 2 Assignment

### Question 1
What type of cybersecurity threat is perhaps most uniquely, given the nature of it, a risk in a research project like SETI@Home, and how might that threat materialize?

**Answer:**  
Distributed untrusted execution and data poisoning are particular risks. Because SETI@Home relies on volunteers’ computers to process research data, a malicious participant could modify the software or submit fabricated results, potentially corrupting the research findings.

---

### Question 2
What are zero-day attacks and why are they a threat?

**Answer:**  
Zero-day attacks exploit vulnerabilities in software, hardware, or firmware before a fix is available, often before the vendor knows about them. They are dangerous because attackers can exploit systems before users can apply a protective patch.

---

### Question 3
What is port scanning and how is it a threat?

**Answer:**  
Port scanning probes a computer or server to identify open ports and available network services. Although it is a legitimate security testing technique, attackers can use it to discover exposed services and identify potential entry points.

---

### Question 4
What are supercookies? Via what means do we most commonly obtain/receive them, and how do they create threats to our systems?

**Answer:**  
Supercookies are persistent tracking mechanisms that identify users through methods beyond ordinary browser cookies. Users commonly encounter them while browsing websites containing advertising or tracking technologies; some forms can also involve network providers. They can be difficult to remove and may allow tracking to continue after ordinary cookies are deleted, threatening users’ privacy.

---

### Question 5
What makes a worm distinct from a virus?

**Answer:**  
A virus attaches itself to a host file or program and spreads when that infected code is executed, often through user action. A worm is a standalone program that can replicate and spread automatically across networks without requiring a host file.

---

### Question 6
Provide a technological example of "security through obscurity".

**Answer:**  
Moving a server’s SSH service from its default port, 22, to an unusual port, such as 49152, and relying on that hidden location for protection is an example of security through obscurity. An attacker can still discover the service through port scanning.

---

### Question 7
Distinguish the concepts of SSH and VPN.

**Answer:**  
SSH (Secure Shell) provides an encrypted connection to a particular machine, commonly for remote command execution, administration, and file transfers. A VPN (Virtual Private Network) creates an encrypted tunnel that routes selected traffic or all device traffic through another network, depending on its configuration.

---

### Question 8
What purpose does the X.509 standard serve?

**Answer:**  
The X.509 standard defines the format of public key certificates, which associate an identity with a public key through a digital signature. These certificates support authentication and secure communications, including HTTPS.

---

### Question 9
Why might a company want to perform pen testing?

**Answer:**  
A company performs penetration testing to identify and assess security weaknesses through authorized, simulated cyberattacks. The findings help the company fix vulnerabilities before attackers exploit them and evaluate how effectively its security controls work.

---

### Question 10
Of the following HTTP status codes, which most likely suggests that a distributed denial-of-service (DDoS) attack may be occurring?

**Answer:**  
503 Service Unavailable.
