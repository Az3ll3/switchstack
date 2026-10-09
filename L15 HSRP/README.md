# Switching L15: HSRP Failover & Redundant Gateways

A CCNP-level enterprise networking lab demonstrating **HSRP** on Layer 3 switches, redundant default gateways, per-VLAN load sharing, STP alignment, interface/IP SLA tracking, and Layer 2 security.

## Skills

`HSRP` `First Hop Redundancy` `L3 Switching` `STP` `RSTP/PVST+` `VLANs` `802.1Q Trunking` `OSPF` `IP SLA` `Interface Tracking` `Root Guard` `BPDU Guard` `Port Security` `MD5 Authentication` `Failover Testing`

---

## Topology

### Main Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

### HSRP Configuration & Verification

![HSRP Configuration](./HSRP.png)

### Connectivity Testing

![Connectivity Test](./CONNECTIVITY-TEST-ACROSS-WHOLE-NETWORK.png)

### Topology Overview

- **SW1 and SW2** operate as Layer 3 switches and provide redundant default gateways.
- Used RSTP/PVST+ in this lab to demonstrate STP alignment with HSRP.
- **SW1** is HSRP Active and STP Root for VLAN 10.
- **SW2** is HSRP Active and STP Root for VLAN 20.
- **SW3** provides access-layer connectivity for end devices.
- **R1** provides upstream routing and a loopback used for reachability tracking.
- HSRP tracking monitors both the physical uplink and IP SLA reachability.
- OSPF provides routing between the Layer 3 switches and upstream router.

---

## Addressing

| VLAN | Subnet | SW1 SVI | SW2 SVI | Virtual IP | Active / STP Root |
| ------ | -------- | -------- | --------- | ------------ | ------------------- |
| 10 | 10.1.10.0/24 | 10.1.10.2 | 10.1.10.3 | 10.1.10.1 | SW1 |
| 20 | 10.1.20.0/24 | 10.1.20.2 | 10.1.20.3 | 10.1.20.1 | SW2 |

| Device | Interface | IP Address |
| -------- | ----------- | ------------ |
| R1 | Gi0/0 | 10.1.0.1/30 |
| R1 | Gi0/1 | 10.1.0.5/30 |
| R1 | Lo0 | 1.1.1.1/32 |
| SW1 | Gi0/0 | 10.1.0.2/30 |
| SW2 | Gi0/0 | 10.1.0.6/30 |
| PC1 | VLAN 10 | 10.1.10.11/24 |
| PC2 | VLAN 20 | 10.1.20.11/24 |

---

## HSRP Design

The lab uses **HSRP version 2** with two groups for per-VLAN load sharing.

| | VLAN 10 | VLAN 20 |
| --- | ---: | ---: |
| SW1 Priority | 110 | 100 |
| SW2 Priority | 100 | 110 |
| HSRP Active | SW1 | SW2 |
| STP Root | SW1 | SW2 |
| Virtual IP | 10.1.10.1 | 10.1.20.1 |
| Track Decrement | 40 | 40 |

This aligns the **HSRP Active switch with the STP Root** for each VLAN, preventing unnecessary traffic from crossing the inter-switch link.

---

## Failover & Tracking

Each Layer 3 switch tracks:

- Physical uplink state using interface tracking
- Upstream reachability using IP SLA

For example, SW1 starts with priority `110` for VLAN 10.

If the tracked uplink fails:

```text
110 - 40 = 70 
