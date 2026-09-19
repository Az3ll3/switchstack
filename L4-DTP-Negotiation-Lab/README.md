# Switching L4: DTP & Trunk Negotiation

> enterprise switching lab focused on DTP negotiation and trunk configuration.

## 🧩Skills

> DTP • 802.1Q • Dynamic Trunking • Static Trunking • VLANs • Trunk Hardening • Cisco IOS • Switchport Verification

---

## Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

---

## IP / VLAN Addressing

| Device | Interface | IP Address        |
| ------ | --------- | ----------------- |
| SW1    | VLAN 10   | `192.168.10.1/24` |
| SW2    | VLAN 10   | `192.168.10.2/24` |

---

## Configuration

### SW1: Dynamic Desirable

```cisco
configure terminal
interface fastEthernet 0/24
switchport trunk encapsulation dot1q
switchport mode dynamic desirable
end
```

Repeat the configuration with the required DTP mode for each round.

### SW1 & SW2: Hardened Production Standard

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

---

## 🧪 Lab Tasks

Before each round, **write down your predicted result**, then configure and verify.

| Round | SW1 Mode                     | SW2 Mode                     |
| -----:| ---------------------------- | ---------------------------- |
|     1 | Dynamic Desirable            | Dynamic Auto                 |
|     2 | Dynamic Desirable            | Dynamic Desirable            |
|     3 | Dynamic Auto                 | Dynamic Auto                 |
|     4 | Static Trunk                 | Static Trunk                 |
|     5 | Static Trunk                 | Dynamic Auto                 |
|     6 | Static Trunk + `nonegotiate` | Static Trunk + `nonegotiate` |

---

## 🔎 Verification Commands

```cisco
show interfaces fa0/24 switchport
show dtp interface fa0/24
show interfaces trunk
```

---
