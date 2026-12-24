# Installing Oracle VirtualBox on Windows

## 1. Introduction

Oracle VirtualBox is a free virtualization platform that allows you to run multiple operating systems as virtual machines on your computer.

In this tutorial, we will install VirtualBox on a Windows host computer.

We will use it to run:

- Kali Linux
- Windows
- Ubuntu
- Metasploitable 2

## 2. Download VirtualBox

1. Open your web browser.
2. Visit the official VirtualBox download page:

   https://www.virtualbox.org/wiki/Downloads

3. Find the Windows hosts section.
4. Download the Windows installer.

Always download VirtualBox from the official website.

## 3. Install VirtualBox

1. Locate the downloaded installer.
2. Double-click the installer.
3. If Windows asks for permission, select Yes.
4. Follow the installation wizard.
5. Keep the default installation options unless you have a reason to change them.
6. Click Install.
7. Wait for the installation to finish.
8. Click Finish.

**Note:** The installer may temporarily interrupt network connectivity while installing network components.

## 4. Launch VirtualBox

1. Open the Windows Start menu.
2. Search for Oracle VirtualBox.
3. Click the application to launch it.

You should see the VirtualBox Manager window.

## 5. Verify the Installation

Open Command Prompt or PowerShell.

Run:

```powershell
VBoxManage --version
```

If the command is not recognized, VirtualBox may not be in your system PATH. You can also verify the installation by opening VirtualBox Manager and checking Help → About VirtualBox.

## 6. Check Hardware Virtualization

Virtual machines work best when hardware virtualization is available.

To check:

1. Press Ctrl + Shift + Esc to open Task Manager.
2. Select Performance.
3. Click CPU.
4. Find the Virtualization status.

It should display Enabled.

If it is disabled, you may need to enable Intel VT-x or AMD-V in your computer's BIOS/UEFI settings.

## 7. Important Configuration Notes

Our host computer has 8 GB RAM.

To avoid slowing down Windows:

- Start with one or two virtual machines at a time.
- Avoid allocating all available memory to virtual machines.
- Keep sufficient resources for Windows.
- Use snapshots before major lab changes.

## 8. Troubleshooting

### VirtualBox does not install

Try running the installer as administrator and check for Windows compatibility issues.

### VirtualBox cannot start a virtual machine

Check hardware virtualization and review any Hyper-V or Windows hypervisor compatibility messages.

### Virtual machines run slowly

Reduce the number of running VMs and check available memory.

---

## Installation Checklist

- [ ] Download VirtualBox for Windows.
- [ ] Install VirtualBox.
- [ ] Launch VirtualBox Manager.
- [ ] Verify the installation.
- [ ] Check hardware virtualization.

**Next:** Installing Kali Linux in VirtualBox.

## References

- https://www.virtualbox.org/wiki/Downloads
- https://www.virtualbox.org/manual/
