# TECHNICAL PROJECT REPORT
# Inter-VLAN Routing and Access Control

**Technology:** Cisco Packet Tracer  
**Project Area:** Networking and Infrastructure Security  
**Lab Type:** Practical Network Configuration and Troubleshooting


## 1. Project Overview

This project involved designing and configuring a small departmental network using Cisco Packet Tracer. The network separates two departments, Finance and IT, into different Virtual Local Area Networks (VLANs).

Initially, the two VLANs operate as separate Layer 2 broadcast domains. To enable controlled communication between them, Router-on-a-Stick inter-VLAN routing was implemented using a router and an IEEE 802.1Q trunk connection.

An extended Access Control List (ACL) was subsequently configured to restrict ICMP echo requests originating from the IT network and targeting the Finance network.

The lab also included a deliberate configuration error to practise identifying, diagnosing and correcting ACL problems.

## 2. Project Objectives

The objectives were to:

1. Create and configure separate Finance and IT VLANs.
2. Assign switch access ports to the correct VLANs.
3. Configure an 802.1Q trunk between the switch and router.
4. Implement inter-VLAN routing using router subinterfaces.
5. Configure an extended ACL to restrict selected network traffic.
6. Verify permitted and denied communication.
7. Introduce and troubleshoot a configuration error.
8. Document the implementation and testing evidence.

## 3. Lab Environment and Tools

| Component | Specification |
|---|---|
| Network simulator | Cisco Packet Tracer |
| Router | Cisco 2911 |
| Switch | Cisco 2960 |
| End devices | Four PCs |
| Routing method | Router-on-a-Stick |
| VLAN tagging | IEEE 802.1Q |
| Access control | Extended IPv4 ACL |

## 4. Network Design and IP Addressing

### 4.1 Network topology

The topology consists of one router connected to one switch through a trunk link. Four PCs are connected to the switch and divided between two departmental VLANs.

- VLAN 10 represents the Finance department.
- VLAN 20 represents the IT department.
- The router provides the default gateway for each VLAN through separate subinterfaces.

### 4.2 IP addressing plan

| Device | Department | VLAN | IP address | Default gateway |
|---|---|---:|---|---|
| PC0 | Finance | 10 | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | Finance | 10 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | IT | 20 | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | IT | 20 | 192.168.20.11/24 | 192.168.20.1 |

### 4.3 Switch port allocation

| Switch port | Connected device | VLAN |
|---|---|---:|
| Fa0/1 | PC0 | 10 |
| Fa0/2 | PC1 | 10 |
| Fa0/3 | PC2 | 20 |
| Fa0/4 | PC3 | 20 |
| Gig0/1 | Router G0/0 | Trunk |

## 5. Implementation and Configuration

### 5.1 VLAN creation and port assignment

Two VLANs were created on the Cisco 2960 switch.

```cisco
vlan 10
 name FINANCE
vlan 20
 name IT
```

The access ports were assigned to their respective VLANs:

```cisco
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10

interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
```

The VLAN configuration was checked using:

```cisco
show vlan brief
```

### 5.2 Trunk configuration

The switch port connected to the router was configured as a trunk:

```cisco
interface gigabitEthernet0/1
 switchport mode trunk
```

The trunk carries traffic from both VLANs over the same physical connection.

Verification command:

```cisco
show interfaces trunk
```

### 5.3 Router-on-a-Stick configuration

The router was configured with two logical subinterfaces on its physical GigabitEthernet0/0 interface.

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

Each subinterface was assigned the default gateway address for its corresponding VLAN.

The interface status was verified using:

```cisco
show ip interface brief
```

### 5.4 Extended ACL configuration

The objective was to block ICMP echo requests from the IT subnet to the Finance subnet while allowing other IPv4 traffic not explicitly denied by the ACL.

The ACL was configured as follows:

```cisco
ip access-list extended BLOCK-IT-TO-FINANCE
 deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 permit ip any any
```

It was applied inbound on the IT router subinterface:

```cisco
interface gigabitEthernet0/0.20
 ip access-group BLOCK-IT-TO-FINANCE in
```

The `deny` statement matches ICMP echo requests from the IT subnet to the Finance subnet. The `permit ip any any` statement allows other IPv4 traffic that does not match the deny rule.

The ACL therefore restricts the specified ping requests; it does not block all communication from IT to Finance.

## 6. Testing and Verification

Testing was performed to establish that the network operated correctly before and after applying the ACL.

| Test | Expected behaviour | Observed result |
|---|---|---|
| PC0 to Finance gateway | Successful | Successful |
| PC2 to IT gateway | Successful | Successful |
| Finance to IT ping | Allowed | Successful |
| IT to Finance ping | Blocked by ACL | Blocked |
| Switch trunk verification | VLANs 10 and 20 carried | Verified |
| Router subinterface status | Interfaces operational | Up/up |

