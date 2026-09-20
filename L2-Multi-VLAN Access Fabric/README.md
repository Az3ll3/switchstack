# Switching L2: VLAN Segmentation & Broadcast Isolation

> Segmented six hosts into three VLANs on one switch, proved same-VLAN traffic works, and proved inter-VLAN traffic fails without a router.

## Skills

> `VLANs` • `Access Ports` • `Broadcast Domains` • `MAC Learning` • `802.1Q Access Behavior` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | VLAN | Address | Pair |
| ------ | ---: | ------- | ---- |
| PC1 | 10 | `192.168.10.1/24` | with PC4 |
| PC4 | 10 | `192.168.10.2/24` | with PC1 |
| PC2 | 20 | `192.168.10.3/24` | with PC5 |
| PC5 | 20 | `192.168.10.4/24` | with PC2 |
| PC3 | 30 | `192.168.10.5/24` | with PC6 |
| PC6 | 30 | `192.168.10.6/24` | with PC3 |

| VLAN | Name | Ports |
| ---: | ---- | ----- |
| 10 | `USERS_A` | Fa0/1, Fa0/4 |
| 20 | `USERS_B` | Fa0/2, Fa0/5 |
| 30 | `USERS_C` | Fa0/3, Fa0/6 |

## What I Demonstrated

* Built three named VLANs and pinned access ports to them
* Proved PC1 can reach PC4 (same VLAN) at Layer 2
* Proved PC1 cannot reach PC2 (different VLAN) with no L3 gateway
* Showed a VLAN 10 broadcast stays inside VLAN 10
* Verified MAC learning is per-VLAN

## Configuration (by role)

### SW1: VLANs

```cisco
configure terminal
vlan 10
 name USERS_A
vlan 20
 name USERS_B
vlan 30
 name USERS_C
end
write memory
```

### SW1: access ports

```cisco
configure terminal
interface range fastEthernet 0/1 , fastEthernet 0/4
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/2 , fastEthernet 0/5
 switchport mode access
 switchport access vlan 20

interface range fastEthernet 0/3 , fastEthernet 0/6
 switchport mode access
 switchport access vlan 30
end
write memory
```

## Verification

```cisco
show vlan brief
show mac address-table
show interfaces fa0/1 switchport
```

Expected:

```text
VLAN 10 → Fa0/1, Fa0/4
VLAN 20 → Fa0/2, Fa0/5
VLAN 30 → Fa0/3, Fa0/6

PC1 ping PC4 (192.168.10.2) → success
PC1 ping PC2 (192.168.10.3) → fail
PC1 ping 192.168.10.255     → only VLAN 10 hosts reply
```

## Fault / Scenario

**Inject:** put PC2’s port (Fa0/2) into VLAN 10 by mistake

**Observe:** PC1 gonna reaches PC2. Segmentation failed because VLAN membership is the security boundary

**Fix:** restore Fa0/2 to VLAN 20 and re-test isolation.

```mermaid
flowchart TB
    PC1["PC1 VLAN 10"]
    PC4["PC4 VLAN 10"]
    PC2["PC2 VLAN 20"]
    BCAST["VLAN 10 broadcast"]

    PC1 ---|"L2 pass"| PC4
    PC1 -.->|"no L2 path"| PC2
    BCAST --> PC4
    BCAST -.->|"does not flood"| PC2

    style PC1 fill:#4FC3F7,stroke:#0277BD,color:#000
    style PC4 fill:#4FC3F7,stroke:#0277BD,color:#000
    style PC2 fill:#FFD54F,stroke:#F57F17,color:#000
    style BCAST fill:#81C784,stroke:#2E7D32,color:#000
```

Access ports strip tags toward the PC. The switch does the VLAN work. The host receives an untagged frame.

## Takeaway

VLANs split one physical switch into separate broadcast domains. Same VLAN talks. Different VLANs stay isolated until a Layer 3 device is added. Isolation lives in the access-port mapping, so a single wrong `switchport access vlan` is a real outage or a real leak.
