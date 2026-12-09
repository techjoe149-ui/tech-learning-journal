# VLAN Trunking and IEEE 802.1Q Lab

## 1. Project Overview

**Lab:** VLAN Trunking and IEEE 802.1Q Configuration  
**Date:** 2 December 2026  
**Environment:** Cisco Packet Tracer  
**Devices:** Two Cisco 2960 switches and four PCs  
**Project file:** `VLAN_Trunking_802.1Q_Lab.pkt`

### Objective

To configure a trunk connection between two Cisco switches, understand how IEEE 802.1Q VLAN tagging operates, verify communication across switches within the same VLAN, and troubleshoot an incorrect VLAN assignment.

## 2. Network Topology

The lab consisted of:

- Switch0 and Switch1.
- Four end devices: PC0, PC1, PC2 and PC3.
- An inter-switch trunk connection between Fa0/24 on both switches.

### Port assignments

| Device | Switch port | VLAN |
|---|---|---|
| PC0 | Switch0 Fa0/1 | VLAN 10 |
| PC1 | Switch0 Fa0/2 | VLAN 20 |
| PC2 | Switch1 Fa0/1 | VLAN 10 |
| PC3 | Switch1 Fa0/2 | VLAN 20 |

The connection between Switch0 Fa0/24 and Switch1 Fa0/24 was configured as a trunk.

## 3. VLAN Configuration

Two VLANs were created on both switches:

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | FINANCE | Finance department |
| 20 | IT | IT department |

The four PC-facing ports were configured as access ports and assigned to their respective VLANs.

### Commands used

```text
enable
configure terminal

vlan 10
name FINANCE
exit

vlan 20
name IT
exit

interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit
```

The VLAN configuration was repeated on both switches.

## 4. Trunk Configuration

The inter-switch connection was configured as a trunk on both switches.

### Commands used

```text
enable
configure terminal

interface fastEthernet 0/24
switchport mode trunk
end
```

The trunk allows traffic belonging to multiple VLANs to travel between the switches over one physical connection.

IEEE 802.1Q tagging identifies the VLAN associated with frames crossing the trunk.

## 5. IP Addressing

| PC | IP address | Subnet mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.20.10 | 255.255.255.0 |
| PC2 | 192.168.10.11 | 255.255.255.0 |
| PC3 | 192.168.20.11 | 255.255.255.0 |

Default gateways were not configured because the lab did not include a Layer 3 routing device.

## 6. Verification and Testing

The following tests were performed.

### Test 1: Trunk verification

Command:

```text
show interfaces trunk
```

**Observation:** Fa0/24 was confirmed to be operating in trunking mode on both switches.

### Test 2: Same-VLAN communication

- PC0 pinged PC2 successfully.
- PC1 pinged PC3 successfully.

**Observation:** Devices belonging to the same VLAN communicated successfully across the two switches.

### Test 3: Different-VLAN communication

PC0 attempted to ping PC1.

**Observation:** The ping timed out.

**Explanation:** VLAN 10 and VLAN 20 are separate Layer 2 broadcast domains. No Layer 3 routing was configured to allow communication between them. The result was therefore expected.

## 7. Troubleshooting Exercise

### Problem

PC0 could not communicate with PC2, although both devices were intended to belong to VLAN 10.

### Investigation

The VLAN membership on Switch1 was inspected using:

```text
show vlan brief
```

The inspection revealed that Switch1 Fa0/1 had accidentally been assigned to VLAN 20 instead of VLAN 10.

### Correction

The port was returned to VLAN 10:

```text
enable
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
end
```

### Verification

The VLAN membership was checked again, and the PC0-to-PC2 ping was repeated.

**Result:** Connectivity was restored successfully.

This exercise demonstrated how an incorrect access-port VLAN assignment can cause connectivity problems and how to investigate and correct the issue using Cisco IOS commands.

## 8. Results and Lessons Learned

The lab successfully demonstrated:

1. Creating and assigning VLANs on two switches.
2. Configuring trunk ports between switches.
3. Understanding the purpose of IEEE 802.1Q VLAN tagging.
4. Verifying trunk operation using Cisco IOS.
5. Testing same-VLAN communication across switches.
6. Understanding why communication between different VLANs requires Layer 3 routing.
7. Troubleshooting an incorrect VLAN assignment using `show vlan brief`.

### Key technical lesson

A trunk does not perform routing between VLANs. It transports traffic belonging to multiple VLANs between network devices. Layer 3 routing is required for communication between different VLANs.

## 9. Limitations and Future Development

This was a foundational switching lab.

It did not include:

- Inter-VLAN routing.
- Access control lists (ACLs).
- DHCP configuration.
- Redundant trunk links.
- Deliberate trunk failure testing.

These concepts can be developed in subsequent networking labs.

## 10. Evidence and Project Files

The following evidence was saved locally:

- `VLAN_Trunking_802.1Q_Lab.pkt`
- `01-Trunk-Lab-Topology.png`
- `02-VLAN-Configuration.png`
- `03-Same-VLAN-Connectivity.png`
- `04-Different-VLAN-Connectivity-Test.png`
- `05-Trunk-Port-Verification.png`

**GitHub publication status:** Not yet confirmed.