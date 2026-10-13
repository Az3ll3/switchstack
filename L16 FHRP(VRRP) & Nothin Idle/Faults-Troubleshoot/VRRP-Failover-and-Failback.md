# VRRP Failover and Failback Test

[← Back to main README](../README.md)

---

## Fault Summary

I **failed DS1 on purpose** to prove the design survives a device loss and recovers cleanly.

## Effect on the Topology

- **Failover:** DS2 took over as VRRP Master, with **2 pings lost**
- **Failback:** DS1 took Master back after the preempt delay, with **2 pings lost**
- Traffic kept flowing through both events, so redundancy works in both directions

---

## Evidence

| Failover: DS1 down, DS2 Master | Failback: DS1 back, Master restored |
| :---: | :---: |
| ![Failover](../Faults-evidence/Redundancy.png) | ![Failback](../Faults-evidence/TRAFFIC-FLOW.png) |

---

## Test flow

```bash
! Continuous ping from a VPC in VLAN 20
VPC> ping 10.0.20.1 -t

! Fail DS1
DS1(config)# interface [Gi0/0]
DS1(config-if)# shutdown

! Verify DS2 took over
DS2# show vrrp brief

! Restore DS1 and watch it preempt after the delay
DS1(config-if)# no shutdown
DS1# show vrrp brief
```
