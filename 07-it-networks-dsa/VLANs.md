# VLANs

## 1. Why divide a switched LAN?

An Ethernet broadcast is delivered throughout its Layer-2 broadcast domain.
Without VLAN separation, devices on a connected switched LAN share that domain.
A **Virtual LAN (VLAN)** creates a logical Layer-2 network.
Each VLAN is one separate broadcast domain.

Think of one physical office with separate logical departments.
The separation is configured on switches, not created by extra cables alone.

```text
                 One managed switch
               +-------------------+
PC A ----------| VLAN 10           |---------- PC B
PC C ----------| VLAN 20           |---------- PC D
               +-------------------+

A's broadcast reaches B, not C or D.
C's broadcast reaches D, not A or B.
```

The same VLAN can extend across multiple switches.
Different VLANs can coexist on the same switch.
A VLAN is not merely a separate collision domain.
Ordinary full-duplex switch links do not experience Ethernet collisions.

## 2. MAC learning stays within the VLAN context

A switch learns source MAC addresses from received frames.
It associates them with ports and VLANs.
For a known destination, it forwards within the relevant VLAN.
For a broadcast or unknown unicast, it floods eligible ports in that VLAN.
It does not flood ordinary user traffic into every configured VLAN.

```text
Illustrative forwarding entries

VLAN     MAC address          Port
10       02:00:00:00:00:0A    1
10       02:00:00:00:00:0B    2
20       02:00:00:00:00:0C    3
```

Learning PC C's MAC does not let the switch bridge VLAN 10 directly into VLAN 20.
Inter-VLAN communication needs Layer-3 forwarding.

## 3. Access ports and trunk ports

| Port type | Typical role | Ordinary data-frame treatment |
|---|---|---|
| Access | Connect an end-user device | One data VLAN, normally untagged |
| Trunk | Carry multiple VLANs between network devices | Usually tagged by VLAN |

An access port classifies an untagged incoming frame into its configured VLAN.
On ordinary access egress, the endpoint receives an untagged frame.
A trunk lets one physical link carry traffic from several VLANs.
An allowed-VLAN list controls which VLANs can traverse that trunk.

```text
PC A -- access VLAN 10 -- Switch 1
                            ||
                      trunk: VLANs 10,20
                            ||
PC B -- access VLAN 10 -- Switch 2
PC C -- access VLAN 20 -- Switch 2
```

PC A and PC B can share the same Layer-2 domain across this trunk.
PC C remains in a different domain.
Voice-VLAN and VLAN-aware endpoint setups are exceptions to the simple access model.

## 4. IEEE 802.1Q tagging

802.1Q inserts a **4-byte tag** into an Ethernet frame.
It sits between the source MAC address and the original EtherType/length field.

```text
Untagged:
Destination MAC | Source MAC | EtherType | Payload | FCS

Tagged:
Destination MAC | Source MAC | 802.1Q tag | EtherType | Payload | FCS
                                 4 bytes
```

The tag contains:

- TPID: 16 bits, commonly `0x8100` for an 802.1Q tag.
- PCP: 3 priority bits.
- DEI: 1 drop-eligibility bit.
- VID: **12 VLAN identifier bits**.

The final three fields form the 16-bit Tag Control Information.
Total size: `16 + 3 + 1 + 12 = 32 bits = 4 bytes`.

### Worked example: how many VLAN IDs?

```text
12 bits -> 2^12 = 4096 values -> 0 through 4095
VID 0:    priority-tagged frame, no ordinary VLAN identity
VID 4095: reserved
Ordinary usable VLAN identifiers: 1 through 4094
```

Hence `4096 - 2 = 4094` ordinary usable identifiers.
That does not guarantee a particular switch supports 4094 simultaneous VLANs.
Device models and configuration impose additional limits.
Do not confuse the 32-bit complete tag with the 12-bit VID field.

## 5. Native VLAN: avoid an absolute rule

