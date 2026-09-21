# Switching L8: PVST+ Traffic Engineering vs CST

> Engineered VLAN 10 and VLAN 20 onto different forwarding trees on the same four-switch mesh, then compared that with one shared CST-style topology.

## Skills

> `PVST+` • `CST` • `Per-VLAN Root Placement` • `Load Distribution` • `802.1Q Trunks` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

![Path prediction](./LAB-RESULTS-PREDICTION.png)

## Design / Addressing

| Device | VLAN 10 priority | VLAN 20 priority | Role |
| ------ | ---------------: | ---------------: | ---- |
| SW1 | `4096` | `8192` | Root for VLAN 10. Backup for VLAN 20. |
| SW2 | `32768` | `4096` | Root for VLAN 20. |
| SW3 | `8192` | `32768` | Secondary for VLAN 10. |
| SW4 | `32768` | `32768` | Access layer. |

| VLAN | Root | Design intent |
| ---- | ---- | ------------- |
| 10 | SW1 | Push forwarding toward SW1 / SW3 |
| 20 | SW2 | Push forwarding toward SW2 |

## What I Demonstrated

* Built a four-switch partial mesh with trunks carrying VLAN 10 and VLAN 20
* Proved default STP gives both VLANs the same Root and the same blocked link
* Forced SW1 as Root for VLAN 10 (`4096`) and SW2 as Root for VLAN 20 (`4096`)
* Verified two STP instances, two Roots, two forwarding maps on one physical topology
* Used redundant links as active capacity for different VLANs

## Configuration (by role)

### All switches: PVST+ and trunks

```cisco
configure terminal
spanning-tree mode pvst
vlan 10
 name USERS
vlan 20
 name VOICE
interface range fastEthernet 0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
end
write memory
```

### SW1: Root for VLAN 10

```cisco
configure terminal
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
end
```

### SW2: Root for VLAN 20

```cisco
configure terminal
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 32768
end
```

### SW3: secondary for VLAN 10

```cisco
configure terminal
spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 32768
end
```

### SW4: access, default STP

```cisco
configure terminal
spanning-tree vlan 10 priority 32768
spanning-tree vlan 20 priority 32768
end
```

## Verification

```cisco
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree summary
```

## Fault / Scenario

**Inject:** set every VLAN priority back to `32768` (CST-style).  

**Observe:** VLAN 10 and VLAN 20 elect the same Root (lowest MAC). Both VLANs block the same redundant link. One physical path sits idle for every VLAN.  

**Fix:** restore per-VLAN priorities. Re-check both `show spanning-tree vlan 10` and `vlan 20` until Roots and blocked ports differ.

```mermaid
flowchart LR
    subgraph CST["CST-style"]
        C1["One Root"]
        C2["One blocked link"]
        C1 --> C2
    end
    subgraph PVST["PVST+ engineered"]
        P1["VLAN 10 Root = SW1"]
        P2["VLAN 20 Root = SW2"]
        P1 --> P3["Active path A"]
        P2 --> P4["Active path B"]
    end

    style CST fill:#FFD54F,stroke:#F57F17,color:#000
    style PVST fill:#81C784,stroke:#2E7D32,color:#000
```

## Takeaway

PVST+ is a separate STP instance per VLAN. I place Roots on purpose so redundant trunks carry different VLANs on different active paths. Default priority wastes those links as a single shared tree.
