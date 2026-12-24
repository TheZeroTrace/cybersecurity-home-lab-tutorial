# System Requirements and Tools

Before building the cybersecurity home lab, make sure your computer meets the basic requirements.

## 1. Host Computer Requirements

This tutorial uses a Linux host computer.

| Component | Recommended |
|---|---|
| Operating System | Linux |
| RAM | 8 GB minimum; 16 GB preferred |
| Processor | 64-bit CPU with virtualization support |
| Storage | 80 GB or more of available space |
| Virtualization | Intel VT-x or AMD-V enabled |

**Note:** With 8 GB RAM, run only one or two virtual machines at a time. Windows may require additional resources.

## 2. Software Requirements

We will use the following tools:

| Software | Purpose |
|---|---|
| Oracle VirtualBox | Runs virtual machines |
| Kali Linux | Security testing and networking tools |
| Windows | Windows administration and security |
| Ubuntu | Linux administration and networking |
| Metasploitable 2 | Vulnerability assessment practice |

## 3. Download Links

Always download software from official sources.

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux](https://www.kali.org/get-kali/)
- [Windows](https://www.microsoft.com/software-download/)
- [Ubuntu](https://ubuntu.com/download)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)

## 4. Before You Begin

Make sure you have:

- A stable internet connection.
- Enough free disk space.
- Virtualization enabled in your computer's BIOS/UEFI if required.
- Downloaded installation files.
- A basic understanding of how to use your Linux desktop.

## 5. Important Note

Metasploitable 2 is intentionally vulnerable. It must remain isolated from your home network and the public internet.

We will configure a dedicated VirtualBox Internal Network for our lab in a later section.

---

**Next:** Installing Oracle VirtualBox.
