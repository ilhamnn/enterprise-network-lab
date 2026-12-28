07 — Interface Configuration & Device Management

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to manage router and switch interfaces by configuring speed and duplex, adding descriptions, verifying interface status, and disabling unused ports.

*All screenshots for this lab are available in the `images/day-09/` folder.*

## 2. Lab Objectives

- Configure hostnames and IPv4 addressing.
- Configure interface speed and duplex.
- Add interface descriptions.
- Verify interface status.
- Disable unused switch ports.
- Test network connectivity.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and configuration |

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 4 | End-user devices |
| Server | 1 | Internal server |
| Cisco 2960 Switch | 3 | One distribution and two access switches |
| Cisco 2911 Router | 1 | Default gateway |

## 4. Network Topology

### Topology Diagram

```text
                    R1
                    |
          SRV1 ─── SW1
                  /   \
               SW2     SW3
              /   \   /   \
            PC1  PC2 PC3  PC4
```

*Figure 1. See the `images/day-09/` folder.*

### Physical Connectivity

| Source | Destination | Speed / Duplex | Cable |
|---|---|---|---|
| R1 G0/0 | SW1 G0/1 | 1000 / Full | Straight-through |
| SW1 G0/2 | SW2 G0/1 | 1000 / Full | Crossover |
| SW1 Fa0/24 | SW3 Fa0/24 | 100 / Full | Crossover |
| SW1 Fa0/1 | SRV1 | Auto | Straight-through |
| SW2 Fa0/1, Fa0/2 | PC1, PC2 | Auto | Straight-through |
| SW3 Fa0/1, Fa0/2 | PC3, PC4 | Auto | Straight-through |

## 5. Network Addressing

| Device | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| R1 G0/0 | 192.168.50.254 | 255.255.255.0 | — |
| SRV1 | 192.168.50.10 | 255.255.255.0 | 192.168.50.254 |
| PC1 | 192.168.50.1 | 255.255.255.0 | 192.168.50.254 |
| PC2 | 192.168.50.2 | 255.255.255.0 | 192.168.50.254 |
| PC3 | 192.168.50.3 | 255.255.255.0 | 192.168.50.254 |
| PC4 | 192.168.50.4 | 255.255.255.0 | 192.168.50.254 |

## 6. Implementation

| Step | Task | Action or Command |
|---|---|---|
| 1 | Set hostnames | `hostname R1`, `SW1`, `SW2`, `SW3` |
| 2 | Configure the gateway interface | `ip address`, `no shutdown` |
| 3 | Configure end devices | Desktop → IP Configuration |
| 4 | Set speed and duplex | `speed`, `duplex full` |
| 5 | Document the links | `description` |
| 6 | Disable unused ports | `interface range`, `shutdown` |
| 7 | Save the configuration | `write memory` |

## 7. Speed and Duplex

Both ends of a link must use matching speed and duplex settings. A speed mismatch can bring the link down, while a duplex mismatch can cause collisions and poor performance. Auto-negotiation is kept on ports connected to end devices.

## 8. Unused Interfaces

| Switch | Disabled Ports |
|---|---|
| SW1 | Fa0/2 – Fa0/23 |
| SW2 | Fa0/3 – Fa0/24, G0/2 |
| SW3 | Fa0/3 – Fa0/23, G0/1 – G0/2 |

Disabling unused ports prevents unauthorized connections and reduces accidental misconfiguration.

## 9. Interface Documentation

Descriptions such as `TO-R1`, `TO-SW2`, or `PC1` identify what is connected to each port and make troubleshooting faster.

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| Used interfaces | Up / connected | [PASS / FAIL] |
| Unused interfaces | Disabled | [PASS / FAIL] |
| Speed and duplex on uplinks | Match the connectivity table | [PASS / FAIL] |
| PC1 to gateway | Successful | [PASS / FAIL] |
| PC1 to PC3 and SRV1 | Successful | [PASS / FAIL] |

Verification commands: `show ip interface brief` and `show interfaces status`.

*Figures 2–4. Interface status and connectivity tests. See the `images/day-09/` folder.*

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Uplink goes down | Speed mismatch | Match both ends |
| Interface is disabled | Port was shut down | Apply `no shutdown` |
| PC cannot reach the gateway | Wrong IP settings | Compare with the addressing table |

## 12. What I Learned

This lab showed that managing interfaces is more than assigning IP addresses.

Key takeaways:

- Speed and duplex must match on both ends of a link.
- Descriptions make physical connections easier to identify.
- Unused ports should be disabled.

## 13. Skills Practiced

- Interface Configuration
- Speed and Duplex Configuration
- Interface Documentation
- Interface Verification
- Basic Port Security Practices
- Device Management

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)