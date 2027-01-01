# 09 — Troubleshooting Static Routes

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

Building on the Day 11 topology, one fault was deliberately introduced on each of the three routers. The objective is to find and fix the faults using a systematic troubleshooting method.

*All screenshots for this lab are available in the `images/day-11-2/` folder.*

## 2. Lab Objectives

- Verify end-to-end connectivity and identify symptoms.
- Inspect interfaces and routing tables.
- Find incorrect static routes and interface addresses.
- Correct the configuration.
- Validate connectivity after each fix.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and troubleshooting |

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

*Figure 1. See the `images/day-11-2/` folder.*

## 5. Network Addressing

| Network | Subnet | Interface Address |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | R1 G0/0: 192.168.10.254 |
| LAN 2 | 192.168.20.0/24 | R2 G0/0: 192.168.20.254 |
| LAN 3 | 192.168.30.0/24 | R3 G0/0: 192.168.30.254 |
| R1 – R2 | 10.0.12.0/30 | R1 G0/1: 10.0.12.1, R2 G0/1: 10.0.12.2 |
| R2 – R3 | 10.0.23.0/30 | R2 G0/2: 10.0.23.1, R3 G0/1: 10.0.23.2 |

## 6. Troubleshooting Method

| Step | Task | Command |
|---|---|---|
| 1 | Test connectivity | `ping`, `tracert` |
| 2 | Check interfaces and addresses | `show ip interface brief` |
| 3 | Check routing tables | `show ip route` |
| 4 | Correct the fault | `ip route`, `no ip route`, `ip address` |
| 5 | Retest | `ping` |

## 7. Initial Network State

| Test | Expected Symptom |
|---|---|
| PC1 to PC3 | Fails |
| PC1 to PC5 | Fails |
| PC5 to its gateway | Fails |

*Figure 2. Failed connectivity test. See the `images/day-11-2/` folder.*

## 8. Fault Analysis

| Router | Fault | Impact |
|---|---|---|
| R1 | Static route points to 192.168.3.0/24 instead of 192.168.30.0/24 | R1 has no route to LAN 3 |
| R2 | Route to 192.168.10.0/24 uses next hop 10.0.23.2 | Traffic to LAN 1 loops between R2 and R3 |
| R3 | G0/0 is configured as 192.168.33.254 | LAN 3 loses its gateway |

## 9. Resolution

| Router | Correction |
|---|---|
| R1 | Remove the wrong route and add 192.168.30.0/24 via 10.0.12.2 |
| R2 | Remove the wrong route and add 192.168.10.0/24 via 10.0.12.1 |
| R3 | Set G0/0 to 192.168.30.254/24 |

*Figures 3–5. Corrections on R1, R2, and R3. See the `images/day-11-2/` folder.*

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| PC5 to its gateway | Successful | [PASS / FAIL] |
| PC1 to PC3 | Successful | [PASS / FAIL] |
| PC1 to PC5 | Successful | [PASS / FAIL] |

*Figure 6. Final connectivity test. See the `images/day-11-2/` folder.*

## 11. Troubleshooting Reference

| Symptom | Possible Cause |
|---|---|
| Destination host unreachable | Missing route |
| TTL expired in transit | Routing loop |
| Gateway does not reply | Wrong interface address or link down |

## 12. What I Learned

This lab showed the value of checking a network step by step.

Key takeaways:

- An interface can be up and still have the wrong address.
- A route must have both the correct destination and next hop.
- Connectivity should be retested after each change.

## 13. Skills Practiced

- Static Route Troubleshooting
- Routing Table Analysis
- Interface Verification
- Root Cause Analysis
- ICMP Connectivity Testing
- Network Documentation

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)