# High-Level Design

## Architecture Overview

```text
                    Users
                      │
                   Internet
                      │
                 Edge Router
                      │
                  Firewall
                      │
                Spine Switches
                 /          \
                /            \
          Leaf Switch    Leaf Switch
              │               │
      ┌───────┴───────────────┐
      │                       │
 Linux Node A           Linux Node B
          \             /
           \           /
            Linux Node C
                 │
             GlusterFS
                 │
          Docker + NGINX
                 │
     Prometheus + Grafana
```

## Failure Domains

- Edge connectivity
- Network fabric
- Linux nodes
- Distributed storage
- Containerized applications
- Monitoring stack

## Nutanix Concept Mapping

| Project Component | Nutanix Concept |
|-------------------|-----------------|
| Linux Nodes | AHV Hosts (conceptual) |
| Open vSwitch | Virtual Networking |
| GlusterFS | AOS Distributed Storage (conceptual) |
| Docker Workload | Application VM / Service |
| Prometheus & Grafana | Infrastructure Observability |
