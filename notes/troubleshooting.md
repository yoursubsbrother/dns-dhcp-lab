# Troubleshooting log

## Method: work from the bottom up

Use this order for every scenario. Stop at the first step that fails.

1. **Link:** `ip link` (is the interface UP?)
2. **IP:** `ip -br a` (right address, or a `169.254.x.x` self-assigned one?)
3. **Gateway:** `ip route`, then `ping 10.10.10.1`
4. **DNS:** `dig @10.10.10.1 name`, then `cat /etc/resolv.conf`
5. **Server side:** `systemctl status dnsmasq` and `journalctl -u dnsmasq`

## Issues found while building

### 127.0.1.1 returned for local names (Step 5)
- **Symptom:** `dig @10.10.10.1 files.lab.local +short` returned `10.10.10.1` and also `127.0.1.1`.
- **Diagnosis:** Debian puts `127.0.1.1 dns-server` in `/etc/hosts`. dnsmasq reads `/etc/hosts` and, with `expand-hosts`, answers for `dns-server.lab.local` with that loopback address.
- **Root cause:** dnsmasq serving the server's own `/etc/hosts` to clients.
- **Fix:** added `no-hosts` to `/etc/dnsmasq.d/lab.conf`, then restarted dnsmasq. The explicit `host-record` lines still provide the lab records.
- **Verified:** `dig @10.10.10.1 dns-server.lab.local +short` returns only `10.10.10.1`.

## Break/fix scenarios

(Each scenario below records: symptom, diagnosis, root cause, fix, verification, and one interview sentence.)

### Scenario 1: DHCP service stopped
- **Symptom:** after renewing, client1 had `169.254.253.195/16` instead of `10.10.10.50`, and no default route via `10.10.10.1`.
- **Diagnosis:** link was UP (`ip link`), IP was a self-assigned 169.254 address (`ip -br a`), and no gateway was set (`ip route`). On the server, `systemctl status dnsmasq` showed `inactive (dead)` and the journal had no DISCOVER from the client.
- **Root cause:** dnsmasq was stopped, so nothing answered the client's DHCP request.
- **Fix:** `sudo systemctl start dnsmasq`, then renewed the lease on the client.
- **Verified:** client1 got `10.10.10.50/24` with a default route via `10.10.10.1`, and `ping -c2 10.10.10.1` worked.
- **Interview sentence:** if a user says "I have no network," I check for a 169.254 address first, because that means the DHCP server did not answer.

### Scenario 2: Wrong gateway handed out
- **Symptom:** client1 got `10.10.10.50/24` (DHCP worked), but `ip route` showed `default via 10.10.10.99` and pinging the gateway failed with `Destination Host Unreachable`.
- **Diagnosis:** link UP, IP correct, gateway wrong. On the server, `grep router /etc/dnsmasq.d/lab.conf` showed `option:router,10.10.10.99`, while the server's own labnet address is `10.10.10.1`.
- **Root cause:** the dnsmasq router option pointed at an address that does not exist on labnet, so every client was given a dead default gateway.
- **Fix:** changed the option back to `10.10.10.1`, ran `dnsmasq --test`, restarted dnsmasq, and renewed the lease on the client.
- **Verified:** `ip route` showed `default via 10.10.10.1`, the gateway ping worked, and `dig web.lab.local +short` returned `10.10.10.1`.
- **Interview sentence:** if a user has an IP but cannot reach anything, I check `ip route` and ping the default gateway before looking at DNS.

### Scenario 3: Wrong DNS record
- **Symptom:** `ping web.lab.local` failed with `Destination Host Unreachable`, even though the client had a valid lease and could ping the server by IP.
- **Diagnosis:** link UP, IP correct, and `ping 10.10.10.1` worked, so the network was fine. `dig web.lab.local +short` returned `10.10.10.77`, not the server's `10.10.10.1`. On the server, `grep host-record /etc/dnsmasq.d/lab.conf` showed `web.lab.local,10.10.10.77`, and `dns-server.lab.local` still resolved correctly.
- **Root cause:** the `host-record` for `web.lab.local` pointed at an address with no machine behind it.
- **Fix:** changed the record back to `10.10.10.1`, ran `dnsmasq --test`, and restarted dnsmasq.
- **Verified:** `dig web.lab.local +short` returned `10.10.10.1` and `ping -c2 web.lab.local` worked with 0% loss.
- **Interview sentence:** if a name does not work but the IP does, I run `dig` to see what address the name resolves to before I blame the network.

