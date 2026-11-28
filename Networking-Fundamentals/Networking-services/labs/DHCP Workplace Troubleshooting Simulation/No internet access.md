## DHCP Workplace Troubleshooting Simulation

### 1. Problem and Objective

**Incident:** An employee connected to the office Wi-Fi but could not access the internet.

**Objective:** Identify why the laptop was not receiving an IP address through DHCP and determine an appropriate corrective action.

*Note: This was a simulated workplace incident, not a change made to a real company network.*

### 2. Initial Observations

The affected laptop had the following configuration:

| Parameter | Observed value |
|---|---|
| IP address | 169.254.18.42 |
| Subnet mask | 255.255.0.0 |
| Default gateway | Not assigned |
| DNS server | Not assigned |

The `169.254.x.x` address indicated an APIPA (Automatic Private IP Addressing) assignment. The laptop had not successfully obtained its network configuration through DHCP.

### 3. Investigation Process

The investigation followed a systematic troubleshooting approach:

1. Checked whether other employees were experiencing the same problem.
2. Confirmed that other devices on the same office Wi-Fi had valid IP addresses.
3. Verified that the affected laptop was connected to the correct Wi-Fi network.
4. Confirmed that the laptop was configured to obtain its IP address automatically.
5. Reconnected the laptop to Wi-Fi and checked whether DHCP configuration was obtained.
6. Investigated whether DHCP Discover requests from the laptop reached the DHCP server.
7. Examined DHCP server availability and client access policies.

### 4. Evidence Collected

The network administrator provided the following findings:

- DHCP Discover requests from the affected laptop reached the server.
- The DHCP scope had available IP addresses.
- The server did not record a successful lease allocation for the laptop.
- The laptop's MAC address was absent from the permitted-client list.
- The DHCP server was configured to allocate addresses only to approved devices.

### 5. Root Cause

The DHCP server's client access-control policy excluded the affected laptop because its MAC address was not registered as an approved device.

Consequently, the laptop did not receive an IP address from the office DHCP scope and retained its self-assigned APIPA address.

### 6. Proposed Corrective Action

The appropriate administrative response was to:

1. Verify that the laptop belonged to an authorised employee.
2. Confirm its MAC address against company device records.
3. Obtain approval before changing the access-control policy.
4. Add the device to the permitted-client list.
5. Reconnect the laptop and verify DHCP allocation.

### 7. Post-Resolution Configuration

After the administrator approved the device, the laptop received:

| Parameter | Assigned value |
|---|---|
| IP address | 192.168.50.24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.50.1 |
| DNS server | 192.168.50.1 |

### 8. Verification Requirements

The next verification steps are:

- Test connectivity to the default gateway.
- Test DNS resolution using `nslookup`.
- Test external IP connectivity.
- Test normal website access.

**Verification status:** DHCP allocation successful. Final gateway, DNS and internet connectivity tests have not yet been confirmed.

### 9. Lessons Learned

- An APIPA address can indicate unsuccessful DHCP configuration.
- A DHCP problem does not automatically mean the DHCP server is offline.
- Comparing affected and unaffected devices helps establish the scope of an incident.
- DHCP server logs provide useful evidence during troubleshooting.
- DHCP access-control policies can prevent otherwise valid clients from obtaining addresses.
- Network access restrictions should only be changed after authorisation.
- Successful IP allocation does not independently prove complete network connectivity.