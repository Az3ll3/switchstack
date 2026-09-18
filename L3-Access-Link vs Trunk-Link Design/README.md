# 🔀 Switching Lab 03 — Access Link vs Trunk

> enterprise switching lab focused on inter-switch connectivity, access links, trunking, VLAN propagation, and 802.1Q.

---

## 🗺️ Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

---

## 📋 IP Addressing Plan

| Device | Interface | VLAN | IP Address         | Purpose  |
| ------ | --------- | ---: | -----------------  | -------- |
| PC1    | NIC       |   10 | `192.168.20.13/24` | SW1 Host |
| PC2    | NIC       |   10 | `192.168.20.14/24` | SW1 Host |
| PC3    | NIC       |   10 | `192.168.20.15/24` | SW2 Host |
| PC4    | NIC       |   10 | `192.168.20.16/24` | SW2 Host |

**Network:** `192.168.20.0/24`

---

## 🏷️ VLAN Plan

| VLAN ID | VLAN Name | Purpose                    |
| ------: | --------- | -------------------------- |
|      10 | `USERS_A` | Hosts on SW1 and SW2       |
|      20 | `USERS_B` | Future VLAN extension test |

---

## 1. Configure the Inter-Switch Link as an Access Link

Configure Fa0/24 on both SW1 and SW2 as an access port in VLAN 10.

```cisco
configure terminal

vlan 10
 name USERS_A

interface fastEthernet 0/24
 switchport mode access
 switchport access vlan 10

end
```

Repeat the configuration on both switches.

---

## 🔌 2. Test Access-Link Connectivity

Test connectivity between hosts connected to the two switches.

```text
PC1 ↔ PC3
PC1 ↔ PC4
PC2 ↔ PC3
PC2 ↔ PC4
```

Expected:

```text
Connectivity: ✅
```

Because the inter-switch link is an access link in VLAN 10, it carries only VLAN 10 traffic.

---

## 🔄 3. Convert the Link to a Trunk

Configure Fa0/24 on both switches as an 802.1Q trunk and allow only VLAN 10.

```cisco
configure terminal

interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10

end
write memory
```

---

## 🧪 4. Re-Test Connectivity

Test the same hosts again:

```text
PC1 ↔ PC3
PC1 ↔ PC4
PC2 ↔ PC3
PC2 ↔ PC4
```

Expected:

```text
VLAN 10
SW1 ═══ TRUNK ═══ SW2

Connectivity: ✅
```

VLAN 10 continues to work because it is explicitly allowed on the trunk.

---

## 🧩 5. VLAN Extension Test

Create VLAN 20 on only one switch.

```cisco
configure terminal

vlan 20
 name USERS_B

end
```

First test VLAN 20 while the SW1-SW2 link is configured as an access link.

VLAN 20 cannot be extended across an access link configured for VLAN 10.

After converting the link to a trunk, VLAN 20 can be carried across the link only when it exists on both switches and is permitted on the trunk.

---

## 🔎 Key Verification Commands

```cisco
show interfaces trunk
show interfaces fa0/24 switchport
show cdp neighbors
```

---

## 🎯 Lab Objectives

* [x] Configure an inter-switch access link
* [x] Place the link in VLAN 10
* [x] Test cross-switch VLAN 10 connectivity
* [x] Convert the link to an 802.1Q trunk
* [x] Allow only VLAN 10 on the trunk
* [x] Re-test VLAN 10 connectivity
* [x] Demonstrate VLAN extension limitations of access links
* [x] Understand why trunks are used for future VLAN growth

---

## 🧠 6. Lab Notes

Answer:

> **If only one VLAN exists today, why would I still choose a trunk?**

Discuss:

* Future VLAN expansion
* Voice VLAN requirements
* Multiple VLANs across the same physical link
* Standard enterprise network design
* Avoiding future redesign of the inter-switch connection

---

### Lab Status

**Status:** 🟢 Completed
**Track:** CCNP Enterprise / Switching
**Focus:** Access Links • Trunking • 802.1Q • VLAN Extension • Inter-Switch Connectivity
