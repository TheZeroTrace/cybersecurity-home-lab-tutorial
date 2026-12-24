# Install Ubuntu in VirtualBox

This guide explains how to install Ubuntu as a virtual machine inside Oracle VirtualBox on a Windows host computer.

## 1. Download Ubuntu

1. Visit the [official Ubuntu download page](https://ubuntu.com/download/desktop).
2. Download the Ubuntu Desktop ISO.
3. Save the ISO file somewhere easy to find on your Windows host.

## 2. Create the Virtual Machine

1. Open Oracle VirtualBox.
2. Click **New**.
3. Enter the name `Ubuntu-Lab`.
4. Select the Ubuntu ISO file.
5. Choose the appropriate Ubuntu version if prompted.
6. Allocate resources based on your computer's available hardware.

Suggested starting configuration:

| Setting | Suggested value |
|---|---|
| RAM | 2 GB |
| Processors | 2 |
| Virtual disk | 25 GB or more |

These are starting values, not universal requirements. Check the current Ubuntu release requirements before installation.

## 3. Install Ubuntu

1. Start the virtual machine.
2. Select **Try or Install Ubuntu**.
3. Choose your language and keyboard layout.
4. Follow the installer instructions.
5. Select the virtual disk created for this VM.
6. Complete the installation.
7. Restart the virtual machine when prompted.

If the installer asks you to remove the installation medium, eject the ISO from the virtual machine's optical drive before restarting.

## 4. Verify the Installation

After Ubuntu starts, open Terminal and run:

```bash
whoami
cat /etc/os-release
ip -br a
```

These commands display your username, Ubuntu version, and network interfaces.

## 5. Update Ubuntu

If the VM has temporary internet access through VirtualBox NAT, open Terminal and run:

```bash
sudo apt update
sudo apt upgrade -y
```

Enter your password when prompted.

## 6. Configure the Lab Network

For isolated lab exercises:

1. Shut down the Ubuntu VM.
2. Open its VirtualBox settings.
3. Select **Network**.
4. Change the network attachment to **Internal Network**.
5. Enter `CYBERLAB` as the network name.
6. Start the VM again.

The Internal Network must use the same exact name on the other lab machines that need to communicate.

## 7. Verify Network Connectivity

Once the lab network is configured, check the Ubuntu VM's network address:

```bash
ip -br a
```

The planned Ubuntu lab address is:

`192.168.77.40`

You will configure and test the static IP addresses in the network setup chapter.

## 8. Take a Snapshot

After confirming Ubuntu works:

1. Shut down the VM.
2. Open VirtualBox.
3. Select `Ubuntu-Lab`.
4. Open the Snapshots view.
5. Create a snapshot named `Clean-Ubuntu-Install`.

This gives you a recovery point before future exercises.

---

**Next:** Installing Metasploitable 2 in VirtualBox.
