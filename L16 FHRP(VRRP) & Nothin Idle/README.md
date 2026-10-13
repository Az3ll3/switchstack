# L16: VRRP drills

>Built, broken, and fixed on EVE-NG. Every VLAN has a primary path and a backup path, and no link or device sits idle. Dual-Gateway Campus Network: MSTP + VRRP + DHCP Traffic Engineering

## Objective

Design a campus network where traffic is deliberately split across both distribution switches instead of leaving one idle as a standby. VLAN 20 and VLAN 30 each get their own primary path, and each fails over to the other path if something dies.

## Topology

- EVE-NG project file: [`topology/L16-VRRP.unl`](L16-VRRP.unl)
![topology](LAB-TOPOLOGY.png)

---

## Technologies & Skills

>**Protocols & Features**
`MSTP` · `VRRP` · `DHCP` · `EtherChannel` · `802.1Q Trunking` · `Native VLAN` · `VLAN Pruning` · `Inter-VLAN Routing` · `STP Root & Priority Tuning` · `VRRP Preemption`

---

>**Platform & Tooling**
`Cisco IOL` · `EVE-NG` · `Cisco CLI` · `Git / GitHub` · `Markdown Documentation`

---

>**Engineering Skills**
`Traffic Engineering` · `Load Sharing` · `Full Resource Utilization` · `High Availability` · `Redundancy & Fast Failover` · `L2/L3 Path Alignment` · `Fault Injection` · `Troubleshooting` · `Network Design & Documentation`

---

## Skills demonstrated

- **Traffic engineering:** each VLAN's gateway and STP root are on the same switch, so VLAN traffic does not cross the interlink.
- **Load sharing:** VLAN 20 and VLAN 30 are split across D-SW3 and D-SW4, and both switches are active.
- **Resource utilization:** both distribution switches forward traffic; no uplink sits idle.
- **Redundancy:** VRRP failover, DHCP scope survival and STP reconvergence were tested.
- **Fault analysis:** faults injected, diagnosed from CLI output and fixed, documented in [`faults/`](Faults-Troubleshoot).

---

## Traffic engineering

| Mechanism | Setting | Purpose |
| --- | --- | --- |
| MSTP | I1 (VLAN 20) root D-SW3, I2 (VLAN 30) root D-SW4 | Each VLAN uses one uplink path |
| VRRP | Group 2 (VLAN 20) Master D-SW3, group 3 (VLAN 30) Master D-SW4 | Gateway on the same switch as the STP root |
| DHCP | Split scope, D-SW3 hands out lower half, D-SW4 upper half | Both switches serve clients |
| Link optimization | Routed uplinks to core, interlink only carries cross-traffic | Keeps Po12 light |

---

## IP addressing

| VLAN | Subnet | D-SW3 SVI | D-SW4 SVI | VIP | Master |
| --- | --- | --- | --- | --- | --- |
| 20 | 192.168.10.0/26 | .2 | .3 | .1 | D-SW3 |
| 30 | 192.168.10.64/26 | .66 | .67 | .65 | D-SW4 |
| 10 | 192.168.10.128/27 | .130 | .131 | none | D-SW3 |

Core links: `192.168.10.240/30` (C-SW to D-SW3) and `192.168.10.244/30` (C-SW to D-SW4).

---

## Faults

Two real bugs found while building this network, and one failure test I injected and measured. Each link opens the full write-up with evidence and the fix.

| Fault | Type | Summary |
| --- | --- | --- |
| [DHCP silent drop (option 82)](Faults-Troubleshoot/DHCP-Silent-Drop.md) | Real bug | VPCs got no DHCP offer because snooping on the access switches added option 82, which the IOS DHCP server dropped silently. Fixed with `no ip dhcp snooping information option`. |
| [SVI administratively down](Faults-Troubleshoot/SVI-Administratively-Down.md) | Real bug | DS1's Vlan20 was shut, so VRRP group 2 sat in Init and DS2 carried VLAN 20. After `no shutdown`, DS1 retook Master after the 60 s preempt delay (measured 60.25 s). |
| [VRRP failover and failback](Faults-Troubleshoot/VRRP-Failover-and-Failback.md) | Injected test | Failed DS1 on purpose. DS2 took over as Master with 2 pings lost, and DS1 took it back after the preempt delay with 2 pings lost. |
