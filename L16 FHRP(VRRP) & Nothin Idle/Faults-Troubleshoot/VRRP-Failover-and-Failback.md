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

<table>
  <tr>
    <td align="center"><img src="../Faults-evidence/Redundancy.png" width="450"></td>
    <td align="center"><img src="../Faults-evidence/TRAFFIC-FLOW.png" width="450"></td>
  </tr>
  <tr>
    <td align="center"><b>Failover</b><br>DS1 down, DS2 Master</td>
    <td align="center"><b>Failback</b><br>DS1 back, Master restored</td>
  </tr>
</table>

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
