# 08 — Configuring Static Routes

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to configure static routing across three routers so that three separate LANs can communicate with each other.

*All screenshots for this lab are available in the `images/day-11/` folder.*

## 2. Lab Objectives

- Configure router hostnames and IPv4 addresses.
- Use /30 subnets for router-to-router links.
- Configure static routes.
- Verify interface status and routing tables.
- Test end-to-end connectivity.
- Troubleshoot routing issues.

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
| Cisco 2911 Router | 3 | Routing between networks |

## 4. Network Topology

### Topology Diagram

```text
     R1 ─────────── R2 ─────────── R3
     |              |              |
    SW1            SW2            SW3
   /   \          /   \          /   \
 PC1   PC2      PC3   PC4      PC5   PC6
```

*Figure 1. See the `images/day-11/` folder.*

### Physical Connectivity

| Source | Destination | Cable |
|---|---|---|
| R1 G0/1 | R2 G0/1 | Crossover |
| R2 G0/2 | R3 G0/1 | Crossover |
| R1 G0/0, R2 G0/0, R3 G0/0 | SW1, SW2, SW3 G0/1 | Straight-through |
| PCs Fa0 | Switch Fa0/1, Fa0/2 | Straight-through |

## 5. Network Addressing

| Network | Subnet | Interface Address |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | R1 G0/0: 192.168.10.254 |
| LAN 2 | 192.168.20.0/24 | R2 G0/0: 192.168.20.254 |
| LAN 3 | 192.168.30.0/24 | R3 G0/0: 192.168.30.254 |
| R1 – R2 | 10.0.12.0/30 | R1: 10.0.12.1, R2: 10.0.12.2 |
| R2 – R3 | 10.0.23.0/30 | R2: 10.0.23.1, R3: 10.0.23.2 |

| Device | IP Address | Gateway |
|---|---|---|
| PC1, PC2 | 192.168.10.1, 192.168.10.2 | 192.168.10.254 |
| PC3, PC4 | 192.168.20.1, 192.168.20.2 | 192.168.20.254 |
| PC5, PC6 | 192.168.30.1, 192.168.30.2 | 192.168.30.254 |

All PCs use the subnet mask 255.255.255.0.

## 6. Implementation

| Step | Task | Action or Command |
|---|---|---|
| 1 | Configure router interfaces | `ip address`, `no shutdown` |
| 2 | Configure end devices | Desktop → IP Configuration |
| 3 | Add static routes | `ip route <network> <mask> <next-hop>` |
| 4 | Verify routing | `show ip route` |
| 5 | Save the configuration | `write memory` |

## 7. Static Route Design

| Router | Destination Network | Next Hop |
|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 |
| R1 | 192.168.30.0/24 | 10.0.12.2 |
| R1 | 10.0.23.0/30 | 10.0.12.2 |
| R2 | 192.168.10.0/24 | 10.0.12.1 |
| R2 | 192.168.30.0/24 | 10.0.23.2 |
| R3 | 192.168.10.0/24 | 10.0.23.1 |
| R3 | 192.168.20.0/24 | 10.0.23.1 |
| R3 | 10.0.12.0/30 | 10.0.23.1 |

Routing is required in both directions. A ping fails if the destination has no route back to the source.

## 8. Routing Table Analysis

| Code | Meaning |
|---|---|
| C | Directly connected network |
| L | Local interface address |
| S | Static route |

*Figure 2. Routing table on R2. See the `images/day-11/` folder.*

## 9. Packet Forwarding

Traffic from PC1 to PC5 passes through R1, R2, and R3. At each hop the source and destination IP addresses stay the same, while the source and destination MAC addresses change.

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| All router interfaces | Up / up | [PASS / FAIL] |
| Static routes in routing tables | Marked with S | [PASS / FAIL] |
| PC1 to PC3 | Successful | [PASS / FAIL] |
| PC1 to PC5 | Successful | [PASS / FAIL] |
| PC3 to PC6 | Successful | [PASS / FAIL] |

*Figures 3–4. Connectivity and path tests. See the `images/day-11/` folder.*

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Destination host unreachable | Missing route | Check `show ip route` |
| Request timed out | Missing return route | Check routes on the destination side |
| Route not in the table | Next hop unreachable or interface down | Check `show ip interface brief` |
| PC cannot reach other LANs | Wrong default gateway | Verify IP Configuration |

## 12. What I Learned

This lab showed how routers reach networks that are not directly connected.

Key takeaways:

- Each router needs a route to every remote network it must reach.
- The next hop is the neighboring router's interface address.
- Return routes are as important as forward routes.

## 13. Skills Practiced

- Static Routing
- IPv4 Addressing and /30 Subnets
- Router Configuration
- Routing Table Analysis
- End-to-End Connectivity Testing
- Network Troubleshooting

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)