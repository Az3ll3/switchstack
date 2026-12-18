# SVI Administratively Down

[← Back to main README](../README.md)

---

## Fault Summary

`interface Vlan20` on **DS1** was left `shutdown`. DS1 was supposed to be the VRRP master for VLAN 20.

## Effect on the Topology

- VRRP **group 2 sat in `Init`** on DS1 because its SVI was down
- **DS2 carried VLAN 20** instead, so the traffic engineering split collapsed onto one switch
- Everything still worked, which hid the fault: redundancy covered for it, but load sharing was gone

---

## Evidence

| Broken: group 2 in Init, DS2 Master for VLAN 20 | Fixed: DS1 retakes Master |
| :---: | :---: |
| ![Broken](../Faults-evidence/VRRP-MASTER-ISSUE.png) | ![Fixed](../Faults-evidence/VRRP-MASTER-FIX.png) |

---

## Fix

```bash
DS1(config)# interface Vlan20
DS1(config-if)# no shutdown

! Verify
DS1# show vrrp brief
```

After `no shutdown`, DS1 retook Master only after the **60 s preempt delay** (measured **60.25 s**). That delay is by design, so the switch doesn't take over before its routing and tables are ready.
