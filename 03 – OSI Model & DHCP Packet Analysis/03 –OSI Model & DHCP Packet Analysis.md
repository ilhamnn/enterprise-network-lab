# Day 03 — OSI Model & DHCP Packet Analysis

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to understand how network communication works through the OSI Model by analyzing DHCP packet transmission between a client and a DHCP server.

Instead of memorizing the seven OSI layers, this lab focuses on observing packet encapsulation, examining protocol headers, and understanding how each layer contributes to network communication.

The analysis uses Cisco Packet Tracer Simulation Mode to inspect DHCP messages and identify the information carried across different network layers.

## 2. Lab Objectives

- Understand the seven layers of the OSI Model.
- Observe packet encapsulation and decapsulation.
- Analyze DHCP communication between a client and server.
- Identify Ethernet, IPv4, UDP, and DHCP information.
- Understand broadcast communication during DHCP discovery.
- Analyze source and destination addressing.
- Observe the DHCP DORA process.
- Understand the relationship between network protocols and OSI layers.

## 3. Requirements

### Software

| Software | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and packet analysis |

### Network Devices

| Device | Quantity | Purpose |
|---|---:|---|
| PC | 1 | DHCP client |
| Switch | 2 | LAN connectivity |
| Router | 2 | Inter-network routing |
| Server | 1 | DHCP server |

### Network Components

- Ethernet connections.
- IPv4 addressing.
- DHCP service.
- Cisco Packet Tracer Simulation Mode.

## 4. Network Topology

### Topology Diagram

<!-- Add topology screenshot here -->

*Figure 1. DHCP analysis topology simulated in Cisco Packet Tracer.*

### Device Inventory

| Device Name | Device Type | Function |
|---|---|---|
| PC1 | End Device | DHCP client |
| SW1 | Switch | Client-side connectivity |
| SW2 | Switch | Server-side connectivity |
| R1 | Router | Client-side gateway |
| R2 | Router | Server-side gateway |
| SRV1 | Server | DHCP server |

### Physical Connectivity

| Source Device | Destination Device | Connection |
|---|---|---|
| PC1 | SW1 | Ethernet |
| SW1 | R1 | Ethernet |
| R1 | R2 | WAN connection |
| R2 | SW2 | Ethernet |
| SW2 | SRV1 | Ethernet |

*Note: Physical interface numbers and cable types should be documented according to the actual Packet Tracer topology.*

## 5. Network Addressing

| Item | Address | Description |
|---|---|---|
| Local Network | 192.168.1.0/24 | Client LAN |
| R1 Interface | 192.168.1.1/24 | Client default gateway |
| DHCP Server (SRV1) | 192.168.1.100/24 | DHCP server |
| WAN Network | 10.0.0.0/24 | Inter-router network |

*Note: The WAN interface addresses, server-side LAN addressing, and DHCP pool configuration must be recorded from the actual lab configuration.*

## 6. Implementation

### Step 1 — Configure DHCP Server

Open the Server device and navigate to:

`Services → DHCP`

Configure the DHCP service with the appropriate network parameters.

| Parameter | Value |
|---|---|
| DHCP Service | ON |
| Pool Name | LAN_POOL |
| Default Gateway | 192.168.1.1 |
| DNS Server | [Configured DNS] |
| Start IP Address | [Configured Starting IP] |
| Subnet Mask | 255.255.255.0 |
| Maximum Users | [Configured Maximum Users] |

<!-- Add DHCP server configuration screenshot here -->

*Figure 2. DHCP service configuration on SRV1.*

### Step 2 — Configure DHCP Client

Open PC1 and navigate to:

`Desktop → IP Configuration`

Select DHCP to request network configuration automatically.

<!-- Add DHCP client screenshot here -->

*Figure 3. PC1 requesting an IP address through DHCP.*

### Step 3 — Generate DHCP Traffic

