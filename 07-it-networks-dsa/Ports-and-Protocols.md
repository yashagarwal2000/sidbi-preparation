# Ports and Protocols

## 1. Begin with two different addresses

An IP address identifies a network interface for packet delivery.
A port number identifies a transport endpoint on that host.
Think of the IP address as a building address and the port as a service desk.
The analogy helps, but a port is a number in software, not a physical socket.

```text
Packet arrives at server IP 192.0.2.10
                    |
              Transport layer
               /           \
         TCP port 22    TCP port 443
          SSH service    HTTPS service
```

IP routing gets the packet to the host.
TCP or UDP then helps deliver its contents to the appropriate application.
Ports are transport-layer fields; IP addresses are network-layer fields.

## 2. TCP and UDP have separate namespaces

TCP provides a reliable, ordered byte stream using connections.
UDP sends datagrams without built-in delivery or ordering guarantees.
An application using UDP may add reliability itself.

- TCP port 53 and UDP port 53 are distinct endpoints.
- A host can provide services on both at the same time.
- A port number alone does not identify the transport protocol.
- Not every IP protocol uses TCP or UDP ports.

For example, OSPF uses **IP protocol number 89**, not "port 89".
The IP protocol field and a TCP/UDP port field are different fields.

## 3. Server listening ports and client ephemeral ports

A server usually listens on a known destination port.
A client usually obtains a temporary, or **ephemeral**, source port.
The operating system chooses that port from its configured range.

```text
Client 192.0.2.20                 Server 192.0.2.10
TCP source 53000  ------------->  TCP destination 443
TCP destination 53000 <---------  TCP source 443
```

The reply reverses the source and destination addresses and ports.
The client's port need not equal the server's port.
Two clients can contact the same server listening port simultaneously.
TCP distinguishes connections using both endpoint addresses and ports.

### Worked example: two browser connections

```text
Connection A: TCP, 192.0.2.20:53000 -> 192.0.2.10:443
Connection B: TCP, 192.0.2.20:53001 -> 192.0.2.10:443
```

Both use the server's HTTPS service, but their source ports differ.
For A, a response goes to `192.0.2.20:53000`, not port 443.
A useful flow identifier is the five-tuple:
`protocol, source IP, source port, destination IP, destination port`.

## 4. Number ranges

Ports are 16-bit numbers: `0` through `65535`.

| Range | IANA category | Study meaning |
|---|---|---|
| 0–1023 | System / well-known | Familiar standard services |
| 1024–49151 | User / registered | Registered application services |
| 49152–65535 | Dynamic / private | No permanent IANA service assignments |

Port 0 is reserved, not a normal service destination.
An OS's actual ephemeral range may differ from the dynamic/private range.
Do not assume every ephemeral port must be greater than 49151.

## 5. Standard assignments worth learning

These are standard/default assignments, not proof of what traffic actually is.
Administrators can configure services on different ports.

| Service | Transport and port | Important distinction |
|---|---|---|
| FTP control | TCP 21 | Commands and login |
| FTP active data | TCP 20 | Conventional server-side source port |
| SSH / SFTP | TCP 22 | SFTP uses SSH, not FTP |
| Telnet | TCP 23 | No built-in encryption |
| SMTP relay | TCP 25 | Primarily server-to-server mail |
| Mail submission | TCP 587 | Commonly uses STARTTLS |
| Submission with implicit TLS | TCP 465 | TLS begins immediately |
| DNS | UDP 53 and TCP 53 | TCP is not limited to zone transfers |
| DHCPv4 server | UDP 67 | Receives client requests |
| DHCPv4 client | UDP 68 | Receives server replies |
| TFTP | UDP 69 | Initial request; transfer uses other UDP ports |
| HTTP/1.1, ordinary cleartext | TCP 80 | Not HTTPS |
| HTTPS, HTTP/1.1 or HTTP/2 | TCP 443 | TLS-protected HTTP |
| HTTP/3 | UDP 443 | HTTP over QUIC |
| POP3 / POP3 implicit TLS | TCP 110 / 995 | Mail retrieval |
| IMAP / IMAP implicit TLS | TCP 143 / 993 | Mailbox synchronization |
| NTP | UDP 123 | Time synchronization |
| SNMP agent requests | UDP 161 | Manager polls agent |
| SNMP traps / informs | UDP 162 | Notifications to manager |
| RIP for IPv4 | UDP 520 | Distance-vector routing |
| BGP | TCP 179 | Routing between BGP peers |
| LDAP / LDAP implicit TLS | TCP 389 / 636 | Directory services |
| RDP | TCP and UDP 3389 | Remote desktop |

### FTP's important exception

FTP separates its control connection from its data connection.
In traditional active mode, the server initiates data from TCP port 20.
In passive mode, the server advertises another listening data port.
The client initiates the data connection to that advertised port.
Therefore, "all FTP data uses destination port 20" is incorrect.
Plain FTP does not encrypt credentials; FTPS and SFTP are different solutions.

## 6. From recall to troubleshooting

If DNS works over UDP but large replies fail, check TCP 53 too.
If HTTP/3 fails while ordinary HTTPS works, UDP 443 may be blocked.
An open port means a service may be reachable, not that it is safe.
A firewall can allow or deny traffic by protocol, address and port.
Port numbers do not themselves encrypt, authenticate or identify an application.

## 7. Practice

### Q1. A client uses TCP 54000 to reach HTTPS TCP 443. Where does the reply go?

<details><summary>Answer</summary>

To the client's IP address and TCP destination port 54000.
The server's reply source port is 443.

</details>

### Q2. Can DNS listen on TCP 53 and UDP 53 on one server?

<details><summary>Answer</summary>

Yes. TCP and UDP have separate port namespaces.
Both transports are used by DNS.

</details>

### Q3. Correct these claims: OSPF uses port 89; passive FTP data always uses port 20.

<details><summary>Answer</summary>

OSPF runs directly over IP protocol 89.
Passive FTP uses a server-advertised data port, not necessarily 20.

</details>

## Revision summary

- IP identifies the host/interface; a port identifies a transport endpoint.
- Clients usually use ephemeral source ports; servers use listening ports.
- Remember paired assignments: 20/21, 22/23, 67/68, 110/143, 161/162.
- DNS uses UDP and TCP 53; HTTP/3 normally uses UDP 443.
- SMTP roles distinguish 25, 587 and 465.
- OSPF has an IP protocol number, not a TCP/UDP port.
- Aligned with `networks.md` Q10, Q16, Q20, Q22–Q25; caveats expanded here.
