# 06 — IPv4 Address Configuration & Router Interface Setup

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to configure IPv4 addressing on a router and end devices, then verify end-to-end connectivity between three separate LANs connected through a single Cisco 2911 router.

*All screenshots for this lab are available in the `images/day-08/` folder.*

## 2. Lab Objectives

- Configure the router hostname.
- Configure IPv4 addresses and descriptions on router interfaces.
- Enable interfaces using `no shutdown`.
- Configure IPv4 addresses and default gateways on end devices.
- Verify interface status.
- Save the running configuration.
- Test end-to-end connectivity using ping.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and configuration |

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 6 | End-user devices |
| Cisco 2960 Switch | 3 | LAN connectivity |
| Cisco 2911 Router | 1 | Gateway between LANs |

## 4. Network Topology

### Topology Diagram

```text
PC1, PC2 ── SW1 ── (G0/0) R1 (G0/1) ── SW2 ── PC3, PC4
                          (G0/2)
                             |
                            SW3
                             |
                          PC5, PC6
```

*Figure 1. See the `images/day-08/` folder.*

### Physical Connectivity

| Source Device | Destination Device | Connection |
|---|---|---|
| PC1, PC2 | SW1 (Fa0/1, Fa0/2) | Straight-through |
| PC3, PC4 | SW2 (Fa0/1, Fa0/2) | Straight-through |
| PC5, PC6 | SW3 (Fa0/1, Fa0/2) | Straight-through |
| SW1 (G0/1) | R1 (G0/0) | Straight-through |
| SW2 (G0/1) | R1 (G0/1) | Straight-through |
| SW3 (G0/1) | R1 (G0/2) | Straight-through |

## 5. Network Addressing

| Network | Subnet | R1 Interface | Gateway |
|---|---|---|---|
| LAN A | 10.0.0.0/8 | G0/0 | 10.255.255.254 |
| LAN B | 172.16.0.0/16 | G0/1 | 172.16.255.254 |
| LAN C | 192.168.30.0/24 | G0/2 | 192.168.30.254 |

| Device | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| PC1 | 10.0.0.1 | 255.0.0.0 | 10.255.255.254 |
| PC2 | 10.0.0.2 | 255.0.0.0 | 10.255.255.254 |
| PC3 | 172.16.0.1 | 255.255.0.0 | 172.16.255.254 |
| PC4 | 172.16.0.2 | 255.255.0.0 | 172.16.255.254 |
| PC5 | 192.168.30.1 | 255.255.255.0 | 192.168.30.254 |
| PC6 | 192.168.30.2 | 255.255.255.0 | 192.168.30.254 |

## 6. Implementation

| Step | Task | Action or Command |
|---|---|---|
| 1 | Set the router hostname | `hostname R1` |
| 2 | Check the initial interface status | `show ip interface brief` |
| 3 | Configure each interface | `ip address`, `description`, `no shutdown` |
| 4 | Save the configuration | `copy running-config startup-config` |
| 5 | Configure the PCs | Desktop → IP Configuration |

## 7. Inter-Network Communication

Each PC sends traffic for another network to its default gateway. R1 is directly connected to all three networks, so it can forward packets between them without any static or dynamic routing.

## 8. Interface Analysis

| Condition | Status / Protocol |
|---|---|
| Before configuration | Administratively down / down |
| After `no shutdown` with an active link | Up / up |

Router interfaces are shut down by default, unlike most switch ports.

## 9. Configuration Management

The running configuration is stored in RAM and is lost after a reboot. Saving it to the startup configuration in NVRAM keeps the settings.

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| Interfaces G0/0 – G0/2 | Up / up | [PASS / FAIL] |
| Each PC to its gateway | Successful | [PASS / FAIL] |
| PC1 to PC3 | Successful | [PASS / FAIL] |
| PC1 to PC5 | Successful | [PASS / FAIL] |
| PC3 to PC6 | Successful | [PASS / FAIL] |

*Figures 2–4. Interface status and connectivity tests. See the `images/day-08/` folder.*

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Interface is down | `no shutdown` not applied or cable missing | Check the interface and cabling |
| PC cannot reach other networks | Wrong or missing gateway | Verify IP Configuration |
| PC cannot reach its gateway | Wrong IP address or subnet mask | Compare with the addressing table |
| First ping times out | ARP resolution | Ping again |

## 12. What I Learned

This lab helped me understand how a router connects different IPv4 networks.

Key takeaways:

- Each router interface belongs to a different network.
- The router interface address is the default gateway for its LAN.
- IP address, subnet mask, and gateway must all be correct for communication.

## 13. Skills Practiced

- IPv4 Address Configuration
- Router Interface Configuration
- Default Gateway Configuration
- Interface Verification
- ICMP Connectivity Testing
- Configuration Management

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)