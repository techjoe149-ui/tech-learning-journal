1. VLANs (Virtual Local Area Networks)

A VLAN is a logical division of a physical switch network into separate Layer 2 broadcast domains.

In our lab, we created:

VLAN 10 – FINANCE
Network: 192.168.10.0/24

VLAN 20 – IT
Network: 192.168.20.0/24

Switch port assignments:
Fa0/1 and Fa0/2 – Finance
Fa0/3 and Fa0/4 – IT

Important concepts:
- An access port normally belongs to one VLAN.
- Devices in the same VLAN can communicate at Layer 2, subject to other conditions.
- Different VLANs are separate broadcast domains.
- A Layer 2 switch does not normally route traffic between VLANs.

Remember: 
Creating VLANs separates networks. It does not automatically enable communication between them.


2. TRUNKING AND IEEE 802.1Q

A trunk is a switch connection that carries traffic belonging to multiple VLANs over one physical link.

We configured:

interface gigabitEthernet0/1
 switchport mode trunk

Verification command:

show interfaces trunk

IEEE 802.1Q is the VLAN tagging standard used to identify which VLAN an Ethernet frame belongs to when travelling across a trunk.

Important distinction:
A trunk carries multiple VLANs. It does not perform routing between them.


3. INTER-VLAN ROUTING

Inter-VLAN routing allows devices in different VLANs and IP networks to communicate.

We used a Cisco 2911 router and Router-on-a-Stick.

Router-on-a-Stick uses one physical router interface with multiple logical subinterfaces.

Configuration:

interface gigabitEthernet0/0
 no ip address

interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

Important commands:

show ip interface brief
show running-config
show ip route

Default gateways:

Finance: 192.168.10.1
IT: 192.168.20.1

A default gateway is the device a host sends traffic to when the destination is outside its local IP network.

Remember:
A device can have the correct IP address but still fail to communicate with other networks if its default gateway is incorrect.


4. ACCESS CONTROL LISTS (ACLs)

An ACL is a set of rules used by network devices to permit or deny traffic based on specified criteria.

Depending on the ACL type, criteria can include:
- Source IP address
- Destination IP address
- Protocol
- Source and destination ports

Our objective:
Block ICMP echo requests from IT to Finance while allowing the tested Finance-to-IT ping communication.

ACL configuration:

ip access-list extended BLOCK-IT-TO-FINANCE
 deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 permit ip any any

Application:

interface gigabitEthernet0/0.20
 ip access-group BLOCK-IT-TO-FINANCE in

Understanding the rule:

deny = Block matching traffic.
icmp = Match ICMP traffic.
192.168.20.0 = Source network (IT).
0.0.0.255 = Source wildcard mask.
192.168.10.0 = Destination network (Finance).
0.0.0.255 = Destination wildcard mask.
echo = Match ICMP echo requests.

The command:

permit ip any any

Allows other IPv4 traffic that does not match an earlier ACL rule.

Remember:
Our ACL blocks specified ping requests. It does not block all IT-to-Finance communication.


5. WILDCARD MASKS

A wildcard mask tells an ACL which parts of an IP address must match.

For our /24 networks:

Subnet mask: 255.255.255.0
Wildcard mask: 0.0.0.255

The wildcard mask is the inverse of the subnet mask.

You should practise calculating wildcard masks for different subnet sizes.


6. ACL DIRECTION: INBOUND AND OUTBOUND

We applied our ACL inbound on the IT router subinterface:

interface gigabitEthernet0/0.20
 ip access-group BLOCK-IT-TO-FINANCE in

Inbound means traffic entering the router through that particular interface or subinterface.

Our ACL checks traffic entering through the IT subinterface.

Why did Finance-to-IT ping still work?

The Finance-originated ping request entered the router through the Finance subinterface, not the IT subinterface.

The reply from IT was not an ICMP echo request. It therefore matched the permit rule.

Remember:
ACL direction and traffic matching criteria determine which packets are affected.

An ACL is not automatically a stateful firewall.


7. NETWORK TROUBLESHOOTING

We deliberately introduced an incorrect source network in our ACL.

Incorrect source:
192.168.30.0

Correct source:
192.168.20.0

We investigated using:

show ip access-lists

We identified the incorrect rule and duplicate sequence number entries.

We removed the incorrect entry:

no 10

We then entered the correct rule and repeated our tests.

Troubleshooting process:

1. Identify the expected behaviour.
2. Test the actual behaviour.
3. Inspect the relevant configuration.
4. Identify the difference.
5. Correct the problem.
6. Repeat the test.

Remember:
Never assume a configuration is correct simply because the command was accepted.


8. IMPORTANT CISCO COMMANDS

show vlan brief
Displays VLANs and access port assignments.

show interfaces trunk
Displays trunk status and VLANs carried.

show ip interface brief
Displays interface IP addresses and status.

show running-config
Displays the current device configuration.

show ip route
Displays the router routing table.

show ip access-lists
Displays ACL rules and match counters.

ping
Tests basic connectivity.

traceroute
Investigates the path taken by packets.

no 10
Removes ACL entry sequence 10 when entered in the relevant ACL configuration mode.


9. MAIN LESSONS

- VLANs separate networks into different broadcast domains.
- Trunks carry multiple VLANs over one physical connection.
- 802.1Q identifies VLAN traffic across trunks.
- Router-on-a-Stick enables communication between VLANs.
- Default gateways allow hosts to reach other networks.
- ACLs control traffic according to configured matching rules.
- ACL direction matters.
- Troubleshooting requires testing and inspecting configurations.