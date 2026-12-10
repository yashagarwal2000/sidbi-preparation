# PAT (Port Address Translation)

## 1. Why share an IPv4 address?

A **private IPv4 address** can be reused inside separate networks.
For example, `192.168.1.11` is in an RFC 1918 private range and is not
globally routed on the public Internet. A public address, by contrast,
can be globally routed when properly assigned and advertised.

In this lesson, `198.51.100.40` and `203.0.113.80` stand in for public
addresses. These are RFC 5737 documentation addresses, not live Internet
destinations.

Think of a building with one postal address and many mailboxes. The
building number gets the reply to the right door; the mailbox number
helps the receptionist pass it to the right tenant. PAT similarly uses
one outside IP address with port numbers to tell conversations apart.

## 2. NAT is the family; PAT is one member

**Network Address Translation (NAT)** changes IP addresses in packets.
PAT is also called **NAPT** (Network Address and Port Translation) or
**NAT overload**. It can change both the IPv4 address and a TCP/UDP port.

| Form | Basic idea | Example use |
|---|---|---|
| Static address-only NAT | A fixed one-to-one mapping | One inside host always maps to the same outside address |
| Dynamic address-only NAT | A temporary one-to-one mapping from a pool | Each active address mapping takes an address from the pool |
| PAT / NAPT | Multiple inside hosts share one outside address, distinguished by transport mappings | A LAN shares one Internet-facing IPv4 address |

PAT uses network-layer addresses and transport-layer ports. It does not
translate MAC addresses as part of PAT. For a refresher on the difference,
see [Ports and Protocols](Ports-and-Protocols.md).

## 3. Worked example: same source port and same destination

Two office PCs independently pick source port `53000`. Both connect to
the same HTTPS server at `203.0.113.80:443` using TCP. The PAT gateway's
outside address is `198.51.100.40`.

```text
PC A 192.168.1.11:53000 --+
                         +-- PAT gateway -- HTTPS server 203.0.113.80:443
PC B 192.168.1.12:53000 --+   outside: 198.51.100.40
```

### Outbound: translate the source

The two flows already have distinct inside source IPs. If the gateway
gave both the same outside port, the server would see the same protocol
and endpoint pair for both. Here the gateway chooses different ports:

| Protocol | Inside source | Translated outside source | Remote destination |
|---|---|---|---|
| TCP | `192.168.1.11:53000` | `198.51.100.40:61001` | `203.0.113.80:443` |
| TCP | `192.168.1.12:53000` | `198.51.100.40:61002` | `203.0.113.80:443` |

```text
A before: TCP 192.168.1.11:53000  -> 203.0.113.80:443
A after:  TCP 198.51.100.40:61001 -> 203.0.113.80:443

B before: TCP 192.168.1.12:53000  -> 203.0.113.80:443
B after:  TCP 198.51.100.40:61002 -> 203.0.113.80:443
```

The destination does not change in this outbound example. The gateway
records translations so it can undo the address and port change later.
PAT need not change a source port if it can keep it without ambiguity.

### Return: translate the destination

The server replies to the endpoint it saw. The gateway looks up the
return traffic using its translation state and restores the inside
destination, if the reply is permitted.

```text
A outside reply: TCP 203.0.113.80:443 -> 198.51.100.40:61001
A inside reply:  TCP 203.0.113.80:443 -> 192.168.1.11:53000

B outside reply: TCP 203.0.113.80:443 -> 198.51.100.40:61002
B inside reply:  TCP 203.0.113.80:443 -> 192.168.1.12:53000
```

The inside hosts both get destination port `53000`, but each gets only
its own reply. Protocol matters: TCP `61001` and UDP `61001` are different
endpoints. Implementations may also use remote endpoint information.
The rule is that active translations must be unambiguous, not that
every port number must be globally unique across all flows.

## 4. What if the packet comes from outside first?

Suppose a new TCP packet arrives for `198.51.100.40:61003`. There is no
matching translation for that port in this example, so the gateway
ordinarily has no inside destination to forward it to.

A configured **inbound mapping** (for example, port forwarding) can
supply that destination. Firewall and other policy still govern whether
traffic is allowed. NAT is translation, not encryption, authentication
or a security guarantee. An outbound-created mapping is not a general
invitation to accept traffic from anywhere.

For the exam, associate PAT with **many-to-one IPv4 address sharing**.
IPv6 does not require PAT to conserve public addresses in this way.

## 5. Practice

### Q1. Trace a permitted reply from the server to TCP `198.51.100.40:61002`. What changes?

<details><summary>Answer</summary>

The TCP mapping for `61002` points to PC B. The gateway changes the
destination IP to `192.168.1.12` and the destination port to `53000`.
The reply source stays `203.0.113.80:443`.

</details>

### Q2. A UDP datagram arrives at `198.51.100.40:61001`. Can it use the TCP mapping for PC A?

<details><summary>Answer</summary>

No. The numeric port matches, but the transport protocol does not.
Without an applicable UDP translation or inbound mapping, there is no
inside destination for that datagram.

</details>

### Q3. An office wants temporary one-to-one mappings from four outside addresses. Which form fits?

<details><summary>Answer</summary>

Dynamic address-only NAT fits. Each mapping uses one pool address, so
with four in use another mapping must wait for one to be freed or fail.
PAT instead lets multiple inside hosts share an outside address.

</details>

## Revision summary

- NAT is the general idea; PAT/NAPT uses transport mappings to share an IPv4 address.
- Outbound traffic gets an outside source; permitted replies get their inside destination back.
- Ordinary unsolicited inbound traffic needs an applicable mapping and must satisfy policy.
- Exam alignment: [networks.md, Q35](networks.md).
