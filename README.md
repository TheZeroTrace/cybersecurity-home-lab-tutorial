# Cybersecurity Home Lab Tutorial

A beginner-friendly, step-by-step guide to building a cybersecurity home lab using Oracle VirtualBox on a Windows host computer.

---

## About This Guide

This guide provides step-by-step instructions for building an isolated cybersecurity home lab using virtual machines.

The lab environment is designed for beginners who want to understand cybersecurity concepts through practical exercises and hands-on demonstrations.

The guide covers:

- Virtual machine installation and configuration
- Linux fundamentals
- Windows administration
- Networking concepts
- Network discovery
- Service identification
- Vulnerability assessment
- Basic security testing

Each chapter explains a specific stage of building and configuring the lab.

## 1. Lab Environment

The physical host computer runs Windows, with Oracle VirtualBox installed to manage the virtual machines.

The lab consists of the following virtual machines:

| Virtual Machine | Purpose |
|---|---|
| Kali Linux | Security testing and networking tools |
| Windows | Windows administration and security |
| Ubuntu | Linux administration and networking |
| Metasploitable 2 | Vulnerability assessment practice |

## 2. System Requirements

Recommended host computer specifications:

| Component | Requirement |
|---|---|
| Operating System | Supported Windows version |
| RAM | 8 GB minimum; 16 GB preferred |
| Processor | 64-bit processor |
| Virtualization | Intel VT-x or AMD-V enabled |
| Storage | 80 GB or more of available space recommended |
| Hypervisor | Oracle VirtualBox |

**Performance note:** With 8 GB RAM, run only one or two virtual machines at a time. Windows virtual machines may require additional resources.

## 3. Software and Tools

Download the required software from official sources:

| Software | Purpose | Download |
|---|---|---|
| Oracle VirtualBox | Virtual machine management | [Download](https://www.virtualbox.org/wiki/Downloads) |
| Kali Linux | Security testing environment | [Download](https://www.kali.org/get-kali/) |
| Windows | Windows administration and security | [Download](https://www.microsoft.com/software-download/) |
| Ubuntu | Linux administration | [Download](https://ubuntu.com/download) |
| Metasploitable 2 | Vulnerability assessment practice | [Download](https://sourceforge.net/projects/metasploitable/) |

## 4. Tutorial Chapters

Follow the chapters in order to build the cybersecurity home lab.

| Chapter | Topic | Guide |
|---|---|---|
| 01 | Introduction | [Read Guide](01-Introduction/introduction.md) |
| 02 | System Requirements | [Read Guide](02-Requirements/requirements.md) |
| 03 | Install VirtualBox on Windows | [Read Guide](03-Install-VirtualBox/installation.md) |
| 04 | Install Kali Linux | [Read Guide](04-Install-Kali/installation.md) |
| 05 | Install Windows | [Read Guide](05-Install-Windows/installation.md) |
| 06 | Install Ubuntu | [Read Guide](06-Install-Ubuntu/installation.md) |
| 07 | Install Metasploitable 2 | [Read Guide](07-Install-Metasploitable/installation.md) |
| 08 | Configure the Lab Network | [Read Guide](08-Network-Setup/network-setup.md) |
| 09 | Test the Lab | [Read Guide](09-Test-The-Lab/testing.md) |

## 5. Lab Network Configuration

The lab uses an isolated VirtualBox Internal Network.

**Network name:** `CYBERLAB`

**Subnet:** `192.168.77.0/24`

Planned IP address configuration:

| Virtual Machine | IP Address |
|---|---|
| Kali Linux | 192.168.77.10 |
| Metasploitable 2 | 192.168.77.20 |
| Windows | 192.168.77.30 |
| Ubuntu | 192.168.77.40 |

These addresses are planned configurations. They must be assigned to the virtual machines before network testing.

### Network Safety

Metasploitable 2 is intentionally vulnerable and must remain isolated.

- Use VirtualBox Internal Network for the vulnerable target.
- Never connect Metasploitable 2 using Bridged Networking.
- Do not expose vulnerable machines to the public internet.
- Do not connect the vulnerable target to a home or production network.
- Perform security testing only against systems you own or have explicit permission to assess.

## 6. Learning Objectives

After completing the guide, learners should understand the fundamentals of:

- Virtualization and virtual machine management
- Linux command-line operations
- Windows system administration
- TCP/IP networking
- IP addressing and subnet masks
- Network connectivity testing
- Network discovery using Nmap
- Service identification
- Basic vulnerability assessment
- Cybersecurity lab documentation

## 7. Lab Testing

The final chapter covers basic lab verification, including:

- Checking virtual machine network configurations
- Verifying IP addresses
- Testing connectivity between lab machines
- Identifying services on the Metasploitable 2 target
- Troubleshooting common network configuration issues

All exercises must remain within the isolated lab environment.

## 8. Safety and Disclaimer

This lab is intended strictly for educational purposes and authorized security testing.

Metasploitable 2 contains intentional security vulnerabilities. It must remain isolated from production systems, home networks, and the public internet.

Never scan, access, or test systems without proper authorization.

The instructions in this guide are intended for a controlled virtual environment.


