# Enterprise Multi-VLAN & Inter-VLAN Routing Network

**Cisco Packet Tracer | Network design, configuration and troubleshooting project**

Prepared by: Mark Nelson A. Delavin

## Summary

Designed, built and verified a three-site enterprise network (Headquarters, Branch A, and Branch B) in Cisco Packet Tracer (`Enterprise-MultiVLAN-OSPF-RoaS.pkt`). The network segments six departments across isolated VLANs, routes inter-VLAN traffic via Router-on-a-Stick, exchanges routes dynamically using single-area OSPF, centralizes IP addressing with DHCP relay, enforces traffic filtering via extended ACLs, and hardens the switching layer. Every service was tested end to end and checked with the relevant show commands.

## Skills Demonstrated

- **Layer 2 switching & VLANs:** 802.1Q trunks, native VLAN tagging, VLAN pruning, and black-hole VLANs for unused ports
- **Inter-VLAN routing:** Router-on-a-Stick subinterfaces across three sites
- **Dynamic routing:** Single-area OSPFv2 (Process 1, Area 0) with passive interfaces on LAN links
- **DHCP:** Centralized server pools on R1 with `ip helper-address` relay agents on remote routers
- **Access control:** Extended ACLs filtering inter-departmental traffic inbound on WAN interfaces
- **Switch hardening:** Rapid-PVST+, PortFast, BPDU Guard, sticky port-security, and SSHv2 management
- **Troubleshooting:** Systematic diagnosis across Layer 2 trunks, OSPF adjacencies, DHCP relays, and ACL hit counters

## Project Goals

- Isolate each department into its own Layer 2 VLAN across HQ, Branch A, and Branch B
- Route inter-VLAN traffic at each site using Router-on-a-Stick
- Share all LAN, management, and WAN subnets across sites using OSPF Area 0
- Serve DHCP leases centrally from HQ (R1) to all remote VLANs
- Harden all access and core switches against Layer 2 attacks and unauthorized access
- Restrict Sales (VLAN 30) to HTTP and HTTPS traffic only when accessing Servers (VLAN 60)

## Network Design

![Enterprise Multi-VLAN Network Topology](../Screenshots/Topology.png)

### Devices

| Site | Devices | Departments / Roles |
| --- | --- | --- |
| HQ | R1 (2911), SW-CORE (3650, L2 role), SW-HQ1, SW-HQ2 | HR (10), Finance (20), Central DHCP |
| Branch A | R2 (2911), SW-A (2960) | Sales (30), Marketing (40) |
| Branch B | R3 (2911), SW-B (2960) | IT (50), Servers (60) |

### Connections

| Link | From | To | Type / Subnet |
| --- | --- | --- | --- |
| HQ router trunk | R1 Gi0/2/0 | SW-CORE Gi1/1/3 | 802.1Q Trunk (VLANs 10, 20, 99) |
| HQ core-to-access 1 | SW-CORE Gi1/1/1 | SW-HQ1 Gi6/1 | 802.1Q Trunk (VLANs 10, 99) |
| HQ core-to-access 2 | SW-CORE Gi1/1/2 | SW-HQ2 Gi5/1 | 802.1Q Trunk (VLANs 20, 99) |
| HQ access PCs | SW-HQ1 / SW-HQ2 Fa0/1, Fa1/1–4/1 | 5 PCs per switch | Access VLAN 10 / VLAN 20 |
| Branch A trunk | R2 Gi0/0 | SW-A Gi0/1 | 802.1Q Trunk (VLANs 30, 40, 99) |
| Branch A PCs | SW-A Fa0/1–5 / Fa0/6–10 | End devices | Access VLAN 30 / VLAN 40 |
| Branch B trunk | R3 Gi0/0 | SW-B Gi0/1 | 802.1Q Trunk (VLANs 50, 60, 99) |
| Branch B hosts | SW-B Fa0/1–5 / Fa0/6–10 | PCs / Servers | Access VLAN 50 / VLAN 60 |
| WAN HQ–Branch A | R1 Gi0/0/0 | R2 Gi0/0/0 | 10.0.12.0/30 (R2 .1, R1 .2) |
| WAN HQ–Branch B | R1 Gi0/1/0 | R3 Gi0/0/0 | 10.0.13.0/30 (R1 .1, R3 .2) |
| WAN Branch A–B | R2 Gi0/1/0 | R3 Gi0/1/0 | 10.0.23.0/30 (R3 .1, R2 .2) |

### Addressing

