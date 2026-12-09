# Independent Router-on-a-Stick Assessment

## 1. Problem and Objective

A small organisation has two departments: Operations and Customer Service. Each department requires its own network segment, but devices in both departments must communicate where permitted.

The objective was to independently configure VLAN segmentation and inter-VLAN routing using a single router interface connected to a managed switch through an 802.1Q trunk.

## 2. Environment and Tools

- Cisco Packet Tracer
- Cisco 2911 router
- Cisco 2960 switch
- Four end-user PCs

## 3. Network Design

| Department | VLAN | Network | Default Gateway |
|---|---:|---|---|
| Operations | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Customer Service | 20 | 192.168.20.0/24 | 192.168.20.1 |

### PC addressing plan

| Device | Department | IP Address |
|---|---|---|
| PC0 | Operations | 192.168.10.10 |
| PC1 | Operations | 192.168.10.11 |
| PC2 | Customer Service | 192.168.20.10 |
| PC3 | Customer Service | 192.168.20.11 |

### Switch port allocation

- Fa0/1–Fa0/2: VLAN 10 — OPERATIONS
- Fa0/3–Fa0/4: VLAN 20 — CUSTOMER-SERVICE
- GigabitEthernet0/1: Trunk connection to router GigabitEthernet0/0

## 4. Implementation

The work involved:

1. Creating VLAN 10 and VLAN 20.
2. Assigning the appropriate switch access ports to each VLAN.
3. Configuring the switch-to-router connection as an 802.1Q trunk.
4. Enabling the router's physical GigabitEthernet0/0 interface.
5. Creating router subinterfaces:
   - G0/0.10 for VLAN 10, using 192.168.10.1/24.
   - G0/0.20 for VLAN 20, using 192.168.20.1/24.
6. Configuring the PCs with their respective IP addresses and default gateways.

## 5. Testing and Observations

The following connectivity tests were confirmed successful:

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Successful |
| PC2 | PC0 | Successful |
| PC2 | PC3 | Successful |
| PC3 | PC0 | Successful |
| PC1 | PC2 | Successful |

The successful cross-VLAN tests demonstrated that traffic could pass between the two VLANs through the router.

## 6. Troubleshooting

During testing, PC0 initially had an incorrect default gateway:

- Incorrect: 192.168.20.1
- Correct: 192.168.10.1

The gateway was corrected through PC0's Desktop → IP Configuration settings.

Connectivity was tested again, and the previously unsuccessful tests subsequently worked.

This demonstrated the importance of checking endpoint IP configuration and ensuring that a device uses the gateway belonging to its own subnet.

## 7. Results

The assessment achieved its objectives:

- Two separate VLANs were created.
- Switch access ports were assigned to the correct VLANs.
- The router-switch connection operated as an 802.1Q trunk.
- Router subinterfaces provided gateways for both VLANs.
- Communication within and between the VLANs was successfully tested.

## 8. Lessons Learned

- VLANs provide logical network segmentation.
- Trunk links carry traffic from multiple VLANs over one physical connection.
- Router subinterfaces enable inter-VLAN routing using a single physical router interface.
- Correct default gateway configuration is essential for communication beyond a device's local subnet.
- Connectivity should be verified through practical testing rather than assumed from configuration alone.

## 9. Evidence

The following screenshots accompany this report:

1. Independent_Router_on_a_Stick_Topology.png
2. Independent_Router_on_a_Stick_VLAN_Assignment.png
3. Independent_Router_on_a_Stick_Trunk_Configuration.png
4. Independent_Router_on_a_Stick_Router_Subinterfaces.png
5. Independent_Router_on_a_Stick_Inter_VLAN_Test.png

Packet Tracer file: Independent_Router_on_a_Stick_Assessment.pkt

## 10. Project Status

Practical configuration, connectivity testing and evidence collection completed. Documentation prepared for portfolio inclusion.

