# Subnetting: From the Basics to Exam Questions

Read this first, then [TCP connection and congestion control](TCP-Connection-and-Congestion-Control.md). These notes explain concepts; use [Networks MCQs](networks.md) for practice afterward.

## 1. What is an IP address?

An IPv4 address identifies a network interface. It has **32 bits**, written as four groups of eight bits called **octets**.

```text
192       .168       .10        .77
11000000  .10101000  .00001010  .01001101
   8 bits + 8 bits + 8 bits + 8 bits = 32 bits
```

Each octet ranges from 0 to 255.

An address has two parts:

```text
[ Network prefix | Host part ]
  Which network?   Which address within that network?
```

Think of a street name and a house number. The **prefix length** tells us where to divide these parts; the decimal dots alone do not.

## 2. What does /24 mean?

For `192.168.10.77/24`, the first 24 bits form the network prefix. The remaining `32 - 24 = 8` bits form the host part.

```text
192.168.10          .77
[24 network bits]  [8 host bits]
```

The **subnet mask** marks network bits with 1 and host bits with 0:

```text
/24: 11111111.11111111.11111111.00000000
     255     .255     .255     .0
```

A `/26` uses 26 network bits and 6 host bits:

```text
/26: 11111111.11111111.11111111.11000000
     255     .255     .255     .192
```

The final octet is `128 + 64 = 192`. A valid CIDR mask has consecutive 1s followed by consecutive 0s.

## 3. What is subnetting?

**Subnetting divides one address block into smaller networks.**

Imagine dividing a large office network into separate departmental networks.

```text
Original: 192.168.10.0/24 (256 addresses)
                       |
       +---------------+---------------+---------------+
       |               |               |               |
      /26             /26             /26             /26
     .0-.63         .64-.127       .128-.191       .192-.255
```

We extended the prefix from `/24` to `/26`: **2 bits were borrowed** from the original host part.

```text
Equal subnets created = 2^(new prefix - original prefix)
                      = 2^(26 - 24) = 4

Addresses per subnet = 2^(32 - new prefix)
                     = 2^6 = 64
```

More prefix bits mean **more, smaller subnets** within the original block.

## 4. Network, broadcast and usable hosts

For a conventional IPv4 subnet:

- **Network address:** all host bits are 0; identifies the subnet.
- **Broadcast address:** all host bits are 1; addresses all hosts on that subnet.
- **Usable host addresses:** normally the addresses between those two.

```text
192.168.10.64/26

.64          .65 ................ .126          .127
Network      First usable          Last usable   Broadcast
```

```text
Total addresses = 2^6 = 64
Usable hosts    = 64 - 2 = 62
```

**Exceptions:** `/31` can use both addresses on an IPv4 point-to-point link; `/32` denotes one address/host route. Do not apply the subtract-two rule to them. IPv6 has no broadcast and uses different conventions.

## 5. Worked example: 192.168.10.77/26

This is the concept behind Networks Q5.

### Step 1: Find the mask and block size

```text
/26 mask = 255.255.255.192
Block size in the last octet = 256 - 192 = 64
```

### Step 2: Write the ranges

| Network's last octet | Range |
| ---: | --- |
| 0 | 0-63 |
| 64 | 64-127 |
| 128 | 128-191 |
| 192 | 192-255 |

### Step 3: Find where 77 belongs

77 lies in **64-127**.

| Required answer | Result |
| --- | --- |
| Network | 192.168.10.64 |
| Broadcast | 192.168.10.127 |
| First usable | 192.168.10.65 |
| Last usable | 192.168.10.126 |
| Usable hosts | 62 |

**Do not confuse the network/broadcast pair with the first/last usable pair.**

### Why this shortcut works

The general calculation is **IP address bitwise AND subnet mask**:

```text
77:    01001101
192:   11000000
AND:   01000000 = 64
```

Setting the six host bits to 1 gives `01111111 = 127`, the broadcast octet.

## 6. When the boundary is in another octet

Example: `172.16.5.130/22`.

```text
Mask = 255.255.252.0
Interesting octet = third octet
Block size there = 256 - 252 = 4
Third-octet ranges = 0-3, 4-7, 8-11, ...
```

The third octet, 5, lies in 4-7:

```text
Network:     172.16.4.0
Broadcast:   172.16.7.255
First host:  172.16.4.1
Last host:   172.16.7.254
Host bits:   32 - 22 = 10
Usable hosts: 2^10 - 2 = 1022
```

Notice that all later host octets become **0 for the network** and **255 for the broadcast**. Applying the block shortcut only to the final octet would be wrong here.

## 7. How many bits should we borrow?

Networks Q6: divide `172.16.0.0/16` into **at least 50 equal subnets**, maximizing hosts per subnet.

```text
2^5 = 32: not enough
2^6 = 64: enough

Borrow the smallest sufficient number: 6 bits
New prefix = 16 + 6 = /22
Host bits = 32 - 22 = 10
Usable hosts per subnet = 2^10 - 2 = 1022
```

Borrowing 7 would work for subnet count, but would unnecessarily reduce hosts per subnet.

For a host requirement, reverse the reasoning. To support **50 usable hosts** in each conventional subnet:

```text
2^5 - 2 = 30: too few
2^6 - 2 = 62: enough
Keep 6 host bits, so use /26.
```

## 8. CIDR summaries and VLSM

**CIDR** describes address blocks using prefix lengths, rather than relying on historical class A/B/C boundaries.

**Summarization** combines appropriately aligned contiguous blocks into one route:

```text
200.10.64.0/24
200.10.65.0/24
200.10.66.0/24
200.10.67.0/24
        |
        v
200.10.64.0/22
```

Four blocks mean `2^2`, so shorten `/24` by 2 bits. The third octet 64 is aligned on a multiple of 4. The resulting range is `200.10.64.0` through `200.10.67.255`.

Contiguity alone is insufficient: `.65` through `.68` cannot be summarized as one exact `/22`.

**VLSM** means Variable Length Subnet Mask: use different subnet sizes for different needs.

Example within `192.168.1.0/24`:

| Group | Required usable hosts | Allocated block | Usable hosts |
| --- | ---: | --- | ---: |
| A | 100 | 192.168.1.0/25 | 126 |
| B | 50 | 192.168.1.128/26 | 62 |
| C | 20 | 192.168.1.192/27 | 30 |

Allocate large blocks first, respect alignment, and never overlap blocks. The range `.224-.255` remains unused in this example.

## 9. Quick reference

| Prefix | Mask | Addresses | Conventional usable hosts |
| --- | --- | ---: | ---: |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

## 10. Practice

### A. Find the subnet

For `192.168.1.130/27`, find the network, broadcast and usable range.

<details>
<summary>Answer</summary>

Mask `.224`, block 32. 130 lies in 128-159.

- Network: 192.168.1.128.
- Broadcast: 192.168.1.159.
- Usable: 192.168.1.129-192.168.1.158, 30 hosts.

</details>

### B. Borrowed bits

Split a `/24` into at least 8 equal subnets with maximum hosts per subnet.

<details>
<summary>Answer</summary>

Borrow 3 bits because `2^3 = 8`. New prefix `/27`, 5 host bits, 30 usable hosts per conventional subnet.

</details>

### C. Cross an octet boundary

Find the network and broadcast for `10.2.19.8/20`.

<details>
<summary>Answer</summary>

Mask 255.255.240.0; third-octet block 16. 19 lies in 16-31. Network 10.2.16.0; broadcast 10.2.31.255.

</details>

**Revision habit:** prefix -> mask -> block/range -> network and broadcast -> usable hosts.
