# Cybersecurity Roadmap: Beginner to Advanced
## A practical learning and certification plan for a 3rd-year B.Tech CSE student

**Version:** December 2026  
**Suggested duration:** 9–12 months  
**Suggested commitment:** 8–12 focused hours per week  
**Outcome:** Strong foundations, hands-on lab experience, a focused specialization, a public portfolio, and a sensible certification plan.

---

## 1. How to use this roadmap

Cybersecurity is not one job. It includes penetration testing, security operations (SOC), cloud security, application security, digital forensics, incident response, governance, and security engineering.

Do not try to master every branch at once. Build common foundations first, then choose **one primary track** and one secondary area.

### Recommended sequence

1. Learn how computers, operating systems, networks, and web applications work.
2. Learn core security principles and common attack/defence patterns.
3. Practise in legal, intentionally vulnerable labs.
4. Build projects that demonstrate investigation and engineering skills.
5. Choose a specialization and pursue a relevant certification only when ready.
6. Publish clear reports, code, and write-ups that prove what you can do.

### Weekly study rhythm (8–12 hours)

| Activity | Hours/week |
|---|---:|
| Concepts and structured course | 3 |
| Guided labs and practical exercises | 3–4 |
| Project / scripting / investigation | 1–2 |
| Notes, revision, and write-ups | 1 |
| Career preparation / CTF | 0–1 |

**Rule:** Every topic should produce something observable: a lab completed, a packet analysed, a script written, a detection rule tested, or a report documented.

---

## 2. Phase 0 — Set up a safe learning lab (Week 1)

### Hardware and software

- A laptop with 8 GB RAM minimum; 16 GB is more comfortable for virtual machines.
- VirtualBox or VMware Workstation (check current licensing for your use).
- Ubuntu Linux VM.
- Kali Linux VM only when a lab specifically needs its tools.
- Windows evaluation VM for Windows and Active Directory practice, following Microsoft's licensing terms.
- Git and GitHub for version control and portfolio work.
- A password manager and multi-factor authentication for your own accounts.

### Lab safety

- Use host-only or isolated virtual networks for vulnerable machines.
- Take VM snapshots before experiments.
- Never scan, exploit, brute-force, or test systems without explicit written authorization.
- Use CTF platforms, your own lab, or a clearly scoped bug-bounty program.
- Do not upload real credentials, personal data, company logs, or malware samples to public repositories.
- Keep a lab journal: date, objective, scope, commands/tools, evidence, result, and lessons.

### Deliverable

Create a GitHub repository named `cybersecurity-learning-journal` with:
- `README.md`
- `weekly-notes/`
- `networking-labs/`
- `linux-windows/`
- `web-security/`
- `blue-team/`
- `projects/`
- `certifications/`

Never publish flags, walkthrough answers, or platform-prohibited content if the platform rules disallow it. Write original explanations.

---

## 3. Phase 1 — Computer, networking, and operating-system foundations (Weeks 2–7)

This phase is non-negotiable. Security tools are not a substitute for understanding the systems they inspect.

### A. Computer and operating-system fundamentals

Learn:
- CPU, memory, storage, processes, threads, system calls.
- User mode vs kernel mode.
- Filesystems, permissions, users, groups, services, logs.
- Virtualization, containers, and basic cloud concepts.
- Windows architecture, Registry, Event Viewer, PowerShell.
- Linux filesystem hierarchy, permissions, processes, services, systemd, SSH, shell scripting.

Practise:
- Create users and groups in Linux.
- Set file permissions and explain `rwx`.
- Inspect processes, open ports, and services.
- Read authentication and system logs.
- Use PowerShell to inspect Windows processes and event logs.

