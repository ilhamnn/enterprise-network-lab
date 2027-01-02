# 10 — VLSM & Static Routing

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to subnet the `172.20.10.0/24` network with VLSM according to each LAN's host requirement, then use static routing to connect all subnets across three routers.

*All screenshots for this lab are available in the `images/day-15/` folder.*

## 2. Lab Objectives

- Subnet a /24 network using VLSM.
- Assign the first usable address to each PC.
- Assign the last usable address to each router LAN interface.
- Configure point-to-point links and static routes.
- Verify routing tables.
- Test end-to-end connectivity.

## 3. Requirements

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 4 | End-user devices |
| Cisco 2960 Switch | 4 | LAN connectivity |
| Cisco 2911 Router | 3 | Routing between subnets |

### Host Requirements

| Network | Required Hosts |
|---|---:|
| LAN A | 90 |
| LAN B | 50 |
| LAN C | 25 |
| LAN D | 12 |
| R1 – R2 link | 2 |
| R2 – R3 link | 2 |

## 4. Network Topology

### Topology Diagram

```text
 LAN A ── R1 ────────── R2 ────────── R3 ── LAN D
          |             |
        LAN B         LAN C
```

*Each LAN consists of one switch and one PC. Figure 1. See the `images/day-15/` folder.*

### Physical Connectivity

| Source | Destination | Cable |
|---|---|---|
| R1 G0/0, G0/1 | SW1, SW2 | Straight-through |
| R2 G0/0 | SW3 | Straight-through |
| R3 G0/0 | SW4 | Straight-through |
| R1 G0/2 | R2 G0/2 | Crossover |
| R2 G0/1 | R3 G0/1 | Crossover |

## 5. Network Addressing

### VLSM Plan

| Network | Subnet | Mask | Usable Range | Broadcast |
|---|---|---|---|---|
| LAN A | 172.20.10.0/25 | 255.255.255.128 | .1 – .126 | .127 |
| LAN B | 172.20.10.128/26 | 255.255.255.192 | .129 – .190 | .191 |
| LAN C | 172.20.10.192/27 | 255.255.255.224 | .193 – .222 | .223 |
| LAN D | 172.20.10.224/28 | 255.255.255.240 | .225 – .238 | .239 |
| R1 – R2 | 172.20.10.240/30 | 255.255.255.252 | .241 – .242 | .243 |
| R2 – R3 | 172.20.10.244/30 | 255.255.255.252 | .245 – .246 | .247 |

### Device Addresses

| Device | IP Address | Gateway |
|---|---|---|
| PC1 (LAN A) | 172.20.10.1 | 172.20.10.126 |
| PC2 (LAN B) | 172.20.10.129 | 172.20.10.190 |
| PC3 (LAN C) | 172.20.10.193 | 172.20.10.222 |
| PC4 (LAN D) | 172.20.10.225 | 172.20.10.238 |
| R1 G0/2 / R2 G0/2 | 172.20.10.241 / .242 | — |
| R2 G0/1 / R3 G0/1 | 172.20.10.245 / .246 | — |

## 6. Implementation

| Step | Task | Action or Command |
|---|---|---|
| 1 | Plan the subnets, largest first | VLSM table |
| 2 | Configure router interfaces | `ip address`, `no shutdown` |
| 3 | Configure the PCs | Desktop → IP Configuration |
| 4 | Test each local gateway | `ping` |
| 5 | Configure static routes | `ip route` |
| 6 | Save the configuration | `write memory` |

## 7. Static Route Design

| Router | Destination Networks | Next Hop |
|---|---|---|
| R1 | 172.20.10.192/27, .224/28, .244/30 | 172.20.10.242 |
| R2 | 172.20.10.0/25, .128/26 | 172.20.10.241 |
| R2 | 172.20.10.224/28 | 172.20.10.246 |
| R3 | 172.20.10.0/25, .128/26, .192/27, .240/30 | 172.20.10.245 |

## 8. VLSM Analysis

Subnets are allocated from the largest requirement to the smallest so that they do not overlap. Each subnet provides 2^h − 2 usable addresses, where h is the number of host bits. One usable address in every LAN is taken by the router gateway.

## 9. Routing Table Analysis

`show ip route` should list connected (C), local (L), and static (S) routes with different mask lengths under the same major network.

*Figure 2. Routing table on R2. See the `images/day-15/` folder.*

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| Each PC to its gateway | Successful | [PASS / FAIL] |
| PC1 to PC2 | Successful | [PASS / FAIL] |
| PC1 to PC3 | Successful | [PASS / FAIL] |
| PC1 to PC4 | Successful | [PASS / FAIL] |

*Figures 3–4. Connectivity tests. See the `images/day-15/` folder.*

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| `Bad mask` or overlap message | Wrong mask or network address | Compare with the VLSM table |
| PC cannot reach its gateway | Wrong IP or mask | Verify IP Configuration |
| Remote LAN unreachable | Missing or incorrect route | Check `show ip route` on every router |

## 12. What I Learned

This lab showed how VLSM uses address space efficiently.

Key takeaways:

- Subnet size should follow the number of hosts required.
- Static routes must use the correct mask for each subnet.
- Routes are needed in both directions.

## 13. Skills Practiced

- VLSM and IPv4 Subnetting
- Static Routing
- Router Interface Configuration
- Routing Table Verification
- End-to-End Connectivity Testing

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)