# Installing Oracle VirtualBox on Linux

## 1. Introduction

Oracle VirtualBox is a virtualization platform that allows us to run multiple operating systems as virtual machines on one physical computer.

We will use VirtualBox to run Kali Linux, Windows, Ubuntu, and Metasploitable 2.

## 2. Download VirtualBox

Visit the official VirtualBox download page:

https://www.virtualbox.org/wiki/Downloads

Select the Linux distribution that matches your host operating system.

Follow the official installation instructions for your distribution.

## 3. Install VirtualBox

For Ubuntu or Debian-based Linux distributions, you can install VirtualBox from the package manager:

```bash
sudo apt update
sudo apt install virtualbox
```

Enter your password when prompted.

**Note:** These commands apply to Ubuntu and Debian-based distributions. Other Linux distributions use different package managers.

## 4. Verify the Installation

After installation, open a terminal and run:

```bash
VBoxManage --version
```

If VirtualBox is installed correctly, the command should display its version number.

You can also launch VirtualBox from your applications menu.

## 5. Open VirtualBox

Start VirtualBox and familiarize yourself with the main interface.

You should see options to:

- Create a new virtual machine.
- Configure virtual machine settings.
- Start and stop virtual machines.
- Manage virtual storage.

## 6. Important Settings

Before creating virtual machines, check the following:

- Hardware virtualization is enabled if required.
- Your computer has enough available RAM.
- You have enough free disk space.
- VirtualBox is working correctly.

With an 8 GB host computer, avoid running too many virtual machines simultaneously.

## 7. Troubleshooting

### VirtualBox does not open

Check whether the installation completed successfully.

### VirtualBox cannot use hardware virtualization

Check your BIOS/UEFI settings for Intel VT-x or AMD-V.

### Insufficient memory

Close unnecessary applications and run fewer virtual machines.

---

## Installation Checklist

- [ ] Download VirtualBox.
- [ ] Install VirtualBox.
- [ ] Launch VirtualBox.
- [ ] Verify the version.
- [ ] Confirm virtualization is available.

**Next:** Installing Kali Linux.
