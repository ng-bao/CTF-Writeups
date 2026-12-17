# Description
Norvik Financial's SOC caught an encrypted flow leaving **pay-api-03**, an internet-facing payments server, carried over a protocol the server has no business speaking. By the time responders reacted, the transfer was over. They grabbed a memory image and a packet capture before pulling the box offline.

# Tools
* Powershell
* Cyberchef
* Volatility 3
* Wireshark

# Artifacts
We were given 2 artifacts:
* `pay-api-03.mem`: Memory image of the compromised Ubuntu server.
* `norvik-egress.pcap`: Network capture of the server's egress traffic during the incident.

# Solve
 Question 1: The SOC flagged egress traffic that pay-api-03 has no reason to generate. Among the otherwise ordinary traffic, one flow uses an IP protocol that is neither TCP, UDP, nor ICMP. What is the IP protocol number of that flow?
 
First, we checked how many and each type of protocol by using `Statistics -> Protocol Hierarchy` 

![](Images/Screenshot%202026-12-17%20172434.png)

Look at that, we found some protocols. With `UDP`, we have `NTP` and `DNS`; With `TCP` we have `TLS`, `SSH` and `TCP`; In addition we also have `ICMP` and the last one is our answer - ESP.

> Encapsulating Security Payload (ESP) is a security protocol of IPsec that provides confidentiality, integrity, and authentication for data transmitted over a network. It encrypts the data being sent so that unauthorized users cannot read or modify it during transmission. It is widely used in Virtual Private Networks (VPNs) to ensure secure communication over an insecure network.

Answer: `ESP`

---

Question 2: How many packets of that protocol were recorded in the capture?

Just look at the Protocol Hierarchy again, we can see the answer in `Packets` column.

Answer: `6`

---

Question 3: Kernel version strings are shared by every host running the same package build. What is the unique build ID of the kernel binary running on pay-api-03?

With that question, we need to investigate the memory image. We all know this server is running linux so we will use linux's plugin to analyze it. To check the Kernel version, we used the `linux.vmcoreinfo.VMCoreInfo` to check it

```powershell
 python "$Env:Volatility3\vol.py" -f .\pay-api-03.mem linux.vmcoreinfo.VMCoreInfo
```

> VMCOREINFO is a special ELF note section. It contains various information from the kernel like structure size, page size, symbol values, field offsets, etc. These data are packed into an ELF note section and used by user-space tools like crash and makedumpfile to analyze a kernel’s memory layout.

![](Images/Screenshot%202026-12-17%20182513.png)

Answer: `b9829ea73789f000ed569201c859b14573984ef2`

---

Question 4: What KASLR offset was applied to the kernel image at boot?

>Kernel Address Space Layout Randomization, or KASLR, is a memory protection that randomises where the kernel and sometimes its modules are loaded in memory. By making addresses less predictable, it reduces the reliability of exploits that depend on fixed kernel locations.

Same with question 3, we can find it by using that plugin. And the answer will be find in `KERNELOFFSET` field.

![](Images/Pasted%20image%2020261217183815.png)

![](Images/Pasted%20image%2020261217183903.png)

Answer: `0x1c200000`

---

Question 5: Minutes before the exfiltration, a sudoers drop-in file was created that grants the payapp service account passwordless root execution. What is the full path of this file?

> The `sudoers` file is a configuration file located at `/etc/sudoers` on most Linux systems. It is used to define the rules that govern which users or groups can execute commands as the `root` user or another specified user. The file is read by the `sudo` command, which is a utility that allows a permitted user to execute a command with elevated privileges.
> A sudoers drop-in keeps a delegated privilege in its own file under _/etc/sudoers.d_ instead of mixing local rules into _/etc/sudoers_. That matters when a deployment user, service account, or admin group needs one narrow rule that can be reviewed, disabled, and backed out without editing the main policy file.

First, we tried to use the `linux.pagecache.Files` to  lists files from memory but it don't work. So we redirect to cmd history because the sudoers drop-in file can create via `bash`. To check it, we used the `linux.bash.Bash` plugin

```powershell
python "$Env:Volatility3\vol.py" -f pay-api-03.mem linux.bash.Bash
```

![](Images/Pasted%20image%2020261217211548.png)

In the bash history, we can see a command was executed

```bash
chmod 440 /etc/sudoers.d/payapp
```

 The attacker change the permissions for a file named `payapp` and it located in `/etc/sudoers.d/`, 440 means `r--r-----` permissions, and this is a necessary step if the attacker wants to execute it.

![](Images/Pasted%20image%2020261217213016.png)

Answer: `payapp`

---
Question 6: The host holds two ESP security associations that form a single hand-built tunnel with the attacker. What are the outbound SPI, the inbound SPI, and the reqid that binds them together?

> Encapsulating Security Payload (ESP) is a security protocol of IPsec that provides confidentiality, integrity, and authentication for data transmitted over a network. It encrypts the data being sent so that unauthorized users cannot read or modify it during transmission. It is widely used in Virtual Private Networks (VPNs) to ensure secure communication over an insecure network.
> 
> Security Parameter Index (SPI): Identifies the security association between sender and receiver so that the correct keys and algorithms are used for encryption and authentication.

Go back to the `pcapng` file, we used filter with keyword `esp` to list all `esp` protocol.

![](Images/Screenshot%202026-12-18%20001940.png)

Two machines `203.0.113.10` and `203.0.113.66` is communicating together. First, we used the `linux.ip.Addr` plugin to determine our server's ip

```powershell
 python "$Env:Volatility3\vol.py" -f .\pay-api-03.mem   linux.ip.Addr
```

![](Images/Pasted%20image%2020261218002456.png)

After determined our server's ip, we know that our server was transfered data outside, so our server is `outbound SPI` (send data) and the attacker's server is `inbound SPI` (receive data). Checking more detail at packets `1711` and `1712`, we can get two `SPI` which are  `0xbee395c6` and `0x30d8d4c4` one by one. With the `reqid`, we found it by using  the `linux.xfrm.XfrmShow` plugin.

```powershell
 python "$Env:Volatility3\vol.py" -f .\pay-api-03.mem   linux.xfrm.XfrmShow
```

> XFRM is the Linux kernel framework that applies and manages IPsec packet transformations, such as encryption, authentication, and policy-driven handling of traffic as it moves across network boundaries.

![](Images/Pasted%20image%2020261218004925.png)

Oh, we can also find the `SPI` by this plugin:)). Look at the highlight, the reqid is `1`

![](Images/Pasted%20image%2020261218005103.png)

Answer: `0xbee395c6, 0x30d8d4c4, 1`

---

Question 7: What is the kernel virtual address of the outbound (pay-api-03 to attacker) security association's xfrm_state structure, as reported by XFRM Inspector?

# References
* VMCOREINFO: [VMCOREINFO — The Linux Kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/kdump/vmcoreinfo.html)
* sudoers drop-in file: [Demystifying the Linux `sudoers` File: A Comprehensive Guide — linuxvox.com](https://linuxvox.com/blog/linux-sudoers-file/)
* sudoers drop-in file: [How to create a sudoers drop-in file](https://www.simplified.guide/sudo/sudoers-drop-in-create)
* Encapsulating Security Payload (ESP): [Encapsulating Security Payload - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/what-is-encapsulating-security-payload/)