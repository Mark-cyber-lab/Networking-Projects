# Small Branch Office Redundancy & Security

**Cisco Packet Tracer | Network design, configuration and troubleshooting project**

Prepared by: Mark Nelson A. Delavin

## Summary

Designed, built and verified a resilient, segmented small branch office network in Cisco Packet Tracer (`Small Branch Office Redundancy & Security.pkt`). The architecture provides gateway redundancy with HSRP, Layer 2 loop prevention and link aggregation with Rapid-PVST+ and LACP EtherChannel, outbound internet access via dynamic PAT, public web hosting via static NAT, inter-VLAN traffic isolation via extended ACLs, and access-layer port security. Every failover scenario and security rule was verified against the final saved configuration.

## Skills Demonstrated

- **First-hop redundancy:** HSRP across four VLANs with active/standby priorities, preemption, and WAN interface tracking
- **Layer 2 resilience & switching:** Rapid-PVST+ root bridge tuning, LACP EtherChannel (`Po1`), 802.1Q trunks, and black-hole VLAN 999
- **Network Address Translation:** Non-overlapping dynamic NAT overload pools per router and static 1:1 NAT for public web hosting
- **Traffic filtering:** Stateful/reflexive-style extended ACLs (`established`, `echo-reply`) on router subinterfaces and WAN links
- **Access-layer hardening:** Sticky port-security (`shutdown` and `restrict` modes), PortFast, BPDU Guard, and DTP suppression (`nonegotiate`)
- **Troubleshooting:** Diagnosing HSRP split-brain conditions, trunk VLAN mismatches, and pre/post-NAT ACL order of operations

## Project Goals

- Survive primary router (R1) or WAN link failure without dropping client sessions using HSRP
- Survive core switch link failure using LACP EtherChannel and Rapid-PVST+
- Provide internet access to internal users via dynamic NAT pools and publish `WEB-SRV` via static NAT
- Enforce granular segmentation: Admin reaches Sales/Servers/Mgmt (SSH/ICMP); Sales reaches `WEB-SRV` (HTTP/HTTPS/ICMP) only; Servers cannot initiate inward connections; outside hosts reach port 80 on `203.0.113.10` only
- Lock down switch access ports against rogue MAC addresses and unauthorized switches

## Network Design

![Network Topology](../Screenshots/Topology.png)

### Devices

| Layer / Zone | Devices | Model & Role |
| --- | --- | --- |
| External / WAN | ISP, Internet-PC, SW-WAN | ISP (2911), external test PC, SW-WAN (2960) bridging WAN |
| Gateway / Routing | R1, R2 | 2911 routers (HSRP Active/Standby, NAT, extended ACLs) |
| Core / Distribution | CORE1, CORE2 | 2960-24TT switches (STP Root/Secondary, LACP EtherChannel) |
| Access | SW-ADMIN, SW-SALES, SW-SERVER | 2960 access switches |
| End Hosts | PC-A1, PC-A2, PC-S1, PC-S2, WEB-SRV | Department workstations and internal web server |

### Connections

| Link | From | To | Type / Subnet |
| --- | --- | --- | --- |
| ISP external host | Internet-PC | ISP Gi0/1 | Access (`8.8.8.0/24`) |
| ISP WAN uplink | ISP Gi0/0 | SW-WAN Fa0/1 | Access (`203.0.113.1/28`) |
| R1 WAN link | R1 Gi0/0 | SW-WAN Fa0/2 | Access (`203.0.113.2/28`) |
| R2 WAN link | R2 Gi0/0 | SW-WAN Fa0/3 | Access (`203.0.113.3/28`) |
| R1 LAN trunk | R1 Gi0/1 | CORE1 Gi0/1 | 802.1Q Trunk (VLANs 10, 20, 30, 99) |
| R2 LAN trunk | R2 Gi0/1 | CORE2 Gi0/1 | 802.1Q Trunk (VLANs 10, 20, 30, 99) |
| Core interconnect | CORE1 Fa0/23–24 | CORE2 Fa0/23–24 | LACP EtherChannel (`Po1`) Trunk |
| Admin switch uplink | SW-ADMIN Gi0/1 | CORE1 Fa0/1 | 802.1Q Trunk (VLANs 10, 99) |
| Sales switch uplink | SW-SALES Gi0/1 | CORE1 Fa0/2 | 802.1Q Trunk (VLANs 20, 99) |
| Server switch uplink | SW-SERVER Gi0/1 | CORE1 Fa0/3 | 802.1Q Trunk (VLANs 30, 99) |
| Admin PCs | PC-A1, PC-A2 | SW-ADMIN Fa0/2–3 | Access VLAN 10 |
| Sales PCs | PC-S1, PC-S2 | SW-SALES Fa0/2–3 | Access VLAN 20 |
| Web Server | WEB-SRV | SW-SERVER Fa0/2 | Access VLAN 30 |

