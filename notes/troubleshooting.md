# Troubleshooting log

## Issues found while building

### 127.0.1.1 returned for local names (Step 5)
- **Symptom:** `dig @10.10.10.1 files.lab.local +short` returned `10.10.10.1` and also `127.0.1.1`.
- **Diagnosis:** Debian puts `127.0.1.1 dns-server` in `/etc/hosts`. dnsmasq reads `/etc/hosts` and, with `expand-hosts`, answers for `dns-server.lab.local` with that loopback address.
- **Root cause:** dnsmasq serving the server's own `/etc/hosts` to clients.
- **Fix:** added `no-hosts` to `/etc/dnsmasq.d/lab.conf`, then restarted dnsmasq. The explicit `host-record` lines still provide the lab records.
- **Verified:** `dig @10.10.10.1 dns-server.lab.local +short` returns only `10.10.10.1`.
