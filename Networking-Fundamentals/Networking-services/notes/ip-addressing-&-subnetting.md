# Week 2 – IP Addressing and Network Services

# PART 1: IP ADDRESSING AND SUBNETTING

## Session 1: IPv4 Addressing and Binary Foundations

**Recorded learning:** 24 November 2026  
**Track:** Networking  
**Topic:** IPv4 addressing and binary representation

### 1. Learning objectives

- Understand what an IP address is.
- Understand the structure of an IPv4 address.
- Identify octets and their valid ranges.
- Understand how binary numbers represent IP addresses.
- Convert simple binary numbers into decimal and vice versa.
- Introduce the network and host portions of an IP address.

### 2. Understanding IPv4

An IPv4 address is a logical address used to identify a device on an IP network.

An IPv4 address contains **32 bits**, divided into four groups called octets.

Example:

`192.168.100.21`

Each octet contains 8 bits and is represented as a decimal number between 0 and 255.

An IPv4 address therefore has four octets:

- First octet: 192
- Second octet: 168
- Third octet: 100
- Fourth octet: 21

An address such as `192.168.300.21` is invalid because an octet cannot exceed 255.

### 3. Understanding binary representation

Computers work with binary values: 0 and 1.

Each IPv4 octet contains eight binary positions with the following weights:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

To convert binary to decimal, add the values of the positions containing 1.

Examples:

- `00000101` = 4 + 1 = 5
- `00001010` = 8 + 2 = 10
- `00010110` = 16 + 4 + 2 = 22
- `00101101` = 32 + 8 + 4 + 1 = 45
- `11111111` = 255

### 4. Decimal-to-binary practice

Examples covered:

| Decimal | Binary |
|---:|---|
| 6 | `00000110` |
| 10 | `00001010` |
| 12 | `00001100` |
| 19 | `00010011` |
| 25 | `00011001` |

An important lesson was that every octet must contain eight bits. For example, `101` must be written as `00000101` when representing an 8-bit octet.

### 5. Network and host portions

An IP address has two important logical portions:

- **Network portion:** Identifies the network to which a device belongs.
- **Host portion:** Identifies an individual device or interface within that network.

The subnet mask determines where the network portion ends and the host portion begins.

Example:

`192.168.1.10/24`

With a `/24` prefix:

- Network address: `192.168.1.0`
- Host identifier: `.10`

Devices on the same IP network can communicate directly over the local network. Communication with a different IP network generally requires a router and an appropriate default gateway.

### 6. Practical work on macOS

Command used:

```bash
ipconfig getifaddr en0
```

Observed output:

```text
192.168.100.21
```

This displayed the IPv4 address assigned to the Mac's `en0` interface at the time of the test.

### 7. Key lessons

- IPv4 addresses contain 32 bits.
- Each octet contains eight bits.
- Each octet has a valid decimal range of 0–255.
- Binary representation is fundamental to understanding subnet masks and subnetting.
- The subnet mask determines the network and host boundary.

---

## Session 2: Subnet Masks and CIDR Notation

**Recorded learning:** 24 November 2026  
**Track:** Networking  
**Topic:** Subnet masks, network bits, host bits and CIDR

### 1. Learning objectives

- Understand the purpose of a subnet mask.
- Identify network bits and host bits.
- Interpret CIDR prefix notation.
- Convert common CIDR prefixes into dotted-decimal subnet masks.
- Calculate the number of host bits in a subnet.

### 2. What is a subnet mask?

A subnet mask determines which bits of an IP address represent the network and which represent the host.

In binary:

- 1 represents a network bit.
- 0 represents a host bit.

Example:

```text
IP address:  192.168.1.10
CIDR:        /24
Subnet mask: 255.255.255.0
```

The `/24` means the first 24 bits are network bits.

The remaining 8 bits are host bits.

### 3. Understanding CIDR

CIDR stands for Classless Inter-Domain Routing.

CIDR notation represents the number of network bits in an IP address.

Examples:

