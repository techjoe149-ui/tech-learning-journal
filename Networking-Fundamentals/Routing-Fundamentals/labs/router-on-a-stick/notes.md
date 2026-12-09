# ROUTER-ON-A-STICK
## Learning & Troubleshooting Reference Notes

**Lab:** Independent Router-on-a-Stick Assessment  
**Purpose:** A quick reference for understanding, repeating and troubleshooting the exact lab.

### 1. What I Built

We connected:

- One Cisco 2911 router.
- One Cisco 2960 switch.
- Four PCs.
- Two VLANs.

The two departments were:

- VLAN 10 — OPERATIONS
- VLAN 20 — CUSTOMER-SERVICE

The switch connected to the router using one trunk link.

### 2. How the Network Works

**VLANs:** Divide a physical switch network into separate logical networks.

**Access ports:** Connect end devices to their assigned VLAN.

**Trunk:** Carries traffic belonging to multiple VLANs over one physical link. 802.1Q tags identify the VLAN.

**Router subinterfaces:** Provide separate logical Layer 3 interfaces on one physical router interface.

**Default gateway:** The address a device uses to send traffic to destinations outside its own subnet.

### 3. Step-by-Step Configuration Procedure

#### Step 1 — Plan the network

Before configuring anything, establish:

- Department names.
- VLAN IDs.
- IP networks.
- PC addresses.
- Default gateways.
- Switch port assignments.

Our addressing plan:

| Department | VLAN | Gateway |
|---|---:|---|
| Operations | 10 | 192.168.10.1 |
| Customer Service | 20 | 192.168.20.1 |

#### Step 2 — Create the VLANs

On the switch:

```text
enable
configure terminal
vlan 10
name OPERATIONS
vlan 20
name CUSTOMER-SERVICE
end
show vlan brief
```

**Verify:** Both VLANs appear in the VLAN table.

#### Step 3 — Assign access ports

```text
configure terminal

interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 10

interface range fastEthernet 0/3-4
switchport mode access
switchport access vlan 20

end
show vlan brief
```

**Verify:**

- Fa0/1 and Fa0/2 belong to VLAN 10.
- Fa0/3 and Fa0/4 belong to VLAN 20.

#### Step 4 — Configure the trunk

On the switch:

```text
configure terminal
interface gigabitEthernet 0/1
switchport mode trunk
no shutdown
end
show interfaces trunk
```

**Verify:** GigabitEthernet0/1 shows trunking, with 802.1Q and VLANs 10 and 20 active.

#### Step 5 — Configure router subinterfaces

On the router:

```text
enable
configure terminal

interface gigabitEthernet 0/0
no shutdown

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0

end
show ip interface brief
```

**Verify:**

- G0/0 is up/up.
- G0/0.10 has `192.168.10.1` and is up/up.
- G0/0.20 has `192.168.20.1` and is up/up.

#### Step 6 — Configure the PCs

| PC | IP address | Gateway |
|---|---|---|
| PC0 | 192.168.10.10 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 192.168.20.1 |

Subnet mask for all: `255.255.255.0`.

In Packet Tracer:

**PC → Desktop → IP Configuration**

Enter the IP address, subnet mask and correct default gateway.

#### Step 7 — Test connectivity

Use Command Prompt on a PC:

```text
ping 192.168.10.11
ping 192.168.20.10
```

The first test checks same-subnet communication. The second checks communication between VLANs.

### 4. Troubleshooting Encountered

#### Problem: PC0 had an incorrect default gateway

**Observed configuration:**

```text
IPv4 address: 192.168.10.10
Subnet mask: 255.255.255.0
Default gateway: 192.168.20.1
```

**Why it was wrong:**

PC0 belonged to the `192.168.10.0/24` network, but its gateway belonged to `192.168.20.0/24`.

**How we investigated:**

1. Observed failed ping tests.
2. Opened PC0's Desktop → Command Prompt.
3. Ran `ipconfig`.
4. Inspected the IPv4 address, subnet mask and gateway.
5. Identified the gateway mismatch.

**Correction:**

Changed the gateway to:

```text
192.168.10.1
```

**Result:** Subsequent connectivity tests succeeded.

**Lesson:** Always inspect endpoint addressing before assuming the router or switch is faulty.

### 5. Troubleshooting Checklist for Future Labs

When a ping fails, use this sequence:

| Check | What to inspect | Useful command/action |
|---|---|---|
| 1. Physical connection | Correct cable and connected ports | Inspect topology |
| 2. Interface status | Interfaces operational | `show ip interface brief` |
| 3. PC addressing | IP, mask and gateway | `ipconfig` |
| 4. VLAN membership | Correct access-port VLAN | `show vlan brief` |
| 5. Trunk | Correct trunk and active VLANs | `show interfaces trunk` |
| 6. Router subinterfaces | Correct IPs and operational state | `show ip interface brief` |
| 7. Connectivity | Test local and remote destinations | `ping <IP address>` |

Do not change several settings at once. Identify the likely fault, make one correction and repeat the failed test.

### 6. Common Mistakes to Avoid

1. Assigning a PC to the wrong VLAN.
2. Using the wrong VLAN ID in a router subinterface.
3. Forgetting `no shutdown` on the router's physical interface.
4. Configuring the router link as an access port instead of a trunk.
5. Using the wrong default gateway on a PC.
6. Confusing the router's physical interface with its subinterfaces.
7. Assuming that a successful same-VLAN ping proves inter-VLAN routing works.
8. Assuming a configuration is correct without checking its operational status.

### 7. Important Commands to Remember

| Command | Device | Purpose |
|---|---|---|
| `show vlan brief` | Switch | Check VLANs and access ports |
| `show interfaces trunk` | Switch | Verify trunk |
| `show ip interface brief` | Router | Check interface addresses and status |
| `ipconfig` | Packet Tracer PC | Inspect endpoint addressing |
| `ping <IP>` | PC | Test connectivity |

### 8. What to Practise Again

Before considering this skill independently mastered, practise:

1. Creating VLANs without copying the commands.
2. Assigning access ports correctly.
3. Configuring and verifying a trunk.
4. Creating router subinterfaces with the correct VLAN tags.
5. Assigning correct PC addresses and gateways.
6. Explaining why inter-VLAN routing is necessary.
7. Diagnosing a deliberately incorrect default gateway.
8. Explaining the difference between same-subnet and cross-subnet ping tests.

### 9. Key Lessons to Retain

- VLANs provide logical separation.
- Trunks transport multiple VLANs.
- Router subinterfaces provide Layer 3 gateways.
- Correct endpoint addressing is as important as correct network-device configuration.
- Troubleshooting should follow evidence, not guesswork.

**Lab boundary:** These notes cover the independent Router-on-a-Stick assessment only. 