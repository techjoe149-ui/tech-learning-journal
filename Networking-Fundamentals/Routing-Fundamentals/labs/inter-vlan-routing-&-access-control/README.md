# Inter-VLAN Routing and Access Control

## 1. Project Overview

This lab demonstrates how to configure communication between separate VLANs using **Router-on-a-Stick**, then apply an extended Access Control List (ACL) to control traffic between the networks.

The lab was built in Cisco Packet Tracer to practise network segmentation, inter-VLAN routing, traffic filtering and network troubleshooting.

## 2. Objectives

- Create and configure separate Finance and IT VLANs.
- Assign switch access ports to the correct VLANs.
- Configure an 802.1Q trunk between a switch and router.
- Implement inter-VLAN routing using router subinterfaces.
- Configure an extended ACL to restrict selected traffic.
- Verify permitted and denied traffic.
- Troubleshoot an incorrectly configured ACL.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Simulator | Cisco Packet Tracer |
| Router | Cisco 2911 |
| Switch | Cisco 2960 |
| End devices | 4 PCs |
| Routing method | Router-on-a-Stick |
| VLAN tagging | IEEE 802.1Q |

## 4. Network Design

Two departments were represented:

- **VLAN 10 – FINANCE**
- **VLAN 20 – IT**

Each department was assigned a separate IP subnet.

| Device | VLAN | IP Address | Default Gateway |
|---|---|---|---|
| PC0 | Finance | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | Finance | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | IT | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | IT | 192.168.20.11/24 | 192.168.20.1 |

## 5. Implementation

### A. VLAN Configuration

Two VLANs were created on the switch:

```cisco
vlan 10
 name FINANCE
vlan 20
 name IT
```

Access ports were assigned to their respective VLANs:

```cisco
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10

interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
```

### B. Trunk Configuration

The switch port connecting to the router was configured as a trunk:

```cisco
interface gigabitEthernet0/1
 switchport mode trunk
```

The trunk was verified using:

```cisco
show interfaces trunk
```

### C. Router-on-a-Stick Configuration

The router used two subinterfaces to provide gateways for the VLANs:

```cisco
interface gigabitEthernet0/0
 no ip address

interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

### D. Access Control List Configuration

An extended ACL was created to block ICMP echo requests originating from the IT subnet and targeting the Finance subnet.

```cisco
ip access-list extended BLOCK-IT-TO-FINANCE
 deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 permit ip any any
```

The ACL was applied inbound on the IT subinterface:

```cisco
interface gigabitEthernet0/0.20
 ip access-group BLOCK-IT-TO-FINANCE in
```

The policy blocks only the specified ping requests, while allowing other IPv4 traffic not matched by the deny rule.

## 6. Testing and Verification

The following tests were performed:

| Test | Expected result | Observed result |
|---|---|---|
| PC0 to Finance gateway | Successful | Successful |
| PC2 to IT gateway | Successful | Successful |
| Finance to IT ping | Allowed | Successful |
| IT to Finance ping | Blocked | Blocked |
| Trunk verification | VLANs 10 and 20 active | Verified |
| Router subinterfaces | Up/up | Verified |

The results confirmed that inter-VLAN routing was operational and that the ACL enforced the intended directional ICMP restriction.

## 7. Troubleshooting

A deliberate ACL configuration error was introduced by using an incorrect source network address (`192.168.30.0`) instead of the actual IT network (`192.168.20.0`).

The issue was investigated using:

```cisco
show ip access-lists
```

The incorrect ACL entry and duplicate sequence number entries were identified.

The incorrect entry was removed using:

```cisco
no 10
```

The correct rule was then entered and connectivity tests were repeated.

The final tests confirmed that IT-to-Finance ping requests were blocked while Finance-to-IT ping requests remained successful.

## 8. Key Lessons

Through this lab, I practised:

- VLAN creation and switch port assignment.
- Separating departmental networks into different broadcast domains.
- Configuring and verifying 802.1Q trunk links.
- Implementing inter-VLAN routing using router subinterfaces.
- Understanding default gateways and traffic forwarding.
- Writing and applying extended ACLs.
- Understanding ACL direction and matching criteria.
- Diagnosing configuration errors using Cisco IOS show commands.
- Testing network behaviour before and after applying access controls.

## 9. Evidence and Project Files

The project folder contains the final Packet Tracer topology, a working backup, technical documentation and screenshots.

### Packet Tracer files

- `Inter_VLAN_Routing_ACL_FINAL.pkt`
- `Inter_VLAN_Routing_ACL_WORKING_BACKUP.pkt`

### Screenshot evidence

1. `01-Inter-VLAN-Topology.png`
2. `02-VLAN-Configuration.png`
3. `03-Trunk-Port-Verification.png`
4. `04-Router-Subinterfaces.png`
5. `05-Router-Interface-Status.png`
6. `06-Finance-Gateway-Test.png`
7. `07-IT-Gateway-Test.png`
8. `08-Allowed-Inter-VLAN-Connectivity.png`
9. `09-ACL-Configuration-and-Counters.png`
10. `10-ACL-IT-to-FINANCE-Blocked.png`
11. `11-ACL-FINANCE-to-IT-Allowed.png`

### Technical documentation

- `Inter_VLAN_Routing_ACL_Technical_Report.docx` or PDF

The technical report provides detailed explanations of each screenshot, including the configuration or test performed, observations and technical significance.

## 10. Limitations and Future Improvements

This is a foundational simulated lab. The ACL currently blocks only ICMP echo requests from IT to Finance; it does not prevent all communication between the two networks.

Possible future improvements include:

- Developing a more restrictive departmental access policy.
- Testing additional traffic types and ACL behaviour.
- Exploring named ACL sequence management.
- Extending the topology with additional departments and network services.

## 11. Project Status

**Configuration and testing:** Completed and verified in Cisco Packet Tracer.

**Local evidence:** Final `.pkt` file and 11 screenshots saved.



*This project forms part of my practical learning in networking, infrastructure administration and cybersecurity fundamentals.*