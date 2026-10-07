# Switching L13: Router-on-a-Stick

> Built inter-VLAN routing with one router and one 802.1Q trunk, verified connectivity across VLANs, then broke the design to isolate L2/L3 faults and measured the ROAS hairpin.

## Skills

> `Inter-VLAN Routing` • `Router-on-a-Stick` • `802.1Q` • `Router Subinterfaces` • `Trunk Hardening` • `Native VLAN` • `Port Security` • `Sticky MAC` • `Fault Isolation`

## Topology

| Lab Topology | Lab Results |
| :---: | :---: |
| ![Lab Topology](./LAB-TOPOLOGY.png) | ![Lab Results](./LAB-RESULTS.png) |

One router interface carries multiple VLANs through 802.1Q subinterfaces. SW1 uses a hardened trunk with an explicit VLAN list and native VLAN 99.

## What I Demonstrated

* Built Router-on-a-Stick inter-VLAN routing for VLANs 20 and 50
* Created R3 subinterfaces with 802.1Q encapsulation and per-VLAN gateways
* Hardened the SW1-R3 trunk with static trunking, DTP disabled, native VLAN 99, and an explicit allowed VLAN list
* Verified end-to-end connectivity between hosts in different VLANs
* Configured port security with sticky MAC, maximum 1 MAC, and violation restrict
* Captured the ROAS hairpin where inter-VLAN traffic crosses the same physical trunk twice

## Configuration

### SW1: Trunk & Access

```cisco
vlan 20
 name USERS
vlan 30
 name VOICE 
vlan 50
 name GUEST
vlan 99
 name NATIVE
!
interface gigabitEthernet 0/2
 description TRUNK-to-R3
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 99
 switchport trunk allowed vlan 20,50,99
 no shutdown
!
interface range gigabitEthernet 0/0 - 1,3
 switchport mode access
 spanning-tree portfast edge
 spanning-tree bpduguard enable
 end
wr 

```

### R3: Router Subinterfaces

```cisco
interface gigabitEthernet 0/0
 no ip address
 no shutdown
!
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
!
interface gigabitEthernet 0/0.99
 encapsulation dot1Q 99 native
 end 
wr 

```

### Port Security

```cisco
interface range gigabitEthernet 0/0 - 1,3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

## Fault Case

**Inject:** Change the native VLAN on one side of the trunk.

**Observe:** SW1-R3 reports a native VLAN mismatch.

**Fix:** Restore the correct VLAN list, 802.1Q mappings, and native VLAN 99, then verify the trunk and routing state.

```mermaid
flowchart LR
    subgraph SW1["SW1"]
        N1["Native 1<br/>untagged"]
    end
    subgraph SW2["Router subinterfacea"]
        N2["Native 99<br/>untagged"]
    end
    X["MISMATCH<br/>untagged path broken"]

    N1 --- X --- N2

    style N1 fill:#4FC3F7,stroke:#0277BD,color:#000
    style N2 fill:#FF8A80,stroke:#C62828,color:#000
    style X fill:#FFD54F,stroke:#F57F17,color:#000
```

## Takeaway

Router-on-a-Stick provides simple inter-VLAN routing with one router interface, but the same trunk becomes the path for all inter-VLAN traffic.

The hairpin makes the trunk a potential bottleneck. This measured L13 baseline will be reused in **L14** to compare ROAS against multilayer switching.

## EVE-NG

This topology is built on EVE-NG.

Topology file: `L13-Router-on-a-Stick.unl`