The results confirmed that inter-VLAN routing was functioning and that the ACL enforced the intended directional ICMP restriction.

## 7. Screenshot Evidence and Technical Explanations

This section explains each of the eleven screenshots captured during the lab. Each figure identifies what was configured or tested, the observed result and its technical significance.

### Figure 1: Inter-VLAN Network Topology

**Evidence file:** `01-Inter-VLAN-Topology.png`

**Explanation:**  
This screenshot presents the complete Packet Tracer network topology, consisting of a Cisco 2911 router, a Cisco 2960 switch and four end devices. The PCs are divided into Finance and IT departmental networks. The router is connected to the switch through a trunk link.

**Observation:**  
The topology shows the physical connections between the network devices and the separation of the four PCs into two departmental groups.

**Technical significance:**  
The topology provides a visual representation of the network design and shows how the devices are connected to support VLAN segmentation and inter-VLAN routing.

### Figure 2: VLAN Configuration and Port Assignment

**Evidence file:** `02-VLAN-Configuration.png`

**Explanation:**  
The switch VLAN configuration was inspected using the `show vlan brief` command. This command displays the VLANs configured on the switch and the access ports assigned to each VLAN.

**Observation:**  
VLAN 10, named FINANCE, contains Fa0/1 and Fa0/2. VLAN 20, named IT, contains Fa0/3 and Fa0/4.

**Technical significance:**  
This confirms that departmental devices have been assigned to their intended Layer 2 broadcast domains. Correct VLAN membership is essential for network segmentation.

### Figure 3: Trunk Port Verification

**Evidence file:** `03-Trunk-Port-Verification.png`

**Explanation:**  
The trunk connection between the switch and router was inspected using the `show interfaces trunk` command.

**Observation:**  
GigabitEthernet0/1 is operating as a trunk using 802.1Q encapsulation. VLANs 10 and 20 are active on the trunk.

**Technical significance:**  
This confirms that traffic from both departmental VLANs can travel over the same physical switch-to-router connection while retaining VLAN identification.

### Figure 4: Router Subinterface Configuration

**Evidence file:** `04-Router-Subinterfaces.png`

**Explanation:**  
The router running configuration was inspected to verify the subinterfaces used for Router-on-a-Stick routing.

**Observation:**  
GigabitEthernet0/0.10 is configured with VLAN tag 10 and gateway address `192.168.10.1`. GigabitEthernet0/0.20 is configured with VLAN tag 20 and gateway address `192.168.20.1`.

**Technical significance:**  
This demonstrates how one physical router interface can provide Layer 3 gateway services to multiple VLANs through logical subinterfaces.

### Figure 5: Router Interface Status

**Evidence file:** `05-Router-Interface-Status.png`

**Explanation:**  
The `show ip interface brief` command was used to inspect the operational state and IP addresses of the router interfaces.

**Observation:**  
The physical GigabitEthernet0/0 interface and both configured subinterfaces are shown as up/up.

**Technical significance:**  
The output confirms that the router interfaces are operational. This is an important verification step before investigating higher-level connectivity problems.

### Figure 6: Finance Default Gateway Connectivity

**Evidence file:** `06-Finance-Gateway-Test.png`

**Explanation:**  
A ping test was performed from PC0, belonging to the Finance VLAN, to its default gateway at `192.168.10.1`.

**Observation:**  
The ping test was successful.

**Technical significance:**  
This confirms that PC0 can communicate with its router gateway. It provides evidence that the Finance VLAN connection and corresponding router subinterface are functioning.

### Figure 7: IT Default Gateway Connectivity

**Evidence file:** `07-IT-Gateway-Test.png`

**Explanation:**  
A ping test was performed from PC2, belonging to the IT VLAN, to its default gateway at `192.168.20.1`.

**Observation:**  
The ping test was successful.

**Technical significance:**  
This confirms that the IT VLAN can reach its router gateway and that the corresponding router subinterface is operational.

### Figure 8: Permitted Inter-VLAN Connectivity

**Evidence file:** `08-Allowed-Inter-VLAN-Connectivity.png`

**Explanation:**  
A connectivity test was performed from PC0 in the Finance VLAN to PC2 in the IT VLAN after inter-VLAN routing and the ACL had been configured.

**Observation:**  
The ping from Finance to IT was successful.

**Technical significance:**  
This demonstrates that inter-VLAN routing is functioning and that the ACL does not block the tested Finance-to-IT ICMP echo requests. It also confirms that the access policy is directional.

### Figure 9: ACL Configuration and Match Counters

**Evidence file:** `09-ACL-Configuration-and-Counters.png`

**Explanation:**  
The router's ACL was inspected using:

