# System Requirements and Tools

Before building the cybersecurity home lab, make sure your computer meets the basic requirements.

## 1. Host Computer Requirements

This tutorial uses a Windows host computer with Oracle VirtualBox installed.

| Component | Requirement |
|---|---|
| Operating System | Windows 10 or Windows 11 |
| RAM | 8 GB minimum; 16 GB preferred |
| Processor | 64-bit CPU |
| Virtualization | Intel VT-x or AMD-V enabled |
| Storage | 80 GB or more of available space |

**Note:** With 8 GB RAM, run only one or two virtual machines at a time. Windows virtual machines may require additional resources.

## 2. Software Requirements

We will use the following tools:

| Software | Purpose |
|---|---|
| Oracle VirtualBox | Runs virtual machines on Windows |
| Kali Linux | Security testing and networking tools |
| Windows | Windows administration and security |
| Ubuntu | Linux administration and networking |
| Metasploitable 2 | Vulnerability assessment practice |

## 3. Download Links

Download software from official sources:

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux](https://www.kali.org/get-kali/)
- [Windows](https://www.microsoft.com/software-download/)
- [Ubuntu](https://ubuntu.com/download)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)

For VirtualBox, select the Windows hosts download.

## 4. Before You Begin

Make sure you have:

- A working Windows computer.
- A stable internet connection.
- Enough available storage.
- Hardware virtualization enabled if required.
- Downloaded installation files.
- Administrator access to install software.

## 5. Important Security Note

Metasploitable 2 is intentionally vulnerable.

It must remain on an isolated VirtualBox Internal Network. Never connect it to your home network using Bridged Networking or expose it to the public internet.

---

**Next:** Installing Oracle VirtualBox on Windows.
