# ZeroTrace | Cybersecurity Home Lab Tutorial

**Learn. Explore. Secure.**

A beginner-friendly, step-by-step tutorial for building a cybersecurity home lab using VirtualBox, Kali Linux, Windows, Ubuntu, and Metasploitable 2.

This project documents my journey of building a practical cybersecurity lab while learning about operating systems, networking, and vulnerability assessment.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Lab Overview](#lab-overview)
3. [System Requirements](#system-requirements)
4. [Tools and Downloads](#tools-and-downloads)
5. [Installation Guides](#installation-guides)
6. [Network Configuration](#network-configuration)
7. [Testing the Lab](#testing-the-lab)
8. [Safety and Security](#safety-and-security)
9. [Troubleshooting](#troubleshooting)
10. [Project Progress](#project-progress)

---

## 1. Introduction

A cybersecurity home lab is a controlled environment where you can practice technical skills, explore security concepts, and learn how computer systems and networks work.

In this tutorial, I'll demonstrate how to build a virtual lab using free and commonly available tools.

The goal is to create a beginner-friendly environment for hands-on cybersecurity learning.

## 2. Lab Overview

The lab will contain five main components:

| Component | Purpose |
|---|---|
| VirtualBox | Runs the virtual machines |
| Kali Linux | Security testing and network tools |
| Windows | Windows administration and security |
| Ubuntu | Linux administration and networking |
| Metasploitable 2 | Intentionally vulnerable practice target |

### Lab Architecture

The planned lab will connect the virtual machines through an isolated VirtualBox network.

**Planned network:** `CYBERLAB`

| Machine | Planned IP address |
|---|---|
| Kali Linux | 192.168.77.10 |
| Metasploitable 2 | 192.168.77.20 |
| Windows | 192.168.77.30 |
| Ubuntu | 192.168.77.40 |

These are planned static addresses, not confirmed configurations. We'll verify them during setup.

## 3. System Requirements

### Host Computer

- Linux host operating system
- 8 GB RAM
- VirtualBox installed
- Sufficient free disk space
- Internet connection for downloading software

**Important:** With 8 GB of RAM, running all virtual machines simultaneously may not be practical. Start with one or two VMs at a time. More memory, such as 16 GB, is recommended for a smoother experience.

## 4. Tools and Downloads

Download software from official sources:

| Tool | Download |
|---|---|
| VirtualBox | https://www.virtualbox.org/wiki/Downloads |
| Kali Linux | https://www.kali.org/get-kali/ |
| Windows | https://www.microsoft.com/software-download/ |
| Ubuntu | https://ubuntu.com/download |
| Metasploitable 2 | https://sourceforge.net/projects/metasploitable/ |

Check each operating system's requirements and licensing terms before installation.

## 5. Installation Guides

Follow the tutorial folders in order:

1. **VirtualBox:** Install and configure the virtualization software.
2. **Kali Linux:** Create your security testing virtual machine.
3. **Windows:** Set up a Windows virtual machine.
4. **Ubuntu:** Install your Linux virtual machine.
5. **Metasploitable 2:** Set up the intentionally vulnerable practice target.

Each installation guide will include instructions, screenshots, and troubleshooting notes.

## 6. Network Configuration

The virtual machines will use a VirtualBox **Internal Network** named `CYBERLAB`.

This allows the lab machines to communicate with each other without directly exposing the vulnerable target to the host's normal network.

We'll configure and verify the IP addresses during this stage.

## 7. Testing the Lab

Once the network is configured, we'll perform basic connectivity and network discovery tests.

Example connectivity test from Kali:

```bash
ping 192.168.77.20
```

Example service discovery against the Metasploitable 2 lab machine:

```bash
nmap -sV 192.168.77.20
```

These tests must only be performed against machines you own or have explicit permission to test.

## 8. Safety and Security

**Important lab safety rules:**

- Keep Metasploitable 2 on an isolated Internal Network.
- Never use Bridged Networking for Metasploitable 2.
- Never expose vulnerable virtual machines to the public internet.
- Only scan systems you own or have permission to assess.
- Use snapshots before experimenting with configurations.
- Keep your host operating system secure and updated.

The isolated network is intended for lab communication, not internet access.

## 9. Troubleshooting

A dedicated troubleshooting guide will cover common problems, including:

- Virtual machine startup errors
- Insufficient memory
- Network connectivity issues
- Incorrect IP configuration
- Operating system installation problems

## 10. Project Progress

This tutorial is being developed step by step.

- [ ] Install VirtualBox
- [ ] Install Kali Linux
- [ ] Install Windows
- [ ] Install Ubuntu
- [ ] Install Metasploitable 2
- [ ] Configure the isolated lab network
- [ ] Test connectivity
- [ ] Document the completed lab

---

## About ZeroTrace

ZeroTrace is a cybersecurity learning project focused on hands-on labs, practical experiments, Linux, networking, and security fundamentals.

The purpose of this repository is to document what I learn and share beginner-friendly instructions that others can follow.

**Learn. Explore. Secure.**

*Every trace tells a story.*