| CIDR | Subnet mask | Network bits | Host bits |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 16 | 16 |
| /24 | 255.255.255.0 | 24 | 8 |
| /25 | 255.255.255.128 | 25 | 7 |
| /26 | 255.255.255.192 | 26 | 6 |
| /27 | 255.255.255.224 | 27 | 5 |
| /28 | 255.255.255.240 | 28 | 4 |
| /30 | 255.255.255.252 | 30 | 2 |

### 4. Understanding host capacity

The number of host bits determines the total number of addresses available in a subnet.

Formula:

`Total addresses = 2^h`

Where `h` is the number of host bits.

For conventional IPv4 subnets:

`Usable host addresses = 2^h - 2`

The two excluded addresses are the network address and broadcast address.

Examples:

| CIDR | Host bits | Total addresses | Conventional usable hosts |
|---|---:|---:|---:|
| /29 | 3 | 8 | 6 |
| /28 | 4 | 16 | 14 |
| /27 | 5 | 32 | 30 |
| /26 | 6 | 64 | 62 |
| /24 | 8 | 256 | 254 |

### 5. Understanding the subnet mask in binary

For example, `/26`:

```text
11111111.11111111.11111111.11000000
```

This represents:

```text
255.255.255.192
```

There are 26 network bits and 6 host bits.

### 6. Knowledge checks and corrections

The following understanding was demonstrated:

- `/26` has 26 network bits and 6 host bits.
- `/27` has 27 network bits and 5 host bits.
- `/28` has 28 network bits and 4 host bits.

A correction was required when the network and host bit counts for `/25` were initially reversed.

Correct interpretation:

- `/25` = 25 network bits.
- `/25` = 7 host bits.

### 7. Key lessons

- CIDR identifies the number of network bits.
- The host-bit count is calculated as `32 - prefix`.
- The subnet mask separates network and host portions.
- The number of available addresses depends on the number of host bits.

---

## Session 3: Subnet Calculations and Address Validation

**Recorded learning:** 25 November 2026  
**Track:** Networking  
**Topic:** Network addresses, broadcast addresses, usable ranges and block sizes

### 1. Learning objectives

- Calculate the total and usable addresses in a subnet.
- Determine subnet block sizes.
- Identify network and broadcast addresses.
- Calculate the first and last usable host addresses.
- Validate whether an IP address belongs to a particular subnet.

### 2. Understanding subnet block size

The block size determines the number of addresses in each subnet.

For the relevant subnet-mask octet:

`Block size = 256 - subnet mask value`

Examples:

| CIDR | Mask | Block size |
|---|---|---:|
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |

**Important correction:** Do not calculate block size by subtracting 1 from the subnet mask value. Use 256 minus the relevant mask octet.

### 3. Understanding subnet boundaries

For a `/26`, the block size is 64.

The subnet boundaries in the final octet are:

- `.0`
- `.64`
- `.128`
- `.192`

Therefore, the four subnets within the final octet are:

| Network | Address range | Broadcast |
|---|---|---|
| .0 | .0–.63 | .63 |
| .64 | .64–.127 | .127 |
| .128 | .128–.191 | .191 |
| .192 | .192–.255 | .255 |

### 4. Worked example: 192.168.10.70/26

Given:

- IP address: `192.168.10.70`
- Prefix: `/26`
- Subnet mask: `255.255.255.192`
- Block size: 64

The address 70 falls within the subnet beginning at 64 and ending at 127.

| Item | Result |
|---|---|
| Network address | 192.168.10.64 |
| First usable address | 192.168.10.65 |
| Last usable address | 192.168.10.126 |
| Broadcast address | 192.168.10.127 |

### 5. Additional worked examples

**Example A: `192.168.10.150/26`**

| Item | Result |
|---|---|
| Network address | 192.168.10.128 |
| First usable | 192.168.10.129 |
| Last usable | 192.168.10.190 |
| Broadcast | 192.168.10.191 |

**Example B: `192.168.10.200/26`**

| Item | Result |
|---|---|
| Network address | 192.168.10.192 |
| First usable | 192.168.10.193 |
| Last usable | 192.168.10.254 |
| Broadcast | 192.168.10.255 |

