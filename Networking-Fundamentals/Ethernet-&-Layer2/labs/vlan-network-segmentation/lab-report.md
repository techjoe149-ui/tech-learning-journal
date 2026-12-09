# VLAN NETWORK SEGMENTATION LAB
## Technical Implementation and Testing Report

**Project:** VLAN Network Segmentation  
**Track:** Networking  
**Roadmap Phase:** Week 3 — Routing, VLANs, Inter-VLAN Communication and Network Access Controls  
**Date:** 1 December 2026  
**Platform:** Cisco Packet Tracer  
**Network Device:** Cisco Catalyst 2960 Switch  
**Status:** Implementation and planned connectivity tests completed

---

## 1. Executive Summary

This laboratory exercise implemented a basic Virtual Local Area Network (VLAN) segmentation design using a Cisco Catalyst 2960 switch in Cisco Packet Tracer.

The objective was to demonstrate how a single physical Ethernet switch can support multiple logically separated Layer 2 networks through VLAN configuration.

Two VLANs were created: VLAN 10 (FINANCE) and VLAN 20 (IT). Four end devices were connected to the switch, with two computers assigned to each VLAN.

Connectivity testing confirmed successful communication between devices within the same VLAN and unsuccessful direct communication between devices in different VLANs. The results were consistent with the absence of a Layer 3 routing device or inter-VLAN routing configuration.

The exercise demonstrated fundamental network segmentation, VLAN membership configuration, broadcast-domain separation and basic connectivity verification.

## 2. Problem Statement

Organisations commonly operate multiple departments using shared physical network infrastructure. Without logical segmentation, devices may occupy the same Layer 2 broadcast domain, increasing unnecessary broadcast traffic and making network separation more difficult to manage.

This laboratory addressed the need to logically separate departmental devices using VLANs while maintaining a shared physical switching infrastructure.

## 3. Objectives

The exercise aimed to:

- Understand the purpose of VLANs in enterprise networks.
- Differentiate logical network segmentation from physical separation.
- Understand the relationship between VLANs and IP subnets.
- Create and name VLANs on a Cisco Layer 2 switch.
- Assign switch access ports to their respective VLANs.
- Verify VLAN membership using Cisco IOS commands.
- Test connectivity within and between VLANs.
- Observe the effect of Layer 2 segmentation when no inter-VLAN routing is configured.

## 4. Laboratory Environment

| Component | Specification |
|---|---|
| Simulation platform | Cisco Packet Tracer |
| Switch | Cisco Catalyst 2960 |
| End devices | Four PCs |
| Switching technology | Ethernet Layer 2 switching |
| Network topology | Single-switch topology |
| Cabling | Copper straight-through |
| IP addressing | Static IPv4 |
| Subnet mask | 255.255.255.0 |
| Routing device | None |
| VLAN tagging/trunking | Not configured |

### Topology

The laboratory consisted of one Cisco 2960 switch connected directly to four PCs.

- PC0 and PC1 were assigned to VLAN 10.
- PC2 and PC3 were assigned to VLAN 20.

The design intentionally excluded a router or Layer 3 switch to isolate the effects of VLAN segmentation.

## 5. Network Addressing and VLAN Design

| Device | Switch Port | VLAN | IP Address | Subnet Mask |
|---|---|---|---|---|
| PC0 | Fa0/1 | 10 — FINANCE | 192.168.10.10 | 255.255.255.0 |
| PC1 | Fa0/2 | 10 — FINANCE | 192.168.10.11 | 255.255.255.0 |
| PC2 | Fa0/3 | 20 — IT | 192.168.20.10 | 255.255.255.0 |
| PC3 | Fa0/4 | 20 — IT | 192.168.20.11 | 255.255.255.0 |

No default gateways were configured because the laboratory did not include a routing device.

## 6. Implementation and Configuration

### 6.1 VLAN Creation

The following Cisco IOS commands were executed to create and name the two VLANs:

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

**Purpose:** Create two logically separate VLANs and assign descriptive names for easier administration.

### 6.2 Access-Port Assignment

The first two switch ports were assigned to VLAN 10:

```text
interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 10
exit
```

The next two ports were assigned to VLAN 20:

```text
interface range fastEthernet 0/3 - 4
switchport mode access
switchport access vlan 20
exit
```

The configuration was then terminated:

```text
end
```

**Purpose:** Ensure that each connected end device belongs to its intended VLAN.

### 6.3 Configuration Verification

The following command was used to inspect the VLAN database and port assignments:

```text
show vlan brief
```

The output confirmed:

- VLAN 10 — FINANCE — Fa0/1 and Fa0/2.
- VLAN 20 — IT — Fa0/3 and Fa0/4.