### Addressing

| Department / Zone | VLAN | Subnet | HSRP VIP | R1 IP | R2 IP |
| --- | --- | --- | --- | --- | --- |
| Admin | 10 | 192.168.10.0/24 | 192.168.10.1 | .2 | .3 |
| Sales | 20 | 192.168.20.0/24 | 192.168.20.1 | .2 | .3 |
| Server Room | 30 | 192.168.30.0/24 | 192.168.30.1 | .2 | .3 |
| Management / Native | 99 | 192.168.99.0/24 | 192.168.99.1 | .2 | .3 |
| Void (Unused ports) | 999 | None | None | – | – |
| WAN | – | 203.0.113.0/28 | – | .2 | .3 |

**End Hosts & Switch Management:**
- **ISP Gateway:** `203.0.113.1` | **Static NAT Public IP (`WEB-SRV`):** `203.0.113.10`
- **End Devices:** PC-A1 (`192.168.10.11`), PC-A2 (`192.168.10.12`), PC-S1 (`192.168.20.11`), PC-S2 (`192.168.20.12`), WEB-SRV (`192.168.30.10`).
- **Switch SVIs (VLAN 99):** `192.168.99.11` through `192.168.99.15` (default gateway `192.168.99.1`).

## Implementation

### 1. Switching, EtherChannel, and Spanning Tree

All switches use Rapid-PVST+, native VLAN 99 on trunks, and VLAN 999 for shut-down unused ports. `CORE1` is configured as the primary STP root (`24576`) and `CORE2` as secondary (`28672`), joined by an LACP EtherChannel (`Po1`).

```
! VLANs (all switches)
vlan 10
 name ADMIN
vlan 20
 name SALES
vlan 30
 name SERVER-ROOM
vlan 99
 name MANAGEMENT
vlan 999
 name VOID

! Spanning Tree priorities
! CORE1
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,99 priority 24576
! CORE2
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,99 priority 28672

! LACP EtherChannel (CORE1 and CORE2)
interface range FastEthernet0/23 - 24
 channel-protocol lacp
 channel-group 1 mode active
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99

! CORE1 trunks to access switches & R1
interface FastEthernet0/1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
 switchport mode trunk
interface FastEthernet0/2
 switchport trunk native vlan 99
 switchport trunk allowed vlan 20,99
 switchport mode trunk
interface FastEthernet0/3
 switchport trunk native vlan 99
 switchport trunk allowed vlan 30,99
 switchport mode trunk
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
```

### 2. Access-layer port security

Access ports enforce sticky MAC learning, PortFast, BPDU Guard, and `nonegotiate`. Admin and Server ports shut down on violation (`max 2` and `max 1`), whereas Sales ports use `restrict` mode (`max 2`).

```
! SW-ADMIN (Fa0/2-3, VLAN 10, default violation shutdown)
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable

! SW-SALES (Fa0/2-3, VLAN 20, violation restrict)
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 20
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable

! SW-SERVER (Fa0/2, VLAN 30, default max 1 & violation shutdown)
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 30
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### 3. Router subinterfaces and HSRP (R1, R2)

R1 is configured with priority `105`, preemption, and WAN interface tracking (`standby <group> track GigabitEthernet0/0`). If R1's WAN link fails, its priority drops by 10 (to `95`), allowing R2 (default priority `100`) to take over seamlessly.

```
! R1 (R2 uses .3 addresses, omits priority and track lines)
interface GigabitEthernet0/1
 ip nat inside
 no shutdown

interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.0
 ip nat inside
 ip access-group ADMIN-ACL in
 standby 10 ip 192.168.10.1
 standby 10 priority 105
 standby 10 preempt
 standby 10 track GigabitEthernet0/0

