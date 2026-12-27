# Day 02 – Network Device Connectivity and Physical Infrastructure

## 1. Overview

This laboratory focuses on physical network infrastructure and device connectivity using Cisco Packet Tracer.

The lab simulates a multi-site enterprise network consisting of routers, switches, workstations, and a server. It emphasizes physical topology design, interface identification, transmission media selection, and physical connectivity troubleshooting.

The implementation consists of two interconnected sites connected through a dedicated fiber optic backbone.

## 2. Lab Objectives

- Identify network device interfaces and connectivity requirements.
- Establish physical connections between routers, switches, PCs, and servers.
- Understand Ethernet cabling standards.
- Differentiate straight-through and crossover Ethernet cables.
- Understand single-mode and multi-mode fiber optic connections.
- Design a basic multi-site enterprise network topology.
- Verify physical connectivity and troubleshoot link failures.
- Understand port mapping between interconnected network devices.

## 3. Network Architecture
### Topology Diagram

_Figure 1. Two-site network topology. See the `images/day-02/` folder._
_Figure 2. Single-mode fiber link between R1 and R3. See the `images/day-02/` folder._

The laboratory uses a two-site enterprise network architecture.

### Site A – Branch Office

**Devices**

| Device | Model | Quantity |
|---|---|---:|
| Router R1 | Cisco 2911 | 1 |
| Router R2 | Cisco 2911 | 1 |
| Switch SW1–SW4 | Cisco 2960 | 4 |
| PC1–PC2 | PC-PT | 2 |

**Physical Connections and Port Mapping**

| Source | Interface | Destination | Interface | Media |
|---|---|---|---|---|
| R1 | G0/0 | R2 | G0/0 | Copper |
| R2 | G0/1 | SW1 | G0/1 | Copper |
| SW1 | G0/2 | SW2 | G0/2 | Copper |
| SW1 | Fa0/1 | SW3 | Fa0/1 | Copper |
| SW2 | Fa0/1 | SW4 | Fa0/1 | Copper |
| SW3 | Fa0/2 | PC1 | Fa0 | Copper |
| SW4 | Fa0/2 | PC2 | Fa0 | Copper |

**Topology Structure**

- R1 connects to R2 as the upstream router.
- R2 connects to SW1 as the main LAN gateway.
- SW1 connects to SW2 and SW3.
- SW2 connects to SW4.
- SW3 and SW4 provide endpoint connectivity for PC1 and PC2.

### Site B – Main Office

**Devices**

| Device | Model | Quantity |
|---|---|---:|
| Router R3 | Cisco 2811 | 1 |
| Router R4 | Router-PT | 1 |
| Switch SW5–SW8 | Cisco 2960 | 4 |
| PC3 | PC-PT | 1 |
| SRV1 | Server-PT | 1 |

**Physical Connections and Port Mapping**

| Source | Interface | Destination | Interface | Media |
|---|---|---|---|---|
| R3 | Fa1/0 | R4 | Fa4/0 | Multi-Mode Fiber |
| R4 | Fa0/0 | SW5 | Fa0/1 | Copper |
| SW5 | Gi0/1 | SW6 | Gi0/1 | Copper |
| SW5 | Gi0/2 | SW7 | Gi0/1 | Copper |
| SW6 | Gi0/2 | SW8 | Gi0/1 | Copper |
| SW7 | Fa0/1 | PC3 | Fa0 | Copper |
| SW8 | Fa0/1 | SRV1 | Fa0 | Copper |

**Topology Structure**

- R3 connects to R4 as the upstream router.
- R4 connects to SW5 as the main LAN gateway.
- SW5 connects to SW6 and SW7.
- SW6 connects to SW8.
- SW7 provides endpoint connectivity for PC3.
- SW8 provides endpoint connectivity for SRV1.

## 4. Inter-Site Connectivity

Site A and Site B are interconnected through a dedicated fiber optic backbone.

**Inter-Site Connection**

