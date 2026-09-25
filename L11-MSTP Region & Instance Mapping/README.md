# Switching L11: MSTP Region & Instance Mapping

> Built one MST region on four switches, mapped six VLANs into two instances, placed a Root per instance, then broke the region with a revision mismatch.

## Skills

> `MSTP` • `MST Region` • `VLAN-to-Instance Map` • `Per-Instance Root` • `Region Digest` • `Boundary Port`

## Topology

![Lab Topology](./LAB-TOPOLOGY.png)

![MST instance map](./MST-INSTANCE-CUSTOMIZATION-DIAGRAM.png)

Name, revision, and VLAN map must match on every switch. That triple is the region digest. One mismatch and that switch leaves the region.

## What I Demonstrated

- Configured the same MST region on SW1-SW4
- Mapped VLANs into MSTI 1 and MSTI 2 so six VLANs share two trees
- Set SW1 as MSTI 1 Root, SW2 as MSTI 2 Root, SW3 as MSTI 0 Root
- Verified VLAN 10/40 follow instance 1 and VLAN 20/30/50 follow instance 2
- Changed SW4 revision to `11` and watched it become an MST boundary

## Configuration (by role)

### All switches: region

```cisco
configure terminal
spanning-tree mode mst
spanning-tree mst configuration
 name SWITCHSTACK
 revision 3
 instance 1 vlan 10,40
 instance 2 vlan 20,30,50
exit
end
write memory
```

### SW1: MSTI 1 Root

```cisco
configure terminal
spanning-tree mst 1 priority 4096
spanning-tree mst 2 priority 8192
end
```

### SW2: MSTI 2 Root

```cisco
configure terminal
spanning-tree mst 2 priority 4096
spanning-tree mst 1 priority 8192
end
```

### SW3: MSTI 0 Root

```cisco
configure terminal
spanning-tree mst 0 priority 4096
end
```

## Verification

```cisco
show spanning-tree mst configuration
show spanning-tree mst 0
show spanning-tree mst 1
show spanning-tree mst 2
show spanning-tree root
```

## Fault case

**Inject:** on SW4, `revision 11` inside `spanning-tree mst configuration`

**Observe:** SW4 digest no longer matches. It sits outside the region. Links to SW1/SW3 become MST boundary ports. Internal instance load-sharing stops on that switch

**Fix:** restore `revision 3`. Re-check `show spanning-tree mst configuration` until the digest matches everywhere.

```mermaid
flowchart TD
    R["Region digest"]
    R --> N["name SWITCHSTACK"]
    R --> V["revision 3"]
    R --> M["VLAN map I1=10,40  I2=20,30,50"]
    M --> OK["Same digest = one region"]
    M --> BAD["SW4 revision 11"]
    BAD --> B["Boundary"]

    style OK fill:#81C784,stroke:#2E7D32,color:#000
    style B fill:#FF8A80,stroke:#C62828,color:#000
    style R fill:#1976d2,color:#fff,stroke:#0d47a1
```

## Takeaway

MSTP is a region plus a few instances. Six VLANs ride two trees. I keep name, revision, and VLAN map identical, then place Roots per instance so different VLAN groups use different active paths. A single revision typo splits the fabric at the boundary.

## EVE-NG

This topology is built on EVE-NG.Topology file: `L10-MSTP.unl`
Open the topology file in EVE-NG to inspect the topology.
