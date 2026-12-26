# 05 — Ethernet LAN Switching & MAC Address Tables

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to understand how switches learn MAC addresses, forward frames, flood unknown traffic, and update their MAC address tables. The lab uses six PCs connected across three switches, so frames can be traced through several hops.

*All screenshots for this lab are available in the `images/` folder.*

## 2. Lab Objectives

- Observe Ethernet switching behavior.
- Generate traffic using ICMP ping.
- Analyze ARP and ICMP traffic in Simulation Mode.
- Understand how switches learn MAC addresses.
- View and clear dynamic MAC address entries.
- Observe how unknown traffic is flooded.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and packet analysis |

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 6 | End-user devices |
| Cisco 2960 Switch | 3 | LAN connectivity |

### Network Components

- Ethernet connections.
- IPv4 addressing.
- Cisco Packet Tracer Simulation Mode.

## 4. Network Topology

### Topology Diagram

```text
PC1 ─┐          PC3 ─┐          PC5 ─┐
     SW1 ─────────── SW2 ─────────── SW3
PC2 ─┘          PC4 ─┘          PC6 ─┘
```

*Figure 1. See the `images/` folder.*

### Device Inventory

| Device Name | Device Type | Function |
|---|---|---|
| PC1 – PC6 | End Device | Traffic source and destination |
| SW1, SW3 | Switch | Edge connectivity |
| SW2 | Switch | Edge and transit connectivity |

### Physical Connectivity

| Source Device | Destination Device | Connection |
|---|---|---|
| PC1, PC2 | SW1 (Fa0/1, Fa0/2) | Straight-through |
| PC3, PC4 | SW2 (Fa0/1, Fa0/2) | Straight-through |
| PC5, PC6 | SW3 (Fa0/1, Fa0/2) | Straight-through |
| SW1 (G0/1) | SW2 (G0/1) | Crossover |
| SW2 (G0/2) | SW3 (G0/1) | Crossover |

## 5. Network Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.1 | 255.255.255.0 |
| PC2 | 192.168.1.2 | 255.255.255.0 |
| PC3 | 192.168.1.3 | 255.255.255.0 |
| PC4 | 192.168.1.4 | 255.255.255.0 |
| PC5 | 192.168.1.5 | 255.255.255.0 |
| PC6 | 192.168.1.6 | 255.255.255.0 |

All devices are in the same broadcast domain, so no default gateway is required.

## 6. Implementation

| Step | Task | Action or Command |
|---|---|---|
| 1 | Assign IP addresses | Desktop → IP Configuration on each PC |
| 2 | Generate traffic | `ping 192.168.1.5` from PC1 |
| 3 | View learned addresses | `show mac address-table` on each switch |
| 4 | Clear learned addresses | `clear mac address-table dynamic` on each switch |
| 5 | Observe flooding | Ping again in Simulation Mode |

## 7. Switching Process

PC1 does not initially know the MAC address of PC5, so it sends an ARP request as a broadcast (`FFFF.FFFF.FFFF`). Each switch floods the frame out all ports except the one it arrived on. PC5 replies with its MAC address, and the ICMP traffic follows.

| Condition | Switch Behavior |
|---|---|
| Broadcast frame | Flooded |
| Unknown unicast | Flooded |
| Known unicast | Forwarded out the learned port only |

*Figure 2. ARP and ICMP traffic in Simulation Mode. See the `images/` folder.*

## 8. MAC Address Table Analysis

Switches learn addresses from the **source** MAC address of incoming frames. After the ping from PC1 to PC5, the expected entries are:

| Switch | PC1 MAC learned on | PC5 MAC learned on |
|---|---|---|
| SW1 | Fa0/1 | G0/1 |
| SW2 | G0/1 | G0/2 |
| SW3 | G0/1 | Fa0/1 |

The table may also show MAC addresses belonging to neighboring switch ports.

*Figure 3. MAC address tables. See the `images/` folder.*

## 9. Clearing the MAC Address Table

After the dynamic entries are cleared, the switches no longer know where each PC is located. PC1 may still hold PC5's address in its ARP cache, so the next frame is sent as unicast and flooded until the switches learn the addresses again.

*Figure 4. MAC address table after clearing. See the `images/` folder.*

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| PC1 ping to PC5 | Successful | [PASS / FAIL] |
| Dynamic entries on all switches | Present after ping | [PASS / FAIL] |
| Clear dynamic entries | PC entries removed | [PASS / FAIL] |
| Ping after clearing | Successful, entries relearned | [PASS / FAIL] |

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Ping fails | Wrong IP address or mask | Check each PC's configuration |
| Link is down | Wrong cable or port | Check cabling and interface status |
| Link stays amber | Spanning Tree still converging | Wait about 30–50 seconds |
| MAC table is empty | No traffic or entries aged out | Generate traffic again |

## 12. What I Learned

This lab helped me understand how switches build and maintain MAC address tables.

Key takeaways:

- Switches learn from source addresses and forward based on destination addresses.
- Broadcast and unknown unicast frames are flooded.
- One port can be associated with several MAC addresses when it connects to another switch.

## 13. Skills Practiced

- Ethernet LAN Switching
- MAC Address Table Analysis
- ARP and ICMP Traffic Observation
- Packet Tracer Simulation Mode
- Basic Layer 2 Troubleshooting

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)