### 6. Independent exercise: 192.168.20.128/27

Given:

- IP address: `192.168.20.128/27`
- Subnet mask: `255.255.255.224`
- Block size: 32

Correct results:

| Item | Result |
|---|---|
| Network address | 192.168.20.128 |
| First usable | 192.168.20.129 |
| Last usable | 192.168.20.158 |
| Broadcast | 192.168.20.159 |

**Corrections made during the exercise:**

- The network address was initially identified as `.0`; corrected to `.128`.
- The broadcast address was initially identified as `.127`; corrected to `.159`.
- The first usable `.129` and last usable `.158` were subsequently identified correctly.

### 7. Troubleshooting exercise

Scenario:

A device has been configured with:

```text
IP address: 192.168.50.35
Subnet mask: 255.255.255.0
```

The intended subnet is `/28`.

Correct configuration:

```text
IP address: 192.168.50.35
Subnet mask: 255.255.255.240
Gateway:    192.168.50.33
```

The `.35` address belongs to the `192.168.50.32/28` subnet.

A basic gateway reachability test was introduced:

```bash
ping -c 4 192.168.50.33
```

This sends four ICMP echo requests to the gateway.

### 8. Key lessons

- The network address identifies the subnet.
- The broadcast address is the final address in the subnet.
- The first and last usable addresses are between the network and broadcast addresses.
- The next subnet begins immediately after the previous subnet's broadcast address.
- A gateway must be assigned a usable address within the relevant subnet.
- A subnet mask that does not match the intended network design can cause connectivity problems.

---

## Session 4: Departmental VLSM Addressing Plan — Nairobi Business Solutions Ltd.

**Recorded learning:** 25 November 2026  
**Track:** Networking  
**Topic:** Practical subnet allocation and departmental IP addressing

### 1. Scenario and problem statement

Nairobi Business Solutions Ltd. needs an IP addressing plan for four departments:

- Administration
- Finance
- IT Support
- Guest Wi-Fi

The organisation has been given the address block:

`192.168.50.0/24`

The task is to divide this address space into suitable subnets without overlapping allocations.

This exercise demonstrates how an organisation can plan its IP address space before configuring network devices.

**Important:** This was an addressing-plan lab. It was not a deployed enterprise network.

### 2. Addressing requirements and allocations

#### Department 1: Administration

Requirements:

- 12 employee devices
- 1 printer
- 1 gateway

Total required usable addresses: 14.

Allocated subnet:

`192.168.50.0/28`

Subnet mask:

`255.255.255.240`

| Item | Allocation |
|---|---|
| Network address | 192.168.50.0 |
| Gateway | 192.168.50.1 |
| Printer | 192.168.50.2 |
| DHCP range | 192.168.50.3–192.168.50.14 |
| First usable | 192.168.50.1 |
| Last usable | 192.168.50.14 |
| Broadcast | 192.168.50.15 |

Usable capacity: 14 addresses.

#### Department 2: Finance

Requirements:

- 10 computers
- 1 gateway

Total required usable addresses: 11.

Allocated subnet:

`192.168.50.16/28`

Subnet mask:

`255.255.255.240`

| Item | Allocation |
|---|---|
| Network address | 192.168.50.16 |
| Gateway | 192.168.50.17 |
| DHCP range | 192.168.50.18–192.168.50.30 |
| First usable | 192.168.50.17 |
| Last usable | 192.168.50.30 |
| Broadcast | 192.168.50.31 |

Usable capacity: 14 addresses.

#### Department 3: IT Support

Requirements:

- 8 computers
- 1 gateway

Total required usable addresses: 9.

Allocated subnet:

`192.168.50.32/28`

Subnet mask:

`255.255.255.240`

| Item | Allocation |
|---|---|
| Network address | 192.168.50.32 |
| Gateway | 192.168.50.33 |
| DHCP range | 192.168.50.34–192.168.50.41 |
| First usable | 192.168.50.33 |
| Last usable | 192.168.50.46 |
| Broadcast | 192.168.50.47 |

Usable capacity: 14 addresses.

Unused usable addresses: `.42–.46`, giving five spare addresses.

