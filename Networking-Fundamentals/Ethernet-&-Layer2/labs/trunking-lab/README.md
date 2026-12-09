# VLAN Trunking and IEEE 802.1Q Lab

## Overview

This project demonstrates VLAN segmentation and trunk configuration between two Cisco switches using Cisco Packet Tracer.

The lab explores how multiple VLANs can communicate across separate switches through an IEEE 802.1Q trunk link while maintaining Layer 2 network separation.

## Objectives

- Create and configure VLAN 10 (FINANCE) and VLAN 20 (IT).
- Assign switch access ports to the correct VLANs.
- Configure a trunk link between two Cisco 2960 switches.
- Verify trunk operation using Cisco IOS commands.
- Test connectivity between devices in the same VLAN across different switches.
- Troubleshoot an incorrect VLAN assignment.

## Lab Environment

| Component | Configuration |
|---|---|
| Simulator | Cisco Packet Tracer |
| Switches | 2 × Cisco 2960 |
| End devices | 4 PCs |
| VLAN 10 | FINANCE |
| VLAN 20 | IT |
| Trunk connection | Fa0/24 to Fa0/24 |
| Trunk protocol | IEEE 802.1Q |

## Network Design

Each switch has two access ports:

- Fa0/1 — VLAN 10 (FINANCE)
- Fa0/2 — VLAN 20 (IT)

The switches are interconnected through Fa0/24 configured as a trunk.

## Key Commands

```text
show vlan brief
show interfaces trunk
```

Trunk configuration:

```text
configure terminal
interface fastEthernet 0/24
switchport mode trunk
end
```

## Testing Results

| Test | Expected result | Observed result |
|---|---|---|
| PC0 to PC2 (VLAN 10) | Successful | Successful |
| PC1 to PC3 (VLAN 20) | Successful | Successful |
| PC0 to PC1 (different VLANs) | No communication without routing | Timed out |
| Trunk verification | Fa0/24 trunking | Confirmed |

## Troubleshooting

A deliberate VLAN assignment error was introduced on Switch1 Fa0/1.

The resulting connectivity failure was investigated using `show vlan brief`. The port was found in VLAN 20 instead of VLAN 10.

The configuration was corrected, and connectivity was successfully restored.

## Skills Demonstrated

- Cisco switch configuration
- VLAN creation and segmentation
- Access-port configuration
- Trunk-port configuration
- IEEE 802.1Q fundamentals
- Network connectivity testing
- Basic Layer 2 troubleshooting

## Limitations

This lab did not implement inter-VLAN routing, ACLs, DHCP or redundant trunk links. These are potential areas for subsequent practical work.

## Project Files

- `VLAN_Trunking_802.1Q_Lab.pkt` — Packet Tracer topology.
- `VLAN_Trunking_802.1Q_Technical_Report.md` — detailed technical report.
- Evidence screenshots — topology, configuration, connectivity and trunk verification.

## Learning Outcome

The lab demonstrated how VLANs maintain logical network separation and how trunk links transport traffic belonging to multiple VLANs between switches. It also reinforced the distinction between Layer 2 switching and Layer 3 routing.