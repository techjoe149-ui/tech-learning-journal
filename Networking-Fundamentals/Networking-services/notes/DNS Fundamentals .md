### DNS Fundamentals & Troubleshooting — 27 November 2026

#### 1. Key Concepts
- **DNS (Domain Name System):** Translates domain names into IP addresses so devices can locate network services.
- **DNS Resolver:** Receives DNS queries and helps locate the requested records, sometimes answering from cache.
- **Root Server:** Directs queries towards the appropriate Top-Level Domain (TLD) server.
- **TLD Server:** Directs queries to the domain's authoritative DNS server.
- **Authoritative DNS Server:** Holds the DNS records for a domain.

#### 2. Common DNS Records

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| CNAME | Creates an alias for another domain name |
| NS | Identifies authoritative name servers |

#### 3. Practical Commands

```bash
nslookup example.com
dig example.com
dig example.com A
dig example.com AAAA
scutil --dns
```

**Command purposes:**
- `nslookup`: Queries DNS and displays resolved addresses.
- `dig`: Provides detailed DNS query information.
- `dig example.com A`: Queries IPv4 records.
- `dig example.com AAAA`: Queries IPv6 records.
- `scutil --dns`: Inspects DNS resolver configuration on macOS.

#### 4. Important DNS Observations
- `NOERROR` indicates that the DNS query completed without a DNS error.
- `NXDOMAIN` means the requested domain name could not be found in the DNS information available to the resolver.
- A successful DNS lookup does not guarantee that the destination server or application is reachable.
- A DNS timeout differs from `NXDOMAIN`: a timeout means no response was received within the expected period.
- DNS results can include multiple IP addresses.
- TTL indicates how long a DNS record may remain cached.

#### 5. Workplace Troubleshooting Lessons
During the simulated Finance portal incident (INC-2026-014), the investigation established that:
- One employee could not resolve an internal application hostname.
- A colleague could resolve the same hostname.
- The authoritative DNS server contained the correct record.
- The affected employee was using a VPN-assigned DNS server.
- The VPN DNS server lacked the required internal DNS forwarding configuration.
- The simulated administrator corrected the configuration and verified successful resolution.

**Root cause:** Incorrect internal DNS resolution configuration on the VPN-assigned DNS server.

**Resolution:** The administrator configured the appropriate internal DNS forwarding/resolution and verified access.

*Note: This was a simulated workplace incident, not a repair performed on a real company network.*

#### 6. Troubleshooting Principles
1. Establish whether the problem affects one user or multiple users.
2. Test DNS resolution using `nslookup`.
3. Compare DNS settings and results with a working device.
4. Investigate VPN and network configuration differences.
5. Test IP reachability after successful DNS resolution.
6. Escalate configuration changes to the responsible administrator when required.

#### 7. Learning Gap
Further independent practice is needed in selecting diagnostic commands and following a logical troubleshooting sequence before recommending configuration changes.

#### 8. Evidence and Tools
- Environment: MacBook Pro, macOS Ventura.
- Tools: Terminal, `nslookup`, `dig`, `scutil`.
- Evidence: Actual DNS command outputs and a documented simulated workplace incident.
- GitHub publication: Not yet confirmed.