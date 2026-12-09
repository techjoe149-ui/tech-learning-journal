# VLAN Network Segmentation Lab

**Cisco Packet Tracer | Cisco Catalyst 2960 | VLAN Configuration | Layer 2 Networking**

## Overview

This project demonstrates the implementation and verification of VLAN-based network segmentation using a Cisco Catalyst 2960 switch in Cisco Packet Tracer.

A single physical switch was configured to support two logically separated departmental networks:

- **VLAN 10 — FINANCE**
- **VLAN 20 — IT**

Four end devices were connected to the switch, with two devices assigned to each VLAN. Static IPv4 addressing and connectivity testing were used to verify communication within and between the network segments.

The lab demonstrates practical understanding of Layer 2 segmentation, VLAN membership, broadcast-domain separation and basic network verification.

## Project Objectives

- Implement logical network segmentation using VLANs.
- Create and name VLANs on a Cisco Layer 2 switch.
- Configure access ports for departmental network separation.
- Verify VLAN membership through Cisco IOS commands.
- Test same-VLAN and cross-VLAN connectivity.
- Understand why communication between separate IP subnets requires Layer 3 routing.

## Network Topology

The simulated environment contains:

- 1 × Cisco Catalyst 2960 switch
- 4 × End-user PCs
- Copper straight-through Ethernet connections
- 2 × VLANs
- Static IPv4 addressing

### Topology Diagram

The Packet Tracer topology screenshot is available in the project evidence folder.

## IP Addressing Plan

| Device | Switch Port | VLAN | IP Address |
|---|---|---|---|
| PC0 | Fa0/1 | 10 — FINANCE | 192.168.10.10/24 |
| PC1 | Fa0/2 | 10 — FINANCE | 192.168.10.11/24 |
| PC2 | Fa0/3 | 20 — IT | 192.168.20.10/24 |
| PC3 | Fa0/4 | 20 — IT | 192.168.20.11/24 |

**Subnet mask:** `255.255.255.0`

No default gateways were configured because inter-VLAN routing was outside the scope of this exercise.

## Configuration

### 1. Create VLANs

```text
enable
configure terminal

vlan 10
name FINANCE
exit

vlan 20
name IT
exit
```

### 2. Assign Access Ports

**VLAN 10 — FINANCE**

```text
interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 10
exit
```

**VLAN 20 — IT**

```text
interface range fastEthernet 0/3 - 4
switchport mode access
switchport access vlan 20
exit
```

### 3. Verify VLAN Configuration

```text
show vlan brief
```

The command confirmed the expected VLANs and access-port assignments.

## Connectivity Testing

Connectivity was tested using ICMP ping commands from the simulated PCs.

| Test | Result | Interpretation |
|---|---|---|
| PC0 → PC1 | Successful | Same-VLAN communication |
| PC2 → PC3 | Successful | Same-VLAN communication |
| PC0 → PC2 | Timed out | No inter-VLAN routing configured |
| PC3 → PC1 | Timed out | No inter-VLAN routing configured |

The observed results matched the intended network design.

## Key Technical Concepts Demonstrated

- Virtual Local Area Networks (VLANs)
- Layer 2 network segmentation
- Broadcast domains
- Access-port configuration
- IPv4 addressing and subnetting
- Cisco IOS VLAN management
- ICMP connectivity testing
- Layer 2 versus Layer 3 networking

## Project Structure

```text
VLAN_Network_Segmentation_Lab/
│
├── VLAN_Network_Segmentation_Lab.pkt
│
├── README.md
│
├── Lab_Report/
│   └── VLAN_Network_Segmentation_Technical_Report
│
└── Evidence/
    ├── 01-VLAN-Network-Topology.png
    ├── 02-VLAN-Configuration.png
    ├── 03-Same-VLAN-Connectivity.png
    └── 04-Cross-VLAN-Connectivity-Test.png
```


## Scope and Limitations

This laboratory focused on VLAN creation, access-port assignment and basic Layer 2 segmentation verification.

It did not implement:

- Trunk links or IEEE 802.1Q tagging.
- Inter-VLAN routing.
- Router-on-a-stick.
- Layer 3 switching.
- Access Control Lists (ACLs).
- Formal departmental security policies.

These are subsequent learning objectives, not claimed deliverables of this project.

## Skills Demonstrated

- Basic Cisco switch configuration.
- VLAN creation and administration.
- Logical network segmentation.
- IP addressing and subnet awareness.
- Network connectivity verification.
- Technical documentation and evidence collection.

## Future Development

The next planned development stages are:

1. Configure trunk ports and understand IEEE 802.1Q tagging.
2. Implement inter-VLAN routing.
3. Introduce network access-control policies.
4. Extend the design into a more realistic multi-department enterprise network.

## Project Status

**Completed:** VLAN creation, access-port assignment, configuration verification and planned connectivity tests.

**Evidence:** Packet Tracer simulation file and four screenshots.




*Part of a structured networking and infrastructure learning roadmap focused on practical implementation, troubleshooting and demonstrable technical competence.*