# Client test results (from client1)

| Command | Expected | Actual |
|---|---|---|
| ping -c2 client2.lab.local | replies from 10.10.10.127 (name learned from DHCP lease) | pass, 0% loss |
| ping -c2 dns-server.lab.local | replies from 10.10.10.1 | pass, 0% loss |
| dig web.lab.local +short | 10.10.10.1 | 10.10.10.1 |
| dig debian.org +short | public IPs via forwarder (9.9.9.9) | 4 public IPs |
| nslookup web.lab.local | Server 10.10.10.1, address 10.10.10.1 | pass |

## DHCP DORA explained (from notes/dora-capture.txt)

- **Discover:** the client has no address, so it broadcasts to everyone on labnet asking "is there a DHCP server?"
- **Offer:** the server answers with an address it is willing to lease (10.10.10.50 for client1, matched by MAC) plus gateway and DNS settings.
- **Request:** the client broadcasts that it accepts that offer, which also tells any other DHCP server to withdraw its offer.
- **Acknowledge:** the server confirms the lease and its duration, and the client configures the interface.

A Release at the start of the capture is the client giving its old lease back during ifdown.