The VLAN configuration was successfully verified.

## 7. Testing and Results

Connectivity tests were performed using the Command Prompt on the simulated PCs.

### 7.1 Same-VLAN Connectivity

**Test 1: PC0 to PC1**

```text
ping 192.168.10.11
```

**Observed result:** Successful replies were received.

**Test 2: PC2 to PC3**

```text
ping 192.168.20.11
```

**Observed result:** Successful replies were received.

**Interpretation:** Devices within the same VLAN and IP subnet successfully communicated through the Layer 2 switch.

### 7.2 Cross-VLAN Connectivity

**Test 3: PC0 to PC2**

```text
ping 192.168.20.10
```

**Observed result:** Request timed out.

**Test 4: PC3 to PC1**

```text
ping 192.168.10.11
```

**Observed result:** Request timed out.

**Interpretation:** Devices belonging to different VLANs and IP subnets could not communicate directly in this topology because no Layer 3 routing or default gateways were configured.

### 7.3 Test Summary

| Test | Source | Destination | Expected Behaviour | Observed Result |
|---|---|---|---|---|
| 1 | PC0 | PC1 | Same-VLAN communication | Successful |
| 2 | PC2 | PC3 | Same-VLAN communication | Successful |
| 3 | PC0 | PC2 | No direct cross-VLAN communication | Request timed out |
| 4 | PC3 | PC1 | No direct cross-VLAN communication | Request timed out |

All four connectivity tests produced the expected results.

## 8. Technical Analysis

The laboratory demonstrated that VLANs create separate Layer 2 broadcast domains within a shared physical switching infrastructure.

Devices assigned to the same VLAN can communicate through the switch when their addressing and connectivity are correctly configured.

Devices assigned to different VLANs are logically separated at Layer 2. Communication between their different IP subnets requires a Layer 3 routing function, such as a router or Layer 3 switch.

An important distinction is that VLAN segmentation alone does not establish a complete security policy. Inter-VLAN routing and appropriate access-control rules determine which communications are permitted between network segments.

The exercise also reinforced the distinction between:

- **VLAN:** A Layer 2 logical segmentation mechanism.
- **IP subnet:** A Layer 3 addressing boundary.

Although VLAN IDs and subnet numbers were aligned in this exercise, they are separate networking concepts.

## 9. Troubleshooting and Limitations

No configuration errors were reported during VLAN creation, access-port assignment or connectivity testing.

The expected cross-VLAN connectivity failures were observed and interpreted within the intended topology design. They were not treated as faults requiring repair.

No deliberate fault-injection exercise was performed.

The following features were outside the scope of this exercise:

- Trunk-port configuration.
- IEEE 802.1Q VLAN tagging.
- Inter-VLAN routing.
- Router-on-a-stick configuration.
- Layer 3 switch routing.
- Access Control Lists (ACLs).
- Formal security-policy enforcement.

These topics are reserved for subsequent stages of the networking roadmap.

## 10. Evidence and Project Files

The laboratory produced the following local project evidence:

| Evidence | Description |
|---|---|
| VLAN_Network_Segmentation_Lab.pkt | Packet Tracer simulation file |
| 01-VLAN-Network-Topology.png | Complete network topology |
| 02-VLAN-Configuration.png | VLAN database and port assignments |
| 03-Same-VLAN-Connectivity.png | Successful same-VLAN ping |
| 04-Cross-VLAN-Connectivity-Test.png | Cross-VLAN connectivity test |

These files provide evidence of the implemented topology, configuration and observed connectivity results.

**GitHub publication:** Pending.

## 11. Conclusion

The VLAN Network Segmentation Laboratory successfully demonstrated how multiple logical networks can be created using a single Layer 2 switch.

Two departmental VLANs were implemented and verified. Connectivity testing confirmed communication within each VLAN and the absence of direct communication between the two VLANs in the absence of Layer 3 routing.

The exercise established a practical foundation for subsequent work involving trunk links, IEEE 802.1Q tagging, inter-VLAN routing and network access controls.

## 12. Learning Outcomes

Following this exercise, I demonstrated the ability to:

- Explain the purpose of VLAN-based network segmentation.
- Distinguish VLANs from IP subnets.
- Identify separate Layer 2 broadcast domains.
- Create and name VLANs using Cisco IOS.
- Configure access ports for specific VLANs.
- Verify VLAN membership using `show vlan brief`.
- Conduct and interpret basic connectivity tests.
- Explain why inter-VLAN communication requires Layer 3 routing.

**Project classification:** Foundational networking laboratory — VLAN configuration and segmentation verification.

