# Routing

## 1. What a router does

A router forwards IP packets between networks.
Its main question is: "For this destination, what is the next hop?"
It does not need to know every physical link the packet will cross.
Each router makes its own next-hop decision.

```text
PC A -- LAN A -- Router 1 -- Router 2 -- LAN B -- PC B
                     next hop          final LAN
```

A packet's destination IP normally remains unchanged during routing.
The link-layer frame is replaced for each outgoing link.
NAT, when configured, is a separate function that can change IP addresses.
IPv4 TTL decreases at each routing hop to limit looping.
IPv6 uses the corresponding Hop Limit field.

## 2. Forwarding versus learning routes

**Route learning** builds knowledge about reachable destination prefixes.
**Forwarding** uses installed routes to handle a particular packet.
This is the control-plane versus data-plane distinction.

Routes can come from:

- **Connected networks:** networks directly attached to an active interface.
- **Static routes:** routes deliberately configured by an administrator.
- **Dynamic protocols:** routes exchanged or computed using routing protocols.

A routing information base may contain candidate routes.
A forwarding table contains the selected information used to forward traffic.
Knowing a route does not guarantee the next-hop link is currently working.

## 3. Reading a route

Example: `10.20.30.0/24 via 192.0.2.2`.

- The prefix identifies a set of destination addresses.
- `/24` means the first 24 address bits must match.
- The next hop is the adjacent router to which the packet should be sent.
- The outgoing interface determines which local link is used.
- The route may also carry a metric and a route-source preference.

For `10.20.30.0/24`, the address range is `10.20.30.0–10.20.30.255`.
Routing matches the whole prefix; usable-host rules are a separate issue.

## 4. Longest prefix match: work it slowly

When several installed routes match, forwarding chooses the **longest prefix**.
More prefix bits mean a more specific destination set.
Do not first compare the metrics of unrelated prefix lengths.

Use this illustrative forwarding table:

| Destination prefix | Next hop | Outgoing interface |
|---|---|---|
| 0.0.0.0/0 | 192.0.2.1 | WAN |
| 10.0.0.0/8 | 192.0.2.2 | Core |
| 10.20.0.0/16 | 192.0.2.3 | Campus |
| 10.20.30.0/24 | 192.0.2.4 | Building |
| 10.20.30.128/25 | 192.0.2.5 | Lab |

Assume the listed next hops are reachable through their interfaces.

### Worked destination: 10.20.30.150

```text
/0  matches every IPv4 destination
/8  matches 10.x.x.x
/16 matches 10.20.x.x
/24 matches 10.20.30.x
/25 matches 10.20.30.128 through 10.20.30.255
                                      ^
                                150 is in this range
```

All five routes match.
The `/25` is longest, so send to `192.0.2.5` through Lab.

The `/25` mask is `255.255.255.128`.
The last-octet block size is `256 - 128 = 128`.
The two blocks are 0–127 and 128–255.

### More destinations using the same table

| Destination | Longest match | Reason |
|---|---|---|
| 10.20.30.40 | 10.20.30.0/24 | 40 is outside the /25 block |
| 10.20.40.7 | 10.20.0.0/16 | Third octet does not match the /24 |
| 10.99.1.2 | 10.0.0.0/8 | Second octet does not match the /16 |
| 203.0.113.9 | 0.0.0.0/0 | No more specific listed route matches |

## 5. The default route

IPv4 `0.0.0.0/0` matches every destination.
It wins only when no more specific installed route matches.
IPv6's default route is `::/0`.
A default route is not the same as a route to one host.
An IPv4 host route is `/32`; an IPv6 host route is `/128`.
If there is no matching route, forwarding normally fails and the packet is dropped.
An ICMP error may be generated, subject to protocol rules and policy.

## 6. Metrics and policy: two separate decisions

Before forwarding, the router must choose which candidate routes to install.
For competing routes to the **same prefix**, it may consider route-source
preference and the routing protocol's own selection rules.
Administrative distance is a common vendor-specific route-source preference.
Its values are not a universal Internet standard.

