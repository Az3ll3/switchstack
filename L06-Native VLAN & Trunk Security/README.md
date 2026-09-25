# Switching L6: Native VLAN Mismatch & Trunk Hardening

> Built a pruned 802.1Q trunk with a dedicated native VLAN, injected a native-VLAN mismatch, caught the CDP warning, and restored a secure trunk.

## Skills

> `802.1Q Native VLAN` • `Tagged vs Untagged` • `NATIVE_VLAN_MISMATCH` • `Allowed VLANs` • `nonegotiate` • `Trunk Security`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | Native VLAN | Allowed on trunk |
| ------ | ----------: | ---------------- |
| SW1 | `99` | `10, 20, 99` |
| SW2 | `99` → `100` (fault) | `10, 20, 99` |

| VLAN | Name | Role |
| ---: | ---- | ---- |
| 10 | `MANAGEMENT` | Tagged data |
| 20 | `USERS` | Tagged data |
| 99 | `UNTAGGED-NATIVE` | Untagged on the trunk. No user ports. |

## What I Demonstrated

* Moved native off VLAN 1 onto a dedicated parking VLAN
* Disabled DTP and pruned the allowed list
* Proved data VLANs are tagged; native VLAN frames are not
* Injected a mismatch and captured `%CDP-4-NATIVE_VLAN_MISMATCH`
* Restored native `99` on both ends and re-verified the trunk

## Configuration (by role)

### Common Trunk Configuration

```cisco
configure terminal
vlan 10
 name MANAGEMENT
vlan 20
 name USERS
vlan 99
 name NATIVE_PARKING

interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
end
write memory
```

### SW2: mismatch inject

```cisco
configure terminal
interface fastEthernet 0/24
 switchport trunk native vlan 100
end
```

## Verification

```cisco
show interfaces fa0/24 trunk
show interfaces fa0/24 switchport
show logging | include NATIVE
```

Expected:

```text
Healthy: Native VLAN 99 both sides | Allowed 10,20,99 | Negotiation Disabled

Mismatch: %CDP-4-NATIVE_VLAN_MISMATCH
          Untagged traffic broken / misclassified
          Tagged VLAN 10/20 still tagged as 10/20
```

## Fault / Scenario

**Inject:** SW1 native `99`, SW2 native `100`.  
**Observe:** CDP flags the mismatch. Untagged frames are claimed by different VLANs on each side. That is the hopping risk. Tagged VLAN 10 stays VLAN 10.  
**Fix:** set SW2 back to native VLAN 99; confirm logs clear and `show interfaces trunk` matches.

```mermaid
flowchart LR
    subgraph SW1["SW1"]
        N1["Native 99
        untagged"]
    end
    subgraph SW2["SW2"]
        N2["Native 100
        untagged"]
    end
    X["MISMATCH
    untagged path broken"]

    N1 --- X --- N2

    style N1 fill:#4FC3F7,stroke:#0277BD,color:#000
    style N2 fill:#FF8A80,stroke:#C62828,color:#000
    style X fill:#FFD54F,stroke:#F57F17,color:#000
```

```mermaid
flowchart TD
    T["802.1Q trunk"]
    T --> G["Tagged → VLAN 10 / 20"]
    T --> U["Untagged → native 99"]

    style T fill:#1976d2,color:#fff,stroke:#0d47a1
    style G fill:#42a5f5,color:#000
    style U fill:#ffb74d,color:#000
```

## Takeaway

Native VLAN must match on both trunk ends. I park native on an unused VLAN and turn DTP off so untagged traffic stays on the parking VLAN.
