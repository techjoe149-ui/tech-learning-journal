### Incident INC-2026-014: Internal Finance Portal Unavailable

**Status:** Resolved (simulated incident)  
**Organisation:** Nairobi Business Solutions Ltd. (fictional)  
**Department:** Finance  
**Priority:** Medium

#### 1. Problem Statement

A Finance employee could not access the organisation's internal Finance application using the hostname `finance-portal.company.local`.

The browser displayed a server-not-found error. However, another employee could access the application successfully.

The issue affected one employee and disrupted access to an internal business application.

#### 2. Environment and Tools

- Two employee computers (simulated).
- Internal application hostname: `finance-portal.company.local`.
- Authoritative DNS server: `192.168.50.10`.
- Local DNS resolver: `192.168.100.1`.
- VPN-assigned DNS server: `10.20.0.10`.
- Application server: `192.168.50.20`.
- Diagnostic tool: `nslookup`.

*Note: All company infrastructure, IP addresses and incident results in this exercise are fictional simulation data.*

#### 3. Diagnostic Process

**Step 1: Establish the scope**

The affected employee could access external websites and email, but not the Finance portal. Other employees could access the portal.

This suggested that general internet connectivity was working and the problem might be isolated to the affected employee's configuration or DNS resolution path.

**Step 2: Test DNS resolution**

Command:

`nslookup finance-portal.company.local`

The affected computer returned:

`NXDOMAIN`

This meant the queried DNS server responded but reported that the requested hostname did not exist in the DNS information available to it.

**Step 3: Compare with a working computer**

The colleague's computer successfully resolved the hostname to:

`192.168.50.20`

This established that the hostname had a working DNS record available through at least one resolution path.

**Step 4: Check the authoritative DNS server**

The network administrator confirmed the authoritative DNS server address.

Command:

`nslookup finance-portal.company.local 192.168.50.10`

Result:

`192.168.50.20`

This confirmed that the authoritative DNS server contained the expected record.

**Step 5: Investigate VPN DNS configuration**

Further investigation revealed that the affected employee had an active VPN connection, while the colleague did not.

The DNS configuration comparison showed:

| Configuration | VPN disconnected | VPN connected |
|---|---|---|
| DNS server | 192.168.100.1 | 10.20.0.10 |
| Internet access | Working | Working |
| Finance portal | Resolves | NXDOMAIN |

This showed that connecting to the VPN changed the DNS server being used.

**Step 6: Identify the root cause**

The network administrator established that the VPN DNS server (`10.20.0.10`) did not have an appropriate forwarding or internal zone-resolution configuration for `company.local`.

Consequently, DNS queries sent through the VPN DNS server returned NXDOMAIN, even though the authoritative DNS server contained the correct record.

#### 4. Root Cause

Incorrect internal DNS forwarding/resolution configuration on the VPN-assigned DNS server.

#### 5. Resolution

The administrator configured the VPN DNS server to resolve the internal `company.local` zone through the appropriate internal DNS infrastructure.

The configuration was then tested.

#### 6. Verification

Command:

`nslookup finance-portal.company.local 10.20.0.10`

Expected simulated result:

`192.168.50.20`

The affected employee reconnected to the VPN and successfully accessed the Finance portal using its hostname.

The colleague's access remained unaffected.

**Incident outcome:** Resolved in the simulation.

#### 7. Preventive Recommendations

- Test internal DNS resolution whenever VPN DNS settings change.
- Ensure VPN DNS servers can resolve required internal DNS zones.
- Document DNS forwarding and internal zone configurations.
- Include internal application DNS checks in VPN deployment testing.
- Maintain a clear escalation process for DNS-related incidents.

#### 8. Lessons Learned

- Successful internet access does not guarantee successful internal DNS resolution.
- NXDOMAIN differs from a DNS timeout: it indicates that a DNS response was received.
- Comparing an affected computer with a working computer helps isolate configuration differences.
- Directly querying an authoritative DNS server helps establish whether the required record exists.
- VPN connections can change DNS servers and therefore change how internal hostnames are resolved.
- A technician should gather evidence and escalate server-side configuration changes to an authorised administrator when appropriate.

#### 9. Practical Limitations

This was a guided workplace troubleshooting simulation. The diagnostic commands and outputs were simulated; no actual company DNS or VPN infrastructure was accessed or modified.

The separate `nslookup`, `dig` and `scutil --dns` exercises were performed on my  Mac.