Metrics are not interchangeable across all protocols:

- RIP counts hops.
- OSPF adds interface costs along paths.
- BGP applies policy and path attributes, not one universal distance metric.

Once installed, ordinary destination-based forwarding uses longest prefix match.
Some systems support equal-cost multipath and policy-based forwarding too.
These features do not make the basic longest-prefix rule incorrect.

## 7. RIP, OSPF and BGP

| Feature | RIP for IPv4 | OSPF | BGP |
|---|---|---|---|
| Approach | Distance vector | Link state | Path vector |
| Typical scope | Within an AS | Within an AS | Between ASes and inside an AS |
| Core selection idea | Hop count | Lowest total cost | Policy and path attributes |
| Transport | UDP 520 | Directly over IP, protocol 89 | TCP 179 |
| Main study point | 15 usable hops; 16 unreachable | SPF, areas, backbone area 0 | AS_PATH and routing policy |

An **autonomous system (AS)** is a network or group of networks under a
common routing administration, identified by an AS number.

### RIP

RIP shares reachability and distance information with neighbors.
Its 15-hop usable limit makes it unsuitable for very large routed networks.
Count-to-infinity can delay convergence after failures.
Split horizon and poison reverse reduce certain looping problems.
They are not a guarantee that every transient loop disappears.

### OSPF

OSPF floods link-state advertisements within its area structure.
Routers build a topology view and run Dijkstra's shortest-path-first algorithm.
Paths are chosen by accumulated cost, not simply the number of routers.
Area 0 is the backbone in a multi-area OSPF design.
OSPF runs over **IP protocol 89**, not TCP 89 or UDP 89.
Cost often reflects configured bandwidth-related values; configuration matters.

### Worked OSPF cost example

```text
A --cost 10--> B --cost 10--> D   total = 20
A --cost  5--> C --cost 30--> D   total = 35
```

Assuming these are the only candidate paths, OSPF prefers A–B–D.
Both paths have two links, but their costs differ.

### BGP and the iBGP/eBGP nuance

**eBGP** peers are in different autonomous systems.
**iBGP** peers are within the same autonomous system.
Both use BGP over TCP 179.
BGP is therefore not restricted to sessions that cross an AS boundary.
iBGP distributes BGP reachability internally; an IGP often resolves next hops.

LOCAL_PREF, AS_PATH and other attributes influence route selection.
Higher LOCAL_PREF is generally preferred within an AS.
AS_PATH length can matter, but a shorter path does not always win.
For example, policy can prefer a longer AS path with higher LOCAL_PREF.
There is no universally correct rule that BGP chooses the fastest link.

## 8. Practice

### Q1. Which route handles 10.20.30.200 in the worked table?

<details><summary>Answer</summary>

`10.20.30.128/25`, via `192.0.2.5`.
200 lies in 128–255, and /25 is the longest matching prefix.

</details>

### Q2. Does a default route beat a matching /24 with a higher metric?

<details><summary>Answer</summary>

No, assuming both are installed for ordinary destination-based forwarding.
The /24 wins by longest prefix match; their metrics are not compared first.

</details>

### Q3. Correct: OSPF uses UDP 89; BGP always selects the fewest AS hops.

<details><summary>Answer</summary>

OSPF uses IP protocol 89 directly.
BGP applies policy and multiple attributes; shortest AS_PATH is not an absolute rule.

</details>

## Revision summary

- Learning creates routes; forwarding uses them.
- Longest prefix wins among matching installed routes.
- /0 is default; /32 is an IPv4 host route.
- RIP: hops, UDP 520, 16 means unreachable.
- OSPF: link state, accumulated cost, SPF, IP protocol 89.
- BGP: path vector and policy, TCP 179, both eBGP and iBGP.
- Aligned with `networks.md` Q24–Q25; prefix and policy examples expand the basics.
