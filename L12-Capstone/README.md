# Switching L12: Enterprise Campus Switching

> Designed, implemented, and fault-tested a redundant enterprise campus switching architecture featuring dual-homed access switches, multilayer distribution, customized MSTP, deterministic load sharing, LACP EtherChannels, HSRP gateway redundancy, inter-VLAN routing, OSPF, and split-scope DHCP and several access-layer security features.

## Skills

>`ENCOR Campus Architecture` `Hierarchical Network Design` `Customized MSTP` `Load Sharing` `STP` `LACP EtherChannel` `Inter-Distribution EtherChannel` `Routed EtherChannel` `HSRP`  `HSRP Gateway Redundancy` `SVIs` `Inter-VLAN Routing` `OSPF` `Split-Scope DHCP` `Port Security` `Failure Testing`

## Topology

![Enterprise Campus Switching Topology](./LAB-TOPOLOGY.png)

# **Design / Addressing**

## **Architecture:**

- Two multilayer distribution switches: N35 and N36.
- Two access switches: SW3 and SW4.
- Both access switches are dual-homed to both distribution switches.
- LACP EtherChannels aggregate redundant physical uplinks.
- A dedicated Layer 2 EtherChannel provides inter-distribution trunk connectivity.
- Separate routed Layer 3 EtherChannels provide distribution-to-distribution OSPF transit.
- HSRP provides redundant default gateways for all user VLANs.
- SVIs provide gateway interfaces and inter-VLAN routing.


## **VLAN & IP Addressing Plan**

| VLAN | Name | Subnet | HSRP Active |
| --- | --- | --- | --- |
| 10 | MGMT | 192.168.11.0/24 | N35 |
| 20 | USERS | 192.168.21.0/24 | N35 |
| 30 | VOICE | 192.168.30.0/24 | N36 |
| 40 | SERVERS | 192.168.40.0/24 | N35 |
| 50 | GUEST | 192.168.50.0/24 | N36 |
| 99 | NATIVE | untagged only | — |
| 100 | TRANSIT (N35↔N36 OSPF) | 192.168.100.0/24 | — |

## **MST Region & Load-Sharing Design**

| Instance | VLANs | Root Bridge | Secondary |
| --- | --- | --- | --- |
| MST 1 | 10, 20, 40 | N35 | N36 |
| MST 2 | 30, 50 | N36 | N35 |
| MST 0 (IST) | Native and unmapped VLANs | N35 | N36 |

**Load-sharing strategy:**

- N35 is the primary root for MST Instance 1.
- N36 is the primary root for MST Instance 2.
- HSRP active gateways follow the corresponding MST root placement.
- Different VLAN groups therefore use different preferred distribution paths.
- Redundant paths remain available for recovery when an uplink or distribution switch fails.

## **EtherChannel Architecture**

| Port-Channel | Connection | Mode | Function |
| --- | --- | --- | --- |
| Po1 | SW3 ↔ N35 | L2 LACP | Access uplink |
| Po2 | SW3 ↔ N36 | L2 LACP | Access uplink |
| Po3 | SW4 ↔ N35 | L2 LACP | Redundant access uplink |
| Po4 | SW4 ↔ N36 | L2 LACP | Redundant access uplink |
| Po5 | N35 ↔ N36 | L2 LACP | Inter-distribution trunk |
| Po6 / Po7 | N35 ↔ N36 | L3 LACP | Routed OSPF transit |

Po6 and Po7 are independent routed EtherChannels, providing separate logical transit paths between the distribution switches.

## Demonstrated

- **Enterprise dual-homed access architecture:** Implemented redundant access-to-distribution connectivity, ensuring that either distribution switch can remain available to the access layer following a distribution-side failure.

- **Customized MSTP and deterministic load sharing:** Created a custom MST region with multiple instances, VLAN-to-instance mapping, primary and secondary root placement, and instance-specific forwarding paths.

- **Multi-layer EtherChannel implementation:** Configured LACP-based Layer 2 EtherChannels between access and distribution switches, an additional Layer 2 EtherChannel within the distribution layer, and independent routed Layer 3 EtherChannels for distribution-to-distribution communication.

- **Gateway redundancy and inter-VLAN communication:** Implemented HSRP across distribution switches, configured SVIs for individual VLANs, and enabled multilayer switching for inter-VLAN routing.

- **Dynamic routing with OSPF:** Established routed distribution-layer connectivity through Layer 3 EtherChannels and validated OSPF neighbor relationships and learned routes.

- **Split-scope DHCP architecture:** Divided DHCP address allocation responsibilities between distribution switches, configured excluded address ranges, and provided clients with the HSRP virtual IP as their default gateway.

- **Access-layer security:** Applied access-port protection using PortFast, BPDU Guard, and port-security policies, with violation behavior verified against the supported switch image.

- **Operational failure testing:** Simulated EtherChannel bundle failures, spanning-tree path transitions, and HSRP gateway failover to validate network resilience and recovery behavior.

## Takeaway

This project demonstrates practical experience with enterprise campus switching beyond individual protocol configuration.

It brings together the technologies responsible for maintaining availability, controlling Layer 2 forwarding, distributing traffic across redundant paths, providing resilient default gateways, and maintaining routed connectivity.

The central engineering objective was to make redundancy operational rather than merely physical: every redundant link, spanning-tree instance, gateway, and routing adjacency had a defined purpose and was validated through failure testing and CLI evidence.

**Key takeaway:** Designed and validated a redundant multilayer campus network using customized MSTP load sharing, L2/L3 LACP EtherChannels, HSRP, OSPF, and split-scope DHCP, with emphasis on predictable forwarding, fault isolation, and network availability.

 >**Note: This lab was built and tested on EVE-NG, took me a week to complete. The topology file is included in this repository as `L12-Etherchannel & Portchannel.unl`.**
