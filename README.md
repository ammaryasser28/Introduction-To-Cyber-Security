# Introduction to Cybersecurity — Study Notes

[![Read online](https://img.shields.io/badge/Read%20online-Blue%20Team%20Notes-2747c9?logo=bookstack&logoColor=white)](https://ammaryasser28.github.io/?t=intro) ![Fundamentals](https://img.shields.io/badge/Fundamentals-informational) ![Network Security](https://img.shields.io/badge/Network%20Security-informational)

Study notes and practical exercises from the **Introduction to Cybersecurity** course, building the foundation every security analyst needs: how networks and the web work, how common attacks exploit them, and which security controls stop them.

📖 **Read it online:** every note in this repo is on [Blue Team Notes](https://ammaryasser28.github.io/?t=intro), with interactive diagrams, search across all four courses, and progress tracking.

> 🌐 **Language:** the notes are written in Arabic (Egyptian dialect), with every technical term and command kept in English. Each note also has a full English version: switch to **EN** at the top of [the site](https://ammaryasser28.github.io/?t=intro&lang=en).

## Learning Path

The notes are organized like a learning path: each **module** is a folder, and its **rooms** (notes) are numbered in the order to study them, from the easiest to the hardest. Every module builds on the ones before it.

> **Before this course:** [Pre-Security](https://github.com/ammaryasser28/Pre-Security)  
> **After this course:** [Cybersecurity Essentials](https://github.com/ammaryasser28/Cyber-Security-Essentials)

| # | Module | What you learn | Rooms |
|---|---|---|---|
| 01 | Security Foundations | The vocabulary everything builds on: assets, threats, vulnerabilities and risk, CIA and AAA, social engineering and malware | 4 |
| 02 | Operating Systems & Platforms | Operating systems and hardening, then virtualization and the cloud | 4 |
| 03 | Cryptography | One connected story where each note solves what the previous one left open, ending in the TLS handshake | 10 |
| 04 | Firewalls | From a single firewall rule to stateful inspection, DPI, outbound control, DNS sinkholes and UTM | 5 |
| 05 | How the Web & Email Work | How websites are built and served, HTTP, cookies, CDNs, how email travels and how SPF, DKIM and DMARC protect it | 6 |
| 06 | Secure Network Architecture | Segmenting and watching the network: VLANs and internal firewalls, the DMZ, IDS vs IPS, and VPNs | 4 |
| 07 | Network Attacks | Attacks that abuse what came before: sniffing and scanning, spoofing, ARP poisoning, DNS attacks, SYN floods, watering holes | 7 |
| 08 | Wireless & IoT | Devices beyond the wired network: Wi-Fi security and IoT | 2 |
| 09 | Secure Development & Testing | Finding the weakness before the attacker: secure design, fuzzing, vulnerability scanning and sandboxes | 2 |

## Contents (44 notes)

### Module 01 — Security Foundations

1. [Assets, Threats, Vulnerabilities & Risk](01%20-%20Security%20Foundations/01%20-%20Assets%2C%20Threats%2C%20Vulnerabilities%20%26%20Risk.md)
2. [Security Fundamentals — CIA, AAA & Access Control](01%20-%20Security%20Foundations/02%20-%20Security%20Fundamentals%20%E2%80%94%20CIA%2C%20AAA%20%26%20Access%20Control.md)
3. [Social Engineering & Phishing](01%20-%20Security%20Foundations/03%20-%20Social%20Engineering%20%26%20Phishing.md)
4. [Malware & Antivirus](01%20-%20Security%20Foundations/04%20-%20Malware%20%26%20Antivirus.md)

### Module 02 — Operating Systems & Platforms

1. [Operating Systems](02%20-%20Operating%20Systems%20%26%20Platforms/01%20-%20Operating%20Systems.md)
2. [OS Hardening & Patch Management](02%20-%20Operating%20Systems%20%26%20Platforms/02%20-%20OS%20Hardening%20%26%20Patch%20Management.md)
3. [Virtualization](02%20-%20Operating%20Systems%20%26%20Platforms/03%20-%20Virtualization.md)
4. [Cloud Computing & Cloud-based Cybersecurity](02%20-%20Operating%20Systems%20%26%20Platforms/04%20-%20Cloud%20Computing%20%26%20Cloud-based%20Cybersecurity.md)

### Module 03 — Cryptography

1. [Cryptography Fundamentals](03%20-%20Cryptography/01%20-%20Cryptography%20Fundamentals.md)
2. [Cryptography Journey — Overview](03%20-%20Cryptography/02%20-%20Cryptography%20Journey%20%E2%80%94%20Overview.md)
3. [Security Properties](03%20-%20Cryptography/03%20-%20Security%20Properties.md)
4. [Symmetric Encryption](03%20-%20Cryptography/04%20-%20Symmetric%20Encryption.md)
5. [Asymmetric Encryption](03%20-%20Cryptography/05%20-%20Asymmetric%20Encryption.md)
6. [Hashing](03%20-%20Cryptography/06%20-%20Hashing.md)
7. [HMAC](03%20-%20Cryptography/07%20-%20HMAC.md)
8. [Digital Signature](03%20-%20Cryptography/08%20-%20Digital%20Signature.md)
9. [Digital Certificate & Certificate Authority (CA)](03%20-%20Cryptography/09%20-%20Digital%20Certificate%20%26%20Certificate%20Authority%20%28CA%29.md)
10. [TLS & HTTPS Handshake — Where It All Comes Together](03%20-%20Cryptography/10%20-%20TLS%20%26%20HTTPS%20Handshake%20%E2%80%94%20Where%20It%20All%20Comes%20Together.md)

### Module 04 — Firewalls

1. [Firewall Rules & Policies](04%20-%20Firewalls/01%20-%20Firewall%20Rules%20%26%20Policies.md)
2. [Stateless vs Stateful Firewalls](04%20-%20Firewalls/02%20-%20Stateless%20vs%20Stateful%20Firewalls.md)
3. [Packet Inspection Types](04%20-%20Firewalls/03%20-%20Packet%20Inspection%20Types.md)
4. [Outbound Traffic Control & DNS Sinkholes](04%20-%20Firewalls/04%20-%20Outbound%20Traffic%20Control%20%26%20DNS%20Sinkholes.md)
5. [UTM](04%20-%20Firewalls/05%20-%20UTM.md)

### Module 05 — How the Web & Email Work

1. [How Websites Are Built and Hosted](05%20-%20How%20the%20Web%20%26%20Email%20Work/01%20-%20How%20Websites%20Are%20Built%20and%20Hosted.md)
2. [How Browsers Talk to Servers](05%20-%20How%20the%20Web%20%26%20Email%20Work/02%20-%20How%20Browsers%20Talk%20to%20Servers.md)
3. [Cookies — How Websites Remember You](05%20-%20How%20the%20Web%20%26%20Email%20Work/03%20-%20Cookies%20%E2%80%94%20How%20Websites%20Remember%20You.md)
4. [CDNs, Multi-Server Pages & the Full Page Load](05%20-%20How%20the%20Web%20%26%20Email%20Work/04%20-%20CDNs%2C%20Multi-Server%20Pages%20%26%20the%20Full%20Page%20Load.md)
5. [How Email Works](05%20-%20How%20the%20Web%20%26%20Email%20Work/05%20-%20How%20Email%20Works.md)
6. [Email Security — SPF, DKIM & DMARC](05%20-%20How%20the%20Web%20%26%20Email%20Work/06%20-%20Email%20Security%20%E2%80%94%20SPF%2C%20DKIM%20%26%20DMARC.md)

### Module 06 — Secure Network Architecture

1. [VLANs & Network Segmentation](06%20-%20Secure%20Network%20Architecture/01%20-%20VLANs%20%26%20Network%20Segmentation.md)
2. [DMZ](06%20-%20Secure%20Network%20Architecture/02%20-%20DMZ.md)
3. [IDS vs IPS](06%20-%20Secure%20Network%20Architecture/03%20-%20IDS%20vs%20IPS.md)
4. [VPN](06%20-%20Secure%20Network%20Architecture/04%20-%20VPN.md)

### Module 07 — Network Attacks

1. [Network Attacks — Introduction](07%20-%20Network%20Attacks/01%20-%20Network%20Attacks%20%E2%80%94%20Introduction.md)
2. [Sniffers & Port Scanning](07%20-%20Network%20Attacks/02%20-%20Sniffers%20%26%20Port%20Scanning.md)
3. [Spoofing](07%20-%20Network%20Attacks/03%20-%20Spoofing.md)
4. [ARP & ARP Cache Poisoning](07%20-%20Network%20Attacks/04%20-%20ARP%20%26%20ARP%20Cache%20Poisoning.md)
5. [DNS Attacks](07%20-%20Network%20Attacks/05%20-%20DNS%20Attacks.md)
6. [SYN Flood Attacks](07%20-%20Network%20Attacks/06%20-%20SYN%20Flood%20Attacks.md)
7. [Watering Hole Attack](07%20-%20Network%20Attacks/07%20-%20Watering%20Hole%20Attack.md)

### Module 08 — Wireless & IoT

1. [Wireless Networks](08%20-%20Wireless%20%26%20IoT/01%20-%20Wireless%20Networks.md)
2. [IoT Devices](08%20-%20Wireless%20%26%20IoT/02%20-%20IoT%20Devices.md)

### Module 09 — Secure Development & Testing

1. [Secure Software Design & Fuzzing](09%20-%20Secure%20Development%20%26%20Testing/01%20-%20Secure%20Software%20Design%20%26%20Fuzzing.md)
2. [Vulnerability Scanning & Sandboxes](09%20-%20Secure%20Development%20%26%20Testing/02%20-%20Vulnerability%20Scanning%20%26%20Sandboxes.md)

---

**Author:** Bn Yasser — Cybersecurity Instructor  
[LinkedIn](https://www.linkedin.com/in/bn-yasser/) · [GitHub](https://github.com/ammaryasser28)

⭐ If these notes help you, consider giving the repo a star.