### Scenario 4: DNS server unreachable
- **Symptom:** pinging by IP worked, but `ping web.lab.local` failed with `Temporary failure in name resolution`, and `dig web.lab.local` reported `communications error to 10.10.10.200#53: host unreachable`.
- **Diagnosis:** link UP, IP correct, and `ping 10.10.10.1` worked. `cat /etc/resolv.conf` showed `nameserver 10.10.10.200`. `dig @10.10.10.1 web.lab.local +short` returned `10.10.10.1`, which proved the DNS server was healthy and the client was asking the wrong address.
- **Root cause:** the client's `/etc/resolv.conf` pointed at a nameserver address that does not exist on labnet.
- **Fix:** renewed the DHCP lease (`ifdown` then `ifup`), so dhcpcd rewrote `resolv.conf` with the server's settings.
- **Verified:** `resolv.conf` showed `nameserver 10.10.10.1`, `dig web.lab.local +short` returned `10.10.10.1`, and `ping -c2 web.lab.local` worked.
- **Interview sentence:** if pinging by IP works but names fail, I check `/etc/resolv.conf` and test the DNS server directly with `dig @server` to see whether the server or the client is at fault.

### Scenario 5: Address conflict
- **Symptom:** client2 was manually given `10.10.10.50`, client1's reserved address. `arping -I enp7s0 10.10.10.50` from the server got 6 responses to 5 probes, from two different MAC addresses (client1 and client2). A plain `ping` still worked because the server's ARP cache held client1's MAC, so the fault was intermittent and easy to miss.
- **Diagnosis:** `arping` showed two MACs answering for one IP. The server's lease file listed only client1 on `10.10.10.50`, with no lease for client2, so the extra machine was using the address without having been given it.
- **Root cause:** a static address was configured by hand on client2 that collided with a DHCP reservation.
- **Fix:** removed the manual address (`ip addr flush dev enp1s0`) and brought the interface up again with DHCP (`ifup enp1s0`), so client2 returned to the pool.
- **Verified:** after flushing the server's ARP entry, `arping` got 5 of 5 replies from one MAC (client1), and the lease file showed client2 back on `10.10.10.127`.
- **Interview sentence:** if a host works sometimes and fails other times, I check for a duplicate IP with `arping` and look for two MAC addresses answering.

### Scenario 6: Firewall blocking DHCP (port 67)
- **Symptom:** after renewing, client1 fell back to a self-assigned `169.254.253.195/16` with no default route via `10.10.10.1`, the same symptom as Scenario 1.
- **Diagnosis:** link UP, IP self-assigned, no gateway. On the server, dnsmasq was `active` (so not Scenario 1), and `sudo ufw status numbered` had no `67/udp` rule. The journal showed no `DHCPDISCOVER` from the failed renew, so the request never reached dnsmasq. The kernel log had no `UFW BLOCK` lines because `/etc/ufw/after.rules` sends traffic for `--dport 67` straight to the default policy without logging it.
- **Root cause:** `sudo ufw delete allow 67/udp` closed the port that DHCP clients use to reach the server, and the firewall dropped their requests silently.
- **Fix:** `sudo ufw allow 67/udp`, then renewed the lease on the client.
- **Verified:** the client got `10.10.10.50/24` with `default via 10.10.10.1`, and `dig web.lab.local +short` returned `10.10.10.1`.
- **Interview sentence:** if a client self-assigns a 169.254 address but the DHCP service is running, I check whether a firewall is dropping UDP port 67 before I touch the DHCP config.
