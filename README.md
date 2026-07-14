# Enterprise Infrastructure Resiliency Lab

> A hands-on infrastructure engineering project that simulates the architecture, deployment, monitoring, and operation of a modern enterprise hyperconverged datacenter.

## Overview

Modern datacenters are more than just servers connected to switches—they are highly resilient systems designed to withstand hardware failures, network outages, and operational incidents while continuing to deliver services.

This project is an end-to-end simulation of a small enterprise datacenter inspired by modern HCI platforms such as Nutanix. It combines enterprise networking, Linux systems administration, distributed storage, containerized workloads, observability, and incident response into a single learning environment.

Rather than focusing on a single technology, the goal is to understand how the different infrastructure layers work together and how failures propagate across the stack.

---

## Architecture

```
                           Enterprise Infrastructure Lab

        ┌────────────────────────────────────────────────────────────┐
        │                 Architecture & Documentation               │
        └────────────────────────────────────────────────────────────┘
                                 │
         ┌───────────────────────┼────────────────────────┐
         │                       │                        │
         ▼                       ▼                        ▼
 Packet Tracer           Linux Infrastructure      Monitoring
 Enterprise Network      Compute Cluster         Observability
         │                       │                        │
         └───────────────────────┼────────────────────────┘
                                 ▼
                     Failure Injection Lab
                                 ▼
                  Runbooks & Incident Reports
```

---

## Project Goals

- Design an enterprise datacenter network using a spine-leaf architecture.
- Build a three-node Linux compute cluster.
- Simulate hyperconverged infrastructure using distributed storage.
- Deploy containerized workloads.
- Implement infrastructure monitoring and alerting.
- Practice operational troubleshooting through realistic failure scenarios.
- Document architecture decisions, runbooks, and postmortems.

---

# Current Features

## Enterprise Networking

- Enterprise spine-leaf topology
- VLAN segmentation
- IEEE 802.1Q trunking
- Spanning Tree Protocol (STP)
- LACP EtherChannel
- Inter-VLAN routing
- Access Control Lists (ACLs)
- Enterprise IP addressing plan

---

## Planned Infrastructure

- Three Ubuntu Server nodes
- Open vSwitch virtual networking
- Distributed storage using GlusterFS
- Docker workloads
- Shared application storage
- Prometheus monitoring
- Grafana dashboards

---

## Planned Operations

- Infrastructure monitoring
- Failure injection
- Incident response
- Operational runbooks
- Postmortem documentation

---

# Repository Structure

```text
enterprise-resiliency-lab/

├── architecture/
│   ├── company-requirements.md
│   ├── design-decisions.md
│   ├── network.md
│   ├── nutanix.md
│   └── diagrams/
│
├── packet-tracer/
│   ├── topology-final.pkt
│   ├── network-design.md
│   ├── ip-addressing.md
│   ├── vlan-plan.md
│   └── validation.md
│
├── linux/
│   ├── node1.md
│   ├── node2.md
│   ├── node3.md
│   └── installation.md
│
├── networking/
│
├── storage/
│
├── applications/
│
├── monitoring/
│
├── incidents/
│
├── runbooks/
│
├── postmortems/
│
└── docs/
```

---

# Technology Stack

### Networking

- Cisco Packet Tracer
- Enterprise Switching
- VLANs
- STP
- EtherChannel (LACP)
- ACLs

### Systems

- Ubuntu Server
- OpenSSH
- Linux Networking

### Infrastructure

- Open vSwitch
- GlusterFS
- Docker

### Observability

- Prometheus
- Grafana
- Node Exporter

---

# Learning Objectives

This project is designed to develop practical skills in:

- Enterprise networking
- Linux systems administration
- Hyperconverged infrastructure
- Distributed storage
- Infrastructure monitoring
- Incident response
- Operational documentation
- Infrastructure resiliency

---

# Roadmap

- [x] Architecture Planning
- [x] Enterprise Network Design
- [x] VLAN Segmentation
- [x] STP
- [x] EtherChannel
- [x] Inter-VLAN Routing
- [x] ACLs
- [ ] Linux Compute Cluster
- [ ] Open vSwitch
- [ ] GlusterFS
- [ ] Docker Workloads
- [ ] Prometheus
- [ ] Grafana
- [ ] Failure Injection
- [ ] Runbooks
- [ ] Postmortems

---

# Why This Project?

As a software engineer, I wanted to better understand the infrastructure that applications run on.

Instead of treating networking, storage, monitoring, and operations as separate topics, this project brings them together into a single enterprise environment. The goal is not only to deploy infrastructure, but also to understand how it behaves under failure, how to monitor it effectively, and how to recover from operational incidents.

The project is inspired by modern hyperconverged infrastructure platforms and follows an infrastructure engineering approach rather than focusing on any single technology.
