# ZeroTrace | Cybersecurity Home Lab Tutorial

**Every trace tells a story.**

A beginner-friendly, hands-on guide to building a cybersecurity home lab using Oracle VirtualBox on a Windows host computer.

Learn. Explore. Secure.

---

## About This Project

This project documents my journey into cybersecurity through hands-on learning and practical lab exercises.

The goal is to build an isolated virtual environment where I can explore:

- Linux fundamentals
- Windows administration
- Networking concepts
- Virtual machines
- Vulnerability assessment
- Basic security testing

This repository is also a learning log that I will continue improving as I gain practical experience.

## Lab Environment

The physical host computer runs Windows with Oracle VirtualBox installed.

The planned virtual machines are:

| Virtual Machine | Purpose |
|---|---|
| Kali Linux | Security testing and networking tools |
| Windows | Windows administration and security |
| Ubuntu | Linux administration and networking |
| Metasploitable 2 | Vulnerability assessment practice |

## Hardware

| Component | Specification |
|---|---|
| Host OS | Windows 10 or Windows 11 |
| RAM | 8 GB available; 16 GB preferred |
| Hypervisor | Oracle VirtualBox |
| Storage | 80 GB or more of available space recommended |

**Performance note:** With 8 GB of host RAM, run only one or two virtual machines at a time. Windows 11 guest requirements may make it difficult to run alongside other VMs.

## Lab Network Design

The planned isolated lab network is:

| Machine | Planned IP |
|---|---|
| Kali Linux | 192.168.77.10 |
| Metasploitable 2 | 192.168.77.20 |
| Windows | 192.168.77.30 |
| Ubuntu | 192.168.77.40 |

Network name: `CYBERLAB`

Subnet: `192.168.77.0/24`

These are planned addresses, not verified results. They must be configured on each virtual machine.

**Safety:** Metasploitable 2 is intentionally vulnerable. Keep it on a VirtualBox Internal Network. Never connect it to a bridged network or expose it to the public internet.

## Tutorial Chapters

Follow the tutorial in order:

1. [Introduction](01-Introduction/introduction.md)
2. [System Requirements](02-Requirements/requirements.md)
3. [Install VirtualBox on Windows](03-Install-VirtualBox/installation.md)
4. [Install Kali Linux](04-Install-Kali/installation.md)
5. [Install Windows](05-Install-Windows/installation.md)
6. [Install Ubuntu](06-Install-Ubuntu/installation.md)
7. [Install Metasploitable 2](07-Install-Metasploitable/installation.md)
8. [Configure the Lab Network](08-Network-Setup/network-setup.md)
9. [Test the Lab](09-Test-The-Lab/testing.md)

## Tools and Downloads

- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux](https://www.kali.org/get-kali/)
- [Windows](https://www.microsoft.com/software-download/)
- [Ubuntu](https://ubuntu.com/download)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)

Download software from official sources.

## Screenshots

Screenshots of the completed lab and testing results will be added to the `screenshots/` folder as the project progresses.

## Learning Objectives

Through this project, I aim to develop practical skills in:

- Virtualization and lab setup
- Linux command-line operations
- Windows system administration
- TCP/IP networking
- Network discovery
- Service identification
- Basic vulnerability assessment
- Security documentation

## Disclaimer

This lab is intended for education and authorized security testing only.

Metasploitable 2 is intentionally vulnerable and must remain isolated from production systems, home networks, and the public internet.

Only test systems you own or have explicit permission to assess.

---

## ZeroTrace

**Every trace tells a story.**

Learn. Explore. Secure.

*Documenting the journey, one lab at a time.*
