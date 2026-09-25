# Switching L9: Redundant Uplinks & STP Path-Cost Design

> Built a distribution-to-access triangle, set SW1 as Root, then used STP path cost to pick the primary uplink and park the cross-link in Blocking.

## Skills

> `STP` • `PVST+` • `Redundant Uplinks` • `Root Bridge` • `Path Cost` • `Failover Path` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | Role | VLAN 10 priority |
| ------ | ---- | ---------------: |
| SW1 | Distribution / Root | `4096` |
| SW2 | Access | `32768` |
| SW3 | Access | `32768` |

| Link | STP cost | Intent |
| ---- | -------: | ------ |
| SW1 to SW2 | `4` | Preferred production path |
| SW1 to SW3 | `19` | Less preferred uplink |
| SW2 to SW3 | default | Backup path to Root |

## What I Demonstrated

* Added a SW2-SW3 cross-link so access switches have a backup path to Root
* Forced SW1 as VLAN 10 Root with priority `4096`
* Tuned uplink costs (`4` vs `19`) so SW1-SW2 is the preferred path
* Verified STP blocks one side of the cross-link (SW3 in this topology)
* Named the remaining failure domain: if SW1 dies, both uplinks die with it

## Configuration (by role)

### SW1: Root and uplink costs

```cisco
configure terminal
spanning-tree vlan 10 priority 4096

interface fastEthernet 0/1
 description Uplink-to-SW2
 spanning-tree cost 4

interface fastEthernet 0/2
 description Uplink-to-SW3
 spanning-tree cost 19
end
write memory
```

### SW2 and SW3: access, default priority

```cisco
configure terminal
spanning-tree vlan 10 priority 32768
interface range fastEthernet 0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
end
write memory
```

## Verification

```cisco
show spanning-tree vlan 10
show spanning-tree interface fa0/1 detail
show spanning-tree interface fa0/2 detail
```

## Takeaway

STP keeps redundant cables in the topology and blocks the extra path until a failure. I set Root with priority and pick the production uplink with path cost. The leftover risk is SW1 itself: a second distribution switch is the next design step.
