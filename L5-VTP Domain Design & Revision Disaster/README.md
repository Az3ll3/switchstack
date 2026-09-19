# 🔄 Switching L5: VTP Operations & Revision Disaster

> enterprise switching lab focused on VTP server/client/transparent modes, VLAN propagation, revision numbers, and the classic VTP revision-number disaster scenario.

## 🧩Skills

> VTP • VTP Server/Client/Transparent • VLAN Propagation • VTP Revision Numbers • 802.1Q • Static Trunking • DTP Independence • VLAN Database Management • VTP Disaster Recovery • Switch Verification*

---

## Lab Topology

![Lab Topology](./LAB-TOPOLOGY.png)

---

## IP / VTP Addressing

| Device | VTP Mode    |
| ------ | ----------- |
| SW1    | Server      |
| SW2    | Client      |
| SW3    | Transparent |

**VTP Domain:** `SWITCHSTACK`
**VTP Password:** `cisco123`
**VTP Version:** `2`
**Management VLAN:** `10`

---

## 🎯 Lab Objectives

* Configured SW1 as a VTP Server.
* Configured SW2 as a VTP Client.
* Configured SW3 as a VTP Transparent switch.
* Built a chain using static 802.1Q trunks.
* Created VLANs on the VTP Server.
* Verified VLAN propagation to the VTP Client.
* Verified that VLANs are not automatically created in the Transparent switch's local database.
* Tracked VTP configuration revision numbers.
* Simulated a VTP revision-number disaster.
* Understand why a higher revision number can overwrite the VLAN database.

---

## Configuration

## Common configs

```bash
configure terminal

vtp domain SWITCHSTACK
vtp password cisco123
vtp version 2
```

## SW1: VTP Server

```bash
vtp mode SERVER

vlan 10
 name MANAGEMENT

interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate

end
```

---

## SW2: VTP Client

```bash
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

---

## SW3: VTP Transparent

```bash
vtp mode TRANSPARENT

interface fastEthernet 0/23
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate

end
```

---

## Lab Tasks

### 1. Build the VTP Domain

Connect:

```text
SW1 (Server) ─── SW2 (Client) ─── SW3 (Transparent)
```

Use static trunks on all inter-switch links.

---

### 2. Create VLANs on SW1

On **SW1 only**, create:

```bash
vlan 20
vlan 30
vlan 40
vlan 50
```

Verify that:

* SW1 contains VLANs `10,20,30,40,50`
* SW2 automatically learns VLANs `20,30,40,50`
* SW3 does **not** automatically add these VLANs to its local VLAN database

---

### 3. Track VTP Revision Numbers

After every VLAN database change, record:

```bash
show vtp status
```

Pay attention to:

```text
Configuration Revision
```

---

### 4. Verify VLAN Databases

Run:

```bash
show vlan brief
```

Compare the VLAN databases on all three switches.

* Which VLANs exist on SW1?
* Which VLANs exist on SW2?
* Which VLANs exist on SW3?
* Why does Transparent mode behave differently?

---

## 🔍 Verification Commands

### VTP Status

```bash
show vtp status
```

Check:

* VTP domain
* VTP mode
* VTP version
* Configuration revision
* Number of existing VLANs

### VLAN Database

```bash
show vlan brief
```

### Trunk Status

```bash
show interfaces trunk
```

---

##  VTP DISASTER SCENARIO

Use a **spare switch** as the rogue VTP client.

The objective is to demonstrate why the VTP configuration revision number matters.

### Scenario

1. Prepare the spare switch.
2. Configure the same:

   * VTP domain
   * VTP password
   * VTP version
   * VTP client mode
3. Give the spare switch a **higher VTP revision number**.
4. Ensure its VLAN database is empty.
5. Connect it to the existing VTP domain.

### Observe

Once the rogue switch joins the domain, observe the VLAN database on the legitimate switches.

Check:

```bash
show vtp status
show vlan brief
```

---

## 🧠 Why the Disaster Happens

VTP uses the **configuration revision number** to determine which VLAN database information is newer.

The important sequence is:

```text
Rogue Switch
     │
     │ Higher Revision Number
     ▼
Existing VTP Domain
     │
     │ VLAN information considered newer
     ▼
VLAN Database Updated
```

---

## 🧩 Key Concepts Demonstrated

```text
VTP Server
    │
    │ VLAN advertisements
    ▼
VTP Client
    │
    │ VTP advertisements forwarded
    ▼
VTP Transparent
```

### Core takeaway

> **VTP revision number represents the version of the VLAN database, not the number of VLANs.**

---
