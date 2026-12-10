# IPsec and VPN

## 1. Start with the tunnel

A **virtual private network (VPN)** creates a logical private path over
another network, often the Internet. A secure VPN protects the traffic
it carries between its VPN endpoints.

Think of a locked mailbag between two offices. The courier can read the
address on the bag but not the letters inside. Protection begins where the
bag is locked and ends where it is opened, not wherever the letters travel.

```text
Remote access: a user's laptop == VPN over Internet == office gateway -- office LAN
Site-to-site:  branch LAN -- gateway A == VPN over Internet == gateway B -- HQ LAN
```

**Remote access** connects an individual device to a private network.
**Site-to-site** joins networks, typically through a gateway at each site.
A VPN does not by itself make a person anonymous. The VPN provider or
gateway may know who connected, and sites can still identify signed-in users.

## 2. IPsec protects traffic at Layer 3

**IPsec (Internet Protocol Security)** is a suite for protecting IP packets
at the network layer, Layer 3. Applications need not each implement IPsec
to benefit from it. Two IPsec protocols serve different purposes:

| Protocol | What it can provide | What to remember |
|---|---|---|
| AH (Authentication Header) | Integrity and data-origin authentication | Does not encrypt; covers selected IP header fields as well as packet data |
| ESP (Encapsulating Security Payload) | Confidentiality and/or integrity with data-origin authentication, depending on transforms | Authenticated encryption (AEAD) provides both confidentiality and integrity/authentication |

**Confidentiality** prevents reading the protected data. **Integrity**
detects changes. **Data-origin authentication** checks that packet data came
from a peer with the appropriate key; it does not identify an individual user.

AH excludes unpredictable mutable IP header fields, such as IPv4 TTL,
from its integrity check. Otherwise ordinary routing changes could make
an authentic packet look tampered with. Because AH does not encrypt,
someone on the path can still read the packet contents.

## 3. ESP transport vs tunnel mode

These diagrams assume ESP with authenticated encryption and omit details
such as an explicit IV. `Data` includes the transport header (for example,
TCP) and the application bytes. Both diagrams start from:

```text
[Original IP header][Data]
```

**Transport mode** commonly protects traffic between the two communicating
hosts. The original IP header stays on the outside for routing; some
fields, such as the protocol indicator, are updated.

```text
Host A ===== transport-mode ESP protection ===== Host B

[Original IP header][ESP header][Data + ESP trailer][Tag]
                                |<-- encrypted -->|
                    |<-- authenticated by ESP --->|
```

**Tunnel mode** puts the entire original IP packet inside ESP and adds a
new outer IP header for routing. The tunnel endpoints can be gateways,
or a host and gateway, for example.

```text
Host A -- Gateway A ===== tunnel-mode ESP protection ===== Gateway B -- Host B

[Outer IP header][ESP header][Original IP header + Data + ESP trailer][Tag]
                             |<------------- encrypted ------------>|
                 |<------------- authenticated by ESP ------------>|
```

In both diagrams, the ESP header is authenticated but not encrypted.
The tag is used to verify integrity. ESP does not encrypt or authenticate
the outside IP header. In tunnel mode the *inner* IP header is part of the
encrypted and authenticated data. The outside addresses, packet sizes and
timing can remain visible.

## 4. Worked example: follow a branch packet

A branch PC at `10.1.0.7` sends to an HQ server at `10.2.0.9`.
The two gateways use ESP tunnel mode with AEAD. The addresses on the
Internet-facing sides below are documentation examples.

```text
On branch LAN:  IP 10.1.0.7 -> 10.2.0.9 | TCP + data
On Internet:    IP 192.0.2.10 -> 198.51.100.20 | ESP | encrypted inner packet
On HQ LAN:      IP 10.1.0.7 -> 10.2.0.9 | TCP + data
```

1. Gateway A receives the branch packet and makes it the inner packet.
   It applies ESP, then uses `192.0.2.10 -> 198.51.100.20` in the new IP header.
2. Internet routers forward toward `198.51.100.20`. They do not need to
   see `10.2.0.9` or the TCP header.
3. Gateway B verifies the ESP protection and decrypts the inner packet.
   It removes the tunnel wrapping and forwards to `10.2.0.9` on the HQ LAN.

The protected span is **gateway to gateway**. IPsec in this example
does not protect the LAN legs; a separate layer can still protect them.
See [Routing](Routing.md) for how routers choose a next hop.

## 5. Where IKE and TLS fit

**IKE (Internet Key Exchange)** authenticates IPsec peers and negotiates
keys and **security associations (SAs)**. Think of an SA as agreed
protection settings and keys for traffic in one direction.
Two-way ESP traffic normally uses an SA in each direction.
IKE sets up the protection; ESP applies it to data packets.

A **TLS VPN** uses TLS instead of IPsec for the secure channel.
It commonly uses TCP port 443, but that port alone does not identify a VPN.
Depending on the product, it can give access to selected applications
or carry network traffic. A TLS VPN does not need to run over IPsec.
See [Ports and Protocols](Ports-and-Protocols.md) for ports vs protocols.

## 6. Practice

### Q1. A packet has AH only. Can someone who sees it read the payload?

<details><summary>Answer</summary>

Yes. AH authenticates packet data and selected IP header fields, but it
does not encrypt. A normal TTL decrement is not an integrity failure.

</details>

### Q2. A laptop sends an ESP tunnel-mode packet to an office gateway. Which addresses does an Internet router use?

<details><summary>Answer</summary>

The outer header contains addresses for the laptop-to-gateway tunnel.
The router forwards using the outer destination, not the address of the
office server carried in the original inner IP header.

</details>

### Q3. Two hosts use ESP transport mode with AEAD. Is their TCP header still visible to a router?

<details><summary>Answer</summary>

No. The TCP header is inside the protected data, along with the TCP
payload. The router still sees the original IP header outside ESP.

</details>

## Revision summary

- IPsec works at Layer 3. AH authenticates but does not encrypt.
- ESP protection depends on the transforms; AEAD encrypts and authenticates.
- Transport keeps the original IP header outside ESP; tunnel wraps it.
- IKE negotiates protection. TLS VPN is a separate approach.
- Exam alignment: [networks.md, Q34](networks.md).