interface GigabitEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.2 255.255.255.0
 ip nat inside
 ip access-group SALES-ACL in
 standby 20 ip 192.168.20.1
 standby 20 priority 105
 standby 20 preempt
 standby 20 track GigabitEthernet0/0

interface GigabitEthernet0/1.30
 encapsulation dot1Q 30
 ip address 192.168.30.2 255.255.255.0
 ip nat inside
 ip access-group SERVER-ACL in
 standby 30 ip 192.168.30.1
 standby 30 priority 105
 standby 30 preempt
 standby 30 track GigabitEthernet0/0

interface GigabitEthernet0/1.99
 encapsulation dot1Q 99 native
 ip address 192.168.99.2 255.255.255.0
 standby 99 ip 192.168.99.1
 standby 99 priority 105
 standby 99 preempt
 standby 99 track GigabitEthernet0/0
```

### 4. WAN routing and NAT (R1, R2)

Both routers use non-overlapping dynamic NAT overload pools for Admin and Sales (`ACL 1`) while sharing the identical static NAT entry (`203.0.113.10`) so `WEB-SRV` remains reachable across router failover.

```
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.240
 ip nat outside
 ip access-group OUTSIDE-ACL in
 no shutdown

ip route 0.0.0.0 0.0.0.0 203.0.113.1

access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
ip nat inside source static 192.168.30.10 203.0.113.10

! R1 dynamic pool
ip nat pool POOL1 203.0.113.8 203.0.113.9 netmask 255.255.255.240
! R2 dynamic pool
ip nat pool POOL1 203.0.113.6 203.0.113.7 netmask 255.255.255.240

ip nat inside source list 1 pool POOL1 overload
```

### 5. Security ACLs (R1, R2)

Extended ACLs are applied inbound on each VLAN subinterface and the WAN interface on both routers. `established` and `echo-reply` rules allow return traffic without permitting unauthorized new sessions.

```
! ADMIN-ACL (inbound on Gi0/1.10)
ip access-list extended ADMIN-ACL
 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit tcp 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255 eq 22
 permit icmp 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit udp any host 224.0.0.2 eq 1985
 permit tcp 192.168.10.0 0.0.0.255 8.8.8.0 0.0.0.255 eq www
 permit tcp 192.168.10.0 0.0.0.255 8.8.8.0 0.0.0.255 eq 443
 permit ip 192.168.10.0 0.0.0.255 any

! SALES-ACL (inbound on Gi0/1.20)
ip access-list extended SALES-ACL
 permit icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq www
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 443
 permit icmp 192.168.20.0 0.0.0.255 host 192.168.30.10
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit udp any host 224.0.0.2 eq 1985
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 any

! SERVER-ACL (inbound on Gi0/1.30)
ip access-list extended SERVER-ACL
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 permit tcp 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 established
 permit tcp 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255 established
 permit icmp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit icmp 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 echo-reply
 permit icmp 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255 echo-reply
 deny ip 192.168.30.0 0.0.0.255 192.168.0.0 0.0.0.255.255
 permit ip 192.168.30.0 0.0.0.255 any

! OUTSIDE-ACL (inbound on Gi0/0, evaluated pre-NAT against public IPs)
ip access-list extended OUTSIDE-ACL
 permit tcp any 203.0.113.0 0.0.0.15 eq www
 permit tcp any 203.0.113.0 0.0.0.15 established
 permit icmp any 203.0.113.0 0.0.0.15 echo-reply
 permit icmp any 203.0.113.0 0.0.0.15 unreachable
 permit icmp host 203.0.113.1 any echo
 deny ip any any
