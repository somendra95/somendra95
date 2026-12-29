# Somendra

**Cybersecurity student · Greater Noida, India**  
Open to entry-level security operations (SOC L1) roles and VAPT internships worldwide. Available immediately for full-time work, including rotating night shifts.

[LinkedIn](https://www.linkedin.com/in/somendra-58ba90412/) · [TryHackMe](https://tryhackme.com/p/somendra95) · [Root Me lab](https://www.linkedin.com/feed/update/urn:li:activity:7498061111460593664/) · [OhSINT badge](https://www.linkedin.com/feed/update/urn:li:activity:7498257496814350338/)

## Defensive security practice

**[Try the interactive cases](https://somendra95.github.io/defensive-security-practice/)** · [Read the worked examples](https://github.com/somendra95/defensive-security-practice/blob/main/CASEBOOK.md) · [View the project](https://github.com/somendra95/defensive-security-practice)

A workstation stops sending logs. Is it idle, or has monitoring failed? Compare the records, choose a response and write a short handover. The casebook covers five SOC investigations and ten application security reviews aligned with the OWASP Top 10 (2025).

*Independent, AI-assisted practice with fictional data. No platform credit or certification.*

## Security lab portfolio

| Focus | What I practised in coursework and labs |
| --- | --- |
| **Network traffic analysis** | Reviewed packet captures in Wireshark during simulated incidents to identify which systems communicated and which protocols they used. |
| **Linux hardening** | Configured Linux virtual machines and tested their security settings. |
| **Web and network security** | Assessed lab applications and systems with Burp Suite and Nmap, then documented each finding and its supporting evidence. |
| **Python** | Parsed lab data and automated routine tasks. |

## How I read a packet capture

*Illustrative example with synthetic data*

A workstation looks up `updates.example` and receives `192.0.2.24` in response. Two seconds later, it opens a TLS connection to that address. Was this a routine software update?

**What the capture shows**  
The destination and timing are consistent with an update. The packets alone don’t identify the application that made the connection or confirm an update took place.

**What I’d check next**  
I’d match the connection time to the workstation’s process logs and check whether the approved updater ran at that time.

## Education

- Bachelor of Computer Applications, Manipal University Jaipur · Expected 2028
- Diploma in Cyber Security and Ethical Hacking, WebAsha Technologies · In progress
- Certified Ethical Hacker (CEH) exam preparation · In progress
