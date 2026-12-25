# Phase 1: Diagrams

![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Phase](https://img.shields.io/badge/Phase-1%20Managed%20Cutover-purple)
![Docs](https://img.shields.io/badge/Docs-Portfolio%20Ready-informational)

## Physical, DNS, and Monitoring Paths

---

## Overview

These text diagrams record the historical Phase 1 ER605 and Omada cutover before the 2026-09-27 UniFi refresh. The [current UniFi topology](../../diagrams/current-topology.md) shows the later network core.

The diagrams should make the network easy to understand without requiring access to the actual environment.

---

## Physical Topology

```text
Internet
   |
ONT
   |
AT&T Gateway / IP Passthrough
   |
TP-Link ER605 Router
   |
TP-Link TL-SG2210P Managed Switch
   |
   |-- Deco APs
   |-- Proxmox Host
   |-- Primary Pi-hole
   |-- Secondary Pi-hole
   |-- Wired Clients
   |-- Wireless Clients
```

---

## DNS Resolution Flow

```text
Client Device
   |
ER605 DHCP-Provided DNS
   |
Pi-hole HA VIP
   |
Active Pi-hole Node
   |
Unbound Recursive Resolver
   |
Internet DNS Resolution
```

---

## Monitoring Flow

```text
Infrastructure Targets
   |
Prometheus / Blackbox Exporter
   |
Grafana Dashboards
   |
Alertmanager
   |
Discord Alerts
```
