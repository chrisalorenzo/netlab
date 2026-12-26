# Current Topology: UniFi, segmented

![Lab network map, 2026-11-19](lab-network-2026-11-19.svg)

The UDM Pro and USW-24-PoE have been the network core since the
2026-09-27 equivalent-state cutover. Since 2026-11-16 the wired owner
stations are on a Clients segment and the whole Deco mesh is on an
untrusted Wi-Fi segment
([Phase 2](../docs/phase-2-vlan-segmentation/overview.md#logical-design)).
On 2026-11-19, the date of the map, every server, the DNS VIP, both
subnet routers and the Proxmox nodes were on the server network, and Lab
services, CI, Agents and Guests existed and were empty.

The map shows each switch port with its native and tagged VLAN, the
segments and their state, and the zone firewall policies.

Addresses on the map use the `192.0.2.0/27` through `192.0.2.192/27`
RFC 5737 documentation subnets from the Phase 2 write-up, and devices are
shown by role. Neither VLAN ids nor addresses match the real plan.

The [Phase 1 diagrams](../docs/phase-1-managed-network-cutover/diagrams.md)
record the earlier ER605 and Omada network.

The source is a hand-written SVG. Edit it as text; it renders on GitHub
and Forgejo as an image.
