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

![](Screenshot%202026-12-17%20172434.png)

Look at that, we found some protocols. With `UDP`, we have `NTP` and `DNS`; With `TCP` we have `TLS`, `SSH` and `TCP`; In addition we also have `ICMP` and the  final one is our answer - ESP.
Answer: `ESP`

---
Question 2: How many packets of that protocol were recorded in the capture?

Just look at the Protocol Hierarchy again, we can see the answer in `Packets` column.
Answer: `6`

---
Question 3: Kernel version strings are shared by every host running the same package build. What is the unique build ID of the kernel binary running on pay-api-03?

With that question, we need to investigate the memory image. We all know this server is running linux so we will use linux's plugin to analyze it. To check the Kernel version, we used the `linux.vmcoreinfo.VMCoreInfo` to check it

> VMCOREINFO is a special ELF note section. It contains various information from the kernel like structure size, page size, symbol values, field offsets, etc. These data are packed into an ELF note section and used by user-space tools like crash and makedumpfile to analyze a kernel’s memory layout.

