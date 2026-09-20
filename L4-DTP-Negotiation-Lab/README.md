# Switching L4: DTP Negotiation vs Hardened Static Trunks

> Ran six DTP mode combinations on one link, predicted trunk vs access before applying, then locked the production standard: static trunk + `nonegotiate`.

## Skills

> `DTP` • `dynamic desirable / auto` • `Static Trunk` • `switchport nonegotiate` • `Allowed VLANs` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

## Design / Addressing

| Device | Interface | Address |
| ------ | --------- | ------- |
| SW1 | VLAN 10 | `192.168.10.1/24` |
| SW2 | VLAN 10 | `192.168.10.2/24` |

| Round | SW1 | SW2 | Expected |
| -----: | --- | --- | -------- |
| 1 | Dynamic Desirable | Dynamic Auto | Trunk |
| 2 | Dynamic Desirable | Dynamic Desirable | Trunk |
| 3 | Dynamic Auto | Dynamic Auto | **Access (no DTP initiator)** |
| 4 | Static Trunk | Static Trunk | Trunk |
| 5 | Static Trunk | Dynamic Auto | Trunk |
| 6 | Static Trunk + `nonegotiate` | Static Trunk + `nonegotiate` | Trunk, DTP off |

## What I Demonstrated

* Predicted each DTP pair before configuring, then proved it with `show` commands
* Showed auto/auto does not form a trunk: both sides wait
* Showed a static trunk still forms with dynamic auto
* Hardened the link: no DTP, explicit allowed VLANs
* Kept DTP in the lab. Production trunks are static.

## Configuration (by role)

### Per-round (example: desirable)

```cisco
configure terminal
interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode dynamic desirable
end
```

Repeat with `dynamic auto` or `switchport mode trunk` per the table. Predict first, then verify.

### SW1 & SW2: production standard

```cisco
configure terminal
interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,20,30,99
end
write memory
```

## Verification

```cisco
show interfaces fa0/24 switchport
show dtp interface fa0/24
show interfaces trunk

```

## Fault / Scenario

**Inject:** leave both sides `dynamic auto` (round 3) and assume “it will trunk.”

**Observe:** link comes up as access. VLAN 10 SVI pings can still work if both ports fall into the same access VLAN, while other VLANs stay dark. DTP is also a VLAN-hopping surface if a rogue device asks the port to trunk.  

**Fix:** `switchport mode trunk` + `switchport nonegotiate` + an allowed-VLAN list on both ends.

```mermaid
flowchart TD
    Q{"Does anyone actively
    ask to trunk?"}
    Q -->|"desirable or static trunk"| T["Operational trunk"]
    Q -->|"auto + auto"| A["Stays access"]

    style T fill:#81C784,stroke:#2E7D32,color:#000
    style A fill:#FF8A80,stroke:#C62828,color:#000
    style Q fill:#FFD54F,stroke:#F57F17,color:#000
```

## Takeaway

DTP is convenient and unsafe as a design. Auto/auto stays access. A rogue desirable neighbor can still try to negotiate a trunk. Production trunks I build are static, `nonegotiate`, and VLAN-pruned.
