# Configure the Cybersecurity Lab Network

This chapter explains how to create an isolated network for the virtual machines running inside Oracle VirtualBox on a Windows host computer.

We will use a VirtualBox **Internal Network** named `CYBERLAB`.

## 1. Lab Network Design

The planned network is:

| Virtual Machine | Planned IP Address |
|---|---|
| Kali Linux | 192.168.77.10 |
| Metasploitable 2 | 192.168.77.20 |
| Windows | 192.168.77.30 |
| Ubuntu | 192.168.77.40 |

Subnet mask: `255.255.255.0`

These are planned addresses. They must be configured on the virtual machines before they will work.

## 2. Configure VirtualBox Networking

Repeat these steps for each VM that needs to communicate on the lab network:

1. Shut down the virtual machine.
2. Open VirtualBox on your Windows host.
3. Select the VM.
4. Click **Settings**.
5. Select **Network**.
6. Under **Adapter 1**, enable the network adapter.
7. Set **Attached to** to **Internal Network**.
8. Enter `CYBERLAB` as the network name.
9. Click **OK**.

Make sure every lab VM uses exactly the same network name.

**Important:** Do not use Bridged Adapter for Metasploitable 2. Keep it isolated from your home network and the public internet. Do not enable a second NAT or Bridged adapter on that machine.

## 3. Configure Kali Linux

Start Kali and open Terminal.

Find the network interface:

```bash
ip -br a
```

Identify the interface connected to the Internal Network. Its name may differ between installations.

You can configure a temporary IP address for testing by replacing `eth0` with the actual interface name:

```bash
sudo ip addr add 192.168.77.10/24 dev eth0
sudo ip link set eth0 up
```

Check the result:

```bash
ip -br a
```

This temporary configuration may disappear after a reboot. Persistent configuration can be added later.

## 4. Configure Metasploitable 2

Start Metasploitable 2 and log in.

Find its network interface:

```bash
ifconfig
```

Configure its planned address using the interface name shown on your machine. For example, if the interface is `eth0`:

```bash
sudo ifconfig eth0 192.168.77.20 netmask 255.255.255.0 up
```

Check the address:

```bash
ifconfig
```

## 5. Configure Windows VM

Start the Windows guest VM.

1. Open **Control Panel**.
2. Select **Network and Internet**.
3. Open **Network and Sharing Center**.
4. Select **Change adapter settings**.
5. Right-click the lab network adapter and select **Properties**.
6. Select **Internet Protocol Version 4 (TCP/IPv4)**.
7. Click **Properties**.
8. Select **Use the following IP address**.

Enter:

| Setting | Value |
|---|---|
| IP address | 192.168.77.30 |
| Subnet mask | 255.255.255.0 |
| Default gateway | Leave blank |
| Preferred DNS | Leave blank |

Click **OK** to save.

## 6. Configure Ubuntu

Start Ubuntu and open Terminal.

Find the network interface:

```bash
ip -br a
```

For a temporary test configuration, replace `enp0s3` with the actual interface name:

```bash
sudo ip addr add 192.168.77.40/24 dev enp0s3
sudo ip link set enp0s3 up
```

Verify the address:

```bash
ip -br a
```

## 7. Test the Lab Network

Start Kali and Metasploitable 2.

From Kali, test the Metasploitable address:

```bash
ping -c 4 192.168.77.20
```

A successful response indicates that the two VMs can communicate.

If the test fails, check:

- Both VMs are running.
- Both adapters use Internal Network.
- Both network names are exactly `CYBERLAB`.
- The IP addresses and subnet masks are correct.
- You selected the correct network interface.

## 8. Network Safety Rules

- Keep Metasploitable 2 isolated.
- Do not use Bridged Networking for vulnerable machines.
- Do not expose the lab to the public internet.
- Do not scan devices outside your own lab without authorization.
- Remember that Internal Network does not provide internet access.

---

**Next:** Testing the cybersecurity home lab.
