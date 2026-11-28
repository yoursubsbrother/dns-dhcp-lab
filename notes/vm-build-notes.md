# VM build notes

## Clone procedure
1. Build a minimal Debian base VM (SSH server + standard utilities), install dnsutils tcpdump curl net-tools, shut it off.
2. Clone with virt-clone --auto-clone into dns-server, client1, client2.
3. Boot each clone alone: set hostname, regenerate SSH host keys and machine-id, fix /etc/hosts.
4. Attach NICs: dns-server on default + labnet, clients on labnet only.

## NIC assignments and MAC addresses

### dns-server
```
 Interface   Type      Source    Model    MAC
-------------------------------------------------------------
 -           network   default   virtio   52:54:00:db:84:b1
 -           network   labnet    virtio   52:54:00:05:9a:56

```

### client1
```
 Interface   Type      Source   Model    MAC
------------------------------------------------------------
 -           network   labnet   virtio   52:54:00:61:fd:d9

```

### client2
```
 Interface   Type      Source   Model    MAC
------------------------------------------------------------
 -           network   labnet   virtio   52:54:00:c7:45:49

```
