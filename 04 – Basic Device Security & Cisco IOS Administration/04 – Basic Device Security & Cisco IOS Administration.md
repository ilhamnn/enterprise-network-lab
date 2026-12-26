# Day 04 — Basic Device Security & Cisco IOS Administration

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to understand how network devices are secured using fundamental Cisco IOS configurations, including hostnames, privileged EXEC passwords, password encryption, and configuration management.

The topology is simple, but these concepts form the foundation for SSH, AAA, TACACS+, RADIUS, and device hardening.

*All screenshots for this lab are available in the `images/` folder.*

## 2. Lab Objectives

- Configure device hostnames.
- Protect Privileged EXEC mode.
- Understand the difference between `enable password` and `enable secret`.
- Enable password encryption.
- Verify the security configuration.
- Save the configuration to startup memory.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and device configuration |

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 3 | End-user devices |
| Cisco 2960 Switch | 2 | LAN connectivity |
| Cisco 2911 Router | 1 | Network gateway device |

### Network Components

- Ethernet connections.
- Cisco IOS Command Line Interface.

## 4. Network Topology

### Topology Diagram

```text
PC1 ──┐
      SW1 ──── R1
PC2 ──┘ │
        SW2 ──── PC3
```

*Figure 1. See the `images/` folder.*

### Device Inventory

| Device Name | Device Type | Function |
|---|---|---|
| PC1, PC2, PC3 | End Device | End-user devices |
| SW1, SW2 | Switch | Secured infrastructure devices |
| R1 | Router | Secured infrastructure device |

### Physical Connectivity

| Source Device | Destination Device | Connection |
|---|---|---|
| PC1 | SW1 (Fa0/1) | Ethernet |
| PC2 | SW1 (Fa0/2) | Ethernet |
| PC3 | SW2 (Fa0/1) | Ethernet |
| SW1 (G0/1) | R1 (G0/0) | Ethernet |
| SW1 (G0/2) | SW2 (G0/1) | Ethernet (crossover) |

## 5. Network Addressing

IP addressing is not required for this lab. All configuration is performed through the device CLI, and the focus is on administrative access security.

## 6. Implementation

The same steps are applied to R1, SW1, and SW2.

| Step | Task | Command | Screenshot |
|---|---|---|---|
| 1 | Set the hostname | `hostname R1` / `SW1` / `SW2` | Figure 2 |
| 2 | Set the enable password | `enable password CCNA` | Figure 3 |
| 3 | Review the configuration | `show running-config` | Figure 4 |
| 4 | Encrypt stored passwords | `service password-encryption` | Figure 5 |
| 5 | Set the enable secret | `enable secret Cisco` | Figure 6 |
| 6 | Save the configuration | `write memory` | Figure 7 |

*The passwords above are lab examples only and must not be used on real devices.*

## 7. Security Concepts

| Feature | Description |
|---|---|
| Enable Password | Protects Privileged EXEC mode, but is stored in plain text by default. |
| Enable Secret | Protects Privileged EXEC mode, is stored as a hash, and overrides the enable password. |
| Service Password Encryption | Obscures plain-text passwords in the configuration. |

## 8. Password Protection Analysis

| Condition | Appearance in `show running-config` |
|---|---|
| Enable password only | Readable plain text |
| After password encryption | Type 7 string |
| Enable secret | Hashed value (typically Type 5 in Packet Tracer) |

Type 7 encryption is weak and can easily be reversed. It only prevents casual viewing, so `enable secret` should be used to protect administrative access.

## 9. Configuration Management

| Configuration | Location | Behavior After Reboot |
|---|---|---|
| Running configuration | RAM | Lost |
| Startup configuration | NVRAM | Retained |

`write memory` or `copy running-config startup-config` copies the running configuration to the startup configuration.

## 10. Verification

| Test | Expected Result | Actual Result |
|---|---|---|
| Hostname changed | R1, SW1, and SW2 appear in the prompt | [PASS / FAIL] |
| Enter Privileged EXEC with the enable secret | Access granted | [PASS / FAIL] |
| Enter Privileged EXEC with the enable password | Access denied | [PASS / FAIL] |
| Passwords in running configuration | Not shown in plain text | [PASS / FAIL] |
| Configuration after reload | Retained | [PASS / FAIL] |

*Figure 8. Final running configuration. See the `images/` folder.*

## 11. Troubleshooting

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Enable password is rejected | Enable secret takes priority | Use the enable secret |
| Configuration lost after reboot | Configuration not saved | Run `write memory` |
| Command is rejected | Wrong CLI mode | Enter global configuration mode |

## 12. What I Learned

This lab introduced the basic practices for protecting administrative access on Cisco devices.

Key takeaways:

- `enable secret` is safer than `enable password`.
- Password encryption with Type 7 is not strong protection.
- Changes must be saved to survive a reboot.
- The same security standard should be applied to all network devices.

## 13. Skills Practiced

- Cisco IOS Navigation
- Router and Switch Administration
- Password Security
- Device Hardening Fundamentals
- Configuration Verification
- Startup Configuration Management

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals