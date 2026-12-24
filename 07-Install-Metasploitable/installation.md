# Install Metasploitable 2 in VirtualBox

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for cybersecurity training and vulnerability assessment.

**Security warning:** This machine is deliberately insecure. Keep it isolated from your home network and the public internet.

## 1. Download Metasploitable 2

1. Visit the [Metasploitable 2 download page](https://sourceforge.net/projects/metasploitable/).
2. Download the Metasploitable 2 archive.
3. Extract the downloaded archive on your Windows host computer.
4. Locate the virtual machine files.

## 2. Add the Virtual Machine to VirtualBox

1. Open Oracle VirtualBox.
2. Select **Machine** → **Add**.
3. Browse to the extracted Metasploitable folder.
4. Select its `.vbox` file.
5. Click **Open**.

If your downloaded package contains a different supported virtual disk format, consult its included instructions before importing it.

## 3. Configure the Virtual Machine

Select the Metasploitable 2 VM and open **Settings**.

Suggested starting configuration:

| Setting | Suggested value |
|---|---|
| RAM | 512 MB to 1 GB |
| Processors | 1 |
| Network | Internal Network |
| Network name | CYBERLAB |

Do not allocate unnecessary resources to this lightweight VM.

## 4. Configure Network Isolation

This step is essential.

1. Open the VM's **Settings**.
2. Select **Network**.
3. Set **Attached to** to **Internal Network**.
4. Enter `CYBERLAB` as the network name.
5. Confirm that no second network adapter is enabled.
6. Save the settings.

**Never use Bridged Adapter for Metasploitable 2. Do not expose it to your home network or the public internet.**

## 5. Start Metasploitable 2

1. Select the VM in VirtualBox.
2. Click **Start**.
3. Wait for the login screen.
4. Log in using the default training credentials supplied with the official Metasploitable 2 documentation.

The commonly documented default credentials are:

- Username: `msfadmin`
- Password: `msfadmin`

Change or restrict credentials only if your lab instructions require it. Keep the machine isolated regardless.

## 6. Check the Network Address

After logging in, run:

```bash
ifconfig
```

The planned Metasploitable 2 lab address is:

`192.168.77.20`

You will configure this address in the network setup chapter.

## 7. Confirm the Isolation

Before doing any security exercises, confirm:

- The network adapter is set to **Internal Network**.
- The network name is exactly `CYBERLAB`.
- No Bridged Adapter is enabled.
- No NAT adapter is enabled.
- The VM is not reachable from your home network or the public internet.

## 8. Take a Snapshot

After the machine starts successfully:

1. Shut down Metasploitable 2.
2. Open VirtualBox.
3. Select the VM.
4. Open the Snapshots view.
5. Create a snapshot named `Clean-Metasploitable-Install`.

This provides a recovery point if a future lab exercise changes the machine.

---

**Next:** Configuring the isolated cybersecurity lab network.