| VLAN / Network | Name | Subnet | Gateway | Site |
| --- | --- | --- | --- | --- |
| VLAN 10 | HR | 192.168.10.0/24 | 192.168.10.1 (R1) | HQ |
| VLAN 20 | Finance | 192.168.20.0/24 | 192.168.20.1 (R1) | HQ |
| VLAN 30 | Sales | 192.168.30.0/24 | 192.168.30.1 (R2) | Branch A |
| VLAN 40 | Marketing | 192.168.40.0/24 | 192.168.40.1 (R2) | Branch A |
| VLAN 50 | IT | 192.168.50.0/24 | 192.168.50.1 (R3) | Branch B |
| VLAN 60 | Servers | 192.168.60.0/24 | 192.168.60.1 (R3) | Branch B |
| VLAN 99 (HQ) | Mgmt / Native | 192.168.99.0/24 | 192.168.99.1 (R1) | HQ |
| VLAN 99 (Branch A) | Mgmt / Native | 192.168.199.0/24 | 192.168.199.1 (R2) | Branch A |
| VLAN 99 (Branch B) | Mgmt / Native | 192.168.209.0/24 | 192.168.209.1 (R3) | Branch B |
| VLAN 999 | Void | None | None | Unused ports |

**Switch Management IPs & Router IDs:**
- **Switch SVIs (VLAN 99):** SW-CORE (`192.168.99.4`), SW-HQ1 (`192.168.99.5`), SW-HQ2 (`192.168.99.6`), SW-A (`192.168.199.2`), SW-B (`192.168.209.2`).
- **OSPF Router IDs:** R1 (`1.1.1.1`), R2 (`2.2.2.2`), R3 (`3.3.3.3`).
- Credentials and secrets are omitted and shown as `<user>`, `<password>`, and `<enable-pass>`.

## Implementation

### 1. Switch VLANs, trunks, and Spanning Tree

Each switch hosts only its required local VLANs plus Native Management (99) and Void (999). `SW-CORE` operates strictly at Layer 2 (`no ip routing`) and acts as the Rapid-PVST+ root bridge for HQ.

```
! SW-CORE VLANs & Spanning Tree
vlan 10
 name HR
vlan 20
 name Finance
vlan 99
 name Native-Mgmt
vlan 999
 name Void

spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,99 priority 4096

! SW-CORE trunks
interface g1/1/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
interface g1/1/2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 20,99
interface g1/1/3
 description To R1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
```

Access switches (`SW-HQ1`, `SW-HQ2`, `SW-A`, `SW-B`) run `spanning-tree mode rapid-pvst` and use matching native VLAN 99 trunks restricted to their site-specific VLANs.

### 2. Access port security and black-hole ports

All user-facing ports enable PortFast, BPDU Guard, and sticky port-security (max 2 MACs, `restrict` violation). Unused ports are placed in VLAN 999 and shut down.

```
! Example: SW-A access ports and unused ports
interface range f0/1-5
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict

interface range f0/6-10
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict

interface range f0/11-24, g0/2
 switchport mode access
 switchport access vlan 999
 shutdown
```

### 3. Switch management and SSH

Switches are managed exclusively via SSHv2 on their VLAN 99 SVI (routers use console access only). Management VLAN 99 uses distinct `/24` subnets per site so OSPF can route between them.

```
! Example: SW-A
hostname SW-A
ip domain-name port.local
username <user> secret <password>
enable secret <enable-pass>
crypto key generate rsa modulus 2048
ip ssh version 2

interface vlan 99
 ip address 192.168.199.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.199.1

line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

RSA keys are bound to the hostname and `port.local` domain; if either changes, `crypto key zeroize rsa` must be run before regenerating the modulus 2048 key.

### 4. Router-on-a-Stick and WAN links (R1, R2, R3)

Each router terminates 802.1Q subinterfaces for its local VLANs and connects to peer routers over `/30` point-to-point WAN links. R2 and R3 include `ip helper-address` to forward DHCP broadcasts to R1.

```
! R1 subinterfaces & WAN
interface g0/2/0
 no shutdown
interface g0/2/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/2/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface g0/2/0.99
 encapsulation dot1Q 99 native
 ip address 192.168.99.1 255.255.255.0
interface g0/0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.13.1 255.255.255.252
 no shutdown

! R2 subinterfaces & WAN
interface g0/0
 no shutdown
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 10.0.12.2
interface g0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip helper-address 10.0.12.2
interface g0/0.99
 encapsulation dot1Q 99 native
 ip address 192.168.199.1 255.255.255.0
interface g0/0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown

! R3 subinterfaces & WAN
interface g0/0
 no shutdown
interface g0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
 ip helper-address 10.0.13.1
interface g0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
 ip helper-address 10.0.13.1
interface g0/0.99
 encapsulation dot1Q 99 native
 ip address 192.168.209.1 255.255.255.0
interface g0/0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.23.1 255.255.255.252
 no shutdown
```

### 5. OSPF dynamic routing

Single-area OSPFv2 advertises all LAN, management, and WAN subnets while suppressing hello packets on LAN subinterfaces via `passive-interface default`. OSPF MD5 authentication is intentionally omitted on WAN links.

```
! R1
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface g0/0/0
 no passive-interface g0/1/0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.99.0 0.0.0.255 area 0

! R2
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface g0/0/0
 no passive-interface g0/1/0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.199.0 0.0.0.255 area 0

