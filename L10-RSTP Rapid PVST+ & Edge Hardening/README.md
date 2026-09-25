# Switching L10: Rapid PVST+ Convergence & Edge Hardening

> Same L8 mesh and Roots. Switched the domain to Rapid PVST+, hardened PC ports with PortFast + BPDU Guard, then timed a trunk flap.

## Skills

> `Rapid PVST+` • `Proposal / Agreement` • `PortFast` • `BPDU Guard` • `err-disable`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

Carries [L8](../L8-PVST+%20Traffic%20Engineering%20vs%20CST/): SW-A Root VLAN 10, SW-B Root VLAN 20, trunks between switches, PCs on access ports.

## Design / Addressing

| Piece      | This lab                          |
| ---------- | --------------------------------- |
| STP mode   | `rapid-pvst` on all four switches |
| Host ports | PortFast + BPDU Guard             |
| Trunks     | unchanged from L8                 |

## What I Demonstrated

- Converted the domain to Rapid PVST+ without moving Roots
- Put PortFast + BPDU Guard on every PC port
- Flapped SW-A to SW-B and recovered in ~1-2 seconds
- Tripped `err-disabled` with a rogue switch on an edge port, then recovered

## Configuration (by role)

### All switches: Rapid PVST+

```cisco
configure terminal
spanning-tree mode rapid-pvst
end
write memory
```

### All switches: host ports only

```cisco
configure terminal
interface range fastEthernet 0/1 - 2
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
end
write memory
```

## Verification

```cisco
show spanning-tree summary
show spanning-tree interface fa0/1 detail
show interfaces status
```

## Fault

**Inject:** shut the SW-A to SW-B trunk during `ping -t` on VLAN 10.  

**Observe:** Alternate becomes Root via Proposal/Agreement (~1-2 s). Classic PVST+ on this topology was ~30-50 s.  

**Fix:** `no shutdown`. Tree returns.

**Inject:** spare switch into a PortFast + BPDU Guard port.  

**Observe:** port `err-disabled`.  

**Fix:** unplug, then `shutdown` / `no shutdown`.

```mermaid
flowchart LR
    E["Edge: PortFast"] --> G["BPDU in"] --> X["err-disabled"]
    T["Trunk"] --> P["Proposal / Agreement"] --> A["Alternate -> Root"]

    style X fill:#FF8A80,stroke:#C62828,color:#000
    style A fill:#81C784,stroke:#2E7D32,color:#000
    style E fill:#FFD54F,stroke:#F57F17,color:#000
```

## Takeaway

Rapid PVST+ fails over with a handshake. PortFast brings hosts up immediately. BPDU Guard kills a rogue on an edge port. Those two features stay on access ports.
