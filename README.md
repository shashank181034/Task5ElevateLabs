# Wireshark Network Capture Analysis

## 📌 Overview
This analysis is based on the provided `capture.pcap` file, which was examined using **Wireshark** in Kali Linux.  
The goal was to review captured packets, identify communication patterns, and highlight any potentially suspicious activities.

---

## 🗂 File Details
- **File Name:** `capture.pcap`
- **Capture Duration:** 42.55 seconds
- **Total Packets:** 82
- **Average Packets/sec:** 1.9
- **Average Packet Size:** 101 bytes
- **Link Type:** Ethernet

---

## 📊 Protocol Hierarchy
| Protocol | % Packets | % Bytes | Bytes |
|----------|-----------|---------|-------|
| **Ethernet** | 100% | 15.5% | 1,286 |
| **IPv6** | 58.5% | 27.7% | 2,296 |
| └─ ICMPv6 | 58.5% | 31.8% | 2,632 |
| **IPv4** | 40.2% | 9.3% | 772 |
| └─ UDP | 6.1% | 8.0% | 665 |
| &nbsp;&nbsp;&nbsp;└─ SSDP (Simple Service Discovery Protocol) | 6.1% | 8.0% | 665 |
| └─ IGMP (Internet Group Management Protocol) | 34.1% | 6.8% | 560 |
| **ARP** | 1.2% | 0.3% | 28 |

---

## 🔍 Conversations Summary

### Ethernet
- 11 unique Ethernet address pairs
- Highest traffic: **bc:85:56:a5:d2:50 → 33:33:00:00:00:16** (2 KB transferred)

### IPv4
- Communication with **Multicast** addresses:
  - 192.168.**.*** → 239.255.255.250 (SSDP)
  - 192.168.**.*** → 224.0.0.22 (IGMP)
  - 192.168.**.* → 224.0.0.1 (IGMP)

### UDP
- Source: **192.168.**.***:58993**
- Destination: **239.255.255.250:1900** (SSDP)
- Duration: 11.88s  
- Transfer: 5 packets, 875 bytes

---

## ⚠️ Observations
- **SSDP (Simple Service Discovery Protocol)** traffic was detected — this is common for devices broadcasting their presence on the network (e.g., smart TVs, routers, IoT devices).
- No direct evidence of malicious traffic was found in this capture.
- Heavy use of **multicast addresses** (239.x.x.x and 224.x.x.x) for service discovery and group membership — typical in local networks but should be monitored if unexpected.

---

## 📷 Screenshots Captured
- Packet list view
- Protocol hierarchy view
- Conversations view (Ethernet, IPv4, UDP)
- File capture properties

---

## 🛡 Recommendations
1. **Monitor SSDP traffic** — frequent broadcasts can indicate device discovery abuse.
2. **Review connected devices** — verify all devices on the local network are authorized.
3. **Run extended captures** — 42 seconds may not be enough to detect anomalies.
4. **Enable logging & alerts** — configure IDS/IPS (e.g., Snort, Suricata) for real-time detection.

---

**Analyst:** MVS Shashank  
**Tool:** Wireshark on Kali Linux  
**Date:** August 2025
