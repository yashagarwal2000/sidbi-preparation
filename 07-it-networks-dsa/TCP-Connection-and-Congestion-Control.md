# TCP Connection and Congestion Control

Learn this after [Subnetting](Subnetting.md). Connection management answers "how do endpoints establish communication?" Congestion control answers "how much should the sender put into the network?"

## 1. What is TCP?

**Transmission Control Protocol (TCP)** provides a reliable, ordered **byte stream** between applications.

```text
Application writes bytes
          |
TCP segments them, tracks ACKs, retransmits when necessary
          |
IP carries packets through the network
          |
Receiver's TCP presents ordered bytes to its application
```

The network can lose, reorder or duplicate packets. TCP uses sequence numbers, acknowledgments and retransmission to handle these conditions. It does not promise that a permanently broken network will deliver successfully; a connection can fail.

TCP does **not preserve application message boundaries**. If an application writes two messages, a receiver must use its application protocol to identify them within the byte stream.

TCP itself does not encrypt data. TLS is commonly used over TCP for encryption.

## 2. The terms before the handshake

| Term | Basic meaning |
| --- | --- |
| Segment | A TCP header plus any TCP payload |
| Sequence number | Identifies a position in this direction's byte stream |
| ACK number | Next byte expected, acknowledging the contiguous bytes before it |
| SYN | Flag used to establish a connection and synchronize sequence numbers |
| FIN | Flag used to close one direction gracefully |
| ISN | Initial Sequence Number |
| RTT | Round-Trip Time: roughly the time to send and receive a response |
| MSS | Maximum Segment Size: maximum TCP payload bytes per segment for a connection's negotiated limits |

Each direction has its **own** sequence-number space. The client's sequence numbers do not continue from the server's.

## 3. The three-way handshake

Suppose the client ISN is 1000 and the server ISN is 5000.

```text
Client                                         Server
  |                                               |
  |----- SYN: seq=1000 --------------------------->|
  |                                               |
  |<---- SYN+ACK: seq=5000, ack=1001 ---------------|
  |                                               |
  |----- ACK: seq=1001, ack=5001 ------------------>|
  |                                               |
  +---------- Connection established -------------+
```

1. Client asks to establish a connection and announces its ISN.
2. Server acknowledges the client's SYN and announces its own ISN.
3. Client acknowledges the server's SYN.

For this basic example, these segments carry no application data.

**SYN consumes one sequence number**, so the first client data byte is 1001. A **pure ACK consumes no sequence numbers**. FIN also consumes one.

Typical opening states:

```text
Client: CLOSED -> SYN-SENT -> ESTABLISHED
Server: LISTEN -> SYN-RECEIVED -> ESTABLISHED
```

Do not confuse this with the TLS handshake, which is a separate protocol exchange.

## 4. Sequence numbers count bytes, not segments

After the handshake, the client sends three 100-byte segments:

| Segment | Sequence number of first byte | Bytes carried |
| --- | ---: | --- |
| 1 | 1001 | 1001-1100 |
| 2 | 1101 | 1101-1200 |
| 3 | 1201 | 1201-1300 |

After the first two arrive in order, the server sends **ACK 1201**: "I have the bytes through 1200; send me 1201 next."

This is Networks Q11. ACK 1200 would incorrectly name the last received byte.

If segment 2 is missing but segment 3 arrives, the ordinary cumulative ACK still names **1101**, the first missing byte. Selective Acknowledgment (SACK), when enabled, can additionally describe later received blocks.

## 5. Graceful closing

Each direction can close independently. A common exchange is:

```text
Client                                         Server
  |----- FIN ------------------------------------>|
  |<---- ACK -------------------------------------|
  |          Server may still send data           |
  |<---- FIN -------------------------------------|
  |----- ACK ------------------------------------>|
```

FIN means "I have no more bytes to send in this direction."

Closing often uses four segments, but ACK and FIN can be combined. Simultaneous closing and other cases differ, so do not say closing always takes exactly four.

In the usual active/passive close, the **active closer** enters **TIME_WAIT** for `2 x MSL` (Maximum Segment Lifetime). This allows handling retransmission of the final FIN/ACK exchange and old duplicate segments. Both sides can enter TIME_WAIT in a simultaneous close.

## 6. Two different problems: receiver versus network

### Flow control protects the receiver

The receiver may have limited buffer space. It advertises **rwnd**, the receive window.

```text
Receiver: "I can accept this much more data."
                       |
                       v
                      rwnd
```

### Congestion control protects the network

Routers and links have limited capacity. Too much traffic can cause queues, delays and packet loss.

The sender maintains **cwnd**, the congestion window, to limit how much data it keeps outstanding.

```text
Many senders -> [limited link / router queue] -> receiver
                         |
                 Network congestion
```

In the simplified window model:

```text
Outstanding unacknowledged data limit = min(rwnd, cwnd)
```

If `rwnd = 12 KB` and `cwnd = 8 KB`, the effective limit is **8 KB**, not 20 KB.

That is an outstanding-data limit, not necessarily how much *new* data can be sent immediately. If 5 KB is already outstanding, only 3 KB remains under that limit, assuming no other restrictions.

## 7. Congestion window, threshold and slow start