#### Department 4: Guest Wi-Fi

Requirements:

- Up to 20 guest devices
- 1 gateway

Total required usable addresses: 21.

A `/28` would provide only 14 usable addresses, so a larger `/27` subnet is required.

Allocated subnet:

`192.168.50.64/27`

Subnet mask:

`255.255.255.224`

| Item | Allocation |
|---|---|
| Network address | 192.168.50.64 |
| Gateway | 192.168.50.65 |
| DHCP range | 192.168.50.66–192.168.50.85 |
| First usable | 192.168.50.65 |
| Last usable | 192.168.50.94 |
| Broadcast | 192.168.50.95 |

Usable capacity: 30 addresses.

The remaining usable addresses `.86–.94` are not included in the proposed DHCP pool.

### 3. Consolidated departmental addressing table

| Department | Network/CIDR | Subnet mask | Usable range | Gateway | Broadcast |
|---|---|---|---|---|---|
| Administration | 192.168.50.0/28 | 255.255.255.240 | .1–.14 | .1 | .15 |
| Finance | 192.168.50.16/28 | 255.255.255.240 | .17–.30 | .17 | .31 |
| IT Support | 192.168.50.32/28 | 255.255.255.240 | .33–.46 | .33 | .47 |
| Guest Wi-Fi | 192.168.50.64/27 | 255.255.255.224 | .65–.94 | .65 | .95 |

All addresses above belong to the `192.168.50.0/24` parent block.

### 4. DHCP allocation plan

The proposed DHCP pools are:

| Department | DHCP range |
|---|---|
| Administration | 192.168.50.3–192.168.50.14 |
| Finance | 192.168.50.18–192.168.50.30 |
| IT Support | 192.168.50.34–192.168.50.41 |
| Guest Wi-Fi | 192.168.50.66–192.168.50.85 |

The gateway addresses and Administration printer address are excluded from the DHCP pools to avoid assigning those same addresses dynamically.

### 5. Address-space validation

The allocations do not overlap.

- Administration occupies `.0–.15`.
- Finance occupies `.16–.31`.
- IT Support occupies `.32–.47`.
- Guest Wi-Fi occupies `.64–.95`.

The gap `.48–.63` is valid and remains unallocated.

The next `/27` network boundary after Guest Wi-Fi is `.96`.

### 6. Corrections made during the exercise

The following errors were identified and corrected:

- Administration broadcast address: `.15`, not `.31`.
- IT Support gateway: `.33`, not `.32`.
- IT Support DHCP pool starts at `.34`, not `.33`.
- Guest Wi-Fi broadcast address: `.95`, not `.86`.
- Guest Wi-Fi first usable address: `.65`, not `.63`.
- `.96` is the next network boundary, not a usable address in the Guest Wi-Fi subnet.
- IT Support has five spare usable addresses: `.42–.46`.

### 7. Lessons learned

- Subnets must be sized according to the number of required usable addresses.
- A gateway consumes one usable address.
- Network and broadcast addresses cannot be assigned to ordinary hosts.
- DHCP pools should exclude addresses reserved for gateways, printers and other statically configured devices.
- Different departments can be allocated different subnets to support network organisation and segmentation.
- Address allocations must be checked for overlap.
- Unallocated address space can be retained for future growth.

### 8. Practical limitations

This exercise produced a proposed IP addressing plan. It did not configure VLANs, switches, routers, DHCP services or firewall rules.

Those implementation and testing activities belong to subsequent practical networking work and the approved Enterprise Network Design portfolio project.

---

END OF IP ADDRESSING AND SUBNETTING NOTES

Learning gap — IP addressing and subnetting
Based on your previous answers and corrections during the sessions, here is the assessment.
1. *Skills demonstrated*
Competency	Evidence from previous sessions	Assessment
IPv4 structure	Identified 32-bit structure, four octets and valid octet range	Demonstrated
Binary conversion	Converted several binary values to decimal and decimal values to 8-bit binary	Demonstrated
CIDR notation	Identified network and host bits for several prefixes	Demonstrated, with an initial correction
Subnet masks	Matched common prefixes to dotted-decimal masks	Demonstrated
Host capacity	Used the \(2^h\) and \(2^h-2\) formulas	Demonstrated
Block size	Applied the block-size method after correction	Needs reinforcement
Enterprise address planning	Completed four departmental subnet allocations with guidance and corrections	Guided completion
Address validation	Identified usable ranges and subnet boundaries in worked examples	Partially demonstrated

