# Switching L14: MLS Inter-VLAN Routing

Built a multilayer switch (MLS) lab demonstrating **Inter-VLAN routing using Switch Virtual Interfaces (SVIs)**, with Layer 3 routing between multiple VLANs.

## Skills

`MLS` `Inter-VLAN Routing` `SVIs` `Layer 3 Switching` `VLANs` `802.1Q Trunking` `Access Ports` `ACLs` `Routing Tables`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

| IP Routing | Connectivity Test |
| :---: | :---: |
| ![IP Routing](./IP-ROUTING.png) | ![Ping Evidence](./PING-EVIDENCE.png) |

## Addressing

### Switch 1

| Interface | VLAN | IP Address | Role |
| --- | ---: | --- | --- |
| VLAN 20 | 20 | `192.168.20.2/24` | Default Gateway |
| VLAN 30 | 30 | `192.168.30.2/24` | Default Gateway |
| VLAN 50 | 50 | `192.168.50.2/24` | Default Gateway |

### Switch 2

| Interface | VLAN | IP Address | Role |
| --- | ---: | --- | --- |
| VLAN 20 | 20 | `192.168.20.1/24` | Default Gateway |
| VLAN 30 | 30 | `192.168.30.1/24` | Default Gateway |
| VLAN 50 | 50 | `192.168.50.1/24` | Default Gateway |

## What I Demonstrated

- Created and assigned VLANs to access ports.
- Configured `802.1Q` trunk links between switches.
- Created SVIs using `interface vlan` on multilayer switches.
- Assigned Layer 3 gateway addresses to VLAN interfaces.
- Enabled Layer 3 routing on the multilayer switch.
- Verified Inter-VLAN communication through the MLS.
- Examined routing tables to confirm connected VLAN networks.
- Configured and applied ACLs for traffic control between VLANs.
- Verified end-to-end connectivity across the topology.

## Troubleshooting

- Troubleshot failed Inter-VLAN connectivity.

- The issue turned out to be a simple endpoint configuration mistake: **I forgot to assign an IP address to the VPC.**

- The MLS configuration was working, but the VPC had no usable Layer 3 address to participate in the communication, ahm so yeah!

## Takeaway

This lab reinforced how a **multilayer switch can perform Inter-VLAN routing directly using SVIs**, allowing VLAN-to-VLAN communication without relying on a dedicated router.

The communication flow was:

`VPC → Access Port → VLAN → SVI → Layer 3 Routing → Destination VLAN`

## EVE-NG

This topology is built on EVE-NG.

Topology file: `L14-MLS-Inter-VLAN-Routing.unl`
