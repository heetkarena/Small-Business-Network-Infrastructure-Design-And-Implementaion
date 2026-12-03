# Verification and Evidence Checklist

Use these commands in the relevant device CLI. Capture screenshots of successful results for the project report.

## SW1-CORE

```text
show vlan brief
show interfaces trunk
show ip interface brief
show port-security
show port-security address
show access-lists
show running-config
```

Expected:
- VLANs 10, 20, 30, 40, 50, 60 and 99 exist.
- Gi0/1 is trunking and allows VLANs 10,20,30,40,50,60,99.
- VLAN 99 SVI has 192.168.99.2/24.
- Port security is enabled on used endpoint ports.
- Fa0/13–24 and Gi0/2 are administratively down.

## R1-EDGE

```text
show ip interface brief
show ip route
show access-lists
show ip ssh
show running-config
ping 10.0.0.1
```

Expected:
- G0/0 and all configured subinterfaces are up/up.
- G0/1 is 10.0.0.2 and up/up.
- Connected VLAN routes are present.
- Default route is via 10.0.0.1.
- Guest ACL is applied inbound on G0/0.60.
- SSH management ACL is attached to VTY lines.

## R2-ISP

```text
show ip interface brief
show ip route
ping 10.0.0.2
```

Expected:
- G0/0 is 10.0.0.1 and up/up.
- Static routes for all seven internal VLAN networks point to 10.0.0.2.
- G0/1 is unassigned and administratively down in the no-R3 design.

## Client and service tests

From clients, use `ipconfig` and `ping`:

- Each DHCP client receives an address from its own VLAN pool.
- Each client can ping its own default gateway.
- Authorized inter-VLAN tests work according to the project policy.
- ADMIN client can ping 192.168.50.10 (DNS/DHCP server).
- ADMIN client can ping 192.168.50.20 (web server).

DNS tests from a client command prompt:

```text
nslookup www.aevoratechnologies.local
nslookup intranet.aevoratechnologies.local
nslookup dns.aevoratechnologies.local
```

HTTP test:
- Open `http://www.aevoratechnologies.local` from an allowed internal client.
- Confirm the guest website restriction behaves as configured.

Guest isolation:
- Guest DNS lookups should work.
- Guest attempts to reach internal company subnets should be blocked by the guest ACL.
- Remember that a failed ping to the DNS server does not prove DNS is blocked: the ACL allows DNS on TCP/UDP port 53 but denies other IP traffic to the server subnet.

SSH:
- Confirm an ADMIN source can SSH to R1 and SW1.
- Confirm a non-ADMIN source is denied by the SSH-MANAGEMENT ACL.

## Evidence checklist

- [ ] Full Packet Tracer topology
- [ ] `show vlan brief`
- [ ] `show interfaces trunk`
- [ ] R1 `show ip interface brief`
- [ ] R1 and R2 `show ip route`
- [ ] DHCP client `ipconfig`
- [ ] DNS `nslookup`
- [ ] Internal web page
- [ ] Guest ACL and blocked-access test
- [ ] Port-security output
- [ ] Successful ADMIN SSH session
