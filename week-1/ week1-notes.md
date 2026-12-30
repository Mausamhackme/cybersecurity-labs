# Week 1 Lab Notes: Linux & Networking Basics

**Date:** December 25, 2026  
**Tools Used:** UTM, macOS, Kali Linux, Nmap, Wireshark  

---

## 1. Lab Environment Setup
* **macOS Host IP Address:** `192.168.64.1`
* **Kali Linux IP Address:** `192.168.64.3`
* **Network Mode:** UTM Shared Network (`192.168.64.0/24` subnet)

---

## 2. Essential Linux Commands Learned
* `pwd` — Print working directory (shows where I am).
* `ls -la` — List all files, including hidden ones, with permissions.
* `ip a` — Check network interfaces and IP addresses.
* `hostname -I` — Display the system's active IP address quickly.

---

## 3. Nmap Scan & Wireshark Capture
**Goal:** Discover active hosts on the local subnet, scan the macOS host from Kali, and capture the traffic in Wireshark.

**Commands Run:**
```bash
nmap -sn 192.168.64.0/24
nmap -sV 192.168.64.1
```

**Observations:**
* **Reconnaissance (Attacker View):** Used `nmap -sn 192.168.64.0/24` to discover active hosts on the `/24` subnet, then ran `nmap -sV 192.168.64.1` against the macOS host and identified three open TCP ports: **53** (DNS), **5000** (AirPlay/UPnP), and **7000** (Apple AirTunes).
* **Packet Analysis (Defender View):** Monitored Kali's `eth0` network interface in Wireshark during the scan (capturing 2,707+ packets), observing rapid outbound TCP `[SYN]` probes from `192.168.64.3` followed by red TCP `[RST, ACK]` rejections from `192.168.64.1` on closed ports.

**Evidence Screenshot:**
![Wireshark Nmap Capture](../images/refused-port.png)
## Vulnerability Management: Nessus Essentials Lab Setup

- *Scanner:* Tenable Nessus Essentials (macOS host)
- *Target:* Kali Linux VM (192.168.64.3)
- *Scan Type:* Basic Network Scan (Auth: Fail — unauthenticated external scan)
- *Results:* 1 Medium finding (Plugin #10114 — ICMP Timestamp Request Remote Date Disclosure) and 3 Info findings

![Nessus Unauthenticated Scan](../images/nessus-unauthenticated-list.png)
![kali_lab_check_plugin](../images/kali_lab_check_plugin.png)
