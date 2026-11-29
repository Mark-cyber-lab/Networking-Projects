# Enterprise Multi-VLAN & Inter-VLAN Routing Network

Cisco Packet Tracer project: Enterprise-MultiVLAN-OSPF-RoaS.pkt

## 1. The Goal

Build a three-site enterprise network where:

- Each department sits in its own VLAN and is isolated at Layer 2.
- Inter-VLAN routing is done by **Router-on-a-Stick** (one 802.1Q trunk per site).
- **OSPF (Process 1, Area 0)** on R1, R2, R3 shares all VLAN and WAN subnets, so every department reaches every other across sites.
- **DHCP** is served centrally by R1 through `ip helper-address`.
- Switches are hardened (PortFast + BPDU Guard, port-security, unused ports in a black-hole VLAN, SSH-only management).
- An **ACL** limits Sales (VLAN 30) to HTTP/HTTPS only when reaching Servers (VLAN 60).

## 2. Topology

### Sites and devices

| Site | Devices | Departments |
| --- | --- | --- |
| HQ | R1 (2911), SW-CORE (3650, L2 role), SW-HQ1, SW-HQ2 | HR (10), Finance (20) |
| Branch A | R2 (2911), SW-A (2960) | Sales (30), Marketing (40) |
| Branch B | R3 (2911), SW-B (2960) | IT (50), Servers (60) |

### Links

| From | To | Type |
| --- | --- | --- |
| R1 Gi0/2/0 | SW-CORE Gi1/1/3 | Trunk (subinterfaces .10, .20, .99) |
| SW-CORE Gi1/1/1 | SW-HQ1 Gi6/1 | Trunk (10, 99) |
| SW-CORE Gi1/1/2 | SW-HQ2 Gi5/1 | Trunk (20, 99) |
| SW-HQ1 Fa0/1, Fa1/1–4/1 | 5 PCs | Access VLAN 10 |
| SW-HQ2 Fa0/1, Fa1/1–4/1 | 5 PCs | Access VLAN 20 |
| R2 Gi0/0 | SW-A Gi0/1 | Trunk (30, 40, 99) |
| SW-A Fa0/1–5 / Fa0/6–10 | PCs | Access VLAN 30 / 40 |
| R3 Gi0/0 | SW-B Gi0/1 | Trunk (50, 60, 99) |
| SW-B Fa0/1–5 / Fa0/6–10 | PCs / Servers | Access VLAN 50 / 60 |
| R1 Gi0/0/0 | R2 Gi0/0/0 | WAN 10.0.12.0/30 (R2 .1, R1 .2) |
| R1 Gi0/1/0 | R3 Gi0/0/0 | WAN 10.0.13.0/30 (R1 .1, R3 .2) |
| R2 Gi0/1/0 | R3 Gi0/1/0 | WAN 10.0.23.0/30 (R3 .1, R2 .2) |

### VLAN and addressing plan

| VLAN | Name | Subnet | Gateway | Site |
| --- | --- | --- | --- | --- |
| 10 | HR | 192.168.10.0/24 | .1 (R1) | HQ |
| 20 | Finance | 192.168.20.0/24 | .1 (R1) | HQ |
| 30 | Sales | 192.168.30.0/24 | .1 (R2) | Branch A |
| 40 | Marketing | 192.168.40.0/24 | .1 (R2) | Branch A |
| 50 | IT | 192.168.50.0/24 | .1 (R3) | Branch B |
| 60 | Servers | 192.168.60.0/24 | .1 (R3) | Branch B |
| 99 (HQ) | Mgmt/Native | 192.168.99.0/24 | .1 (R1) | HQ |
| 99 (Branch A) | Mgmt/Native | 192.168.199.0/24 | .1 (R2) | Branch A |
| 99 (Branch B) | Mgmt/Native | 192.168.209.0/24 | .1 (R3) | Branch B |
| 999 | Void | none | none | Unused ports |

VLAN 99 uses a **different subnet per site** so OSPF can route between management networks.

### Switch management IPs

| Switch | VLAN 99 SVI | Default gateway |
| --- | --- | --- |
| SW-CORE | 192.168.99.4 | 192.168.99.1 |
| SW-HQ1 | 192.168.99.5 | 192.168.99.1 |
| SW-HQ2 | 192.168.99.6 | 192.168.99.1 |
| SW-A | 192.168.199.2 | 192.168.199.1 |
| SW-B | 192.168.209.2 | 192.168.209.1 |

### Router IDs

R1 = 1.1.1.1, R2 = 2.2.2.2, R3 = 3.3.3.3.

## 3. Step-by-Step Configuration

Placeholders: `<user>`, `<password>`, `<enable-pass>`.

### Step 1 – Create VLANs on every switch

Create only the VLANs each switch needs. Example for SW-CORE:

```
vlan 10
 name HR
vlan 20
 name Finance
vlan 99
 name Native-Mgmt
vlan 999
 name Void
```

Per switch: SW-HQ1 → 10, 99, 999. SW-HQ2 → 20, 99, 999. SW-A → 30 Sales, 40 Marketing, 99, 999. SW-B → 50 IT, 60 Servers, 99, 999.

### Step 2 – Trunks (802.1Q, native 99, restricted VLANs)

SW-CORE:

```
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

SW-HQ1 (Gi6/1) and SW-HQ2 (Gi5/1) uplinks:

```
interface g6/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
 switchport nonegotiate
