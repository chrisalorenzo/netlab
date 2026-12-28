# Architecture Diagrams

![Status](https://img.shields.io/badge/Status-Current-informational)
![Project](https://img.shields.io/badge/Project-Managed%20Network%20Infrastructure-blue)
![Docs](https://img.shields.io/badge/Docs-Portfolio%20Ready-informational)

## Physical, Logical, DNS, Monitoring, and VLAN Design Diagrams

---

This folder contains architecture diagrams for the managed network infrastructure lab.

## Diagrams

| Diagram | Status |
|---|---:|
| [Current Topology (UniFi, segmented, 2026-11-19)](current-topology.md) | Done |
| [Phase 1 Diagrams (ER605 and Omada, historical)](../docs/phase-1-managed-network-cutover/diagrams.md) | Done |
| [Phase 2 - Zone Matrix and Allowed Flows](phase-2-zone-matrix.svg), in the [design](../docs/phase-2-vlan-segmentation/overview.md#logical-design) | Done |
| Network map, one chosen device: [dark](network-map-dark.png), [light](network-map-light.png) | Done |
| Phase 3 - Firewall Policy Flow | Planned |

New diagrams are hand-written SVG files: they render on GitHub and Forgejo,
diff as text in version control, and need no drawing tool. The Phase 1
diagrams are plain text inside Markdown.

## Notes

Diagrams should be sanitized before publishing and should not expose public IP addresses, MAC addresses, serial numbers, or private credentials.
