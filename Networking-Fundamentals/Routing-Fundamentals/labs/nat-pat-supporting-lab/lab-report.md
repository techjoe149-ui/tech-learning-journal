*NAT/PAT Configuration and Connectivity Verification*

*Project overview*

This supporting networking lab demonstrates how a Cisco router can use Network Address Translation (NAT) with Port Address Translation (PAT) to allow multiple internal hosts to communicate with a server-side test network while sharing one translated source IP address.

The lab was implemented in Cisco Packet Tracer using a Cisco 2911 router, a Cisco 2960 switch, two client PCs, and a server. Connectivity and translation behaviour were checked using ping tests, HTTP access, and Cisco IOS show commands.
Implementation note: This was a guided practical implementation. The configuration and results below describe the work performed in the lab; they should not be presented as an independently designed or independently configured deployment.

*Objectives*

- Configure router interfaces for an internal LAN and an outside test network.
- Identify the NAT inside and NAT outside interfaces.
- Use an access control list (ACL) to identify eligible internal source addresses.
- Configure PAT overload using the router's outside interface address.
- Verify client connectivity and inspect NAT translations and statistics.

*Lab environment*
Component	Details
Simulation platform	Cisco Packet Tracer
Router	Cisco 2911
Switch	Cisco 2960
End devices	PC0, PC1, Server
Cabling	Copper straight-through
NAT method	PAT (NAT overload)


*Topology and addressing*

Device/interface	IPv4 address	Subnet mask	Default gateway / role
PC0	192.168.10.10	255.255.255.0	192.168.10.1
PC1	192.168.10.11	255.255.255.0	192.168.10.1
Router G0/0	192.168.10.1	255.255.255.0	NAT inside
Router G0/1	203.0.113.1	255.255.255.0	NAT outside
Server	203.0.113.10	255.255.255.0	203.0.113.1


The server-side network uses 203.0.113.0/24, a documentation address range reserved for examples and documentation. It represents an outside test network in this simulation; it is not a real public Internet connection.
Physical connections
- PC0 FastEthernet0 → Switch FastEthernet0/1
- PC1 FastEthernet0 → Switch FastEthernet0/2
- Switch FastEthernet0/3 → Router GigabitEthernet0/0
- Router GigabitEthernet0/1 → Server FastEthernet0
Configuration
The following commands were entered on the router during the guided lab:
enable
configure terminal

interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/1
 ip address 203.0.113.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/0
 ip nat inside
 exit

interface gigabitEthernet 0/1
 ip nat outside
 exit

access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface gigabitEthernet 0/1 overload

end
write memory

*Configuration explanation*

- ip nat inside identifies the interface connected to the private LAN.
- ip nat outside identifies the interface connected to the outside test network.
- access-list 1 permit 192.168.10.0 0.0.0.255 identifies the internal subnet whose traffic is eligible for this NAT rule.
- ip nat inside source list 1 interface gigabitEthernet 0/1 overload configures PAT. It uses the address assigned to G0/1 as the translated source address and allows multiple connections to share that address by distinguishing flows with transport-layer port information.

*Verification and observations*

The following results were reported during testing:
Test	Observed result
Router ping to server	Initial test reported 80%; a repeated test reported 100%
PC0 ping to default gateway	100%
PC0 ping to server (203.0.113.10)	100%
PC1 ping to server (203.0.113.10)	100%
PC0 HTTP access to http://203.0.113.10	Page loaded successfully
PC1 HTTP access to http://203.0.113.10	Page loaded successfully
show ip nat translations	Entries for both internal clients were observed; TCP entries were visible after HTTP tests
show ip nat statistics	Reported 11 hits and 12 misses at the time it was checked


The first ping test's packet loss may have been related to initial address resolution, but that cause was not independently confirmed. The repeated successful test is recorded separately rather than treating the initial result as if it had not occurred.

The NAT statistics are a snapshot from the lab session. Hit and miss counters can change as traffic is generated, so they should not be treated as fixed expected values.

*Verification commands*

The following commands were used to inspect or can be used to re-check the router:
show ip nat translations
show ip nat statistics
show ip interface brief
show running-config


- show ip nat translations displays active translation entries.
- show ip nat statistics displays NAT counters and configuration/interface information.
- show ip interface brief provides a quick view of interface addresses and status.
- show running-config allows review of the active configuration.
An empty translation table does not by itself prove that the configuration is wrong: eligible traffic may not yet have triggered a translation.
Troubleshooting and learning points
- A successful ping to the default gateway confirms basic connectivity between a client and its local router interface, but does not alone prove that NAT is working.
- Testing access to the server and checking the translation table provide additional evidence that traffic is traversing the NAT configuration.
- The router's inside/outside interface roles must match the topology.
- The ACL must match the internal source subnet intended for translation.
- PAT overload allows multiple internal hosts to share one translated IP address; transport-layer port information distinguishes their connections.
- NAT translates address information; routing determines where packets are forwarded. They perform different functions.
Outcome
The guided Packet Tracer lab demonstrated connectivity from two internal client PCs to a server on a separate test subnet. HTTP access succeeded from both clients, and NAT translation entries for both internal source addresses were observed. The lab provided practical exposure to configuring and verifying PAT overload on a Cisco router.
Limitations and scope
- This is a simulated Packet Tracer lab, not a production network.
- The outside network is a documentation/test subnet (203.0.113.0/24), not the public Internet.
- The work was completed through guided implementation; independent design and troubleshooting competence still require further practice.
- This supporting exercise does not replace the approved major networking portfolio projects or the networking exit assessment.
- The evidence list records files reported as saved locally. Their contents have not been independently audited in this document.
Evidence


Place the following locally saved evidence files in the evidence/ directory when assembling the project in GitHub:
1. NAT-PAT-Topology-Evidence.png
2. NAT-PAT-PC0-Connectivity-Evidence.png
3. NAT-PAT-PC1-Connectivity-Evidence.png
4. NAT-PAT-HTTP-Service-Evidence.png
5. NAT-PAT-Translation-Evidence.png
6. NAT-PAT-Statistics-Evidence.png
The Packet Tracer project file is:
- NAT-PAT-Supporting-Lab.pkt

*Further development*

A useful next exercise is to introduce a deliberate configuration fault, predict its effect, diagnose it using show commands, correct it, and document the troubleshooting process without step-by-step prompting.