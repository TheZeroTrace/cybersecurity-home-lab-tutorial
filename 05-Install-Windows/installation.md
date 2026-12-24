# Install Windows in VirtualBox

This guide explains how to install a Windows virtual machine inside Oracle VirtualBox on a Windows host computer.

## 1. Important Hardware Note

A Windows 11 virtual machine requires at least:

- 4 GB RAM
- 64 GB storage
- 2 virtual processor cores
- UEFI, Secure Boot, and TPM 2.0 support

These are minimum requirements, not a guarantee of good performance.

**This lab computer has 8 GB of RAM.** Running a Windows 11 virtual machine alongside other virtual machines may be difficult. Close other virtual machines while installing or using Windows. Consider upgrading to 16 GB RAM before running several guests together.

## 2. Download Windows

1. Visit the [official Microsoft Windows download page](https://www.microsoft.com/software-download/).
2. Find the Windows 11 download section.
3. Download the Windows 11 ISO file.
4. Save it somewhere easy to find on your host computer.

Use a valid Windows license where required. Installation and activation are separate steps.

## 3. Create a Virtual Machine

1. Open Oracle VirtualBox on your Windows host.
2. Click **New**.
3. Enter the name `Windows-Lab`.
4. Select the Windows 11 ISO file.
5. Choose the appropriate Windows version if prompted.
6. Configure the virtual machine according to your available hardware.

Do not allocate all your host computer's RAM or processor cores to the virtual machine.

## 4. Configure Windows 11 Requirements

Windows 11 requires features such as UEFI and TPM 2.0.

In VirtualBox, check the virtual machine's settings for:

- UEFI firmware support.
- Secure Boot support, where available.
- A virtual TPM 2.0 device.
- At least two virtual CPUs.
- At least 4 GB RAM.

The exact settings depend on your VirtualBox version and host hardware. If your computer cannot run this configuration comfortably, postpone this step rather than bypassing Windows security requirements.

## 5. Install Windows

1. Start the virtual machine.
2. Follow the Windows Setup instructions.
3. Select your language and keyboard settings.
4. Continue through the installation screens.
5. Select the virtual disk created for this VM.
6. Wait for installation to finish.
7. Complete the initial Windows setup.

## 6. Verify the Installation

After Windows starts:

1. Open the Start menu.
2. Search for `System Information`.
3. Check that Windows has started successfully.
4. Open Command Prompt and run:

```cmd
systeminfo
```

Review the system information displayed.

## 7. Network Safety

For initial setup, a temporary NAT connection may be used if internet access is needed.

For isolated lab exercises, switch the Windows VM to the VirtualBox Internal Network named `CYBERLAB`.

Do not connect intentionally vulnerable lab machines to your home network or expose them to the public internet.

## 8. Take a Snapshot

Once Windows is installed and working:

1. Shut down the virtual machine.
2. Open VirtualBox.
3. Select the Windows VM.
4. Open the Snapshots view.
5. Create a snapshot named `Clean-Windows-Install`.

A snapshot gives you a recovery point before future lab exercises.

---

**Next:** Installing Ubuntu in VirtualBox.
