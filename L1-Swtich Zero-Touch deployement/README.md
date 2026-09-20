# Switching L1: Switch Baseline, Management SVI & SSH Access

> Wiped a switch to factory default, built a production-style baseline (hostname, VLANs, SVI, access ports, SSH), and proved hosts could reach management.

## Skills

> `Switch Initialization` • `VLAN Database` • `Management SVI` • `Access Ports` • `Local Auth` • `SSH VTY` • `Cisco IOS Verification`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

Single access switch. PCs sit on VLAN 10 and reach the switch through the management SVI. No routing in this lab.

## Design / Addressing

| Device | Interface | VLAN | Address | Purpose |
| ------ | --------- | ---: | ------- | ------- |
| SW1 | VLAN 10 (SVI) | 10 | `192.168.10.1/24` | Management |
| PC1 | NIC | 10 | `192.168.10.101/24` | Test host |
| PC2 | NIC | 10 | `192.168.10.102/24` | Test host |
| PC3 | NIC | 10 | `192.168.10.103/24` | Test host |

| VLAN | Name | Purpose |
| ---: | ---- | ------- |
| 10 | `MANAGEMENT` | Switch SVI + lab PCs |

**Default gateway:** `192.168.10.254`

## What I Demonstrated

* Reset a switch cleanly (`startup-config` + `vlan.dat`) before building config
* Created a named VLAN plan and used VLAN 10 for management
* Brought VLAN 10 SVI up and assigned access ports to management
* Locked VTY to local login and SSH-only transport
* Verified VLANs, SVI state, and PC-to-switch reachability

## Configuration (by role)

### SW1: wipe

```cisco
enable
write erase
delete /force vlan.dat
reload
```

### SW1: baseline

```cisco
configure terminal
hostname SW1
enable secret Cisco12345
service password-encryption
no ip domain-lookup

username admin secret Cisco12345

line console 0
 logging synchronous
 exec-timeout 10 0

line vty 0 15
 login local
 transport input ssh

vlan 10
 name MANAGEMENT
vlan 20
 name USERS
vlan 30
 name VOICE

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.254

interface range fastEthernet 0/1 - 3
 switchport mode access
 switchport access vlan 10
end
write memory
```

> Lab credentials only. In production: unique secrets, SSH keys generated, and no shared `admin`/`Cisco12345`.

## Verification

```cisco
show vlan brief
show ip interface brief
show interfaces status
show running-config
```

## Fault / Scenario

```mermaid
flowchart LR
    PC["PC in VLAN 1"]
    SW["SW1 SVI VLAN 10"]
    PC -.->|"no L2 path"| SW

    style PC fill:#FF8A80,stroke:#C62828,color:#000
    style SW fill:#81C784,stroke:#2E7D32,color:#000
```

## Takeaway

A usable switch has a clean VLAN plan, a management SVI that is up, access ports in the right VLAN, and authenticated remote access. I prove it with `show vlan brief`, `show ip interface brief`, and a ping.