For exam arithmetic, we often measure `cwnd` in units of MSS.

```text
cwnd = 4 MSS
MSS  = 1000 bytes
Window = 4000 bytes
```

**ssthresh** is the slow-start threshold.

Under the simple textbook assumptions of full window use and ACKs for all sent data, **slow start approximately doubles cwnd each RTT**:

```text
Successful RTTs:  0   1   2   3   4
cwnd (MSS):      1   2   4   8  16
```

It is called "slow start" because it starts with a small window, not because its growth is linear.

This idealized doubling is not an exact promise for every real connection. ACK behavior and implementation affect growth; modern TCP can start with more than 1 MSS.

## 8. Congestion avoidance

After reaching the threshold, the basic Tahoe/Reno textbook model grows more cautiously, approximately **1 MSS per RTT**:

```text
At threshold:     16
Later RTTs:       17 -> 18 -> 19 -> 20
```

```text
Slow start:           approximately exponential growth
Congestion avoidance: approximately linear growth
```

Not all modern TCP algorithms use this exact behavior. For these exam questions, follow the specified Tahoe/Reno model.

## 9. What happens when loss is detected?

Loss can occur for several reasons. TCP traditionally treats it as a congestion signal; a loss event is not proof of its physical cause or severity.

### Timeout: textbook Tahoe/Reno model

The sender's retransmission timer expires without the required acknowledgment.

For the exam's simplified rule:

```text
ssthresh = old cwnd / 2
cwnd = 1 MSS
Retransmit and restart slow start
```

Real specifications use outstanding flight size for the threshold calculation with a minimum threshold, and details differ across implementations. Use the question's explicit model for numerical answers.

### Three duplicate ACKs

Repeated ACKs naming the same missing byte suggest later segments reached the receiver while an earlier one is missing.

- **Fast retransmit:** retransmit the suspected missing segment without waiting for the timeout.
- **Tahoe:** reduces cwnd to 1 MSS and uses slow start.
- **Reno:** uses **fast recovery** instead of immediately dropping to 1 MSS.

For classic Reno, on entry to fast recovery the window is temporarily inflated to approximately `ssthresh + 3 MSS`. After an ACK acknowledging the recovery data, it returns to `ssthresh` and resumes congestion avoidance.

Thus an exam shorthand saying "Reno halves cwnd after three duplicate ACKs" describes the reduced window after recovery, not every instantaneous value during recovery.

## 10. Worked example: Networks Q13

The question specifies Tahoe, a timeout at `cwnd = 40 MSS`, and **slow-start doubling capped at ssthresh**. Afterward growth is 1 MSS per successful RTT.

```text
Immediately after timeout:
ssthresh = 40 / 2 = 20 MSS
cwnd = 1 MSS
```

| Successful RTTs after timeout | cwnd (MSS) | Explanation |
| ---: | ---: | --- |
| 0 | 1 | Immediately after timeout |
| 1 | 2 | Double |
| 2 | 4 | Double |
| 3 | 8 | Double |
| 4 | 16 | Double |
| 5 | 20 | Doubling capped at threshold, as stated |
| 6 | 21 | Congestion avoidance: add 1 |

**Answer: 21 MSS.** The initial value 1 is at RTT 0, not after the first successful RTT.

## 11. Common exam traps

- Sequence numbers count **bytes**, not segments.
- SYN and FIN each consume one sequence number; a pure ACK does not.
- ACK names the **next expected byte**, not the last received byte.
- Each direction has an independent sequence-number space.
- Flow control uses **rwnd**; congestion control uses **cwnd**.
- Use **min**, not max or sum, for the basic effective window.
- Slow start is approximately exponential; avoidance approximately linear in this model.
- Timeout and Reno's three-duplicate-ACK recovery are not the same response.
- Do not present textbook starting windows or threshold rules as universal modern TCP behavior.

## 12. Practice

### A. ACK arithmetic

Client ISN is 200. After a data-free handshake, it sends 50 data bytes, all received in order. What ACK does the receiver send?

<details>
<summary>Answer</summary>

The SYN uses sequence number 200. Data occupies 201-250. ACK is **251**.

</details>

### B. Windows

`rwnd = 10 KB`, `cwnd = 6 KB`, and 4 KB is outstanding. Under the simple model, how much additional data can be sent?

<details>
<summary>Answer</summary>

Effective outstanding limit is 6 KB. Additional allowance is `6 - 4 = 2 KB`, subject to other TCP/application constraints.

</details>

### C. Growth

Start with `cwnd = 1 MSS` and `ssthresh = 8 MSS`. Assume doubling capped at the threshold, then growth of 1 MSS per RTT. What is cwnd after five successful RTTs?

<details>
<summary>Answer</summary>

At RTTs 0-5: `1, 2, 4, 8, 9, 10`. Answer **10 MSS**.

</details>

### D. Missing data

The receiver expects byte 1101 but receives a segment starting at 1201. Does the cumulative ACK become 1301?

<details>
<summary>Answer</summary>

No. It remains **1101** until the missing gap is filled. SACK can additionally identify out-of-order bytes already received.

</details>

**Revision order:** handshake -> byte numbering and ACKs -> closing -> rwnd versus cwnd -> slow start -> avoidance -> loss response.
