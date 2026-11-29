# DNS and DHCP Lab: a small virtual company network

One Debian server hands out IP addresses (DHCP) and answers name lookups (DNS) for two client machines. It runs on KVM/libvirt with dnsmasq. After it worked, I broke it six ways and fixed each one, the way a help desk or NOC technician does every day.

![DHCP exchange captured with tcpdump: Release, Discover, Offer, Request, ACK](screenshots/06-dora-capture.png)

| Lease table and client lease | Local DNS names and forwarding | A break/fix scenario |
|---|---|---|
| ![Client lease](screenshots/04-client1-lease.png) | ![dig results](screenshots/05-dig-local-names.png) | ![Scenario 1 broken](screenshots/07-scenario1-broken.png) |

## Goal

Build a small isolated network, run DHCP and DNS on one server, verify it at packet level, and write down a repeatable troubleshooting method with real failures.

## Architecture

```text
                +----------------------+
                |  Internet (NAT)      |
                +----------+-----------+
                           | enp1s0 (default network, apt only)
                +----------+-----------+
                |  dns-server          |
                |  10.10.10.1          |
                |  dnsmasq: DHCP + DNS |
                +----------+-----------+
                           | enp7s0 (labnet)
        =====================================  labnet 10.10.10.0/24
              |                       |
     +--------+--------+     +--------+--------+
     | client1         |     | client2         |
     | 10.10.10.50     |     | pool .100-.150  |
     | (reservation)   |     |                 |
     +-----------------+     +-----------------+
```

| Item | Value |
|---|---|
| Network | `labnet`, isolated virtual network with libvirt DHCP disabled |
| Subnet | 10.10.10.0/24 |
| Server | `dns-server`, 10.10.10.1 static on `enp7s0`, plus a NAT NIC on `enp1s0` for updates |
| client1 | DHCP reservation by MAC, always 10.10.10.50 |
| client2 | DHCP pool 10.10.10.100 to 10.10.10.150, 12 hour leases |
| Domain | `lab.local` |
| OS and software | Debian 13, dnsmasq 2.91, UFW |

The clients only have a NIC on `labnet`, so the only DHCP server they can hear is mine.

## What I built

1. **Design:** addressing plan and diagram, an isolated `labnet` network.
2. **VMs:** one minimal Debian base VM, cloned three times, each clone given its own hostname, SSH host keys and machine-id.
3. **Static IP:** `10.10.10.1/24` on the server's lab interface.
4. **DHCP:** dnsmasq scope with a router and DNS option, plus a reservation for client1.
5. **DNS:** `lab.local` zone with local records, an alias, and forwarding to 9.9.9.9 for everything else.
6. **Clients:** leases, name resolution, and a packet capture of the DHCP exchange.
7. **Troubleshooting:** five break/fix scenarios with a checklist.
8. **Firewall:** UFW allowing only SSH, DNS and DHCP, plus a sixth scenario.

## How DHCP worked in my capture

I captured the exchange on the server with `tcpdump` while client1 renewed its lease (`notes/dora-capture.txt`). The client first sent a **Release** for its old lease, then:

- **Discover:** the client has no address, so it broadcasts "is there a DHCP server?"
- **Offer:** the server offers 10.10.10.50 (matched by MAC) plus gateway and DNS settings.
- **Request:** the client broadcasts that it accepts the offer.
- **Acknowledge:** the server confirms the lease and its duration.

## Troubleshooting scenarios

Full write-ups, with commands and verification, are in `notes/troubleshooting.md`. I used the same order every time: link, IP, gateway, DNS, then the server side.

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Client self-assigned a 169.254.x.x address | dnsmasq was stopped | Start the service, renew the lease |
| 2 | Client had an IP but the gateway was unreachable | DHCP router option pointed at 10.10.10.99 | Correct the option, restart, renew |
| 3 | `ping web.lab.local` failed while the IP worked | The DNS record pointed at 10.10.10.77 | Correct the `host-record` |
| 4 | Pinging by IP worked, names failed | Client's `resolv.conf` pointed at a dead nameserver | Renew the lease so DHCP rewrote it |
| 5 | Two MAC addresses answered for 10.10.10.50 | A manual static address collided with a reservation | Remove the static address, return to DHCP |
| 6 | Self-assigned address even though dnsmasq was running | UFW had port 67/udp closed | `ufw allow 67/udp` |

One more problem found while building: dnsmasq was answering `127.0.1.1` for local names because it served the server's own `/etc/hosts`. Adding `no-hosts` fixed it.

## What I learned

- Interface names differ from tutorials (`enp7s0`, not `enp2s0`), so I read them from `ip link` and matched the MAC.
- A `169.254` address only says that no DHCP server answered. The service, the firewall and the network can each be the cause, and the server log tells them apart.
- UFW does not log dropped DHCP requests, because `after.rules` sends port 67 straight to the default policy. The proof was the missing `DHCPDISCOVER` in the dnsmasq log.
- `ping` can look healthy during an address conflict, because the ARP cache holds one MAC. `arping` showed both.
- Reading real output before changing anything saved time on every scenario.

## What I would do next

- Replace dnsmasq with ISC Kea (DHCP) and BIND9 (DNS).
- Turn the server into a router with `ip_forward` and an nftables masquerade rule, so labnet clients can reach the internet.
- Add a reverse DNS (PTR) record and test it with `dig -x 10.10.10.1`.

## Repository layout

```text
README.md
configs/        dnsmasq-lab.conf, server-interfaces-labnet, ufw-rules.txt
notes/          addressing-plan.md, vm-build-notes.md, test-results.md,
                dora-capture.txt, troubleshooting.md
screenshots/    evidence, named by step number
```

The `step/01-design` to `step/08-firewall` branches show the lab in the order I built it.
