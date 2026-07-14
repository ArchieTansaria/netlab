# Enterprise Network Architecture

## Overview
This document describes the enterprise network architecture used throughout the Enterprise Infrastructure Resiliency Lab.

## Topology
```text
Internet
    |
Edge Router
    |
Firewall
   / \
Spine1 Spine2
 |\   /|
 | \ / |
 | / \ |
 |/   \|
Leaf1 Leaf2
```

## Roles
- Edge Router: External connectivity
- Firewall: Security boundary
- Spine: Core switching
- Leaf: Top-of-rack switching
- Nodes: Future HCI compute
- Monitor: Prometheus/Grafana
- Admin PC: Management

## Network Segmentation
- VLAN 10: Management
- VLAN 20: Storage
- VLAN 30: Applications
- VLAN 40: Monitoring
- VLAN 99: Infrastructure

## Resiliency
- Dual spines
- Redundant paths
- STP
- LACP EtherChannel
