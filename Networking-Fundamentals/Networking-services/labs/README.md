# IP Addressing and Network Services

## 1. Overview
This lab explores how the Domain Name System (DNS) translates domain names into IP addresses and how DNS resolution can be examined using macOS command-line tools.

## 2. Objective
- Understand the purpose and basic operation of DNS.
- Identify the roles of DNS resolvers and authoritative servers.
- Examine DNS records, including A, AAAA, MX, CNAME and NS.
- Practise DNS queries using macOS Terminal.
- Develop basic DNS troubleshooting skills.

## 3. Environment and Tools
- **Operating System:** macOS Ventura
- **Device:** MacBook Pro (2017)
- **Interface:** macOS Terminal
- **Tools:** `nslookup`, `dig`, `scutil`

## 4. Practical Work Completed

### DNS Lookup Using nslookup

**Command:**
```bash
nslookup example.com
```

**Observations:**
- The configured DNS resolver returned a response.
- Resolver address: `192.168.100.1`
- DNS port: `53`
- Two IPv4 addresses were returned:
  - `104.20.23.154`
  - `172.66.147.243`
- The response was identified as non-authoritative.

**Result:** DNS resolution for `example.com` was successful during this test.

## 5. Key Concepts Learned
- DNS translates domain names into IP addresses.
- DNS resolution involves resolvers and DNS server hierarchies.
- A records map domain names to IPv4 addresses.
- AAAA records map domain names to IPv6 addresses.
- MX records identify mail servers.
- CNAME records provide domain-name aliases.
- NS records identify authoritative name servers.

## 6. Current Status
**In progress.**

The initial DNS lookup was successful. Further practical exercises and troubleshooting tests remain outstanding.

## 7. Next Steps
- Examine DNS responses using `dig`.
- Query specific DNS record types.
- Inspect macOS DNS configuration.
- Perform practical DNS troubleshooting.
- Document findings and lessons learned.

---
*This lab is part of my Networking learning track, developed through practical exercises, testing and troubleshooting as part of my technical career development roadmap.*





### Exercise 2: dig

## 5. Practical Exercise 2: DNS Inspection Using `dig`

### Objective
Use the `dig` command-line utility to inspect DNS responses and retrieve IPv4 address records for a domain.

### Environment
- Operating System: macOS Ventura
- Tool: Terminal
- Utility: `dig`

### Test 1: General DNS Query

**Command:**
```bash
dig example.com
```

**Observations:**
- Query status: `NOERROR`
- DNS records returned: 2
- DNS record type: A (IPv4)
- DNS resolver: `192.168.100.1`
- DNS port: `53`
- Query time: `116 msec`
- TTL observed: `35 seconds`

**Returned IPv4 addresses:**
- `104.20.23.154`
- `172.66.147.243`

### Test 2: Explicit IPv4 Record Query

**Command:**
```bash
dig example.com A
```

**Observations:**
- Query status: `NOERROR`
- DNS records returned: 2
- DNS record type: A
- DNS resolver: `192.168.100.1`
- DNS port: `53`
- Query time: `101 msec`
- TTL observed: `91 seconds`

**Returned IPv4 addresses:**
- `104.20.23.154`
- `172.66.147.243`

### Key Technical Findings

1. The `dig` utility provides detailed information about DNS queries and responses.
2. `NOERROR` indicates that the DNS query completed successfully.
3. An A record maps a domain name to an IPv4 address.
4. A domain can return multiple IPv4 records.
5. TTL (Time to Live) indicates how long a DNS record may remain cached.
6. Query time measures how long the DNS response took.
7. The responding DNS resolver in both tests was `192.168.100.1`.

### Results

Both DNS queries successfully resolved `example.com` and returned two IPv4 addresses.

The explicit A-record query confirmed how to request a specific DNS record type using `dig`.

### Exercise Status
**Completed.** Both tests executed successfully.

### Next Exercise
Investigate IPv6 DNS records using:

```bash
dig example.com AAAA
```




### Exercise 3: A and AAAA Records

**Objective**

Practise querying specific DNS record types and distinguish between IPv4 and IPv6 address resolution.

**Environment and Tools**
- Operating System: macOS Ventura
- Terminal
- DNS utilities: `dig`
- Test domain: `example.com`

**Part A: Querying an A Record (IPv4)**

Command:

```bash
dig example.com A
```

**Observed results:**
- Status: `NOERROR`
- Query type: `A`
- Records returned: 2
- IPv4 addresses:
  - `104.20.23.154`
  - `172.66.147.243`
- DNS resolver: `192.168.100.1`
- Query time: 101 msec

**Observation:** The A record query successfully returned two IPv4 addresses associated with `example.com`.

**Part B: Querying an AAAA Record (IPv6)**

Command:

```bash
dig example.com AAAA
```

**Observed results:**
- Status: `NOERROR`
- Query type: `AAAA`
- Records returned: 2
- IPv6 addresses:
  - `2606:4700:10::6814:179a`
  - `2606:4700:10::ac42:93f3`
- DNS resolver: `192.168.100.1`
- Query time: 94 msec
- TTL: 76 seconds

**Observation:** The AAAA query successfully returned two IPv6 addresses.

**Key Concepts Demonstrated**

| DNS Record | Function |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |

- `NOERROR` indicates that the DNS query completed without a DNS error.
- `ANSWER: 2` indicates that two DNS records were returned.
- TTL (Time to Live) indicates how long a DNS record may remain cached.
- Query time indicates how long the DNS response took.
- DNS can return multiple address records for one domain.

**Result**

Successfully queried both A and AAAA records using `dig`. The tests demonstrated successful IPv4 and IPv6 DNS resolution for the selected domain.

