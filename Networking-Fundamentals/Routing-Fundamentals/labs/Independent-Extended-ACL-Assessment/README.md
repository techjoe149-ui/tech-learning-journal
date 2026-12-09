# Independent Extended ACL Assessment

## 1. Project Overview

This lab demonstrates the configuration and verification of an extended Access Control List (ACL) in a Cisco Packet Tracer network.

The scenario involves two departments:

- VLAN 10: HUMAN-RESOURCES
- VLAN 20: TECHNICAL-SUPPORT

The objective was to restrict a specific type of traffic initiated by Technical Support towards Human Resources while preserving the permitted traffic direction.

## 2. Objectives

The network policy required that:

1. Technical Support must not initiate ICMP echo requests (pings) to Human Resources.
2. Human Resources must still be able to initiate pings to Technical Support.
3. Other IPv4 traffic between the departments must remain permitted by the ACL configuration.

## 3. Environment and Tools

- Cisco Packet Tracer
- Cisco 2911 router
- Cisco 2960 switch
- Four end devices (PCs)
- VLAN 10: HUMAN-RESOURCES
- VLAN 20: TECHNICAL-SUPPORT
- Router-on-a-Stick inter-VLAN routing
- Extended IPv4 ACL

## 4. Network Addressing

| Device | Department | IP address | Default gateway |
|---|---|---|---|
| PC0 | Human Resources | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | Human Resources | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | Technical Support | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | Technical Support | 192.168.20.11/24 | 192.168.20.1 |

## 5. Baseline Connectivity

Before applying the ACL, connectivity between the two departments was tested.

- PC0 (Human Resources) successfully pinged PC2 (Technical Support).
- PC2 (Technical Support) successfully pinged PC0 (Human Resources).

These tests established that inter-VLAN routing was working before the access policy was introduced.

## 6. ACL Implementation

The following extended ACL was configured:

    ip access-list extended BLOCK-TECHSUPPORT-TO-HR
     deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
     permit ip any any

The ACL was applied inbound on router subinterface G0/0.20:

    interface gigabitEthernet 0/0.20
     ip access-group BLOCK-TECHSUPPORT-TO-HR in

### Explanation

- The source network is 192.168.20.0/24 (Technical Support).
- The destination network is 192.168.10.0/24 (Human Resources).
- The `echo` keyword matches ICMP echo requests.
- The wildcard mask `0.0.0.255` identifies the /24 network range.
- The `permit ip any any` entry permits other IPv4 traffic that does not match the preceding deny rule.

The ACL is applied inbound on the Technical Support router subinterface so that traffic entering the router from that VLAN is evaluated against the policy.

## 7. Verification

The following commands were used to inspect the ACL and its application:

    show access-lists

    show ip interface gigabitEthernet 0/0.20

The ACL inspection showed the configured deny and permit entries. The interface inspection confirmed that `BLOCK-TECHSUPPORT-TO-HR` was applied inbound on G0/0.20.

## 8. Test Results

| Test | Expected result | Observed result |
|---|---|---|
| PC2 Technical Support → PC0 Human Resources (ping) | Blocked | Failed as intended |
| PC0 Human Resources → PC2 Technical Support (ping) | Allowed | Successful |

The results demonstrated that the ACL blocked the specified ICMP echo requests from Technical Support to Human Resources while allowing the reverse ping direction.

**Testing limitation:** The `permit ip any any` rule was configured, but a separate TCP or other non-ICMP application test was not performed. Therefore, the configuration permits other IPv4 traffic by rule, but that behaviour was not independently demonstrated in this assessment.

## 9. Troubleshooting and Lessons

The assessment reinforced the importance of:

- Identifying the correct source and destination networks before writing an ACL.
- Understanding wildcard masks when matching subnets.
- Understanding ACL processing order and the first-match principle.
- Accounting for the implicit deny at the end of an ACL.
- Applying an ACL to the correct interface and direction.
- Verifying both the ACL entries and the interface application.
- Testing traffic in both directions rather than assuming that a one-way restriction blocks all communication.

## 10. Evidence

The `evidence/` directory contains screenshots documenting:

- Extended ACL configuration.
- ACL application to the router subinterface.
- Blocked traffic from Technical Support to Human Resources.
- Allowed traffic from Human Resources to Technical Support.

## 11. Project Files

- `Independent-Extended-ACL-Assessment.pkt` — Packet Tracer simulation.
- `README.md` — project overview and technical report.
- `notes.md` — learning and troubleshooting reference.
- `evidence/` — verification screenshots.

## 12. Outcome

The independent assessment successfully demonstrated the configuration, application and verification of an extended ACL that selectively blocks ICMP echo requests from one department to another while preserving the tested reverse communication direction.

The project provides practical evidence of VLAN-based network segmentation, inter-VLAN routing, extended ACL configuration and network troubleshooting.
