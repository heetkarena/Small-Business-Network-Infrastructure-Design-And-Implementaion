# Server GUI Settings (Packet Tracer)

These are Packet Tracer **Desktop / Services GUI settings**, not Cisco IOS commands. Configure them on the correct Server-PT device.

## SRV-DNS-DHCP

### Desktop > IP Configuration

| Setting | Value |
|---|---|
| IP address | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.50.1 |
| DNS server | 192.168.50.10 |

### Services > DHCP

Set DHCP service to **ON**. Create the following pools:

| Pool name | Default gateway | DNS server | Start IP | Mask | Maximum users |
|---|---|---|---|---|---:|
| ADMIN | 192.168.10.1 | 192.168.50.10 | 192.168.10.100 | 255.255.255.0 | 100 |
| HR | 192.168.20.1 | 192.168.50.10 | 192.168.20.100 | 255.255.255.0 | 100 |
| IT | 192.168.30.1 | 192.168.50.10 | 192.168.30.100 | 255.255.255.0 | 100 |
| EMPLOYEES | 192.168.40.1 | 192.168.50.10 | 192.168.40.100 | 255.255.255.0 | 100 |
| GUEST | 192.168.60.1 | 192.168.50.10 | 192.168.60.100 | 255.255.255.0 | 100 |

No DHCP pool is required for VLAN 50 (servers are static) or VLAN 99 (switch management is static).

### Services > DNS

Set DNS service to **ON** and add these A records:

| Name | Address |
|---|---|
| www.aevoratechnologies.local | 192.168.50.20 |
| intranet.aevoratechnologies.local | 192.168.50.20 |
| dns.aevoratechnologies.local | 192.168.50.10 |

## SRV-WEB

### Desktop > IP Configuration

| Setting | Value |
|---|---|
| IP address | 192.168.50.20 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.50.1 |
| DNS server | 192.168.50.10 |

### Services > HTTP

Set HTTP to **ON**. Customize the index page with the Aevvora Technologies welcome content used in the project.

## Why these settings are on the servers

- DHCP pools are configured on SRV-DNS-DHCP because it provides centralized address allocation.
- DNS records are configured on SRV-DNS-DHCP because it provides name resolution.
- HTTP is enabled on SRV-WEB because that device hosts the internal website.
- The server addresses are static so clients and network services can reliably reach them.