```

## Verification and Results

| Test | Method | Result |
| --- | --- | --- |
| HSRP active/standby state | `show standby brief` confirms R1 Active, R2 Standby on groups 10, 20, 30, 99 | Pass |
| STP root & EtherChannel | `show spanning-tree` confirms CORE1 root; `show etherchannel summary` shows `Po1 (SU)` | Pass |
| Sales to Admin isolation | `PC-S1` pings `PC-A1` (blocked); `PC-A1` pings `PC-S1` (succeeds) | Pass |
| Sales to Web Server access | `PC-S1` browses `WEB-SRV` over HTTP (succeeds) | Pass |
| Server inward isolation | `WEB-SRV` attempts to ping `PC-A1` (blocked by `SERVER-ACL`) | Pass |
| Dynamic NAT overload | `PC-A1` and `PC-S1` ping ISP; `show ip nat translations` shows pool `.6`–`.9` | Pass |
| Static NAT web publishing | `Internet-PC` browses `203.0.113.10` (succeeds); ping to `203.0.113.10` fails | Pass |
| WAN & router failover | Shutting `R1 Gi0/0` or `Gi0/1` fails over HSRP to R2 with continuous ISP reachability | Pass |
| Core link redundancy | Shutting one EtherChannel member link maintains uninterrupted traffic | Pass |
| Access port security | Connecting a rogue PC to `PC-A1`'s port triggers `err-disabled` shutdown | Pass |

### Inter-VLAN & Access Verification

![Inter-VLAN Ping Test](../Screenshots/Intervlan-ping-test.png)

![SSH Functionality Test](../Screenshots/SSH-functionality-test.png)

![Web Connectivity of Sales and Server Room](../Screenshots/Web-connectivity-of-sales-and-server-room.png)

### External Access & Redundancy Verification

![Ping Server Over the Internet](../Screenshots/Ping-server-over-the-internet.png)

![Web Connectivity Over the Internet](../Screenshots/Web-connectivity-over-the-internet.png)

![Redundancy Functionality Check](../Screenshots/Redundancy-functionality-check.png)

## Challenges and Solutions

| Problem | Root cause | Solution |
| --- | --- | --- |
| HSRP split-brain (both R1 and R2 Active on VLANs 10/20) | HSRP hello packets (`224.0.0.2` UDP 1985) were blocked between R1 and R2 due to missing trunk VLANs or ACL drops | Verified trunk allowed VLANs across `CORE1`–`CORE2` and permitted `udp any host 224.0.0.2 eq 1985` on subinterface ACLs |
| Overlapping dynamic NAT translations during failover | Sharing a single identical NAT pool range on both R1 and R2 risked translation conflicts | Assigned separate non-overlapping ranges (`203.0.113.8–.9` on R1, `203.0.113.6–.7` on R2) while keeping static NAT `.10` identical |
| Inbound WAN ACL failed to match `WEB-SRV` | Inbound ACLs on outside interfaces are evaluated before NAT translation (`192.168.30.10`) | Matched the translated public address (`203.0.113.0/28` eq `www`) in `OUTSIDE-ACL` |
| ACL rejected on 2960 switch interfaces | Layer 2 2960 switches do not support routed IP ACLs on access ports | Applied all extended ACLs inbound on R1 and R2 router subinterfaces |

## Troubleshooting Quick Reference

| Fault | Symptom | Diagnostic command |
| --- | --- | --- |
| Both routers show HSRP Active | Intermittent 50% packet loss or asymmetric ACL drops | `show standby brief`, `show interfaces trunk` |
| WAN link down but R1 stays Active | Interface tracking missing or decrement too small | `show standby`, `show track` |
| EtherChannel member suspended (`I` or `D`) | Speed/duplex, trunk native VLAN, or LACP mode mismatch | `show etherchannel summary`, `show interfaces trunk` |
| External client cannot browse `203.0.113.10` | `OUTSIDE-ACL` matching private IP instead of public IP, or static NAT missing | `show ip nat translations`, `show access-lists OUTSIDE-ACL` |
| Return traffic blocked between VLANs | Missing `established` or `echo-reply` entries in inbound ACL | `show access-lists`, `show ip interface Gi0/1.20` |
| Switch port stuck `err-disabled` after rogue test | Packet Tracer lacks `errdisable recovery` command | `show port-security interface fa0/2`, manually run `shutdown` then `no shutdown` |

## Key Takeaways

- **Known architectural limits:** Access switches are single-homed to `CORE1` (reaching `CORE2` via `Po1`), so router and core-link failures are fully redundant while a total `CORE1` failure affects access uplinks.
- **Pre-NAT vs. Post-NAT ACL order:** Inbound WAN ACLs always evaluate packets before NAT translates destination addresses, requiring rules to match the public `203.0.113.0/28` space rather than internal RFC 1918 subnets.
- **Stateful ACL symmetry:** Using `established` for TCP and `echo-reply` for ICMP allows strict one-way initiation policies (Admin to Sales, Internal to Server) without breaking legitimate return traffic.