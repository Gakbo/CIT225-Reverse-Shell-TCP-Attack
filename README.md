# Reverse Shell TCP Remote Control Attack

![Kali Linux](https://img.shields.io/badge/Attacker-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Target](https://img.shields.io/badge/Target-Windows%2010-0078D6?logo=windows&logoColor=white)
![Metasploit](https://img.shields.io/badge/Tool-Metasploit%20%26%20msfvenom-2596CD)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A university penetration-testing lab project that demonstrates a **reverse TCP shell** attack against a **Windows 10** target from a **Kali Linux** attacker, both running in an isolated VirtualBox lab. A Meterpreter payload is built with **msfvenom**, delivered over HTTP via a mock phishing email, and caught with a **Metasploit** `multi/handler`, followed by basic post-exploitation. The report ends with the defensive measures that stop this kind of attack.

> 🎓 Type 1 project for **CIT-225: Introduction to Network Security and Penetration Testing**
> 👥 Team: Sajad Almatrood, Mohammed Khalil, Abdulaziz Alamer, Abdullah Alamri · Advisor: Dr. Khawaja Shahzada Shahid

> ⚠️ **For education only.** Everything here was done on the team's own isolated lab VMs with permission, as coursework. Running these techniques against systems you do not own or have written authorization to test is illegal. This repository is shared to document the exercise and, above all, to show how to **defend** against such attacks.

---

## 🧪 Lab Setup

| Role | Machine | Network |
|---|---|---|
| Attacker | Kali Linux | VirtualBox NAT network |
| Target | Windows 10 | Same NAT network |

Connectivity was confirmed with a ping between the two VMs before the exercise began.

---

## 🔗 Attack Stages

The full write-up, with screenshots, is in the report:
📄 [`docs/CIT225 Project Report - Reverse Shell TCP Attack.docx`](docs/CIT225%20Project%20Report%20-%20Reverse%20Shell%20TCP%20Attack.docx)

| Stage | What happens |
|---|---|
| 1. Payload generation | `msfvenom` builds a Windows Meterpreter reverse-TCP executable (`shell.exe`) pointing at the attacker's IP on port 4444 |
| 2. Payload delivery | A Python HTTP server (`python3 -m http.server 8000`) hosts the file; a mock phishing email (sent through a disposable mail service) links to it |
| 3. Receival | The target downloads `shell.exe` from the attacker's server |
| 4. Listener | On Kali, `msfconsole` runs `exploit/multi/handler` with the matching reverse-TCP payload, LHOST and LPORT |
| 5. Exploitation | Running the file on the target opens a Meterpreter session back to the attacker |
| 6. Post-exploitation | `sysinfo`, `getuid`, `screenshot`, `download`/`upload` and other Meterpreter commands demonstrate the level of access gained |

| msfvenom payload | Meterpreter session |
|:---:|:---:|
| <img src="docs/images/02-payload-msfvenom.png" width="420"> | <img src="docs/images/05-meterpreter-session.png" width="420"> |

---

## 🛡️ Defending Against This (from the report)

The point of the exercise is to understand the attack well enough to stop it:

- **Endpoint protection** — up-to-date antivirus/EDR that detects malicious executables and reverse-shell behaviour. (In the lab, the payload only ran after Defender's real-time protection was turned off — on a protected machine it is caught.)
- **Firewall & IDS** — block unsolicited outbound connections, especially to uncommon ports like 4444, and watch for unusual traffic.
- **User awareness & email security** — don't download or run unknown files or click suspicious links; filter malicious attachments and links at the mail gateway.
- **Application whitelisting** — allow only approved programs to run.
- **Least privilege** — users without admin rights limit what a compromise can do.
- **Reduce attack surface** — disable unused services and ports.
- **Patching** — keep the OS, apps and security tools current.
- **Logging & incident response** — centralised logs and monitoring to detect anomalies, with a response plan ready.

---

## 📂 Project Structure

```
.
├── docs/
│   ├── CIT225 Project Report - Reverse Shell TCP Attack.docx   # Full report
│   └── images/                                                 # Figures from the report
├── LICENSE
└── README.md
```

The IP addresses in the screenshots are private lab addresses, and the emails shown use a throwaway service. Student ID numbers were removed from the report. Nothing else was changed.

---

## 📚 Course Information

| | |
|---|---|
| **Course** | CIT-225: Introduction to Network Security and Penetration Testing |
| **Project** | Type 1 — Reverse Shell TCP Remote Control Attack |
| **Tools** | Kali Linux, msfvenom, Metasploit Framework, VirtualBox |
| **Date** | April 2025 |
| **Team** | Sajad Almatrood, Mohammed Khalil, Abdulaziz Alamer, Abdullah Alamri |
| **Advisor** | Dr. Khawaja Shahzada Shahid |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