Many trunk configurations carry a native VLAN's traffic untagged.
An untagged incoming trunk frame is classified into the configured native VLAN.
Native-VLAN behavior and options vary by platform.
Some platforms can tag native-VLAN traffic too.
Therefore, "every trunk frame is always tagged" is too strong.

Both ends must agree on how untagged traffic is classified.
A mismatch can place traffic in the wrong VLAN.
Do not assume that VLAN 1 must be native on every network.
Restrict allowed VLANs and configure unused ports deliberately.

## 6. Inter-VLAN routing

Devices in different VLANs need a router or Layer-3 switch to communicate.
A normal design uses a distinct IP subnet for each VLAN.
VLAN membership and IP subnet membership are related design choices,
but they are not the same kind of identifier.

Two common designs:

1. **Router-on-a-stick:** router subinterfaces share a tagged trunk.
2. **Layer-3 switch:** switched virtual interfaces (SVIs) act as gateways.

```text
VLAN 10: 192.168.10.0/24
PC A:    192.168.10.10
Gateway: 192.168.10.1
                 |
          Layer-3 routing
                 |
Gateway: 192.168.20.1
PC C:    192.168.20.10
VLAN 20: 192.168.20.0/24
```

### Worked packet journey: A contacts C

1. A compares C's address with its own `/24`; C is outside A's subnet.
2. A uses ARP to learn its gateway's MAC, if not already cached.
3. A sends a frame to the gateway MAC, with destination IP `192.168.20.10`.
4. The Layer-3 device routes the packet toward VLAN 20.
5. It learns C's MAC using ARP if necessary and creates a new Ethernet frame.

A does not normally ARP directly for C across VLAN boundaries.
The destination IP remains C's address; the link-layer destination changes.
Routing can still be denied by an ACL or firewall policy.
Having gateways configured does not guarantee communication is permitted.

## 7. Security and STP

VLANs limit Layer-2 broadcast scope and support segmentation.
They are **not encryption** and are not a complete security boundary by themselves.
Authorized inter-VLAN routing, misconfiguration or attacks can undermine separation.
Use appropriate access controls and encryption where required.

Redundant switch links can create Layer-2 loops.
Ethernet frames have no IP-like TTL to stop indefinite Layer-2 circulation.
Loops can cause broadcast storms and unstable MAC learning.
**Spanning Tree Protocol (STP)** establishes a loop-free forwarding topology.
It blocks/discards traffic on selected redundant paths until they are needed.
STP variants can operate per VLAN or per mapped VLAN instance.
STP prevents switching loops; it does not perform inter-VLAN routing.

## 8. Practice

### Q1. A switch has VLANs 10, 20 and 30. How many broadcast domains?

<details><summary>Answer</summary>

Three, for these three VLANs, assuming no other VLANs in the scenario.
The number of connected PCs does not change that count.

</details>

### Q2. Why is "802.1Q has a 16-bit VLAN ID" wrong?

<details><summary>Answer</summary>

The VID is 12 bits. The 16-bit control information also includes PCP and DEI.
The entire tag is 32 bits, or 4 bytes.

</details>

### Q3. Can a trunk carry untagged traffic, and does a VLAN encrypt it?

<details><summary>Answer</summary>

Yes, commonly for a configured native VLAN; exact behavior is platform-dependent.
No. VLAN tagging/classification does not encrypt the payload.

</details>

## Revision summary

- One VLAN is one Layer-2 broadcast domain, even across several switches.
- Switch MAC forwarding uses VLAN context.
- Access ports normally carry one untagged data VLAN; trunks carry multiple VLANs.
- 802.1Q tag = 4 bytes; VID = 12 bits; ordinary IDs = 1–4094.
- Native-VLAN traffic may be untagged; configuration must match.
- Different VLANs need Layer-3 routing; security policy may still block them.
- STP prevents Layer-2 loops, not routing problems.
- Aligned with `networks.md` Q26–Q27, with native-VLAN and security caveats.
