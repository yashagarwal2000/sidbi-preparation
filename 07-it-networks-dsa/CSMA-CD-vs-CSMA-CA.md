# CSMA/CD vs CSMA/CA

## 1. One medium, many senders

Imagine a group sharing one microphone. Everyone listens before speaking,
but two people can still start at nearly the same time.
Networks with a shared medium have the same problem.

- **Carrier Sense:** Listen to check whether the medium is busy.
- **Multiple Access:** More than one station can use the same medium.
- **CD (Collision Detection):** Detect a collision while sending, then retry.
- **CA (Collision Avoidance):** Take steps before sending to make overlap less likely.

These are rules for sharing the link, not for routing IP packets.

## 2. CSMA/CD: classic shared Ethernet

On a shared half-duplex Ethernet segment, stations compete to send.
Think of a bus cable or a hub, not a modern full-duplex switch link.

1. Listen and defer if another frame is on the wire.
2. When sending, keep monitoring the medium for a collision.
3. If a collision is detected, send a short jam signal and abort the frame.
4. Choose a random backoff in slot times, then retry when the medium permits.

With **binary exponential backoff**, repeated collisions widen the window
from which the random wait is picked, up to a cap.
This makes two unlucky senders less likely to choose the same wait again.

On a **switched full-duplex** Ethernet link, each direction can carry
traffic at the same time. The two devices do not contend for a shared
half-duplex medium, so there are no Ethernet collisions and no CSMA/CD.

## 3. Worked example: why the minimum frame uses a round trip

**Propagation time** is how long a signal takes to travel along the link.
**Transmission time** is how long the sender takes to put all the frame bits
onto the link. The sender needs to be transmitting when the collision returns.

```text
A starts a frame                        B is at the far end
A ---------------- first bit ------------------------> B   one-way: Tp
A <--------- effect of collision near B --------------- B   back:    Tp
```

In the worst case B starts just before A's first bit reaches B.
B thought the link was idle; A may not see the collision until almost `2 * Tp`.
For this idealized model:

```text
Tp = distance / signal speed
Frame transmission time = frame bits / link rate
Minimum frame bits = link rate * (2 * Tp)
```

Use the Q32 values: `100 Mbps`, `2 km`, and `2 x 10^8 m/s`.

```text
Distance              = 2,000 m
One-way delay         = 2,000 / (2 x 10^8) s = 10 us
Worst-case round trip = 2 x 10 us = 20 us
Bits sent in 20 us    = (100 x 10^6) x (20 x 10^-6) = 2,000 bits
Minimum whole bytes   = 2,000 / 8 = 250 B
```

`125 B` lasts only `10 us` at this rate: it covers one direction, not two.
**250 B is the answer for the model**, not a real Ethernet cabling rule.
For example, standard 10/100 Ethernet has a 64-byte minimum MAC frame;
real Ethernet distance limits depend on the physical standard and topology.

## 4. CSMA/CA: Wi-Fi contention

A Wi-Fi radio cannot reliably detect a collision the Ethernet way while
transmitting. Its own signal is strong, and the overlap may occur at a
receiver that can hear two stations which cannot hear each other.

1. Check whether the wireless channel is busy and wait the required idle gap.
2. When backoff is needed, pick a random slot count. Count down only while
   the medium stays idle; freeze on busy and resume after the next idle gap.
3. Transmit when the count reaches zero.
4. In a basic unicast exchange, the receiver sends a link-layer ACK if it
   receives the frame successfully. On an ACK timeout, the sender may retry.

An ACK is feedback, not a collision detector. A missing ACK means delivery
was not confirmed; noise could have damaged the data frame or the ACK.
CA reduces collisions but does not eliminate them.

## 5. Worked example: hidden nodes and optional RTS/CTS

```text
Station A <--------> Access point <--------> Station C
    |                                            |
    +---------- A and C cannot hear each other --+
```

Without a reservation, A starts sending to the access point (AP).
C hears no transmission from A and may start too. Both signals then overlap
at the AP, even though each station listened before sending.

With optional **RTS/CTS**, A first asks the AP to reserve airtime:

```text
A  -> AP : RTS (Request to Send)
AP -> A  : CTS (Clear to Send); C can hear the AP and defers
A  -> AP : data
AP -> A  : ACK
```

C does not need to hear A's RTS. If it hears the AP's CTS, the duration
information tells it how long to defer. RTS/CTS costs airtime, is not
required for every frame, and even RTS frames can collide.

## 6. Practice

### Q1. A model runs at 20 Mbps over 2.5 km at `2 x 10^8 m/s`. What is the minimum whole-byte frame?

<details><summary>Answer</summary>

One-way delay is `2,500 / (2 x 10^8) s = 12.5 us`, so round-trip delay
is `25 us`. The sender puts out `(20 x 10^6) x (25 x 10^-6) = 500`
bits in that time. `500 / 8 = 62.5 B`, so round up to **63 B** in this model.

</details>

### Q2. Two PCs each have their own full-duplex switch port and transmit at once. Is CD needed?

<details><summary>Answer</summary>

No. These are separate full-duplex links, not a shared half-duplex segment.
Switch queueing is possible, but it is not an Ethernet collision.

</details>

### Q3. A Wi-Fi sender gets no ACK. Can it conclude two data frames collided?

<details><summary>Answer</summary>

No. It can retry, but the data frame or its ACK could have been lost or
damaged for another reason. Missing confirmation is not proof of a collision.

</details>

## Revision summary

- Classic shared half-duplex Ethernet: detect, jam, back off and retry.
- For the ideal CSMA/CD minimum, multiply the rate by **round-trip** propagation time.
- Wi-Fi: listen, back off and use ACK feedback; optional RTS/CTS helps with hidden nodes.
- Exam alignment: [networks.md, Q32 and Q33](networks.md).
