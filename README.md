# Small-Business-Network-Infrastructure-Design-And-Implementaion

## Aevvora-Technologies Network Configuration 

Implementation of the **Small Business Network Infrastructure Design & Implementation** project using Cisco Packet Tracer.

## Final topology represented

- R1-EDGE: internal router, router-on-a-stick, VLAN gateways, DHCP relay, guest ACL, SSH management.
- R2-ISP: upstream router connected to R1 and holding return static routes to the company VLANs.
- SW1-CORE: Layer 2 access switch, VLANs, trunk, port security, management SVI.
- Two Packet Tracer servers: centralized DHCP/DNS and internal HTTP.
- Department PCs, guest wireless clients, access point and printer.

**Scope note:** R3-INTERNET was not added. R2 G0/1 is intentionally unassigned and administratively down. No NAT/PAT or live Internet connectivity is configured. R1's default route points to R2, but R2 has no onward Internet path; this route only represents the upstream next hop and does not create Internet access.

## Files

| File | Purpose |
|---|---|
| `configs/R1-EDGE.txt` | R1 router configuration with explanatory comments |
| `configs/R2-ISP.txt` | R2 static routes and interface configuration |
| `configs/SW1-CORE.txt` | Switch VLANs, access ports, trunk, security and management |
| `documentation/Server_GUI_Settings.md` | DHCP, DNS and HTTP settings entered through Packet Tracer GUI |
| `documentation/Endpoint_Addressing.md` | Server, printer, client and VLAN addressing plan |
| `documentation/Verification_Checklist.md` | Commands and tests to verify the project |
| `documentation/Secrets_and_Lab_Notes.md` | Credential handling, caveats and configuration notes |

## How to use these files

1. Open the `.pkt` project in Cisco Packet Tracer.
2. Select the correct device and open its CLI.
3. Compare the existing running configuration with the relevant file before entering commands.
4. Apply only missing or intentionally changed commands. Do not blindly paste the entire file into a live device: the files include explanatory `!` comments and configuration sections that may already exist.
5. Save each device with `write memory` or `copy running-config startup-config`.
6. Run the verification checklist and save screenshots for your portfolio.

## Important

- The command files are a documented reconstruction of the configuration used in the project, based on the topology and implementation details recorded during the build. Verify interface names and the current running configuration in your `.pkt` file before applying.
- The sample credentials documented in this pack are lab credentials, not production-safe passwords. Change them before sharing a live environment.
- Packet Tracer feature support can vary by device model and IOS simulation. If a command is rejected, check `?` and the device model rather than forcing it.
