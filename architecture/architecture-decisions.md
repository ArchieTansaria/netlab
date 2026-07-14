# Architecture Decision Record (ADR)

## ADR-001 — Network Topology

**Decision**

Use a Spine-Leaf architecture for the datacenter.

**Rationale**

- Optimized for East-West traffic
- Predictable latency
- Horizontal scalability
- Multiple redundant paths
- Common enterprise datacenter design

**Alternative Considered**

Traditional three-tier architecture.

**Reason Rejected**

Better suited to campus networks than virtualized datacenters.

---

## ADR-002 — Network Segmentation

**Decision**

Use VLANs to separate infrastructure traffic.

**Planned VLANs**

| VLAN | Purpose |
|------|---------|
| 10 | Management |
| 20 | Storage |
| 30 | Applications |
| 40 | Monitoring |

**Rationale**

- Security
- Broadcast isolation
- Easier troubleshooting
- Cleaner network organization

---

## ADR-003 — Virtual Networking

**Decision**

Use Open vSwitch.

**Rationale**

- Software-defined switching
- Enterprise-ready virtual networking
- Common in virtualization platforms
- Helps understand virtual infrastructure

---

## ADR-004 — Distributed Storage

**Decision**

Use GlusterFS.

**Rationale**

- Demonstrates replication
- Demonstrates distributed storage
- Supports self-healing
- Lightweight enough for a homelab

**Alternative Considered**

Ceph

**Reason Rejected**

Higher operational complexity for the project's scope.

---

## ADR-005 — Monitoring

**Decision**

Use Prometheus and Grafana.

**Rationale**

- Industry-standard monitoring stack
- Metrics collection
- Dashboards
- Alerting support

---

## ADR-006 — Failure Engineering

**Decision**

Introduce controlled infrastructure failures.

**Rationale**

The objective is to learn operational troubleshooting, incident response, and resiliency—not only deployment.

Target failure domains include:

- Network
- Compute
- Storage
- Applications
- Monitoring
