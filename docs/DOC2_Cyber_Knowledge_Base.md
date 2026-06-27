**DOCUMENT 2**

# Cybersec Journey — Knowledge Base

_Claude updates this during LEARN and LAB sessions. Radhium saves it. This is the second brain._

> Every concept explained gets added to the Concept Map. Every tool used gets added to the Tool Reference. Every command that matters gets added to the Command Cheatsheet. This document grows every session.

---

## Concept Map

_Claude adds entries here during LEARN sessions. Plain English — no jargon without explanation._

| **Concept** | **Plain English Definition** | **Why It Matters in Security** | **Session Added** |
|-------------|------------------------------|-------------------------------|-------------------|
| _[ Claude fills as program progresses ]_ | | | |

---

## Tool Reference

_Every tool used in the program. One row per tool. Claude updates status as tools are practiced._

| **Tool** | **What it does** | **Where it lives** | **Mastery Level** | **First Used** |
|----------|-----------------|-------------------|-------------------|----------------|
| Nmap | Network scanner — finds open ports, services, OS | Kali Linux | ⬜ Not started | — |
| Wireshark | Packet capture and analysis | Windows host | ⬜ Not started | — |
| Metasploit | Exploitation framework | Kali Linux | ⬜ Not started | — |
| Burp Suite | Web proxy and web app testing | Kali Linux | ⬜ Not started | — |
| Hashcat | Password cracking (GPU) | Kali Linux | ⬜ Not started | — |
| John the Ripper | Password cracking (CPU) | Kali Linux | ⬜ Not started | — |
| Nikto | Web server scanner | Kali Linux | ⬜ Not started | — |
| Gobuster | Directory and DNS brute-forcer | Kali Linux | ⬜ Not started | — |
| BloodHound | Active Directory attack path mapper | Kali Linux | ⬜ Not started | — |
| Volatility | Memory forensics framework | Kali Linux | ⬜ Not started | — |
| Autopsy | Disk forensics tool | Kali Linux | ⬜ Not started | — |
| theHarvester | OSINT email and subdomain gatherer | Kali Linux | ⬜ Not started | — |
| OpenVAS | Vulnerability scanner | Kali Linux | ⬜ Not started | — |
| Suricata | Network IDS/IPS | Kali Linux | ⬜ Not started | — |
| Obsidian | Local markdown note-taking | Windows host | ✅ Installed | S--1 |
| VSCode | Code editor | Windows host | ✅ Installed | S--1 |
| Git | Version control | Kali Linux + Windows | ✅ Configured | S--1 |

_Mastery levels: ⬜ Not started · 🔄 Learning · 🟡 Functional · ✅ Comfortable · ⭐ Fluent_

---

## Command Cheatsheet

_Commands that matter — one per row. Claude adds entries as they appear in labs._

### Linux Fundamentals

| **Command** | **What it does** | **Example** |
|-------------|-----------------|-------------|
| `ls -la` | List files including hidden, with permissions | `ls -la /etc` |
| `cd ~` | Go to home directory | `cd ~` |
| `pwd` | Print current directory | `pwd` |
| `cat` | Print file contents | `cat /etc/passwd` |
| `grep` | Search for pattern in output or file | `grep "root" /etc/passwd` |
| `chmod` | Change file permissions | `chmod 755 script.sh` |
| `chown` | Change file owner | `chown kali:kali file.txt` |
| `ps aux` | List all running processes | `ps aux \| grep python` |
| `netstat -tulpn` | Show open ports and listening services | `netstat -tulpn` |
| `ifconfig` | Show network interfaces and IPs | `ifconfig` |
| `ip a` | Modern alternative to ifconfig | `ip a` |
| `uname -r` | Show kernel version | `uname -r` |
| `lsb_release -a` | Show OS version | `lsb_release -a` |
| `sudo apt update && sudo apt upgrade -y` | Update and upgrade all packages | — |
| `sudo apt autoremove -y` | Remove unused packages | — |

### Git

| **Command** | **What it does** | **Example** |
|-------------|-----------------|-------------|
| `git config --global user.name` | Set git username | `git config --global user.name "Radhium"` |
| `git config --global user.email` | Set git email | `git config --global user.email "email"` |
| `git clone [url]` | Clone a remote repo locally | `git clone https://github.com/Radhium/cybersec-journey.git` |
| `git add .` | Stage all changes | `git add .` |
| `git commit -m "[message]"` | Commit staged changes | `git commit -m "S--2: Lab--1"` |
| `git push origin main` | Push commits to GitHub | `git push origin main` |
| `git status` | Show what's changed | `git status` |
| `git log --oneline` | Show commit history compact | `git log --oneline` |

### Nmap _(not yet used — populated when Week 7 begins)_

| **Command** | **What it does** | **Example** |
|-------------|-----------------|-------------|
| _[ Claude fills during Week 7-8 ]_ | | |

---

## CTF Solves

_Every CTF challenge solved. One row per challenge._

| **#** | **Platform** | **Challenge Name** | **Category** | **Difficulty** | **Key Technique** | **Session** |
|-------|-------------|-------------------|--------------|----------------|-------------------|-------------|
| _[ Claude fills as challenges are solved ]_ | | | | | | |

---

## Writeup Index

_Every writeup published. Links to files in the repo._

| **#** | **Target / Challenge** | **Type** | **Published** | **GitHub Link** |
|-------|----------------------|----------|---------------|----------------|
| _[ Claude fills as writeups are produced ]_ | | | | |

---

## Glossary

_Terms that needed explaining. Claude adds here whenever a new term is introduced._

| **Term** | **Plain English** | **Session** |
|----------|------------------|-------------|
| VM (Virtual Machine) | A computer running inside your computer using software. Your Kali Linux runs as a VM inside VirtualBox on Windows. | S--1 |
| Host-only Adapter | A VirtualBox network mode that lets VMs talk to each other and to the Windows host, but blocks internet access. Used for Metasploitable so it can't reach the internet. | S--1 |
| VMDK | Virtual Machine Disk — the file format that stores a VM's entire hard drive as a single file on your real hard drive. | S--1 |
| Npcap | A Windows packet capture driver. Wireshark needs it to actually read live network traffic on Windows. | S--1 |
| Personal Access Token (PAT) | A long random string GitHub uses instead of passwords for Git operations. Stored like a password — never share it. | S--1 |
| _[ Claude fills as program progresses ]_ | | |

---

_End of Document 2 — Knowledge Base — v1 · June 27, 2026_
