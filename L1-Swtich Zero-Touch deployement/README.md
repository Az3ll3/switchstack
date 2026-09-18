# 🔀 Switching L1: SW1 Management & VLAN Baseline

> enterprise switching lab focused on switch initialization, VLANs, management SVI, access ports, and basic SSH configuration.

---

## 🗺️ Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

---

## 📋 IP Addressing Plan

| Device | Interface | VLAN | IP Address | Subnet Mask | Purpose |
| --- | --- | ---: | --- | --- | --- |
| SW1 | VLAN 10 (SVI) | 10 | `192.168.10.1` | `255.255.255.0` | Management |
| PC1 | NIC | 10 | `192.168.10.101` | `255.255.255.0` | Test Host |
| PC2 | NIC | 10 | `192.168.10.102` | `255.255.255.0` | Test Host |
| PC3 | NIC | 10 | `192.168.10.103` | `255.255.255.0` | Test Host |

**Default Gateway:** `192.168.10.254`

---

## 🏷️ VLAN Plan

| VLAN ID | VLAN Name | Purpose |
| ---: | --- | --- |
| 10 | `MANAGEMENT` | Switch management + lab PCs |
| 20 | `USERS` | User endpoints |
| 30 | `VOICE` | Voice/VoIP endpoints |

---

## 1. Wipe SW1

Erase the startup configuration and VLAN database.

```cisco
enable
write erase
delete /force vlan.dat
reload
```

After reload, verify that the switch has returned to its default state.

---

## 2. Baseline Configuration

```cisco
enable
configure terminal

hostname SW1

enable secret Cisco12345
service password-encryption
no ip domain-lookup

!
line console 0
 logging synchronous
 exec-timeout 10 0

!
line vty 0 15
 login local
 transport input ssh

!
username admin secret Cisco12345

!
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

!
ip default-gateway 192.168.10.254

!
vlan 10
 name MANAGEMENT

vlan 20
 name USERS

vlan 30
 name VOICE

end
write memory
```

---

## 🔌 3. Assign Access Ports

Assign the ports connected to PC1, PC2, and PC3 to VLAN 10.

```cisco
configure terminal

interface range fastEthernet 0/1 - 3
 switchport mode access
 switchport access vlan 10

end
write memory
```

---

## 🧪 4. Verification

### Check Startup Configuration

```cisco
show startup-config
```

### Check Running Configuration

```cisco
show running-config
```

### Check VLANs

```cisco
show vlan brief
```

Expected VLANs:

```text
10   MANAGEMENT
20   USERS
30   VOICE
```

### Check SVI Status

```cisco
show ip interface brief
```

Expected:

```text
Interface              IP-Address      Status      Protocol
Vlan10                 192.168.10.1    up          up
```

### Check Interface Status

```cisco
show interfaces status
```

---

## 📡 5. Connectivity Tests

From each PC, test reachability to the management SVI:

```bash
ping 192.168.10.1
```

Expected result:

```text
PC1: ping ──> SW1 VLAN10 SVI  ✅
PC2: ping ──> SW1 VLAN10 SVI  ✅
PC3: ping ──> SW1 VLAN10 SVI  ✅
```

---

## 🎯 Lab Objectives

- [x] Reset SW1 to factory-default state
- [x] Erase startup configuration
- [x] Delete VLAN database
- [x] Configure hostname
- [x] Configure local authentication
- [x] Configure SSH VTY access
- [x] Configure management SVI
- [x] Create VLANs 10, 20, and 30
- [x] Assign PCs to VLAN 10
- [x] Verify VLAN and interface status
- [x] Test PC-to-switch connectivity

---

## 🔎 Key Verification Commands

```cisco
show startup-config
show running-config
show vlan brief
show ip interface brief
show interfaces status
```

---

### Lab Status

**Status:** 🟢 Completed  
**Track:** CCNP ENCOR / Switching  
**Focus:** VLANs • SVI • Management • Access Ports • SSH • Verification
