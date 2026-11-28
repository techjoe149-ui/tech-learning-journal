# DHCP Fundamentals

## 1. Introduction

Dynamic Host Configuration Protocol (DHCP) is a network service that automatically provides devices with the network configuration they need to communicate.

Instead of manually configuring every computer, an administrator can use DHCP to assign:

- IP address
- Subnet mask
- Default gateway
- DNS server
- Lease duration

DHCP is important in workplaces because it reduces manual configuration, prevents many addressing errors and makes network administration easier.

## 2. How DHCP Works: DORA

DHCP uses a four-step process known as DORA.

1. **Discover:** The client broadcasts a request to locate available DHCP servers.
2. **Offer:** A DHCP server offers an available IP address and configuration.
3. **Request:** The client requests the offered address.
4. **Acknowledge:** The server confirms the assignment and provides the lease.

DHCP normally uses UDP port 67 on the server side and UDP port 68 on the client side.

## 3. DHCP Leases

A DHCP lease is the period during which a client is permitted to use an assigned IP address.

When a lease approaches renewal time, the client attempts to renew it. If renewal fails, the client may attempt to obtain a new lease.

Administrators should understand lease duration because it affects address availability and the behaviour of devices that frequently connect and disconnect.

## 4. DHCP Scopes and Address Pools

A DHCP scope defines the range of IP addresses available for assignment within a network.

For example:

- Network: 192.168.50.0/24
- Possible host range: 192.168.50.1–192.168.50.254
- Example DHCP pool: 192.168.50.50–192.168.50.200

A scope may also include exclusions and reservations.

- **Exclusion:** An address or range withheld from automatic assignment.
- **Reservation:** A configuration that associates a particular client with a specific IP address.

### Scope exhaustion

Scope exhaustion occurs when all available addresses in a DHCP pool have been allocated.

New devices may then fail to obtain an address.

An administrator should investigate available addresses, lease duration, inactive leases and the scope configuration before expanding a pool.

## 5. APIPA

Automatic Private IP Addressing (APIPA) allows a device to assign itself an address in:

169.254.0.0/16

A device using an APIPA address generally indicates that it has not successfully obtained an IPv4 configuration from DHCP.

For example:

169.254.18.42

This should trigger investigation rather than an immediate assumption about the cause.

Possible causes include:

- DHCP server unavailable.
- Device connected to the wrong network.
- Wi-Fi or Ethernet connectivity problem.
- DHCP scope exhaustion.
- DHCP relay or VLAN configuration issue.
- Client authentication or access-control restrictions.

APIPA is a symptom, not a complete diagnosis.

## 6. Practical Lab: Inspecting DHCP Configuration on macOS

### Objective

Inspect the DHCP configuration assigned to the MacBook and identify the important network parameters.

### Environment

- Device: MacBook Pro 2017
- Operating system: macOS Ventura
- Interface examined: en0
- Tool: macOS Terminal

### Command used

```bash
ipconfig getpacket en0
```

### Observed results

The command returned a DHCP acknowledgement and configuration information.

| Parameter | Observed value |
|---|---|
| Assigned IP address | 192.168.100.21 |
| Subnet mask | 255.255.255.0 |
| DHCP server | 192.168.100.1 |
| Router | 192.168.100.1 |
| DNS server | 192.168.100.1 |
| Lease duration | 86,400 seconds |
| DHCP response | ACK |

The lease duration corresponds to 24 hours.

### Observations and interpretation

- The device successfully received DHCP configuration.
- The subnet mask indicates a /24 network.
- The router address identifies the configured default gateway.
- The DHCP server address identifies the server that issued the configuration.
- The DNS address identifies the configured resolver.

The fact that the DHCP server, router and DNS server share an IP address does not prove that all three services run on the same physical device.

**Privacy note:** Before publishing terminal screenshots, remove MAC addresses and any other information that could expose personal or network details.

## 7. Workplace Troubleshooting Simulation: Client Receives APIPA

### Scenario

A fictional employee reports that their laptop cannot access the company network.

Other employees are working normally.

The laptop reports:

- IP address: 169.254.18.42
- Subnet mask: 255.255.0.0
- No default gateway
- No usable DNS configuration

### Initial interpretation

The APIPA address indicates that the laptop did not successfully obtain its expected DHCP configuration.

The fact that other users are connected suggests that the problem may be limited to the affected device, its network connection or its access configuration.

