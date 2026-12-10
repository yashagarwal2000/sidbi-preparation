# DNS and DHCP

## 1. Two services, two different jobs

**DNS** answers questions about names and their records.
**DHCP** supplies network configuration to clients for a lease period.
DNS does not normally assign a PC its address.
DHCP does not normally perform the website-name lookup.

```text
New PC -- DHCP --> IP, subnet mask, gateway, DNS server
       -- DNS  --> address for a requested hostname
       -- IP   --> communication with that address
```

We study ordinary DNS and DHCP for IPv4 here.
DHCPv6 has different messages and ports; do not apply DORA to it.

## 2. How DNS lookup works

Suppose a browser needs the IPv4 address of `www.example.com`.
It may first consult browser and operating-system caches.
The host's stub resolver then asks its configured recursive resolver.
A valid cached answer can avoid further upstream queries.

On a simplified cache miss:

```text
Host -- recursive question --> Recursive resolver
                                   |
                                   +--> Root: where are .com servers?
                                   |<-- Referral to .com servers
                                   |
                                   +--> .com TLD: where is example.com?
                                   |<-- Referral to authoritative servers
                                   |
                                   +--> Authoritative: A for www.example.com?
                                   |<-- Answer
Host <-- answer -------------------+
```

A root server knows delegations, not every website's address.
A TLD server handles a top-level domain such as `.com`.
An authoritative server holds authoritative records for its zone.
A resolver caches records and referrals to reduce later work.
Real lookups may use cached delegations, aliases or additional queries.
They do not always contact root, TLD and authoritative servers anew.

### Recursive versus iterative

- **Recursive request:** the requester asks the resolver to obtain the answer
  or return an error, rather than simply handing back a referral.
- **Iterative resolution:** the resolver follows answers and referrals itself.
- A common pattern is recursive host-to-resolver and iterative resolver-to-DNS.
- A resolver may instead forward requests to another recursive resolver.

Caching lasts according to a record's TTL, subject to resolver behavior.
Negative answers can also be cached using DNS negative-caching rules.
DNS changes therefore need not appear immediately everywhere.

## 3. Resource records

| Record | Meaning | Example / note |
|---|---|---|
| A | Name to IPv4 address | `www.example.com -> 192.0.2.80` |
| AAAA | Name to IPv6 address | `www.example.com -> 2001:db8::80` |
| CNAME | Alias to another name | `shop.example.com -> www.example.com` |
| MX | Mail exchanger for a domain | Priority and mail-server hostname |
| NS | Name server for a zone/delegation | Names an authoritative DNS server |
| PTR | Reverse lookup pointer | Address-derived name to hostname |
| SOA | Zone authority metadata | Serial, timers and administrative fields |
| TXT | Text data | Often used for verification and mail policies |

An MX record contains a hostname, not the mail server's IP address.
Lower MX preference numbers are preferred when choosing mail exchangers.
A CNAME points to a name; resolving that name may require another lookup.
A/AAAA records for a target ultimately supply usable addresses.

### Worked example: reverse IPv4 lookup

Start with `192.168.1.10`.
Reverse the **octet order**, not the digits within each octet.
Append the reverse-domain suffix:

```text
192 . 168 . 1 . 10
        reverse octets
10 . 1 . 168 . 192 . in-addr.arpa

Question: PTR for 10.1.168.192.in-addr.arpa
Possible answer: pc10.office.example
```

Private-address reverse records are normally managed inside the organization.
Forward and reverse records are separate; one does not automatically create the other.

## 4. DNS transport: the useful caveats

Ordinary DNS uses **UDP 53 and TCP 53**.
Many routine queries use UDP; DNS implementations also support TCP.
TCP is used for AXFR zone transfers and for ordinary queries when needed.
IXFR can use UDP when its response fits, or TCP.