**Learning Outcome**

Developed practical experience querying specific DNS record types and interpreting DNS response information.

**Status:** Exercise completed.




### Exercise 4: Inspecting macOS DNS Configuration

**Objective**

Inspect the DNS resolver configuration on macOS and identify the nameserver used by the computer.

**Environment and Tools**
- Operating System: macOS Ventura
- Terminal
- macOS `scutil` utility

**Command Executed**

```bash
scutil --dns
```

**Observed Results**

The primary resolver configuration showed:

- Nameserver: `192.168.100.1`
- Network interface: `en0`
- Resolver status: `Reachable, Directly Reachable Address`

Additional resolver entries were associated with local multicast DNS and IPv4/IPv6 reverse-lookup domains.

The scoped DNS configuration also listed `192.168.100.1`.

**Analysis**

The configured nameserver matched the DNS server reported by the earlier `nslookup` and `dig` exercises.

This provides evidence that the Mac's DNS queries were being handled through the configured resolver at `192.168.100.1`.

The additional `mdns` resolver entries serve specialised local-network and reverse-lookup purposes. Their not-reachable status does not, by itself, establish a problem with the primary DNS resolver.

**Result**

Successfully inspected the macOS DNS configuration and identified the configured nameserver and associated network interface.

**Learning Outcome**

Developed practical experience examining DNS resolver settings and relating operating-system configuration to DNS query results.

**Status:** Exercise completed. DNS troubleshooting remains outstanding. 



*DHCP INVESTIGATION ON MY MAC - screenshot :dhcp investigation.png*



## DHCP Fundamentals and Practical Mac Lab

### Practical Exercise 1: Inspecting DHCP Configuration on macOS

**Objective**

Inspect the DHCP configuration assigned to the MacBook and identify the network information supplied by the DHCP server.

**Environment and Tools**

- Device: MacBook Pro 2017
- Operating System: macOS Ventura
- Tool: macOS Terminal
- Network interface: `en0`
- Command: `ipconfig`

### 1. Command Executed

```bash
ipconfig getpacket en0
```

**Command explanation:**

- `ipconfig`: macOS network configuration utility.
- `getpacket`: retrieves the DHCP packet information associated with the interface.
- `en0`: the network interface being inspected.

### 2. Actual Command Output

The command returned a DHCP response (`BOOTREPLY`) containing an acknowledgement (`ACK`).

For portfolio publication, the MAC address has been redacted.

```text
op = BOOTREPLY
htype = 1
flags = 0
hlen = 6
hops = 0
xid = 0x24dbcab2
secs = 0
ciaddr = 0.0.0.0
yiaddr = 192.168.100.21
siaddr = 0.0.0.0
giaddr = 0.0.0.0
chaddr = [REDACTED]
sname =
file =

options:

Options count is 7

dhcp_message_type (uint8): ACK 0x5
server_identifier (ip): 192.168.100.1
lease_time (uint32): 0x15180
subnet_mask (ip): 255.255.255.0
router (ip_mult): {192.168.100.1}
domain_name_server (ip_mult): {192.168.100.1}
end (none):
```

### 3. Interpretation of Results

| DHCP field | Observed value | Interpretation |
|---|---|---|
| `op` | BOOTREPLY | DHCP server response |
| `dhcp_message_type` | ACK (0x5) | Server acknowledged the configuration |
| `yiaddr` | 192.168.100.21 | IPv4 address assigned to the Mac |
| `server_identifier` | 192.168.100.1 | DHCP server identifier |
| `subnet_mask` | 255.255.255.0 | Subnet mask, equivalent to /24 |
| `router` | 192.168.100.1 | Default gateway supplied |
| `domain_name_server` | 192.168.100.1 | DNS server supplied |
| `lease_time` | 0x15180 | Lease duration in hexadecimal |

### 4. DHCP Lease Time Calculation

The lease time was returned in hexadecimal notation:

```text
0x15180
```

Converted to decimal:

```text
86400 seconds
```

Conversion to hours:

```text
86400 / 3600 = 24 hours
```

**Finding:** The DHCP lease duration is 24 hours.

A DHCP lease defines how long a client can use its assigned address before the lease expires. The client normally attempts to renew the lease before expiry.

### 5. Network Configuration Identified

Based on the DHCP response:

| Configuration | Value |
|---|---|
| Assigned IP address | 192.168.100.21 |
| Subnet mask | 255.255.255.0 |
| CIDR notation | /24 |
| Default gateway | 192.168.100.1 |
| DHCP server identifier | 192.168.100.1 |
| DNS server | 192.168.100.1 |
| DHCP lease duration | 24 hours |

### 6. Observations and Lessons

1. The Mac received a DHCP acknowledgement, indicating that the server acknowledged the configuration.
2. The assigned IP address was `192.168.100.21`.
3. The subnet mask indicates a `/24` network.
4. The DHCP server identifier, default gateway and DNS server all returned `192.168.100.1`.
5. The lease duration was 24 hours.
6. A DHCP server can supply several network configuration parameters in addition to an IP address.

**Important distinction:** The matching server, gateway and DNS addresses do not independently establish whether these functions run on the same physical device. A router commonly provides these services.

### 7. Result

Successfully retrieved and interpreted the DHCP packet information from the MacBook using the macOS Terminal.

The exercise demonstrated how to inspect an actual DHCP response and identify the IP address, subnet mask, gateway, DNS server and lease duration supplied to a client.

**Practical status:** Command executed successfully; output inspected and interpreted.

**Next step:** Investigate DHCP-related network configuration and practise identifying common DHCP problems.