Switch Cisco Packet Tracer from Realtime Mode to Simulation Mode.

Configure the event filters to display DHCP traffic.

Generate a DHCP request from PC1 to observe the initial DHCP communication.

### Step 4 — Capture DHCP Packets

Use the Simulation Event List to inspect the DHCP packets.

Select the DHCP Discover event and open its PDU Information.

Examine the packet details across the OSI Model and the inbound/outbound PDU information.

<!-- Add DHCP Discover PDU screenshot here -->

*Figure 4. DHCP Discover packet inspection in Simulation Mode.*

## 7. DHCP Communication Process

DHCP uses a four-step process commonly known as DORA.

| Process | Description |
|---|---|
| Discover | Client broadcasts a request to locate available DHCP servers. |
| Offer | DHCP server offers an available IP configuration. |
| Request | Client requests the offered IP configuration. |
| Acknowledge | DHCP server confirms the IP address assignment. |

### DHCP Discover Packet Analysis

When PC1 does not have an IP address, it sends a DHCP Discover message to locate a DHCP server.

The packet uses broadcast addressing because the client does not yet know which DHCP server should respond.

| Layer | Field | Value |
|---|---|---|
| Layer 2 | Destination MAC | FFFF.FFFF.FFFF |
| Layer 3 | Source IP | 0.0.0.0 |
| Layer 3 | Destination IP | 255.255.255.255 |
| Layer 4 | Protocol | UDP |
| Layer 4 | Source Port | 68 |
| Layer 4 | Destination Port | 67 |
| Layer 7 | Protocol | DHCP Discover |

*Note: These values describe the initial DHCP Discover broadcast. Actual packet fields should be verified in the Packet Tracer PDU details.*

### DHCP Packet Analysis Evidence

<!-- Add screenshots of Discover, Offer, Request, and Acknowledge here -->

*Figure 5. DHCP DORA packet exchange.*

## 8. OSI Layer Analysis

The DHCP Discover packet demonstrates how multiple OSI layers work together during network communication.

| OSI Layer | Responsibility | Observed Protocol / Information |
|---|---|---|
| 7 — Application | Provides network services | DHCP Discover |
| 6 — Presentation | Data representation and translation | No separate DHCP-specific presentation header |
| 5 — Session | Manages communication sessions | No separate DHCP-specific session header |
| 4 — Transport | Process-to-process communication | UDP ports 68 → 67 |
| 3 — Network | Logical addressing and routing | IPv4: 0.0.0.0 → 255.255.255.255 |
| 2 — Data Link | Local delivery and framing | Ethernet broadcast destination MAC |
| 1 — Physical | Transmits bits through physical media | Ethernet electrical or optical signals |

### Layer-by-Layer Explanation

**Layer 1 — Physical**

Transmits binary data through the physical network medium, such as copper Ethernet or fiber optic cables.

**Layer 2 — Data Link**

Handles Ethernet framing and MAC addressing. The DHCP Discover frame uses a broadcast destination MAC address.

**Layer 3 — Network**

Uses IPv4 addressing to identify the source and destination of the packet. The client uses `0.0.0.0` as its source and `255.255.255.255` as its destination during the initial broadcast.

**Layer 4 — Transport**

DHCP uses UDP for communication between the client and server.

- Client port: UDP 68
- Server port: UDP 67

**Layer 5 — Session**

Provides session-related communication functions in the OSI reference model. DHCP does not introduce a separate session-layer header.

**Layer 6 — Presentation**

Represents data formatting and translation functions. DHCP does not introduce a separate presentation-layer header.

**Layer 7 — Application**

DHCP operates at the application layer and provides automatic IP configuration to network clients.

## 9. Packet Encapsulation

Encapsulation occurs when each networking layer adds its relevant information before transmitting data.

The DHCP Discover packet follows this conceptual structure:

