# Switching L5: VTP Roles & Revision-Number Disaster

> Built a VTP domain (server / client / transparent), proved VLAN ads follow role rules, then showed a high-revision spare switch wiping the VLAN database.

## Skills

> `VTP Server / Client / Transparent` • `Configuration Revision` • `VLAN Propagation` • `Static Trunks` • `VLAN Database Recovery` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

| Setting | Value |
| ------- | ----- |
| Domain | `SWITCHSTACK` |
| Password | `cisco123` (lab only) |
| Version | `2` |
| Management VLAN | `10` |

## Design / Addressing

| Device | VTP mode | What it does |
| ------ | -------- | ------------ |
| SW1 | Server | Owns VLAN creates, revision goes up |
| SW2 | Client | Learns VLANs, cannot create locally |
| SW3 | Transparent | Forwards VTP ads, keeps its own VLAN DB |

## What I Demonstrated

* Assigned each switch a deliberate VTP role
* Created VLANs on the server only and watched the client learn them
* Proved transparent does **not** insert those VLANs into its local database
* Tracked `Configuration Revision` after every VLAN change
* Simulated the classic insert-a-spare-switch disaster. The trigger is the **configuration revision**.

## Configuration (by role)

### All: domain

```cisco
configure terminal
vtp domain SWITCHSTACK
vtp password cisco123
vtp version 2
```

### SW1: Server

```cisco
vtp mode server
vlan 10
 name MANAGEMENT
interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
end
```

### SW2: Client

```cisco
vtp mode client
interface fastEthernet 0/23
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
end
```

### SW3: Transparent

```cisco
vtp mode transparent
interface fastEthernet 0/23
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
end
```

### SW1: VLAN creates (server only)

```cisco
vlan 20
vlan 30
vlan 40
vlan 50
```

## Verification

```cisco
show vtp status
show vlan brief
show interfaces trunk
```

Expected after VLAN creates on SW1:

```text
SW1: VLANs 10,20,30,40,50  | mode server  | revision increased
SW2: VLANs 10,20,30,40,50  | mode client  | same revision as SW1
SW3: VLAN 10 local only    | transparent  | does not auto-learn 20-50
```

## Fault / Scenario

**Inject:** spare switch, same domain + password + version, **client** mode, **empty** VLAN DB, **higher** configuration revision. Then plug it in.  

**Observe:** SW1/SW2 treat that database as newer and overwrite. VLANs 20-50 can vanish even though the spare had fewer VLANs.  

**Fix:** isolate the rogue, restore VLANs from the server (or a known-good backup), and check `show vtp status` before inserting any spare. Reset revision by changing domain in the lab, or use transparent plus a documented process in production.

```mermaid
flowchart TD
    R["Rogue client
    empty VLAN DB
    HIGH revision"]
    D["Live VTP domain"]
    W["VLAN database
    overwritten"]

    R -->|"newer revision wins"| D --> W

    style R fill:#FF8A80,stroke:#C62828,color:#000
    style W fill:#FFD54F,stroke:#F57F17,color:#000
    style D fill:#4FC3F7,stroke:#0277BD,color:#000
```

## Takeaway

VTP revision is the version of the VLAN database. An empty high-revision switch can delete production VLANs in seconds. I treat VTP as dangerous by default: static trunks, known roles, and I check `show vtp status` before introducing a spare.
