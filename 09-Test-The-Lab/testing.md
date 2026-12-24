# Test the Cybersecurity Home Lab

This chapter explains how to verify that the virtual machines in your cybersecurity lab can communicate through the isolated VirtualBox network.

All tests in this chapter must be performed only against your own lab machines.

## 1. Start the Virtual Machines

On your Windows host computer, open Oracle VirtualBox.

Start the virtual machines you want to test:

- Kali Linux
- Metasploitable 2
- Windows
- Ubuntu

With an 8 GB host computer, start with Kali and Metasploitable 2 only. Test the other machines separately to avoid running out of memory.

## 2. Check the Network Configuration

Verify the planned IP addresses:

| Virtual Machine | Planned IP Address |
|---|---|
| Kali Linux | 192.168.77.10 |
| Metasploitable 2 | 192.168.77.20 |
| Windows | 192.168.77.30 |
| Ubuntu | 192.168.77.40 |

These addresses must be configured before testing.

On Kali and Ubuntu, run:

```bash
ip -br a
```

On Windows, open Command Prompt and run:

```cmd
ipconfig
```

On Metasploitable 2, run:

```bash
ifconfig
```

Confirm that each machine has the expected address.

## 3. Test Connectivity from Kali

Open Terminal in Kali Linux.

Test the Metasploitable 2 VM:

```bash
ping -c 4 192.168.77.20
```

If you receive replies, the machines can communicate.

If the test fails, check the network adapter settings and IP configuration.

Some systems may block ping requests. A failed ping alone does not prove that the network is disconnected.

## 4. Discover the Lab Target

Use Nmap from Kali to identify services running on your own Metasploitable 2 machine:

```bash
nmap -sV 192.168.77.20
```

This command checks the target for open ports and attempts to identify running services and their versions.

Only scan machines you own or have explicit permission to test.

## 5. Test the Windows VM

From the Windows guest, open Command Prompt.

Test the Kali VM:

```cmd
ping 192.168.77.10
```

Test Ubuntu:

```cmd
ping 192.168.77.40
```

These tests require the relevant VMs to be running and configured on the same Internal Network.

## 6. Test the Ubuntu VM

Open Terminal in Ubuntu.

Test Kali:

```bash
ping -c 4 192.168.77.10
```

Test Metasploitable 2:

```bash
ping -c 4 192.168.77.20
```

## 7. Troubleshooting

If the tests fail, check the following:

- All relevant VMs are running.
- VirtualBox adapters use Internal Network.
- The network name is exactly `CYBERLAB`.
- Each VM has a unique IP address.
- All machines use the same subnet mask.
- You selected the correct network interface.
- The guest operating system firewall is not blocking the test.

Do not solve connectivity problems by connecting Metasploitable 2 to your home network.

## 8. Document Your Results

Record your results in the table below:

| Test | Expected Result | Status |
|---|---|---|
| Kali IP configuration | 192.168.77.10 | Not tested |
| Metasploitable IP configuration | 192.168.77.20 | Not tested |
| Kali to Metasploitable ping | Replies received, if ICMP is allowed | Not tested |
| Nmap service scan | Lab services identified | Not tested |
| Windows network test | Correct lab IP and connectivity | Not tested |
| Ubuntu network test | Correct lab IP and connectivity | Not tested |

Update the status column after you perform each test.

## 9. Capture Screenshots

Take screenshots of:

1. VirtualBox showing your lab virtual machines.
2. Kali Linux running.
3. Metasploitable 2 running.
4. Successful network connectivity tests.
5. Nmap results from your own lab target.

Save appropriate screenshots in the repository's `screenshots/` folder.

Before uploading, remove personal information, private IP details unrelated to the lab, passwords, license keys, and other sensitive data.

---

## Conclusion

You have documented the main steps for building a beginner cybersecurity home lab using VirtualBox on a Windows host.

Use this environment to learn Linux, networking, system administration, and authorized security testing.

**Learn. Explore. Secure.**
