#  Switching L2: VLAN Segmentation & Broadcast Domains

> enterprise switching lab focused on VLAN segmentation, access ports, broadcast domains, MAC address learning, and 802.1Q tagging behavior.

---

## 🗺️ Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

---

## IP Addressing Plan

| Device | Interface | VLAN | IP Address        |
| ------ | --------- | ---: | ----------------- |
| PC1    | NIC       |   10 | `192.168.10.1/24` |
| PC4    | NIC       |   10 | `192.168.10.2/24` |
| PC2    | NIC       |   20 | `192.168.10.3/24` |
| PC5    | NIC       |   20 | `192.168.10.4/24` |
| PC3    | NIC       |   30 | `192.168.10.5/24` |
| PC6    | NIC       |   30 | `192.168.10.6/24` |

**Network:** `192.168.10.0/24`

---

## 🏷️ VLAN Plan

| VLAN ID | VLAN Name | Purpose   |
| ------: | --------- | --------- |
|      10 | `USERS_A` | PC1 + PC4 |
|      20 | `USERS_B` | PC2 + PC5 |
|      30 | `USERS_C` | PC3 + PC6 |

---

## 1. Create VLANs

```cisco
enable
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

---

## 2. Assign Access Ports

Assign PC1/PC4 to VLAN 10, PC2/PC5 to VLAN 20, and PC3/PC6 to VLAN 30.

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

---

## 3. Verification

### Check VLANs

```cisco
show vlan brief
```

Expected VLAN assignments:

```text
VLAN 10 → Fa0/1, Fa0/4
VLAN 20 → Fa0/2, Fa0/5
VLAN 30 → Fa0/3, Fa0/6
```

### Check MAC Address Table

```cisco
show mac address-table
```

### Check Access Port Configuration

```cisco
show interfaces fa0/1 switchport
```

---

## 4. Connectivity Tests

### Same-VLAN Connectivity

From PC1, test connectivity to PC4:

```bash
ping 192.168.10.2
```

Expected:

```text
PC1 ──> PC4  ✅
```

Both hosts belong to VLAN 10 and can communicate at Layer 2.

### Inter-VLAN Connectivity

From PC1, test connectivity to PC2:

```bash
ping 192.168.10.3
```

Expected:

```text
PC1 ────> PC2  ❌
```

PC1 and PC2 belong to different VLANs and no Layer 3 routing is configured.

### Broadcast Test

From PC1, send a VLAN 10 broadcast:

```bash
ping 192.168.10.255
```

Use a packet capture to observe the broadcast.

Expected:

```text
PC1 ──> VLAN 10 Broadcast ──> PC4  ✅
                         └──> VLAN 20  ❌
                         └──> VLAN 30  ❌
```

Only hosts within the same VLAN receive the Layer 2 broadcast.

---

## 🔎 Key Verification Commands

```cisco
show vlan brief
show mac address-table
show interfaces fa0/1 switchport
```

---

## 🎯 Lab Objectives

* [x] Create VLANs 10, 20, and 30
* [x] Configure access ports
* [x] Assign endpoints to VLANs
* [x] Test same-VLAN connectivity
* [x] Test inter-VLAN isolation
* [x] Observe broadcast-domain boundaries
* [x] Verify MAC address learning
* [x] Understand access-port 802.1Q tagging behavior

---

## 🧠 5. Lab Notes

Explain:

* Why PC1 and PC4 can communicate while PC1 and PC2 cannot.
* How VLANs create separate broadcast domains.
* Why the broadcast from PC1 remains within VLAN 10.
* Why end hosts do not see an 802.1Q tag when connected through an access port.

---

### Lab Status

**Status:** 🟢 Completed
**Track:** CCNP ENCOR / Switching
**Focus:** VLANs • Segmentation • Access Ports • Broadcast Domains • MAC Learning • 802.1Q