### Simulated investigation

The fictional investigation identifies that the laptop's MAC address was missing from an authorised-client list in the simulated network policy.

The policy is corrected in the simulation.

### Simulated result

The laptop subsequently receives:

- IP address: 192.168.50.24
- Subnet mask: 255.255.255.0
- Gateway: 192.168.50.1
- DNS: 192.168.50.1

### Important distinction

This was a fictional workplace troubleshooting exercise. It was not an actual company incident or a real network configuration change.

A real technician should verify the network connection, client configuration, DHCP availability, VLAN and access policies before concluding that an authorisation list is responsible.

## 8. Useful DHCP Troubleshooting Commands

### macOS

Inspect DHCP packet information:

```bash
ipconfig getpacket en0
```

Inspect network interface information:

```bash
ifconfig
```

Inspect DNS configuration:

```bash
scutil --dns
```

### Windows

Display IP configuration:

```cmd
ipconfig /all
```

Release the current DHCP configuration:

```cmd
ipconfig /release
```

Request a new DHCP configuration:

```cmd
ipconfig /renew
```

These Windows commands should be practised in an appropriate Windows environment before claiming practical proficiency.

## 9. DHCP Troubleshooting Workflow

When a device cannot obtain a valid network configuration, follow a structured process.

1. Confirm whether the device is connected to the correct Wi-Fi or Ethernet network.
2. Inspect its current IP address and subnet mask.
3. Check whether it has received a default gateway and DNS server.
4. Identify whether it has an APIPA address.
5. Compare the affected device with a working device on the same network.
6. Investigate DHCP server availability and scope capacity.
7. Check VLAN, DHCP relay and authorised access policies where relevant.
8. Renew the DHCP lease when appropriate.
9. Test gateway reachability and DNS resolution.
10. Record findings, corrective action and the final result.

A technician should not assume that every DHCP problem has the same cause.

## 10. What I Have Demonstrated

### Practical work completed

- Executed `ipconfig getpacket en0` on macOS.
- Inspected the DHCP acknowledgement.
- Identified the assigned IP address.
- Interpreted the subnet mask.
- Identified the DHCP server, gateway and DNS configuration.
- Interpreted the lease duration.
- Analysed a fictional APIPA troubleshooting scenario.

### Concepts covered

- DHCP purpose and workplace relevance.
- DORA process.
- DHCP leases and renewal.
- Scopes and address pools.
- Exclusions and reservations.
- Scope exhaustion.
- APIPA and its significance.
- DHCP troubleshooting principles.

## 11. Areas Requiring More Practice

Understanding the concepts is not the same as being independently competent at troubleshooting a production network.

The following areas require further practical work:

1. **Independent DHCP troubleshooting:** Diagnose different failure scenarios without being given the root cause.
2. **Lease renewal:** Practise observing lease behaviour and renewal on a suitable system.
3. **Scope management:** Design address pools, exclusions and reservations.
4. **Scope exhaustion:** Diagnose a simulated network with no available DHCP addresses.
5. **VLANs and DHCP relay:** Understand how clients in different subnets reach a DHCP server.
6. **DHCP packet analysis:** Identify DHCP Discover, Offer, Request and Acknowledgement messages in an authorised lab capture.
7. **Windows administration:** Practise `ipconfig /all`, `/release` and `/renew`.

## 12. Competency Checklist

| Competency | Status |
|---|---|
| Explain DHCP purpose | Covered |
| Explain DORA | Covered |
| Explain DHCP leases | Covered |
| Explain scopes and address pools | Covered |
| Explain APIPA | Covered |
| Inspect DHCP configuration on macOS | Practised |
| Interpret DHCP packet output | Practised |
| Analyse an APIPA scenario | Simulated |
| Independently troubleshoot varied DHCP failures | Further practice required |
| Configure a DHCP server and scope | Further practice required |
| Analyse DHCP traffic in Wireshark | Further practice required |
| Practise Windows DHCP commands | Further practice required |

## 13. Conclusion

DHCP is an essential network service that enables devices to obtain the configuration required for network communication.

The fundamentals and an initial macOS inspection lab have been covered. However, additional practical work is required before claiming independent DHCP troubleshooting or administration competence.

The next learning stage should reinforce independent diagnosis, scope management and DHCP packet analysis.

**Learning status:** Fundamentals covered; practical competency still developing.
