# Network Services

## VLANs
10 Management
20 Storage
30 Applications
40 Monitoring
99 Infrastructure

## Trunking
- 802.1Q
- Native VLAN 99
- Allowed VLANs 10,20,30,40,99

## STP
Primary Root: SPINE1
Secondary Root: SPINE2

## EtherChannel
- LACP
- Port-channel1
- LEAF1 Gi0/1-2 ↔ LEAF2 Gi0/1-2

## ACL
Applications are prevented from accessing the Storage network directly.

## Verification

```text
show vlan brief
show interfaces trunk
show spanning-tree
show etherchannel summary
show access-lists
```
