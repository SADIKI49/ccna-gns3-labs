# Lab 01 — Redundant Campus LAN (VLAN, Rapid-PVST+, LACP, Port Security, HSRP v2)

Campus LAN topology built in **GNS3** with **Cisco IOSv** routers (`R1`, `R2`) and **Cisco IOSvL2** switches (`SW1`, `SW2`, `SW3`) running under KVM.

## Objectives

- Segment 6 end hosts across 3 VLANs (`10`, `20`, `30`) over pruned `802.1Q` trunks (`allowed vlan 10,20,30`).
- Prevent Layer 2 loops with **Rapid-PVST+** (`SW2` as primary Root Bridge, `SW1` as secondary).
- Harden access ports (`Gi0/1`–`Gi0/3` on `SW2` and `SW3`) using **PortFast**, **BPDU Guard**, and **Port Security** (`maximum 1`, `mac-address sticky`, `violation shutdown`).
- Bundle 2 parallel links between `SW2` and `SW3` (`Gi1/1`–`Gi1/2`) using **LACP EtherChannel** (`Port-channel1`).
- Provide per-VLAN default gateway redundancy using **HSRP v2** (`R1` Active with `preempt`, `R2` Standby).

## Topology

![GNS3 Topology](topologie.png.png)
## Network Configuration Evidence

### HSRP Configuration - R1
![HSRP R1](hsrp-R1.png.png)

### HSRP Configuration - R2
![HSRP R2](hsrp-R2.png.png)

### LACP EtherChannel
![LACP EtherChannel](lacp-po1.png.png)

### Port Security Configuration
![Port Security](port-security.png.png)

### Spanning Tree Protocol
![STP VLAN 10](stp-vlan10.png.png)

## IP Addressing Plan

| VLAN | Name | Subnet | HSRP Virtual IP | `R1` (Active, prio 110) | `R2` (Standby, prio 100) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | IT | `192.168.10.0/24` | `192.168.10.254` | `192.168.10.1` | `192.168.10.2` |
| 20 | RH | `192.168.20.0/24` | `192.168.20.254` | `192.168.20.1` | `192.168.20.2` |
| 30 | MANAGEMENT | `192.168.30.0/24` | `192.168.30.254` | `192.168.30.1` | `192.168.30.2` |

## Verification Summary

- `show spanning-tree vlan 10`: `SW2` elected Root Bridge, `Po1` in `Root / FWD` (cost `3`) on `SW3`, host ports in `P2p Edge`.
- `show etherchannel summary`: `Po1(SU)` using `LACP` with `Gi1/1(P)` and `Gi1/2(P)`.
- `show interfaces trunk`: `802.1q` encapsulation carrying only VLANs `10,20,30`.
- `show port-security`: 1 sticky MAC address enforced per access port and `err-disabled` shutdown verified on violation.
- `show standby brief`: groups `10`, `20`, and `30` in `Active` (`P`) on `R1` and `Standby` on `R2`.

## Testing & Verification Evidence

### HSRP Failover and Failback
R1 and R2 gateway redundancy was tested. R2 successfully became Active when R1 went down, and R1 regained the Active role after restoration.

![HSRP Failover](evidence/hsrp-failover.png)

![HSRP Failback](evidence/hsrp-failback.png)

### EtherChannel Failover
Connectivity was verified after shutting down one EtherChannel member.

![EtherChannel Failover](evidence/etherchannel-failover.png)

### Port Security Violation
A new PC with a different MAC address was connected to a secured access port. The violation was detected and the port entered err-disabled state.

![Port Security Violation](evidence/port-security-violation.png)

![Port Security Status](evidence/port-security-status.png)