! R3
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface g0/0/0
 no passive-interface g0/1/0
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 192.168.209.0 0.0.0.255 area 0
```

### 6. Central DHCP server (R1)

R1 hosts seven DHCP pools (`HR`, `FINANCE`, `SALES`, `MARKETING`, `IT`, `SERVERS`, and `MANAGEMENT`) with the first 10 addresses excluded per user subnet.

```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp excluded-address 192.168.50.1 192.168.50.10
ip dhcp excluded-address 192.168.60.1 192.168.60.10
ip dhcp excluded-address 192.168.99.1

! Example pool (repeated for .20, .30, .40, .50, .60, and .99)
ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

### 7. Traffic filtering ACL (R3)

Extended ACL 100 is applied inbound on both of R3's WAN interfaces so Sales traffic is filtered regardless of whether it arrives directly from R2 or via R1.

```
access-list 100 permit tcp 192.168.30.0 0.0.0.255 192.168.60.0 0.0.0.255 eq www
access-list 100 permit tcp 192.168.30.0 0.0.0.255 192.168.60.0 0.0.0.255 eq 443
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.60.0 0.0.0.255
access-list 100 permit ip any any

interface g0/0/0
 ip access-group 100 in
interface g0/1/0
 ip access-group 100 in
```

## Verification and Results

| Test | Method | Result |
| --- | --- | --- |
| VLAN database | `show vlan brief` matches the VLAN plan per switch | Pass |
| 802.1Q trunks | `show interfaces trunk` shows native 99 and allowed VLANs | Pass |
| Switch SVIs | `show ip interface brief` shows Vlan99 up/up | Pass |
| OSPF adjacencies | `show ip ospf neighbor` on R1 shows R2 and R3 in `FULL` state | Pass |
| Dynamic routing | `show ip route ospf` shows all remote VLAN and management subnets | Pass |
| Central DHCP | `show ip dhcp binding` on R1 shows active leases for all VLANs | Pass |
| End-to-end path | `tracert 192.168.50.x` from VLAN 10 traverses R1 to R3 | Pass |
| Switch SSH access | `ssh -l <user> 192.168.209.2` from VLAN 10 PC prompts for login | Pass |
| Sales-to-Server ACL | Sales PC loads HTTP/HTTPS page on VLAN 60 server; ping fails and `show access-lists` increments | Pass |

### Inter-VLAN Routing & ACL Verification

![Inter-VLAN Connectivity Testing](../Screenshots/Intervlan-connectivity-testing.png)

![Inter-VLAN Web Connectivity](../Screenshots/Intervlan-web-connectivity.png)

### Remote Management Verification

![SSH Connectivity](../Screenshots/SSH-connectivity.png)

## Challenges and Solutions

| Problem | Root cause | Solution |
| --- | --- | --- |
| Management VLANs unreachable across sites | Using the same `192.168.99.0/24` subnet at every site prevented OSPF inter-site routing | Assigned unique management subnets per site (`192.168.99.0`, `192.168.199.0`, `192.168.209.0`) |
| Sales traffic bypassed ACL 100 during path failover | ACL 100 was initially applied to only one WAN link on R3 | Applied `ip access-group 100 in` to both `g0/0/0` and `g0/1/0` on R3 |
| SSH key generation failed or invalidated | RSA keys were generated before setting `hostname` and `ip domain-name` | Configured `hostname` and `ip domain-name port.local` first, or ran `crypto key zeroize rsa` before regenerating |
| Access ports entered `err-disabled` state | Triggered by BPDU Guard or sticky MAC violation on protected ports | Inspected via `show interfaces status err-disabled` and reset with `shutdown` / `no shutdown` |

## Troubleshooting Quick Reference

| Fault | Symptom | Diagnostic command |
| --- | --- | --- |
| Missing VLAN on trunk or native mismatch | PC cannot reach switch SVI in another VLAN | `show interfaces trunk`, `show ip route ospf` |
| Missing domain name, RSA key, or local user | SSH to switch fails | `show ip ssh`, `show run \| include domain\|username` |
| Missing `enable secret` | Switch denies privileged exec over SSH | `show run \| include enable` |
| WAN IP mismatch or passive WAN link | OSPF neighbor stuck before `FULL` | `show ip ospf neighbor`, `show ip interface brief` |
| Missing OSPF `network` statement | Remote VLAN absent from routing table | `show ip route ospf`, `show run \| section router ospf` |
| Missing `ip helper-address` or WAN down | Clients get APIPA (`169.254.x.x`) | `show ip dhcp binding`, `show ip interface` |
| ACL 100 misapplied or wrong direction | Sales blocked from web or still able to ping Servers | `show access-lists`, `show ip interface g0/0/0` |
| BPDU Guard or port-security triggered | Access port goes `err-disabled` | `show interfaces status err-disabled`, `show port-security` |
| Wrong access VLAN assignment | PC gets wrong subnet or no connectivity | `show vlan brief`, `show running-config interface <port>` |

## Key Takeaways

- Keeping management VLAN 99 on distinct subnets per site allows OSPF to route administrative SSH traffic cleanly without overlapping address space.
- Applying inbound ACLs on all redundant WAN links prevents asymmetric or failover paths from bypassing security policies.
- Hardening the access layer early with BPDU Guard, sticky port-security, and black-hole VLANs eliminates rogue switching loops and unauthorized device connections.