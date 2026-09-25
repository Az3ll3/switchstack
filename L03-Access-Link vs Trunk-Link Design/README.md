# Switching L3: Access Link vs Trunk on an Inter-Switch Link

> Connected two switches first as a VLAN-10 access link, then as an 802.1Q trunk, and proved a working access link still blocks future VLAN growth.

## Skills

> `Access Links` • `802.1Q Trunks` • `Allowed VLANs` • `VLAN Extension` • `Inter-Switch Design` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | Switch | VLAN | Address |
| ------ | ------ | ---: | ------- |
| PC1 | SW1 | 10 | `192.168.20.13/24` |
| PC2 | SW1 | 10 | `192.168.20.14/24` |
| PC3 | SW2 | 10 | `192.168.20.15/24` |
| PC4 | SW2 | 10 | `192.168.20.16/24` |

| VLAN | Name | Role |
| ---: | ---- | ---- |
| 10 | `USERS_A` | Live hosts on both switches |
| 20 | `USERS_B` | Growth test. Must exist on both ends of a trunk |

## What I Demonstrated

* Built a working inter-switch access link in VLAN 10 and proved host reachability
* Converted the same physical link to an 802.1Q trunk without breaking VLAN 10
* Restricted the trunk with `allowed vlan`
* Showed VLAN 20 cannot ride an access link that is locked to VLAN 10
* Explained why production still uses trunks when only one VLAN exists today

## Configuration (by role)

### SW1 & SW2: access-link phase

```cisco
configure terminal
vlan 10
 name USERS_A
interface fastEthernet 0/24
 switchport mode access
 switchport access vlan 10
end
```

### SW1 & SW2: trunk phase

```cisco
configure terminal
interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10
end
write memory
```

## Verification

```cisco
show interfaces fa0/24 switchport
show interfaces trunk
show cdp neighbors
```

Expected:

```text
Access phase: Operational Mode = static access, Access VLAN 10
              PC1/PC2 ↔ PC3/PC4  → success (VLAN 10 only)

Trunk phase:  Operational Mode = trunk, Allowed = 10
              PC1/PC2 ↔ PC3/PC4  → still success
```

## Fault / Scenario

**Inject:** create VLAN 20 on SW1 only, keep Fa0/24 as access VLAN 10 (or trunk with `allowed vlan 10` only)

**Observe:** VLAN 20 has nowhere to go. An access link carries one VLAN; a trunk only carries what exists *and* is allowed on both sides

**Fix:** convert to trunk, create VLAN 20 on both switches, then add `20` to `allowed vlan`.

```mermaid
flowchart LR
    subgraph ACCESS["Access link"]
        A1["VLAN 10 only"]
    end
    subgraph TRUNK["802.1Q trunk"]
        T1["VLAN 10 tagged"]
        T2["VLAN 20 tagged<br/>if allowed + exists"]
    end

    style ACCESS fill:#FFD54F,stroke:#F57F17,color:#000
    style TRUNK fill:#81C784,stroke:#2E7D32,color:#000
```

## Takeaway

If only one VLAN exists today, a trunk is still the right inter-switch choice: voice, users, and management will share that cable later. I prune with `allowed vlan` so the trunk only carries the VLANs the design needs.