```text
Application Layer
DHCP Message
      |
      v
Transport Layer
UDP Header + DHCP Message
      |
      v
Network Layer
IPv4 Header + UDP Segment
      |
      v
Data Link Layer
Ethernet Header + IPv4 Packet + FCS
      |
      v
Physical Layer
Bits transmitted through network media
```

### Protocol Data Units (PDU)

| OSI Layer | PDU |
|---|---|
| Layer 7–5 | Data |
| Layer 4 | Segment / Datagram |
| Layer 3 | Packet |
| Layer 2 | Frame |
| Layer 1 | Bits |

*Note: UDP uses the term datagram, while TCP uses segment.*

## 10. Verification

Verification is performed to confirm that the DHCP service successfully assigns network configuration to the client.

### DHCP Client Verification

On PC1, open Command Prompt and execute:

```bash
ipconfig
```

Verify the following parameters:

| Parameter | Expected Value |
|---|---|
| IPv4 Address | Within the configured DHCP pool |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | Configured DNS address |

<!-- Add ipconfig verification screenshot here -->

*Figure 6. Verification of dynamically assigned IP configuration.*

### Connectivity Verification

Test connectivity to the default gateway:

```bash
ping 192.168.1.1
```

Record the actual result:

| Test | Expected Result | Actual Result |
|---|---|---|
| DHCP IP Assignment | Successful | [PASS / FAIL] |
| Default Gateway Ping | Successful | [PASS / FAIL] |
| DHCP Server Reachability | Successful | [PASS / FAIL] |

### Packet Verification

Confirm that the Simulation Event List contains the DHCP exchange:

- DHCP Discover
- DHCP Offer
- DHCP Request
- DHCP Acknowledge

<!-- Add final simulation event list screenshot here -->

*Figure 7. DHCP packet exchange verification.*

## 11. Troubleshooting

Potential issues encountered during DHCP simulation:

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Client receives no IP address | DHCP service disabled | Verify DHCP service status |
| DHCP Discover receives no Offer | Server unreachable or DHCP configuration incorrect | Verify network connectivity and DHCP pool |
| Client receives incorrect gateway | Incorrect DHCP pool configuration | Verify default gateway setting |
| DHCP communication fails across routers | Missing DHCP relay configuration | Configure DHCP relay where required |
| Client cannot reach gateway | Incorrect IP configuration or LAN connectivity | Verify addressing, VLAN, and physical connections |

*Only document issues that were actually encountered and resolved during the lab.*

## 12. What I Learned

This lab helped me understand how the OSI Model applies to real network communication.

By inspecting DHCP packets in Cisco Packet Tracer, I learned that network communication involves multiple layers, each contributing specific information and functionality.

Key takeaways:

- DHCP uses broadcast communication during initial discovery.
- UDP ports 67 and 68 are used for DHCP client-server communication.
- Ethernet, IPv4, UDP, and DHCP information are carried within the same encapsulated packet.
- The DHCP DORA process explains how clients obtain network configuration.
- Packet analysis provides a practical way to understand networking protocols beyond theoretical descriptions.
- Understanding encapsulation is essential for troubleshooting network communication.

This knowledge provides a foundation for further CCNA topics, including VLANs, inter-VLAN routing, DHCP relay, ACLs, and network troubleshooting.

## 13. Skills Practiced

- OSI Model Analysis
- DHCP Fundamentals
- DHCP DORA Process
- Packet Encapsulation and Decapsulation
- Ethernet Frame Analysis
- IPv4 Packet Analysis
- UDP Communication
- Broadcast Traffic Analysis
- Cisco Packet Tracer Simulation Mode
- Network Troubleshooting Fundamentals

## 14. References

- Cisco Packet Tracer
- Cisco Networking Academy — Networking Fundamentals
- TushanDorsey, [Network-Engineering-Labs-CCNA-2026](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)
- RFC 2131 — Dynamic Host Configuration Protocol (DHCP)
- RFC 768 — User Datagram Protocol (UDP)