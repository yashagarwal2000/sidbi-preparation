# Link Utilization: Stop-and-Wait and Sliding Windows

[Chapter index](README.md) | Previous: [Hamming code](Hamming-Code.md) | Next: [CSMA/CD vs CSMA/CA](CSMA-CD-vs-CSMA-CA.md)

**Link utilization measures how much of the available link capacity is used.** Here we measure the share of time the sender transmits data frames on a link of fixed speed. The sender can spend part of its time waiting even when it has more frames ready.

## 1. Putting bits on the wire is different from moving them

Think of putting a line of cars onto a bridge. It takes time for all the cars to enter. Once a car enters, it also takes time to travel to the far end.

| Term | Meaning | Formula |
| --- | --- | --- |
| Transmission time (`Tt`) | Time to put all bits of one frame onto the link | `frame length in bits / link rate in bits/s` |
| One-way propagation time (`Tp`) | Time for one bit to travel from one end to the other | `distance / signal speed` |

The first bit arrives at time `Tp`; the last bit arrives at `Tt + Tp`, measured from the start of transmission. **A bigger frame increases `Tt`, not `Tp`.** A longer cable increases `Tp`.

## 2. Stop-and-wait: send one, wait for permission to send the next

The sender transmits one frame. It does not start the next frame until the receiver's **acknowledgment (ACK)** arrives. Assume no losses, the same propagation time each way, and negligible ACK transmission and processing time.

```text
Time          What happens
0             Sender starts putting the frame on the link.
Tt            Sender puts the last bit on the link.
Tt + Tp       Receiver gets the last bit and sends an ACK.
Tt + 2Tp      ACK reaches sender; next frame can start.
```

The sender is actively transmitting for `Tt` out of a `Tt + 2Tp` cycle:

```text
Utilization = transmission time / total cycle time
            = Tt / (Tt + 2Tp)
            = 1 / (1 + 2a), where a = Tp / Tt
```

Do not count propagation only once: the frame goes **out** and the ACK comes **back**. If the question gives non-negligible ACK transmission time or processing delay, add the stated costs to the cycle before dividing.

### Worked example: Networks Q30

Link rate = `1 Mbps`, frame size = `1000 bytes`, one-way propagation = `20 ms`.

```text
Frame length = 1000 x 8 = 8000 bits
Tt           = 8000 / 1,000,000 s = 0.008 s = 8 ms
Cycle        = 8 + 20 + 20 = 48 ms
Utilization  = 8 / 48 = 1/6 = about 16.7%
```

The sender spends 8 ms putting the frame on the link and then 40 ms waiting before it can start the next one. The bits still travel during that wait; the sender just is not putting **new** data bits on the link.

## 3. Sliding window: send more than one while ACKs are on the way

A sender window of **`W` frames** allows up to `W` outstanding frames before an ACK opens space to send more. In the same example, `W = 3` gives this timeline:

```text
0       8      16      24                         48 ms
|   F1  |  F2   |  F3   |-------- sender idle ------|
                                                   ACK for F1 arrives
```

Now the sender transmits for `3 x 8 = 24 ms` out of the same 48 ms, for **50% utilization**. With `W = 6`, the first ACK arrives just as the sender finishes frame 6 at 48 ms. It can then start frame 7 without a gap.

In the ideal steady-state model (back-to-back same-sized frames, no losses, prompt ACKs, enough data to send):

```text
Utilization          = min(1, W x Tt / (Tt + 2Tp))
                     = min(1, W / (1 + 2a))
Minimum full window  = ceil(1 + 2a) frames
```

`ceil` means round **up** to the next integer if needed. A window larger than the minimum does not raise utilization above 100%.

**Rate versus percentage:** At 50% utilization on a `1 Mbps` link, the average data-frame bit rate is `0.5 Mbps` in this model. If the frames contain headers, the useful application payload rate (goodput) is lower.

## 4. The sequence numbers must support that window

Sequence numbers label frames. With `k` bits there are `2^k` labels, so the labels eventually **wrap around** and repeat. The protocol limits how many outstanding frames it allows so the receiver does not mistake old frames for new ones.

| Protocol | Receiver behavior | Maximum sender window with `k` bits |
| --- | --- | --- |
| Go-Back-N | Accepts only the next expected frame (receive window 1) | `2^k - 1` |
| Selective Repeat | Can buffer out-of-order frames inside its window | `2^(k - 1)` with equal sender and receiver windows |

For standard **Selective Repeat** with equal windows, space is needed for both the old window (whose frames can be retransmitted) and the new window. Their sequence-number ranges must not overlap. So `2W <= 2^k`.

### Worked example: Networks Q31

`Tt = 1 ms`, `Tp = 12 ms`. Find the **minimum sequence-number bits** for full utilization with Selective Repeat.

1. The first ACK returns after `1 + 2 x 12 = 25 ms`.
2. The sender must be able to transmit **25 frames** at 1 ms each before that ACK. So `W >= 25`.
3. With 5 bits, Selective Repeat supports at most `2^4 = 16` frames: not enough.
4. With 6 bits, it supports at most `2^5 = 32` frames: enough.

**Answer: 6 bits.** The number 25 is the required *window size*, not the number of bits. For Go-Back-N on the same link, 5 bits would suffice because `2^5 - 1 = 31`.

## 5. Practice

### A. Convert units first

A `2 Mbps` link sends `500-byte` frames. `Tp = 4 ms`. What is stop-and-wait utilization? Ignore ACK transmission and processing time.

<details>
<summary>Answer</summary>

`Tt = (500 x 8) / 2,000,000 s = 2 ms`. The cycle is `2 + 2 x 4 = 10 ms`. Utilization is `2 / 10 = 20%`.

</details>

### B. Use a window

On the same link, what is utilization with `W = 4`? What is the smallest window that reaches 100%?

<details>
<summary>Answer</summary>

With four frames, the sender transmits for `4 x 2 = 8 ms` before the earliest ACK at 10 ms, for **80%** utilization. A window of **5 frames** fills all 10 ms and reaches 100%.

</details>

### C. Distinguish the two protocols

Can 3 sequence-number bits support a sender window of 5 frames in Go-Back-N? In Selective Repeat with equal windows?

<details>
<summary>Answer</summary>

Go-Back-N: **yes**, maximum `2^3 - 1 = 7`. Selective Repeat: **no**, maximum `2^(3 - 1) = 4`; you need at least 4 bits to support a window of 5.

</details>

**Exam order:** Convert bytes to bits, compute `Tt`, use `Tp` once each way, find the required window, then check the protocol's sequence-number limit.
