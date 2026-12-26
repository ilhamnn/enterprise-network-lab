# 01 — Enterprise Multi-Branch Network Architecture

## 1. Overview

This lab is part of my CCNA networking practice using Cisco Packet Tracer.

The objective is to design and understand a simulated enterprise network infrastructure connecting a Headquarters (HQ) and a Remote Branch through an Internet Service Provider (ISP).

The topology introduces network segmentation and security zones to demonstrate how enterprise networks separate employee workstations, internal resources, public-facing services, and external networks.

The simulated company operates across two locations:

- **Headquarters (HQ)** — Main office and centralized business infrastructure.
- **Remote Branch** — Secondary office connected through a simulated WAN.

The infrastructure consists of routers, switches, firewalls, servers, workstations, and an external attacker simulation.

## 2. Lab Objectives

- Design a multi-branch enterprise network topology.
- Understand the roles of routers, switches, and firewalls.
- Identify network boundaries between trusted and untrusted environments.
- Understand network segmentation and security zones.
- Introduce the concept of a Demilitarized Zone (DMZ).
- Understand basic WAN connectivity between geographically separated offices.
- Analyze traffic flow within an enterprise network.
- Prepare the infrastructure for subsequent routing and security configurations.

## 3. Network Topology
### Topology Diagram

_Figure 1. Enterprise multi-branch network architecture simulated in Cisco Packet Tracer. See the `images/day-01/` folder._

### Network Components

| Component | Quantity | Purpose |
|---|---:|---|
| Cisco 2911 Router | 3 | HQ, branch, and ISP routing |
| Cisco 2960 Switch | 3 | LAN connectivity and segmentation |
| Cisco ASA 5505 Firewall | 2 | Network security boundaries |
| PC Workstations | 4 | Employee endpoints |
| Servers | 2 | Internal and public-facing services |
| Laptop | 1 | External attacker simulation |

_Device quantities represent the planned topology and may change during implementation._

## 4. Network Architecture

### 4.1 Headquarters (HQ)

The Headquarters represents the organization's primary office and centralized infrastructure.

It provides employee network connectivity and hosts internal business resources and public-facing services.

**Network Components:**

- 1 × Cisco 2911 Router (R1)
- 1 × Cisco ASA 5505 Firewall (FW1)
- 2 × Cisco 2960 Switches (SW1, SW2)
- 2 × PC Workstations
- 2 × Servers

**Logical Network Structure:**

```text
                    ISP Router
                        |
                   ASA 5505 (FW1)
                    /         \
              Inside Zone    DMZ Zone
                   |             |
                  R1            SW2
                   |             |
                  SW1        DMZ Server
                 /   \
               PC0   PC1

             Internal Server
             Connected to
             Internal LAN
```

_Conceptual diagram. The final topology must reflect the actual device connections and ASA interface/VLAN configuration in Packet Tracer._

The HQ network is organized into two primary security zones:

**Internal Network**

Contains employee workstations and internal business resources. Access to this network should be restricted according to the organization's security policies.

**DMZ (Demilitarized Zone)**

Contains public-facing services that may need to be accessed from external networks.

The DMZ acts as a restricted network segment between the external environment and internal corporate resources. Access between the DMZ and Internal LAN should be controlled through firewall policies.

### 4.2 Remote Branch

The Remote Branch represents a secondary office connected to the Headquarters through the simulated ISP infrastructure.

**Network Components:**

- 1 × Cisco 2911 Router (R2)
- 1 × Cisco ASA 5505 Firewall (FW2)
- 1 × Cisco 2960 Switch (SW3)
- 2 × PC Workstations

**Logical Network Structure:**

```text
                    ISP Router
                        |
                   ASA 5505 (FW2)
                        |
                       R2
                        |
                       SW3
                      /   \
                    PC2   PC3
```

The Remote Branch provides local network connectivity for employees while maintaining a separate security boundary.

Communication between the Remote Branch and HQ depends on routing configuration and firewall security policies.

### 4.3 ISP / WAN Infrastructure

The ISP router represents an external service provider network connecting the Headquarters and Remote Branch.

**Device:**

- 1 × Cisco 2911 Router (ISP)

**Responsibilities:**

- Simulate external WAN connectivity.
- Provide a communication path between HQ and the Remote Branch.
- Represent an untrusted transit network.
- Connect enterprise infrastructure to external network simulations.

This environment is a simplified WAN simulation and does not represent an actual public Internet connection.

### 4.4 External Attacker Simulation

An external laptop represents a potential threat actor operating outside the enterprise network.

The attacker device is connected to the simulated ISP network to represent an untrusted external endpoint.

**Security Considerations:**

- Unauthorized access attempts.
- Exposure of public-facing services.
- Access restrictions between external and internal networks.
- Firewall traffic filtering.
- Protection of sensitive business resources.

The attacker device is included for topology demonstration. No penetration testing, exploitation, or successful unauthorized access is claimed in this lab.

## 5. Network Segmentation

Network segmentation separates network resources according to their operational purposes and security requirements.

| Network Zone | Purpose | Security Level |
|---|---|---|
| HQ Internal LAN | Employee workstations and internal resources | Trusted |
| HQ DMZ | Public-facing services | Restricted |
| Remote Branch LAN | Branch employee workstations | Trusted |
| ISP Network | External communication infrastructure | Untrusted |
| External Attacker Host | Simulated external threat endpoint | Untrusted |

