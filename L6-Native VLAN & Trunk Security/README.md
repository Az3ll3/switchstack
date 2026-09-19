# 🛡️ Switching L6: Native VLAN & Trunk Security

> enterprise switching lab focused on 802.1Q native VLAN behavior, tagged vs untagged trunk traffic, native VLAN mismatches, and trunk security.

---

## 🧩 Skills

> `802.1Q` • `Native VLAN` • `Tagged vs Untagged Traffic` • `Native VLAN Mismatch` • `VLAN Hopping` • `Trunk Security` • `Allowed VLANs` • `switchport nonegotiate` • `Cisco IOS` • `Switchport Verification`

---

## Lab Topology

![Lab Topology](LAB-TOPOLOGY.png)

---

## IP / VLAN Addressing

| **Device** | **Native VLAN** | **Data VLANs on Trunk** |
| ---------- | --------------: | ----------------------- |
| SW1        |            `99` | `10, 20, 99`            |
| SW2        |    `99` → `100` | `10, 20, 99`            |

> SW2 is intentionally changed to native VLAN `100` during the fault-injection phase.

---

## Lab Objectives

* Configure VLAN `99` as the native VLAN
* Verify VLAN 10 connectivity across the trunk
* Understand tagged vs. untagged 802.1Q traffic
* Create a native VLAN, observe the mismatch, and verify the CDP warning
* Understand the security implications of native VLANs
* Restore and verify the correct configuration

---

## Configuration

### SW1 & SW2: Common Trunk Configuration

```bash
configure terminal

vlan 10
 name MANAGEMENT
 exit

vlan 20
 name USERS
 exit

vlan 99
 name NATIVE_PARKING
 exit

interface fastEthernet 0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99

end
write memory
```

> Both switches now use VLAN `99` as the native VLAN, while VLANs `10, 20, 99` are allowed across the trunk.

### SW2: Inject Native VLAN Mismatch ⚠️

Keep SW1 on native VLAN `99`.

```bash
configure terminal

interface fastEthernet 0/24
 switchport trunk native vlan 100

end
```

Expected:

```text
%CDP-4-NATIVE_VLAN_MISMATCH
```

---

## 3. Understand Tagged vs. Untagged Traffic

```mermaid
flowchart TB

    V10["VLAN 10 Device"]
    V20["VLAN 20 Device"]
    V99["VLAN 99 Device<br>(Native VLAN)"]

    F10["Ethernet Frame<br>+ VLAN Tag 10"]
    F20["Ethernet Frame<br>+ VLAN Tag 20"]
    F99["Ethernet Frame<br>No VLAN Tag"]

    V10 --> F10
    V20 --> F20
    V99 --> F99

    F10 --> T["802.1Q Trunk"]
    F20 --> T
    F99 --> T

    style F10 fill:#4FC3F7,stroke:#0277BD,color:#000
    style F20 fill:#81C784,stroke:#2E7D32,color:#000
    style F99 fill:#FFD54F,stroke:#F57F17,stroke-width:4px,color:#000
```

**Key idea:** Data VLAN traffic is normally tagged. Traffic belonging to the native VLAN crosses the trunk without an 802.1Q tag.

---

## 4. Understand the Native VLAN Mismatch

```mermaid
flowchart LR

    subgraph SW1["Switch 1"]
        P1["Fa0/3<br/>Native VLAN 99"]
    end

    subgraph SW2["Switch 2"]
        P2["Fa0/3<br/>Native VLAN 100"]
    end

    T["802.1Q Trunk"]
    X["NATIVE VLAN MISMATCH"]
    C["Communication Broken for Untagged Traffic"]

    P1 <-->|"Untagged traffic affected"| T
    P2 <-->|"Untagged traffic affected"| T

    P1 -.-> X
    P2 -.-> X
    T -.-> C

    style P1 fill:#4FC3F7,color:#000,stroke:#0277BD,stroke-width:2px
    style P2 fill:#FF8A80,color:#000,stroke:#C62828,stroke-width:2px
    style T fill:#E0E0E0,color:#000,stroke:#d32f2f,stroke-width:2px,stroke-dasharray: 5 5
    style X fill:#FFD54F,color:#000,stroke:#F57F17,stroke-width:3px
    style C fill:#ffebee,color:#000,stroke:#d32f2f,stroke-width:3px
```

> A native VLAN mismatch affects untagged traffic. Tagged VLAN 10 frames remain VLAN 10; they are not converted into the native VLAN.

This is why the native VLAN must match on both ends of the trunk.

---

## 🔎 Verification Commands

```bash
show interfaces fa0/24 trunk
```

```bash
show interfaces fa0/24 switchport
```

```bash
show logging | include NATIVE
```

After fixing SW2:

```bash
configure terminal
interface fastEthernet 0/24
 switchport trunk native vlan 99
end
write memory
```

---

## 🧩 Key Concepts Demonstrated

```mermaid
flowchart TD
    A["802.1Q Trunk"]

    A --> B["Tagged"]
    A --> C["Untagged"]

    B --> D["VLAN 10"]
    B --> E["VLAN 20"]

    C --> F["Native VLAN 99"]

    style A fill:#1976d2,color:#fff,stroke:#0d47a1
    style B fill:#42a5f5,color:#fff
    style C fill:#ffb74d,color:#000
   
```

> **Native VLAN security:** Use a dedicated native VLAN that is not assigned to normal end hosts, keep the native VLAN consistent on both trunk ends, and restrict the VLANs allowed across the trunk. This reduces exposure to unintended untagged traffic and VLAN-hopping techniques.
