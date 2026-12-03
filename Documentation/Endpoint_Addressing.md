# Endpoint Addressing Plan

## VLAN networks

| VLAN | Name | Network | Gateway |
|---:|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | EMPLOYEES | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 |
| 60 | GUEST | 192.168.60.0/24 | 192.168.60.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

Subnet mask for all listed VLANs: `255.255.255.0`.

## Static assignments

| Device | Address | Gateway | DNS |
|---|---|---|---|
| SRV-DNS-DHCP | 192.168.50.10 | 192.168.50.1 | 192.168.50.10 |
| SRV-WEB | 192.168.50.20 | 192.168.50.1 | 192.168.50.10 |
| PRINTER-01 | 192.168.40.50 | 192.168.40.1 | 192.168.50.10 |
| SW1-CORE SVI | 192.168.99.2 | 192.168.99.1 (switch default gateway) | N/A |

## DHCP clients

The following clients use DHCP:

- PC-ADMIN-01 and PC-ADMIN-02: VLAN 10
- PC-HR-01 and PC-HR-02: VLAN 20
- PC-IT-01 and PC-IT-02: VLAN 30
- PC-EMP-01 and PC-EMP-02: VLAN 40
- LAP-GUEST-01 and LAP-GUEST-02: VLAN 60

DHCP start addresses are `.100` in each respective subnet, with the matching VLAN gateway and DNS server `192.168.50.10`.

## Router transit

| Device | Interface | Address |
|---|---|---|
| R1-EDGE | G0/1 | 10.0.0.2/30 |
| R2-ISP | G0/0 | 10.0.0.1/30 |

## Switch port map

| Switch port | Connected device(s) | VLAN |
|---|---|---:|
| Fa0/1–2 | Admin PCs | 10 |
| Fa0/3–4 | HR PCs | 20 |
| Fa0/5–6 | IT PCs | 30 |
| Fa0/7–8 | Employee PCs | 40 |
| Fa0/9 | SRV-DNS-DHCP | 50 |
| Fa0/10 | SRV-WEB | 50 |
| Fa0/11 | AP-GUEST | 60 |
| Fa0/12 | PRINTER-01 | 40 |
| Gi0/1 | R1-EDGE G0/0 trunk | 10,20,30,40,50,60,99 |
| Fa0/13–24, Gi0/2 | Unused / shutdown | — |
