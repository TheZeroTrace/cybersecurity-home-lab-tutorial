# Installing Kali Linux in VirtualBox on Windows

## 1. Introduction

Kali Linux is a Linux distribution designed for penetration testing, security research, digital forensics, and security assessments.

In this tutorial, we will install Kali Linux as a virtual machine using Oracle VirtualBox on a Windows host computer.

## 2. Download Kali Linux

1. Open your web browser.
2. Visit the official Kali Linux download page:

   https://www.kali.org/get-kali/

3. Find the Virtual Machines section.
4. Select the VirtualBox image.
5. Download the appropriate 64-bit image.

**Tip:** Using the prebuilt VirtualBox image is generally easier for beginners than installing Kali from an ISO.

## 3. Import Kali Linux into VirtualBox

1. Extract the downloaded archive if necessary.
2. Open Oracle VirtualBox on Windows.
3. Select **File → Import Appliance** if your download contains an OVA appliance.
4. Browse to the extracted OVA file.
5. Select the file and continue.
6. Review the virtual machine settings.
7. Click Import.

If you downloaded a `.vbox` virtual machine package instead, use VirtualBox's **Machine → Add** option and select the `.vbox` file.

## 4. Configure the Virtual Machine

For a computer with 8 GB RAM, start with these settings:

| Setting | Suggested value |
|---|---|
| RAM | 2 GB |
| CPU | 2 cores, if available |
| Storage | Use the supplied virtual disk |
| Network | NAT during initial setup |

Avoid allocating more resources than your Windows host can comfortably provide.

We will change the network configuration to the isolated `CYBERLAB` Internal Network in the network setup chapter.

## 5. Start Kali Linux

1. Select the Kali virtual machine.
2. Click Start.
3. Wait for Kali Linux to load.
4. Sign in using the credentials provided with the downloaded image or the credentials you configured.

For prebuilt images, check Kali's official documentation for the default login details.

## 6. Verify the Installation

Open the Kali terminal and run:

Check the current user:

```bash
whoami
```

Check the operating system:

```bash
cat /etc/os-release
```

Check network interfaces:

```bash
ip -br a
```

These commands help confirm that Kali is working correctly.

## 7. Update Kali Linux

While Kali has temporary internet access through NAT, update the package lists:

```bash
sudo apt update
```

To upgrade installed packages:

```bash
sudo apt full-upgrade
```

After completing updates, shut down Kali and configure its lab network before beginning security exercises.

## 8. Troubleshooting

### Kali does not start

Check the virtual machine settings and available memory.

### Kali runs slowly

Close unnecessary Windows applications and avoid running several virtual machines simultaneously.

### Kali has no internet connection

Check that the VirtualBox network adapter is enabled and configured for NAT during the update stage.

### Kali cannot communicate with other lab machines

Check that the virtual machines use the same Internal Network name: `CYBERLAB`.

---

## Installation Checklist

- [ ] Download Kali's VirtualBox image.
- [ ] Extract the downloaded archive if necessary.
- [ ] Import or add Kali to VirtualBox.
- [ ] Configure RAM and CPU.
- [ ] Start Kali Linux.
- [ ] Verify the operating system.
- [ ] Update Kali.
- [ ] Prepare for isolated network configuration.

**Next:** Installing Windows as a virtual machine.

## References

- https://www.kali.org/get-kali/
- https://www.kali.org/docs/virtualization/import-premade-virtualbox/
- https://www.virtualbox.org/manual/