Resources:
- [Linux Journey](https://linuxjourney.com/)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [Microsoft Learn](https://learn.microsoft.com/)
- [TryHackMe Pre Security](https://tryhackme.com/path/outline/presecurity)

### B. Networking

Learn:
- OSI and TCP/IP models.
- IPv4, IPv6 basics, subnetting, CIDR.
- MAC addresses, ARP, switching, routing.
- TCP vs UDP, ports, sockets, three-way handshake.
- DNS, DHCP, HTTP/HTTPS, TLS, SSH, SMTP.
- NAT, VPNs, proxies, firewalls.
- Common ports and what services use them.
- Packet capture and traffic analysis.

Tools:
- Wireshark
- `ping`, `traceroute` / `tracert`
- `ip` / `ipconfig`
- `ss` / `netstat`
- `dig` / `nslookup`
- `tcpdump`
- Nmap, used only against authorized targets

Resources:
- [Cisco Networking Academy](https://www.netacad.com/)
- [Wireshark User Guide](https://www.wireshark.org/docs/)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [Practical Networking](https://www.practicalnetworking.net/)
- [TryHackMe Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)

**Checkpoint:** Explain what happens from entering a URL in a browser to receiving a web page. Capture a DNS lookup and a TCP/TLS connection in Wireshark and annotate the packets.

### C. Programming and scripting

Prioritize:
- Python: data types, functions, files, exceptions, modules, virtual environments, HTTP requests, JSON, regular expressions.
- Bash: pipes, redirection, grep, awk, sed, shell scripts.
- PowerShell: cmdlets, pipelines, objects, basic automation.
- JavaScript and SQL fundamentals for application security.
- Git, GitHub, command-line debugging.

Resources:
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/)
- [Bash Guide](https://mywiki.wooledge.org/BashGuide)
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)

**Mini-project:** Write a Python log parser that reads a sample authentication log, counts failed logins by source IP, and exports a CSV report. Use synthetic or public training data.

---

## 4. Phase 2 — Core cybersecurity concepts (Weeks 8–11)

### Topics to master

- CIA triad: confidentiality, integrity, availability.
- Authentication, authorization, accounting (AAA).
- Least privilege, defence in depth, zero trust.
- Risk, threat, vulnerability, exploit, impact, likelihood.
- Security policies, controls, and security baselines.
- Encryption vs hashing vs encoding.
- Symmetric and asymmetric cryptography.
- Public/private keys, certificates, PKI, TLS.
- Password storage, salts, password managers, MFA.
- Common malware categories and social engineering.
- Vulnerability management and patching.
- Backups, business continuity, disaster recovery.
- Security awareness and responsible disclosure.

### Frameworks and references

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/)
- [OWASP](https://owasp.org/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CISA Cybersecurity Resources](https://www.cisa.gov/)

### Practical exercises

1. Create a simple risk register for a fictional student-management application.
2. Draw an authentication flow and identify trust boundaries.
3. Compare password hashing with encryption using a safe toy example.
4. Map a sample phishing scenario to relevant MITRE ATT&CK techniques.
5. Write a one-page incident-response checklist for a compromised student account.

**Checkpoint:** You should be able to explain a security incident in terms of asset, threat, vulnerability, control, impact, and response.

---

## 5. Phase 3 — Hands-on security foundations (Weeks 12–17)

### A. Reconnaissance and asset discovery

Learn the difference between passive and active reconnaissance, scope definition, asset inventory, DNS records, service identification, and attack-surface management.

Tools to understand in controlled labs:
- Nmap
- `whois` and DNS utilities
- Wireshark
- `curl`
- Browser developer tools

### B. Vulnerability assessment

Learn:
- Vulnerability vs risk.
- CVE, CVSS, CWE, and security advisories.
- Authenticated vs unauthenticated scans.
- False positives and validation.
- Remediation prioritization and retesting.

Tools:
- Greenbone/OpenVAS Community Edition (where available)
- OWASP ZAP
- Dependency and container scanners such as Trivy

### C. Web and API security

Learn:
- HTTP methods, headers, cookies, sessions.
- Authentication and session management.
- Access control and authorization.
- Input validation and output encoding.
- SQL injection and parameterized queries.
- Cross-site scripting (XSS).
- Cross-site request forgery (CSRF).
- Server-side request forgery (SSRF).
- Path traversal and file upload risks.
- CORS, security headers, rate limiting.
- REST APIs, JWT risks, API authorization.
- Secure password reset and account recovery.

Primary resource:
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free interactive web-security labs.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP crAPI](https://github.com/OWASP/crAPI)

Tools:
- Burp Suite Community Edition
- OWASP ZAP
- Postman or `curl`
- Browser developer tools

**Project 1 — Web application security assessment**

Deploy OWASP Juice Shop or another intentionally vulnerable application locally. Test only the local lab. Produce:
- Scope and environment.
- Threat model.
- Findings with severity and evidence.
- Reproduction steps that stay within the lab.
- Business impact.
- Remediation guidance.
- Retest results.

Do not test public websites just because a weakness appears likely.

---

## 6. Phase 4 — Choose your primary specialization (Weeks 18–30)

Pick **one** track as your primary focus. Study the other tracks at awareness level.

### Track A — Ethical hacking / penetration testing (Red Team)

Best if you enjoy understanding how systems fail and validating security weaknesses.

Learn:
- Methodology, scope, rules of engagement, evidence handling.
- Linux and Windows privilege concepts.
- Network and service enumeration in labs.
- Web application testing.
- Active Directory fundamentals and common misconfigurations.
- Exploit validation and safe proof-of-concept work.
- Privilege escalation concepts.
- Reporting, remediation, and retesting.
- Basic scripting to automate repetitive checks.

Practice:
- [TryHackMe Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [Hack The Box Academy](https://academy.hackthebox.com/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OverTheWire](https://overthewire.org/wargames/)

Portfolio projects:
1. A lab-only penetration-testing report with clear scope and remediation.
2. A Python tool that checks security headers on a local test application.
3. A documented Active Directory lab and defensive lessons learned.

### Track B — SOC analyst / Blue Team / Incident Response

Best if you enjoy logs, investigations, detection, threat hunting, and responding to incidents.

Learn:
- Windows Event Logs and Linux logs.
- SIEM concepts: ingestion, parsing, correlation, alerting, dashboards.
- Network traffic analysis.
- Endpoint detection and response concepts.
- Indicators of compromise (IOCs) and threat intelligence.
- Incident triage, containment, eradication, recovery.
- MITRE ATT&CK mapping.
- Detection engineering and false-positive reduction.
- Digital forensics fundamentals and chain of custody.

Tools:
- Splunk (free learning resources and available free lab options)
- Elastic Security
- Wazuh
- Sysmon
- Wireshark
- Sigma rules

Resources:
- [TryHackMe](https://tryhackme.com/)
- [Splunk Education](https://www.splunk.com/en_us/training.html)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CyberDefenders](https://cyberdefenders.org/)

Portfolio projects:
1. Build a small Wazuh home lab and onboard a test endpoint.
2. Create a detection for repeated failed logins; test it with synthetic events.
3. Investigate a public training PCAP and write an incident report.
4. Map detections to MITRE ATT&CK and document limitations.

### Track C — Cloud security

Best if you enjoy infrastructure, IAM, networks, cloud architecture, and automation.

Learn:
- Shared responsibility model.
- IAM users, roles, policies, federation, MFA.
- Cloud network segmentation and security groups.
- Object storage permissions and encryption.
- Key management and secrets.
- Logging, monitoring, audit trails.
- Container and Kubernetes security basics.
- Infrastructure as Code security.
- Cloud incident response and posture management.

Choose one cloud first:
- AWS: [AWS Skill Builder](https://skillbuilder.aws/)
- Azure: [Microsoft Learn](https://learn.microsoft.com/training/)
- Google Cloud: [Google Cloud Skills Boost](https://www.cloudskillsboost.google/)

Portfolio projects:
1. Deploy a small cloud environment with least-privilege IAM.
2. Configure audit logging and alert on a suspicious test event.
3. Scan a sample container image with Trivy and document remediation.
4. Create a secure architecture diagram and threat model.

### Track D — Application security / DevSecOps

Best if you like software engineering and want to make software secure throughout development.

Learn:
- Secure SDLC and threat modelling.
- OWASP Top 10 and API Security Top 10.
- Secure coding in Python, JavaScript/TypeScript, Java, or your strongest language.
- SAST, DAST, SCA, secret scanning.
- CI/CD security and pipeline permissions.
- Dependency pinning and software supply-chain risks.
- Docker and Kubernetes security.
- SBOM, signing, provenance, and vulnerability remediation.
- Security testing in pull requests.

Tools:
- Semgrep
- CodeQL
- GitHub secret scanning (availability depends on plan/repository settings)
- Trivy
- OWASP ZAP
- Gitleaks
- Dependency review tools

Portfolio projects:
1. Add SAST, dependency scanning, and secret scanning to a demo CI pipeline.
2. Threat-model a REST API and fix authorization flaws.
3. Create a secure Docker image and document hardening choices.
4. Build a security gate that fails a test pipeline when a defined high-risk issue is introduced.

### Track E — Digital forensics and malware analysis (advanced)

Learn only after OS, networking, and scripting foundations:
- Evidence preservation and chain of custody.
- Disk and memory forensics concepts.
- Filesystem artefacts and event timelines.
- Static vs dynamic malware analysis.
- YARA rules and safe sample handling.
- Memory analysis with Volatility.
- Forensic reporting.

Resources:
- [CyberDefenders](https://cyberdefenders.org/)
- [REMnux](https://remnux.org/)
- [Volatility](https://volatilityfoundation.org/)
- [YARA Documentation](https://yara.readthedocs.io/)

Use isolated analysis environments. Never execute unknown samples on your everyday machine.

---

## 7. Phase 5 — Advanced skills (Weeks 31–38 and ongoing)

These topics are not a checklist to rush through. Select the ones that fit your specialization.

- Active Directory security and enterprise identity.
- Advanced web/API authorization testing.
- Cloud threat detection and identity attack paths.
- Container and Kubernetes threat modelling.
- Secure architecture and attack-surface reduction.
- Threat intelligence and ATT&CK-based threat hunting.
- Detection engineering and adversary emulation in a lab.
- Memory forensics and malware behaviour analysis.
- Cryptographic protocol and implementation pitfalls.
- Security automation with Python and APIs.
- Risk assessment, governance, audit, and compliance.
- Security design reviews and incident command.

Advanced references:
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST publications](https://csrc.nist.gov/publications)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [Google Security Blog](https://security.googleblog.com/)
- [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/)

---

## 8. Certification roadmap

Certifications can help structure learning and pass resume filters, but they do not replace practical ability. Verify current exam versions, eligibility, regional pricing, retake terms, and renewal rules on the official provider website before paying.

### Beginner / foundational

| Certification or course | What it demonstrates | When to consider it |
|---|---|---|
| Cisco Networking Academy: Introduction to Cybersecurity | Introductory security awareness; course completion recognition/badge | Early foundation |
| ISC2 Certified in Cybersecurity (CC) | Entry-level security knowledge | After core concepts; check current exam and training availability |
| Google Cybersecurity Professional Certificate | Structured entry-level analyst learning and practical exercises | If you want a guided beginner curriculum |
| TryHackMe path certificates / badges | Completion of guided hands-on training paths | Alongside labs; not equivalent to an independently proctored industry certification |

Official pages:
- [Cisco Networking Academy](https://www.netacad.com/)
- [ISC2 Certifications](https://www.isc2.org/certifications)
- [Google Cybersecurity Certificate](https://grow.google/certificates/cybersecurity/)
- [TryHackMe Learning Paths](https://tryhackme.com/)

### Intermediate / specialization

| Certification | Track | Notes |
|---|---|---|
| CompTIA Security+ | General security | Broad baseline; study the current exam objectives |
| CompTIA CySA+ | Blue Team / SOC | More suitable after hands-on security and analysis experience |
| eJPT | Entry penetration testing | Practical junior pentesting-oriented option |
| PNPT | Penetration testing | Practical assessment and reporting emphasis |
| AWS Certified Security – Specialty | AWS cloud security | Better after meaningful AWS experience |
| Microsoft security role-based certifications | Microsoft security | Select based on the current role-based certification catalogue |
| GIAC certifications | Specialist / enterprise security | Often expensive; employer sponsorship can make them more practical |

Official pages:
- [CompTIA Certifications](https://www.comptia.org/certifications)
- [INE Certifications](https://ine.com/)
- [TCM Security Certifications](https://certifications.tcm-sec.com/)
- [AWS Certification](https://aws.amazon.com/certification/)
- [Microsoft Credentials](https://learn.microsoft.com/credentials/)
- [GIAC Certifications](https://www.giac.org/certifications/)

### Advanced / experienced practitioners

| Certification | Focus | Reality check |
|---|---|---|
| OSCP (OffSec) | Hands-on penetration testing | Significant preparation; not a beginner starting point |
| CISSP (ISC2) | Broad security leadership and architecture | Requires qualifying professional experience for full certification; associate route may apply if exam passed without experience |
| CISM (ISACA) | Security management | Experience requirements apply |
| CCSP (ISC2) | Cloud security | Experience requirements apply |
| GIAC specialist credentials | Deep technical specializations | High cost; choose only when aligned with a role |

Official pages:
- [OffSec Certifications](https://www.offsec.com/courses/)
- [ISC2 Certifications](https://www.isc2.org/certifications)
- [ISACA Certifications](https://www.isaca.org/credentialing)

### A sensible student certification order

A practical sequence could be:

1. Complete Cisco's free introductory course.
2. Complete TryHackMe Pre Security and Cyber Security 101 (or equivalent structured labs).
3. Choose a track.
4. Prepare for **one** relevant certification: Security+ or ISC2 CC for broad foundations; eJPT for entry pentesting; or a SOC-focused path and certification for blue-team roles.
5. Build two substantial projects before spending on an advanced certification.

Do not buy multiple certificates just to decorate a resume. Check whether the jobs you want actually ask for them.

---

## 9. Projects that make a student portfolio credible

Aim for **3–5 well-documented projects**, not 20 copied scripts.

| Project | Skills demonstrated | Evidence to publish |
|---|---|---|
| Network traffic investigation | TCP/IP, Wireshark, analysis | Annotated PCAP notes and incident summary |
| Linux log analyser | Python, parsing, detection | Source code, tests, sample output |
| Web application security assessment | OWASP, Burp/ZAP, reporting | Lab-only findings and remediation report |
| Home SOC lab | SIEM, logs, alert triage | Architecture, detection rules, screenshots with secrets removed |
| Secure CI/CD pipeline | AppSec, DevSecOps | Workflow file, scan results, remediation notes |
| Cloud security baseline | IAM, logging, encryption | Architecture diagram and configuration evidence |

### Standard project README template

For every project, document:
1. Problem statement.
2. Learning objectives.
3. Lab architecture and scope.
4. Technologies used.
5. Setup instructions.
6. Methodology.
7. Evidence and results.
8. Limitations and false positives.
9. Remediation or defensive recommendations.
10. What you would improve next.

A good security report is clear, reproducible, ethical, and honest about limitations.

---

## 10. A 12-month milestone plan

| Month | Focus | Expected outcome |
|---|---|---|
| 1 | Computer, Linux, Windows basics | Comfortable with terminal, processes, files, logs |
| 2 | Networking and packet analysis | Explain DNS, TCP, HTTP, TLS; analyse a PCAP |
| 3 | Python, Bash, PowerShell, Git | Complete a log parser and publish notes |
| 4 | Security principles, crypto, risk | Threat model and risk register |
| 5 | Vulnerability management and web security | Complete legal web labs and first report |
| 6 | Explore red team and blue team | Choose primary specialization |
| 7 | Specialization foundations | Complete structured learning path |
| 8 | Specialization labs | Build first track-specific project |
| 9 | Advanced track topics | Build second project and improve documentation |
| 10 | Certification preparation | Practice exams and objective review |
| 11 | Capstone project | End-to-end portfolio-quality project |
| 12 | Interview and job preparation | Resume, GitHub portfolio, mock interviews, applications |

Adjust this timeline to your semester, exams, internship, and placement schedule. Consistency matters more than finishing early.

---

## 11. Interview preparation

Prepare to explain concepts, not just name tools.

### Foundation questions
- Explain the OSI model and TCP/IP model.
- What happens when you open a website?
- TCP vs UDP?
- What is DNS spoofing at a conceptual level?
- What is the difference between encryption and hashing?
- What are authentication and authorization?
- What is least privilege?
- What is a firewall, IDS, and IPS?
- What are CVE, CVSS, and CWE?
- What is the CIA triad?

### Web and application security
- Explain SQL injection and how parameterized queries prevent it.
- What is XSS? How do output encoding and Content Security Policy help?
- Explain CSRF and the role of anti-CSRF protections.
- What is broken access control?
- Why is server-side authorization required even if the frontend hides a button?
- What are secure cookie attributes?
- What risks can arise from misconfigured CORS?
- How would you secure an API?

### Blue-team questions
- How would you triage a suspicious login alert?
- Which Windows logs could help investigate authentication activity?
- What is an IOC?
- How do you reduce false positives?
- Explain incident response stages.
- How would you investigate a suspicious process?

### Red-team questions
- How do you define scope and rules of engagement?
- What is the difference between a vulnerability scan and a penetration test?
- How do you validate a finding safely?
- What should a professional penetration-testing report contain?
- How do you prioritize findings?

### Behavioural questions
Use the STAR format: Situation, Task, Action, Result. Be ready to discuss a project failure, a false positive, a difficult debugging session, ethical judgement, and how you communicated risk to a non-technical person.

---

## 12. Finding internships and building credibility

- Search for roles such as Security Intern, SOC Analyst Intern, Application Security Intern, Product Security Intern, Cloud Security Intern, Vulnerability Management Intern, and Security Engineering Intern.
- Read job descriptions and map their required skills to your projects.
- Contribute documentation, tests, detection rules, secure examples, or fixes to legitimate open-source security projects.
- Join CTFs and university security communities.
- Write concise technical posts explaining what you learned, what evidence you observed, and how to fix the issue.
- Keep a one-page resume focused on outcomes and evidence.
- Never claim a lab finding as a real-world penetration test.

Useful communities and practice:
- [OWASP Local Chapters](https://owasp.org/chapters/)
- [CTFtime](https://ctftime.org/)
- [Hack The Box](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)
- [CyberDefenders](https://cyberdefenders.org/)
- [GitHub Security Lab](https://securitylab.github.com/)

---

## 13. Free and high-value resource directory

### Structured learning
- [TryHackMe Pre Security](https://tryhackme.com/path/outline/presecurity)
- [TryHackMe Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [Cisco Networking Academy](https://www.netacad.com/)
- [Google Cybersecurity Certificate](https://grow.google/certificates/cybersecurity/)

### Practical labs
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OverTheWire](https://overthewire.org/wargames/)
- [Hack The Box Academy](https://academy.hackthebox.com/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [CyberDefenders](https://cyberdefenders.org/)

### Documentation and standards
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [NIST CSRC](https://csrc.nist.gov/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CISA](https://www.cisa.gov/)
- [CIS Controls](https://www.cisecurity.org/controls)

### Tools and documentation
- [Wireshark](https://www.wireshark.org/docs/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Splunk Education](https://www.splunk.com/en_us/training.html)
- [Trivy](https://trivy.dev/)
- [Semgrep](https://semgrep.dev/)

---

## 14. Progress tracker

Use this checklist as you work through the roadmap.

### Foundations
- [ ] I can use Linux terminal confidently.
- [ ] I can explain users, permissions, processes, services, and logs.
- [ ] I understand Windows basics and Event Viewer.
- [ ] I can explain IP addressing, subnetting, DNS, TCP, UDP, HTTP, and TLS.
- [ ] I can inspect traffic with Wireshark.
- [ ] I can write basic Python scripts and use Git.

### Security fundamentals
- [ ] I can explain CIA, AAA, least privilege, and defence in depth.
- [ ] I understand hashing, encryption, certificates, and MFA.
- [ ] I can explain CVE, CVSS, CWE, and vulnerability management.
- [ ] I can create a basic threat model and risk register.

### Practical skills
- [ ] I have completed beginner security labs.
- [ ] I have completed legal web-security labs.
- [ ] I have written at least one structured security report.
- [ ] I have built a project relevant to my chosen track.
- [ ] I can explain my findings and remediation without relying on a walkthrough.

### Career readiness
- [ ] I have selected a primary specialization.
- [ ] I have 3–5 documented portfolio projects.
- [ ] I have a focused resume and GitHub profile.
- [ ] I have reviewed the current objectives for my chosen certification.
- [ ] I can answer foundation and track-specific interview questions.
- [ ] I can clearly explain ethical boundaries and authorization.

---

## 15. Important professional and legal boundary

Only test systems you own or have explicit permission to assess. Follow the written scope, rules of engagement, platform terms, and applicable laws. In India, understand the Information Technology Act and applicable rules; for real engagements, obtain authorization and appropriate legal guidance. A bug-bounty policy is permission only within its stated scope and conditions.

Never use these skills to access accounts, intercept communications, disrupt services, steal data, deploy malware, or evade detection on systems without authorization. The professional standard is not merely being able to find a weakness; it is knowing how to handle it responsibly.

---

## 16. Your first 7 days

| Day | Task | Output |
|---|---|---|
| 1 | Set up GitHub journal and Linux environment | Working lab and repository |
| 2 | Linux files, permissions, users, processes | Notes plus command practice |
| 3 | Networking: IP, DNS, TCP, UDP | Network diagram |
| 4 | HTTP, HTTPS, TLS, browser developer tools | Annotated request/response |
| 5 | Wireshark packet capture | Short PCAP analysis |
| 6 | Python log parser | Working script and sample CSV |
| 7 | Review and explain what you learned | One-page weekly report |

### Start here

1. Open [TryHackMe Pre Security](https://tryhackme.com/path/outline/presecurity).
2. Enrol in [Cisco Networking Academy](https://www.netacad.com/) and complete Introduction to Cybersecurity.
3. Start [OverTheWire Bandit](https://overthewire.org/wargames/bandit/).
4. Create your learning journal on GitHub.
5. Do not rush into Kali Linux or advanced exploit tools before you understand networking and Linux.

**Final advice:** Build foundations, practise consistently, specialize deliberately, and document your work. In cybersecurity, proof of skill beats a long list of course-completion badges.
