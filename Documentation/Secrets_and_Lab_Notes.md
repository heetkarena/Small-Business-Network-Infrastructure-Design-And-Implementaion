# Secrets and Lab Notes

## Lab credentials shown in the configuration files

The reconstructed lab configuration includes these example credentials:

- Enable secret: `Network@123`
- Local SSH username: `admin`
- Local SSH password secret: `Admin@12345`

These values are included only to document the lab configuration discussed during the project. Treat them as exposed because they are written in a project file. Change them before using the configuration outside Packet Tracer or publishing the files publicly.

## Important configuration distinctions

### 1. R1 default route

R1 has:

```text
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

This sends unknown destinations to R2. It does not mean the network has Internet access. In the final topology, R2 has no external router connected.

### 2. No NAT in the final design

The final design intentionally does not configure:
- `ip nat inside`
- `ip nat outside`
- `ip nat inside source ... overload`
- An R2 default route toward an Internet router

Those commands belonged to the earlier optional R3/NAT expansion plan, which was not selected.

### 3. Guest ACL

The guest ACL permits DHCP and DNS, denies access to the listed internal company subnets, then permits other destinations. Because there is no external route beyond R2, the final topology does not provide actual Internet access to guests.

### 4. Switch management SVI

The switch's `interface vlan 99` address is for management. The Layer 2 2960 switch uses `ip default-gateway 192.168.99.1` to reach management hosts outside its local subnet. Inter-VLAN routing remains on R1.

### 5. Packet Tracer GUI settings

DHCP pools, DNS records and HTTP service were configured through Server-PT GUI tabs. They are therefore documented in `Server_GUI_Settings.md`, not as IOS router commands.

### 6. Validate before applying

This pack is a documented reconstruction from the project details available in the conversation. Check each device's current `show running-config` and confirm interface names before applying changes. Packet Tracer IOS support may differ by model.
