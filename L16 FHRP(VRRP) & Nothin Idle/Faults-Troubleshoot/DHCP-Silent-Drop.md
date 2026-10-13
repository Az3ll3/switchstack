# DHCP Silent Drop (Option 82)

[← Back to main README](../README.md)

---

## Fault Summary

DHCP snooping on the access switches inserted **option 82** into client requests. The IOS DHCP server **dropped them silently**: no error, no log, nothing.

## Effect on the Topology

- VPCs got **no DHCP offer** and stayed without an IP address
- VLANs, trunks, and VRRP were all healthy, so nothing looked broken at L2/L3
- The server never answered, so the failure was invisible from the client side

---

## Problem identification

![Problem identification](../Faults-evidence/DHCP-PROBLEM-IDENTIFY.png)

---

## Evidence

| Broken: no DHCP offer reaches the VPC | Fixed: VPC gets its lease |
| :---: | :---: |
| ![Broken](../Faults-evidence/DHCP-ISSUE.png) | ![Fixed](../Faults-evidence/DHCP-FIX.png) |

---

## Fix

```bash
! On the access switches, stop inserting option 82
AS2(config)# no ip dhcp snooping information option
AS1(config)# no ip dhcp snooping information option

! Verify from the VPC
VPC> ip dhcp
```
