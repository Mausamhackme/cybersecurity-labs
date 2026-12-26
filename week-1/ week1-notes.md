# Week 1 Lab Notes: Linux & Networking Basics

**Date:** December 25, 2026  
**Tools Used:** UTM, Ubuntu, Kali Linux, Nmap, Wireshark  

---

## 1. Lab Environment Setup
* **Ubuntu IP Address:** `192.168.64.X` *(replace with your actual IP)*
* **Kali Linux IP Address:** `192.168.64.Y`
* **Network Mode:** UTM Shared Network

---

## 2. Essential Linux Commands Learned
Use single backticks for inline commands, or triple backticks for blocks of terminal output:

* `pwd` — Print working directory (shows where I am).
* `ls -la` — List all files, including hidden ones, with permissions.
* `ip a` — Check network interfaces and IP addresses.

```bash
# Example terminal command and output
mkdir cyber_lab
cd cyber_lab
```

---

## 3. Nmap Scan & Wireshark Capture
**Goal:** Scan the Ubuntu VM from Kali and capture the packets in Wireshark.

**Command Run:**
```bash
nmap -sV 192.168.64.X
```

**Observations:**
* Write what open ports or services you discovered here.
* Note what protocol colors or packet types appeared in Wireshark (e.g., TCP SYN packets).

**Evidence Screenshot:**
![Wireshark Nmap Capture](../images/week1-wireshark-scan.png)