| Source | Interface | Destination | Interface | Distance | Media |
|---|---|---|---|---:|---|
| R1 | G0/3/0 | R3 | G0/3/0 | 3 km | Single-Mode Fiber |

**Additional Infrastructure Connections**

| Connection | Distance | Transmission Media |
|---|---:|---|
| R1 – R2 | 50 m | Copper Ethernet |
| R3 – R4 | 250 m | Multi-Mode Fiber |

### Cable Selection Considerations

- Copper Ethernet is generally suitable for connections up to 100 meters using standard twisted-pair cabling.
- Multi-mode fiber is commonly used for shorter-distance connections within buildings, campuses, and data centers.
- Single-mode fiber is designed for long-distance transmission, including connections spanning several kilometers.
- Actual compatibility depends on interface specifications, transceivers, cable types, and supported Ethernet standards.

## 5. Cabling Standards

### 5.1 Straight-Through Ethernet

Traditionally used to connect different device types.

Examples:
- Router to Switch
- Switch to PC
- Switch to Server

### 5.2 Crossover Ethernet

Traditionally used to connect similar Ethernet device types.

Examples:
- Switch to Switch
- Router to Router

Modern networking devices may support Auto-MDI/MDIX, allowing automatic adjustment of transmit and receive pairs. Therefore, crossover cables are not always required.

### 5.3 Fiber Optic

**Multi-Mode Fiber (MMF)**

- Uses a relatively larger optical core.
- Designed for short to medium transmission distances.
- Commonly used in campus networks and data centers.

**Single-Mode Fiber (SMF)**

- Uses a smaller optical core.
- Designed for long-distance transmission.
- Commonly used in telecommunications and enterprise backbone infrastructure.

## 6. Implementation Tasks

1. Build the network topology in Cisco Packet Tracer.
2. Place all required routers, switches, PCs, and servers.
3. Identify available interfaces on each network device.
4. Establish physical connections according to the port mapping tables.
5. Select appropriate copper or fiber optic media.
6. Verify interface compatibility.
7. Check physical link status.
8. Inspect device interfaces and troubleshoot connectivity issues.
9. Capture screenshots of the completed topology.

## 7. Verification and Testing

| Test | Expected Result |
|---|---|
| R1 to R2 | Physical link active |
| R2 to SW1 | Physical link active |
| Router-to-Router fiber connection | Compatible interfaces and active link |
| Router-to-Switch connection | Physical link active |
| Switch-to-Switch connection | Physical link active |
| Switch-to-PC connection | Physical link active |
| Switch-to-Server connection | Physical link active |

**Verification Tools**

- Cisco Packet Tracer link status indicators.
- Device interface inspection.
- `show ip interface brief`
- `show interfaces status`
- Basic connectivity testing using ping.

## 8. Troubleshooting Scenarios

1. Incorrect cable selection.
2. Incompatible network interfaces.
3. Incorrect port mapping between network devices.
4. Administratively disabled router or switch interfaces.
5. Incorrect fiber optic interface or transceiver selection.
6. Physical link failure.
7. Incorrect connection between network devices.

## 9. Skills Practiced

- Physical Layer Networking
- Ethernet Cabling Standards
- Copper and Fiber Optic Infrastructure
- Router and Switch Connectivity
- Network Interface Identification
- Port Mapping
- Network Topology Design
- Cisco Packet Tracer
- Physical Network Troubleshooting

## 10. Learning Outcomes

Upon completing this laboratory, the following competencies were practiced:

- Understanding physical connectivity between network devices.
- Identifying router and switch interfaces.
- Establishing connections using appropriate network ports.
- Selecting transmission media based on distance and requirements.
- Understanding copper and fiber optic infrastructure.
- Identifying interface compatibility requirements.
- Performing basic physical-layer troubleshooting.
- Designing a basic multi-site enterprise network topology.

## 11. Reference

Original learning reference:

[Network Engineering Labs – TushanDorsey](https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026)

This laboratory was independently reconstructed and modified for personal learning and portfolio development.