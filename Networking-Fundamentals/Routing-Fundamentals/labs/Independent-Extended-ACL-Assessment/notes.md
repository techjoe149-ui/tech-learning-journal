# Extended ACL — Learning and Troubleshooting Notes

## 1. What Is an Access Control List?

An Access Control List (ACL) is a set of rules used by a router to permit or deny network traffic.

ACLs help administrators enforce communication policies between networks.

In this assessment, the policy was to block ICMP echo requests initiated by Technical Support towards Human Resources without blocking the reverse ping direction.

## 2. Standard ACL vs Extended ACL

- Standard ACLs primarily filter traffic based on the source IPv4 address.
- Extended ACLs can filter traffic using source address, destination address, protocol and, where applicable, port numbers.

An extended ACL was appropriate because the requirement specified both the source network, destination network and traffic type.

## 3. Understanding the ACL

Configured ACL:

    ip access-list extended BLOCK-TECHSUPPORT-TO-HR
     deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
     permit ip any any

### Breaking down the deny rule

    deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo

| Element | Meaning |
|---|---|
| deny | Reject matching traffic |
| icmp | Match ICMP traffic |
| 192.168.20.0 | Source network: Technical Support |
| 0.0.0.255 | Wildcard mask for the /24 network |
| 192.168.10.0 | Destination network: Human Resources |
| 0.0.0.255 | Destination wildcard mask |
| echo | Match ICMP echo requests |

### Understanding the wildcard mask

A wildcard mask tells the router which address bits must match and which may vary.

For `0.0.0.255`:

- The zero octets must match the specified network address.
- The 255 octet allows the corresponding host octet to vary.

This matches the addresses in the specified /24 network.

## 4. Why Include `permit ip any any`?

ACLs are processed from top to bottom. The first matching rule determines the action.

There is also an implicit deny at the end of an ACL. If traffic does not match an explicit permit rule, it is denied.

The command:

    permit ip any any

permits IPv4 traffic that did not match the preceding deny rule.

Without this entry, the ACL would deny all other traffic reaching the end of the list, not just the specified ICMP echo requests.

## 5. Where and Why Was the ACL Applied?

The ACL was applied inbound on router subinterface G0/0.20:

    interface gigabitEthernet 0/0.20
     ip access-group BLOCK-TECHSUPPORT-TO-HR in

G0/0.20 serves VLAN 20, Technical Support.

Inbound means the router evaluates packets as they enter through that subinterface from the Technical Support network.

This placement allows the router to filter traffic originating from Technical Support before forwarding it towards other networks.

## 6. Why Did the Reverse Ping Still Work?

The deny rule is directional.

It matches traffic with:

- Source: 192.168.20.0/24
- Destination: 192.168.10.0/24
- Protocol: ICMP echo request

A ping initiated from Human Resources has the opposite source and destination networks. It does not match that deny rule.

It therefore reaches the next rule, `permit ip any any`, and is permitted by the configured ACL.

The reverse ping test succeeded in the assessment.

## 7. Verification Commands

### Display ACL rules

    show access-lists

Use this to inspect the configured ACL entries.

### Check ACL application

    show ip interface gigabitEthernet 0/0.20

Use this to confirm the inbound and outbound ACLs associated with the interface.

### Test connectivity

    ping 192.168.10.10

Run the test from the relevant PC command prompt, using the destination address required by the test.

## 8. Troubleshooting Checklist

If the expected traffic behaviour does not occur, check:

1. Are the source and destination network addresses correct?
2. Are the wildcard masks correct?
3. Does the rule specify the intended protocol and ICMP message type?
4. Is the ACL name correct?
5. Is the ACL applied to the intended router subinterface?
6. Is the ACL applied in the correct direction?
7. Are the ACL entries in the intended order?
8. Is there an explicit permit rule for traffic that should remain allowed?
9. Are the PCs' IP addresses and default gateways correct?
10. Does the routing configuration work before the ACL is applied?

Test both traffic directions. A successful test in one direction does not establish that the reverse direction behaves the same way.

## 9. Important Learning Points

- Extended ACLs provide more specific traffic filtering than standard ACLs.
- ACLs are processed sequentially.
- The first matching rule determines the action.
- The implicit deny must be considered when designing an ACL.
- Source, destination, protocol and direction all matter.
- An ACL must be applied to an interface before it filters traffic there.
- Verification should include both configuration inspection and practical traffic tests.

## 10. Assessment Scope and Limitation

The assessment verified:

- The ACL entries using `show access-lists`.
- Inbound application on G0/0.20.
- Blocking of Technical Support to Human Resources ICMP echo requests.
- Successful Human Resources to Technical Support ping.

The `permit ip any any` rule was configured, but a separate TCP or other non-ICMP application test was not performed. Do not treat that behaviour as independently tested.

The Packet Tracer simulation and screenshots provide the practical evidence for this assessment.