The separation of these network zones establishes the foundation for implementing access control policies.

Segmentation can be implemented through separate IP subnets, VLANs, firewall interfaces, and security policies, depending on the network design.

## 6. Device Roles and Responsibilities

| Device | OSI Layer | Primary Function |
|---|---|---|
| Router | Layer 3 | Routing between different networks |
| Switch | Layer 2 | Local network connectivity and frame forwarding |
| Firewall | Multiple layers | Traffic inspection and filtering |
| PC | Endpoint | Employee network access |
| Server | Endpoint | Application and service delivery |
| Laptop | Endpoint | External threat simulation |

## 7. Traffic Flow Analysis

The topology introduces several communication scenarios to understand how traffic moves between network segments.

### Scenario 1 — Internal HQ Communication

```text
PC0 → SW1 → PC1
```

Demonstrates local communication between workstations within the same HQ LAN, assuming they belong to the same Layer 2 network.

### Scenario 2 — HQ to Remote Branch

```text
HQ PC
  → SW1
  → R1
  → FW1
  → ISP Router
  → FW2
  → R2
  → SW3
  → Branch PC
```

Represents communication between geographically separated offices through the simulated WAN.

The actual packet path depends on the physical topology, routing configuration, and firewall placement.

### Scenario 3 — External Access to DMZ

```text
External Host
  → ISP Router
  → FW1
  → DMZ Server
```

Demonstrates the intended architecture for accessing public-facing services through a controlled security boundary.

The firewall should only permit explicitly authorized traffic to the DMZ service.

### Scenario 4 — External Access to Internal Network

```text
Attacker Host
  → ISP Router
  → FW1
  → Internal LAN
```

Represents an attempted connection from an untrusted external network toward internal corporate resources.

The expected security behavior is to deny unauthorized traffic according to the configured firewall policies.

Actual traffic behavior depends on the firewall configuration and routing implementation.

## 8. Implementation Scope

The implementation is divided into the following activities:

1. Deploy the required network devices in Cisco Packet Tracer.
2. Build the Headquarters network topology.
3. Establish separate Internal LAN and DMZ segments.
4. Configure the HQ firewall security zones.
5. Build the Remote Branch network topology.
6. Configure the Remote Branch firewall.
7. Connect both locations through the simulated ISP router.
8. Connect the external attacker endpoint.
9. Establish physical and logical network connections.
10. Prepare the topology for IP addressing, routing, and security configuration.

## 9. Verification and Testing

The following tests are planned for subsequent implementation stages.

| Test | Verification Objective |
|---|---|
| Physical Connectivity | Verify device connections and cabling |
| Interface Status | Check interface operational status |
| IP Addressing | Verify IP addresses and subnet masks |
| Local Connectivity | Test communication within each LAN |
| WAN Connectivity | Test communication between HQ and Remote Branch |
| DMZ Access | Verify authorized access to public-facing services |
| Firewall Policies | Verify permitted and denied traffic |
| Network Isolation | Verify restrictions between security zones |

Both successful and unsuccessful connection attempts will be documented to demonstrate the intended network behavior.

Testing results will be documented after the corresponding configurations have been implemented.

## 10. Troubleshooting Considerations

Potential implementation issues include:

- Incorrect physical connections.
- Interface configuration errors.
- Incorrect IP addresses and subnet masks.
- Missing default gateway configuration.
- VLAN assignment or trunking errors.
- Incorrect routing entries.
- Missing or incorrect firewall security policies.
- Improper network segmentation.
- Asymmetric routing.
- Incorrect ASA interface-to-VLAN mapping.

Troubleshooting will follow a layered approach:

1. Verify physical connections and device status.
2. Check interface status and configuration.
3. Validate IP addressing and subnet masks.
4. Inspect VLAN assignments and Layer 2 connectivity.
5. Check ARP entries and routing tables.
6. Inspect firewall policies and traffic logs.
7. Perform end-to-end connectivity tests.

## 11. Skills Practiced

- Cisco Packet Tracer
- Enterprise Network Architecture
- Multi-Branch Network Design
- Network Device Identification
- Layer 2 Switching Fundamentals
- Layer 3 Routing Fundamentals
- Network Segmentation
- DMZ Architecture
- WAN Connectivity
- Firewall Fundamentals
- Traffic Flow Analysis
- Network Troubleshooting Fundamentals

## 12. Learning Outcomes

This lab introduces the fundamentals of enterprise network architecture through a simulated multi-branch environment.

The main learning outcome is understanding how network infrastructure can be organized into separate functional and security zones.

The introduction of an Internal LAN, DMZ, Remote Branch, ISP network, and external attacker endpoint provides a foundation for understanding how organizations structure their infrastructure to balance connectivity and security.

This topology will serve as the foundation for subsequent networking exercises involving:

- IPv4 Addressing and Subnetting
- Variable Length Subnet Masking (VLSM)
- VLAN Configuration
- Trunking
- Inter-VLAN Routing
- Static Routing
- Open Shortest Path First (OSPF)
- Access Control Lists (ACLs)
- Firewall Security Policies
- Network Security Fundamentals

## 13. References

- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) — Network Simulation Tool.
- [Cisco Networking Academy](https://www.netacad.com/) — Networking and Security Fundamentals.
- [Cisco Learning Network](https://learningnetwork.cisco.com/) — CCNA Learning Resources.