Classic DNS without EDNS has a 512-byte UDP message-size limit.
EDNS lets a requester advertise support for a larger UDP payload.
It does not guarantee that the whole network path can carry that size.
Large UDP responses can fragment or be lost.
When a UDP answer has the truncation flag (`TC`), a client normally retries over TCP.
Thus, "DNS uses TCP only for zone transfers" is an unsafe shortcut.
Encrypted DNS transports exist, but are outside this introductory exchange.

## 5. DHCPv4: DORA

A new client may not know its address or the DHCP server's address.
It normally broadcasts its initial DHCPDISCOVER on the local network.
DHCPv4 uses **UDP server port 67 and client port 68**.

```text
Client                                      Server
  | ---- Discover: any server available? ----> |
  | <--- Offer: proposed address/config ----- |
  | ---- Request: select this offer --------> |
  | <--- Acknowledge: lease confirmed ------- |
```

The initial selecting-state DHCPREQUEST is normally broadcast.
It identifies the selected server, letting other offering servers learn the choice.
An offer is a proposal; the ACK confirms the lease.
Configuration commonly includes address, mask, gateway, DNS servers and lease time.

**Do not memorize that every DHCP message is always broadcast.**
Offers and ACKs may be broadcast or unicast, depending on client state,
the broadcast flag, delivery capability and whether a relay is involved.
Later renewal requests are normally unicast to the leasing server.

## 6. Leases, renewal and relay

A lease is permission to use the address for a limited time.
The client must renew it or stop using it when the lease expires.
If the server does not specify different timers, typical defaults are:

- T1 = 50% of lease duration: renew with the original server.
- T2 = 87.5%: rebind, normally broadcasting to find any server.
- Expiry = 100%: stop using the address without a valid renewed lease.

### Worked example: an eight-hour lease

Assume ACK at 09:00, an eight-hour lease and default timers.

```text
09:00 ACK       13:00 T1       16:00 T2       17:00 expiry
   |--------------|--------------|--------------|
   start          4 hours        7 hours        8 hours
```

`8 x 0.5 = 4` hours; `8 x 0.875 = 7` hours.
A successful renewal establishes updated lease timing; this expiry is not inevitable.

Routers normally do not forward local limited broadcasts.
A configured **DHCP relay** bridges this discovery gap:

```text
Client VLAN -- broadcast --> Relay/router -- unicast --> DHCP server
Client VLAN <-- delivery --- Relay/router <-- reply ---- DHCP server
```

The relay supplies subnet-identifying information, notably `giaddr` in DHCPv4.
The server uses that information to choose the appropriate address pool.
Relay delivery is not ordinary routing of the client's original broadcast.

## 7. Practice

### Q1. Does every lookup visit a root server? What does TTL do?

<details><summary>Answer</summary>

No. Valid cached answers or delegations can skip upstream steps.
TTL controls how long a record may remain cached before refreshing is needed.

</details>

### Q2. Which record reverses 192.168.1.10, and what is the query name?

<details><summary>Answer</summary>

PTR, queried at `10.1.168.192.in-addr.arpa`.
Reverse octets, not individual digits.

</details>

### Q3. A UDP DNS reply is truncated. Must the client give up?

<details><summary>Answer</summary>

No. It normally retries using TCP 53.
TCP supports ordinary DNS queries, not just zone transfers.

</details>

### Q4. Why can DHCP serve another VLAN, and must its ACK be broadcast?

<details><summary>Answer</summary>

A configured relay forwards requests to the remote server and relays replies.
The ACK may be unicast or broadcast depending on the delivery circumstances.

</details>

## Revision summary

- DNS resolves records; DHCP leases network configuration.
- Root delegates to TLD; TLD delegates to authoritative servers.
- Recursive resolvers follow referrals and cache answers.
- A/AAAA are forward addresses; PTR is reverse; MX names mail exchangers.
- DNS uses UDP and TCP 53; EDNS does not eliminate truncation/path limits.
- IPv4 DORA uses UDP 67/68; renew, rebind and expiry are distinct stages.
- Aligned with `networks.md` Q17–Q18, with transport and delivery caveats expanded.
