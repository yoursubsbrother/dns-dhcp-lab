# Addressing Plan

## Lab at a glance

| Item | Value |
|---|---|
| Network name | labnet (isolated virtual network, no libvirt DHCP) |
| Subnet | 10.10.10.0/24 |
| Server | dns-server, 10.10.10.1 (static), DHCP + DNS (dnsmasq) |
| Client 1 | client1, DHCP, reserved to 10.10.10.50 |
| Client 2 | client2, DHCP, from pool 10.10.10.100-150 |
| Domain | lab.local |

## Concepts

- **DHCP** automatically gives each machine an IP address, gateway and DNS server when it joins the network.
- **DNS** translates names (like web.lab.local) into IP addresses so people don't have to remember numbers.
- **Why the server needs a static IP:** clients must always know where to find the DHCP and DNS server, and a server can't ask itself for an address.

## Diagram

```text
                +----------------------+
                |  Internet (NAT)      |
                +----------+-----------+
                           | NIC 1 (default, apt only)
                +----------+-----------+
                |  dns-server          |
                |  10.10.10.1          |
                |  dnsmasq: DHCP + DNS |
                +----------+-----------+
                           | NIC 2 (labnet)
        =====================================  labnet 10.10.10.0/24
              |                       |
     +--------+--------+     +--------+--------+
     | client1         |     | client2         |
     | 10.10.10.50     |     | 10.10.10.100-150|
     | (reservation)   |     | (pool)          |
     +-----------------+     +-----------------+
```

## Interface names on dns-server

| Interface | Network | Address |
|---|---|---|
| enp1s0 | default (NAT, internet for apt) | DHCP from libvirt |
| enp7s0 | labnet (lab) | 10.10.10.1/24 static |

## Pool vs reservation

- **Pool (client2):** the server hands out any free address from 10.10.10.100-150. The address can change when the lease expires.
- **Reservation (client1):** the server matches the client's MAC address and always gives it 10.10.10.50, which is outside the pool.