```

(SW-HQ2: allowed vlan 20,99.)

SW-A:

```
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 30,40,99
```

SW-B:

```
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 50,60,99
```

### Step 3 – Access ports (PortFast, BPDU Guard, port-security)

SW-A example (VLAN 30 on Fa0/1–5, VLAN 40 on Fa0/6–10):

```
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
```

Repeat with: SW-B Fa0/1–5 → 50, Fa0/6–10 → 60; SW-HQ1 access ports → 10; SW-HQ2 access ports → 20.

### Step 4 – Shut down unused ports into the black-hole VLAN

```
interface range f0/11-24, g0/2
 switchport mode access
 switchport access vlan 999
 shutdown
```

SW-CORE: `interface range g1/0/1-24, g1/1/4`.

### Step 5 – Spanning Tree

SW-CORE as root:

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,99 priority 4096
```

Apply `spanning-tree mode rapid-pvst` on all other switches as well.

### Step 6 – Management and SSH (every switch)

```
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

Generate the key only after `hostname` and `ip domain-name` are set. If either changes later, run `crypto key zeroize rsa` and generate the key again.

Use the matching SVI/gateway from the management table above for each switch.

### Step 7 – Router-on-a-Stick (R1, R2, R3)

R1 (trunk on Gi0/2/0 toward SW-CORE):

```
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
```

R2 (Gi0/0 toward SW-A):

```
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
```

R3 (Gi0/0 toward SW-B):

```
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
```

### Step 8 – WAN point-to-point links

R1:

```
interface g0/0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.13.1 255.255.255.252
 no shutdown
```

R2:

```
interface g0/0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
```

R3:

```
interface g0/0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface g0/1/0
 ip address 10.0.23.1 255.255.255.252
 no shutdown
```

### Step 9 – OSPF (Process 1, Area 0)

R1:

```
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
```

R2:

```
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
```

R3:

```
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

### Step 10 – Central DHCP on R1

```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp excluded-address 192.168.50.1 192.168.50.10
ip dhcp excluded-address 192.168.60.1 192.168.60.10
ip dhcp excluded-address 192.168.99.1
ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

Repeat the pool for FINANCE (.20), SALES (.30), MARKETING (.40), IT (.50), SERVERS (.60) and MANAGEMENT (.99). R2 and R3 relay requests using `ip helper-address` (Step 7).

### Step 11 – ACL: Sales → Servers allows only HTTP/HTTPS (R3)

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

Applied inbound on both R3 WAN links, so Sales traffic is filtered no matter which path it takes.

## 4. Verification

| Check | Command | Expected |
| --- | --- | --- |
| VLANs | `show vlan brief` | Matches the VLAN plan per switch |
| Trunks | `show interfaces trunk` | Native 99, correct allowed VLANs |
| SVI | `show ip interface brief` | Vlan99 up/up |
| OSPF neighbors | `show ip ospf neighbor` (R1) | R2 and R3 in FULL |
| Routes | `show ip route ospf` | All remote VLAN and mgmt subnets |
| DHCP | `show ip dhcp binding` (R1) | Leases for every VLAN |
| ACL | `show access-lists` (R3) | Hit counters increase |
| Path | `tracert 192.168.50.x` from VLAN 10 | R1 → R3 |
| SSH | `ssh -l <user> 192.168.209.2` from VLAN 10 PC | Login prompt |
| Sales ACL | Sales PC: web page to a VLAN 60 server works, ping fails | As stated |

## 5. Design Notes

- **SW-CORE** is a Layer 2 switch only (no `ip routing`). All inter-VLAN routing happens on R1, R2 and R3.
- **OSPF MD5 authentication** is intentionally not used on the WAN links.
- **Only the switches are managed over SSH.** The routers are accessed by console.
- **Domain name** is `port.local` on every switch. RSA keys are tied to the hostname and domain: if either changes, run `crypto key zeroize rsa` and generate the key again (`modulus 2048`).
- **Management VLAN 99** uses a separate subnet per site (192.168.99.0, 192.168.199.0, 192.168.209.0) so OSPF can route between them.

## 6. Troubleshooting Quick Reference

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| PC cannot reach a switch in another VLAN | VLAN 99 missing from the trunk allowed list, native VLAN mismatch, or missing OSPF route | `show interfaces trunk`, `show ip route ospf`, ping the switch default gateway |
| SSH to a switch fails | Domain name or RSA key does not match the hostname, or no local user | `show ip ssh` (must say Enabled, version 2.0), `show run \| include domain\|username`; regenerate the key if needed |
| Switch asks for no enable password | No `enable secret` configured | `enable secret <enable-pass>` |
| OSPF neighbor not FULL | WAN IP or mask mismatch, WAN interface passive or down | `show ip ospf neighbor`, `show ip interface brief`, confirm `no passive-interface` on the WAN links |
| Remote VLAN subnet missing from routing table | Network statement missing in OSPF | `show ip route ospf`, `show run \| section router ospf` |
| PC gets no IP address | Missing `ip helper-address` on the subinterface, WAN down, or pool exhausted | `show ip dhcp binding` on R1, check `ip helper-address` on R2 and R3 subinterfaces |
| Sales cannot reach a server on web ports | ACL 100 misapplied | `show access-lists` on R3 (hit counters), `show ip interface g0/0/0` |
| Sales can still ping a server | ACL 100 not applied inbound on both R3 WAN links | Apply `ip access-group 100 in` on g0/0/0 and g0/1/0 |
| Access port goes down (err-disabled) | BPDU Guard or port-security violation | `show interfaces status err-disabled`, `show port-security`, then `shutdown` and `no shutdown` the port |
| Wrong VLAN on a PC | Access port in the wrong VLAN | `show vlan brief`, `show running-config interface <port>` |
