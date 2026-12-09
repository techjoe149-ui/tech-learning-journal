*NAT/PAT Supporting Lab — Cisco Packet Tracer*

A guided practical lab demonstrating Cisco NAT with PAT overload. Two internal client PCs use one translated router interface address to reach a server on a separate simulated test network.


*What this lab demonstrates*

- Configuring router interfaces for inside and outside NAT roles.
- Using an ACL to identify the internal subnet eligible for translation.
- Configuring PAT overload with the outside interface address.
- Verifying client connectivity, HTTP access, NAT translations, and NAT statistics.


*Environment*

- Cisco Packet Tracer
- Cisco 2911 router
- Cisco 2960 switch
- Two client PCs and one server
Addressing summary
Device	Address
PC0	192.168.10.10/24
PC1	192.168.10.11/24
Router G0/0 — inside	192.168.10.1/24
Router G0/1 — outside	203.0.113.1/24
Server	203.0.113.10/24


203.0.113.0/24 is a documentation/test range used for the simulated outside network; this lab does not connect to the public Internet.
Key PAT command
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface gigabitEthernet 0/1 overload
The overload keyword enables multiple internal connections to share the outside interface IP address, with transport-layer port information distinguishing the connections.
Results
- PC0 successfully pinged its gateway and the server.
- PC1 successfully pinged the server.
- HTTP access to the server succeeded from both PCs.
- NAT translation entries for both internal clients were observed.
- NAT statistics showed 11 hits and 12 misses when checked.
See [NAT-PAT-Lab-Report.md](NAT-PAT-Lab-Report.md) for the full topology, configuration, verification observations, troubleshooting notes, and limitations.
Evidence and lab file
- Packet Tracer file: NAT-PAT-Supporting-Lab.pkt
- Evidence screenshots: evidence/


*Expected evidence filenames*:

- NAT-PAT-Topology-Evidence.png
- NAT-PAT-PC0-Connectivity-Evidence.png
- NAT-PAT-PC1-Connectivity-Evidence.png
- NAT-PAT-HTTP-Service-Evidence.png
- NAT-PAT-Translation-Evidence.png
- NAT-PAT-Statistics-Evidence.png


*Implementation note*
This was a guided practical implementation, not an independently designed or independently configured deployment.