2. Specific learning gaps
Needs revision
A. Independently identifying network and broadcast addresses

In the 192.168.20.128/27 exercise:
- Initially identified the network address as .0 instead of .128.
- Initially identified the broadcast address as .127 instead of .159.
- Subsequently identified the first usable .129 and last usable .158 correctly.
Gap: You need to identify all four values independently, without relying on a worked example.


Needs revision
B. Applying the block-size formula consistently

You initially needed correction on the formula:

Block size = 256 − relevant subnet-mask octet

Gap: You need to apply this correctly to /26, /27 and /28 and use the result to identify subnet boundaries.


Needs revision
C. Distinguishing network bits from host bits

You initially reversed the /25 calculation, identifying 7 network bits and 25 host bits.

Correct understanding:
- Network bits: 25
- Host bits: 7
Gap: Reinforce the relationship between CIDR prefix and remaining host bits.


Needs independent practice
D. Planning departmental subnets without assistance

During the Nairobi Business Solutions scenario, several allocations needed correction:
- Administration broadcast address.
- IT Support gateway and DHCP starting address.
- Guest Wi-Fi first usable and broadcast addresses.
- Identification of the next subnet boundary.
You eventually completed the addressing plan, but the corrections mean we have not yet established independent mastery.

Gap: You need to plan another departmental network independently, including capacity, subnet sizes, gateways, DHCP pools, broadcast addresses and overlap checks.


Not yet demonstrated
E. Independent end-to-end subnetting

We have not yet established that you can receive an unfamiliar IP addressing problem and independently calculate:
- Required subnet size.
- CIDR prefix and subnet mask.
- Network and broadcast addresses.
- First and last usable addresses.
- Gateway and DHCP allocation.
- Whether the allocations overlap.


3. What this means for your progress
Needs revision before full sign-off
I would record the current subnetting status as:
- IPv4 and binary foundations: Demonstrated.
- CIDR and subnet-mask foundations: Demonstrated with a correction.
- Subnet calculations: Needs revision.
- Departmental VLSM addressing plan: Completed with guidance.
- Independent subnetting competence: Not yet verified.
This is similar to the DNS assessment, where you passed the fundamentals but needed more independent troubleshooting practice.
4. Add this section to your Week 2 README
Learning Gaps and Areas Requiring Further Practice — IP Addressing and Subnetting
Although the foundational concepts and departmental addressing exercise were completed, some areas require further independent practice before subnetting can be considered fully mastered.
Demonstrated understanding
- IPv4 structure and binary representation.
- Conversion between binary and decimal values.
- CIDR notation and common subnet masks.
- Calculation of host capacity.
- Understanding the purpose of network and broadcast addresses.
- Departmental subnet allocation with guidance.
Identified learning gaps
1. Independently identifying network and broadcast addresses.
2. Applying the block-size formula consistently.
3. Retaining the distinction between network bits and host bits.
4. Calculating complete usable address ranges without assistance.
5. Independently allocating departmental subnets and checking for overlapping address ranges.
6. Completing an unfamiliar subnetting problem from requirements through final address allocation without guided corrections.
Further practice required
- Independent /26, /27 and /28 calculations.
- Network, broadcast, first usable and last usable address identification.
- Departmental VLSM allocation exercises.
- DHCP pool and gateway planning.
- Address-space overlap validation.
Current assessment
Status: Needs revision / independent assessment pending.

The enterprise addressing scenario was completed as a guided planning exercise. Independent subnetting competence has not yet been verified.

These gaps will be addressed during networking consolidation and the Week 2 exit assessment. They should not prevent progression into DHCP fundamentals, but subnetting must remain a maintenance and revision priority.