```cisco
show ip access-lists
```

This command displays the configured access-control entries and their match counters.

**Observation:**  
The output shows the intended deny statement for ICMP echo requests from `192.168.20.0/24` to `192.168.10.0/24`, followed by the `permit ip any any` statement. The permit entry also displays match counters.

**Technical significance:**  
This confirms that the intended ACL rules are present on the router. Match counters provide additional evidence that traffic has been evaluated against the ACL entries.

### Figure 10: IT-to-Finance Ping Blocked

**Evidence file:** `10-ACL-IT-to-FINANCE-Blocked.png`

**Explanation:**  
A ping test was performed from PC2 in the IT VLAN to PC0 in the Finance VLAN after the ACL was applied.

**Observation:**  
The ping requests were unsuccessful.

**Technical significance:**  
This demonstrates that the ACL is enforcing the configured restriction on ICMP echo requests originating from the IT subnet and targeting the Finance subnet.

### Figure 11: Finance-to-IT Ping Allowed

**Evidence file:** `11-ACL-FINANCE-to-IT-Allowed.png`

**Explanation:**  
A reverse-direction ping test was performed from PC0 in the Finance VLAN to PC2 in the IT VLAN.

**Observation:**  
The ping test was successful.

**Technical significance:**  
This confirms that the ACL's directional restriction does not prevent the tested Finance-to-IT echo requests. Together with Figure 10, this demonstrates the intended directional behaviour of the access-control policy.

## 8. Troubleshooting and Fault Diagnosis

### 8.1 Deliberate ACL configuration error

A deliberate error was introduced during ACL configuration. The source network was incorrectly entered as `192.168.30.0` instead of the actual IT subnet, `192.168.20.0`.

This meant that the deny statement did not match the intended IT source network.

### 8.2 Diagnostic process

The ACL was inspected using:

```cisco
show ip access-lists
```

The output revealed the incorrect source network address and duplicate entries using sequence number 10.

### 8.3 Corrective action

The incorrect entry was removed using:

```cisco
no 10
```

The correct ACL statement was then entered:

```cisco
deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
```

The ACL was inspected again to verify the corrected configuration.

### 8.4 Retesting

After correcting the ACL:

- IT-to-Finance ping requests were blocked.
- Finance-to-IT ping requests remained successful.

**Troubleshooting lesson:**  
The exercise demonstrated the importance of checking source and destination network addresses, inspecting ACL entries and counters, and repeating connectivity tests after configuration changes.

## 9. Results and Achievements

The lab achieved the following results:

- Created two separate departmental VLANs.
- Assigned access ports to the correct VLANs.
- Configured an 802.1Q trunk connection.
- Implemented Router-on-a-Stick inter-VLAN routing.
- Verified router gateway connectivity.
- Configured an extended ACL for directional ICMP filtering.
- Confirmed that the specified IT-to-Finance ping requests were blocked.
- Confirmed that the tested Finance-to-IT ping requests were allowed.
- Diagnosed and corrected an intentionally introduced ACL configuration error.

The final configuration was saved in the Packet Tracer project file.

## 10. Limitations and Potential Improvements

This lab demonstrates foundational VLAN routing and access-control concepts in a simulated environment.

The ACL restricts ICMP echo requests only. It does not prevent all IPv4 communication between the IT and Finance networks because the remaining traffic is explicitly permitted by `permit ip any any`.

Potential improvements include:

- Developing a more restrictive departmental access-control policy.
- Testing additional traffic types and ACL matching behaviour.
- Exploring more complex network segmentation.
- Extending the topology with additional departments and network services.
- Evaluating the configuration in a more realistic multi-device environment.

The simulation does not establish how the design would perform under real production traffic or operational conditions.

## 11. Project Files and Evidence

The project folder contains the following files:

### Packet Tracer configurations

- `Inter_VLAN_Routing_ACL_FINAL.pkt` — final verified configuration.
- `Inter_VLAN_Routing_ACL_WORKING_BACKUP.pkt` — working backup.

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

### Documentation

- `README.md` — project introduction and overview.
- `Inter_VLAN_Routing_ACL_Technical_Report.docx` or PDF — detailed technical documentation.

## 12. Conclusion

This project provided practical experience in configuring departmental network segmentation, trunk links, Router-on-a-Stick inter-VLAN routing and extended ACLs.

The implementation demonstrated that routing enables communication between separate VLANs, while access-control policies can restrict selected traffic according to source, destination and protocol.

The troubleshooting exercise reinforced the importance of verifying configurations and testing network behaviour rather than assuming that a command has produced the intended result.

**Project verification status:** Configuration and testing completed and confirmed in Cisco Packet Tracer. Local Packet Tracer files and eleven screenshots saved. 


