# Switching L7: STP Root Bridge & BPDU Election

> Built a 3-switch PVST loop, forced Root Bridge election with priority, and verified which port STP blocks on purpose

## Skills

> `STP` • `PVST` • `Bridge ID` • `BPDU Comparison` • `Root / Designated / Blocking Ports` • `Root Path Cost` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | VLAN 10 SVI | STP Priority | Role |
| ------ | ----------- | -----------: | ---- |
| SW-A | `192.168.10.1/24` | `4096` | Root Bridge |
| SW-B | `192.168.10.2/24` | `8192` | Non-root (Designated on B↔C) |
| SW-C | `192.168.10.3/24` | `32768` | Non-root (Blocking on B↔C) |

Bridge ID = **Priority + MAC**. Lowest Bridge ID wins Root. Priority is the control knob, MAC is only the tie-breaker.

## What I Demonstrated

* Designed Root placement with STP priority
* Proved SW-A wins Root because `4096 < 8192 < 32768`
* Mapped Root Port, Designated Port, and Blocking Port on a live triangle
* Verified loop prevention: one Alternate/Blocking port, rest Forwarding

## Configuration (by role)

### Common Trunk Configuration

```cisco
configure terminal
vlan 10
 name USERS
exit
interface range fastEthernet 0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
interface vlan 10
 ip address 192.168.10.X 255.255.255.0
 no shutdown
end
write memory
```

### SW-A: Root

```cisco
configure terminal
spanning-tree vlan 10 priority 4096
end
```

### SW-B: secondary preference

```cisco
configure terminal
spanning-tree vlan 10 priority 8192
end
```

### SW-C: default / least preferred

```cisco
configure terminal
spanning-tree vlan 10 priority 32768
end
```

## Verification

```cisco
show spanning-tree vlan 10
show spanning-tree summary
show spanning-tree interface fa0/1 detail
```

Expected:

```text
SW-A: This bridge is the root | connected ports Desg FWD
SW-B: Root = SW-A | port to SW-A = Root FWD | port to SW-C = Desg FWD
SW-C: Root = SW-A | port to SW-A = Root FWD | port to SW-B = Altn BLK
```

## Fault / Scenario

**Inject:** set every switch back to priority `32768` (or wipe STP priority).  
**Observe:** Root becomes whichever switch has the lowest MAC. Topology can still converge, while Root placement stays uncontrolled.  
**Fix:** restore `4096` on SW-A (and `8192` on SW-B). Re-check `show spanning-tree vlan 10` until SW-A is Root and SW-C holds the Blocking port.

```mermaid
flowchart TD
    BPDU["BPDU compare order<br/>(first difference wins)"]
    BPDU --> R["1. Lower Root Bridge ID"]
    R --> C["2. Lower Root Path Cost"]
    C --> S["3. Lower Sender Bridge ID"]
    S --> P["4. Lower Sender Port ID"]

    style BPDU fill:#1976d2,color:#fff,stroke:#0d47a1
    style S fill:#FFD54F,stroke:#F57F17,color:#000
```

## Takeaway

STP is deterministic: one Root per VLAN, one Designated Port per segment, one Root Port per non-root switch. In production I set Root (and a backup) with priority so Layer 2 design stays intentional.
