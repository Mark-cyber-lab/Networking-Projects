# Enterprise Network with Site-to-Site and Remote Access VPN

**Cisco Packet Tracer 9.0.1 | Network design, configuration and troubleshooting project**

Prepared by: Mark Nelson A. Delavin

## Summary

Designed, built and verified a three-site enterprise network (Headquarters, Branch office and a simulated Internet) in Cisco Packet Tracer. The network provides secure site-to-site connectivity with IPsec, remote worker access over an Easy VPN, centralized and local DHCP, authenticated time synchronization with NTP, and SSH management. Every service was tested end to end and checked with the relevant show commands.

## Skills Demonstrated

- **Layer 3 switching:** VLANs, SVIs, inter-VLAN routing and a routed uplink on a 3560
- **Routing:** static and default routes across a multi-site topology with a simulated ISP
- **Site-to-site IPsec VPN:** IKE Phase 1 and Phase 2, crypto maps and mirrored crypto ACLs
- **Remote access VPN:** Easy VPN with local AAA, an address pool and a dynamic crypto map
- **DHCP:** server-based with a relay agent, and router-based with excluded ranges
- **NTP:** MD5-authenticated time synchronization carried through a VPN tunnel
- **Secure management:** SSH version 2 with local user authentication
- **Troubleshooting:** systematic diagnosis with show and debug commands

## Project Goals

- Connect HQ and Branch securely across an untrusted network using IPsec
- Let a remote user reach HQ resources through a client VPN
- Provide automatic addressing at both sites with DHCP
- Keep all device clocks synchronized to one authenticated NTP source
- Replace router-on-a-stick with Layer 3 switching (SVIs) at HQ
- Document the build and the problems solved along the way

## Network Design

![Network Topology](../Screenshots/Topology.png)

### Devices

| Site | Devices |
| --- | --- |
| HQ | R-HQ (2911), SW-HQ (3560-24PS, Layer 3), SRVR-HQ (DHCP and NTP server), PCHQ-1, PCHQ-2 |
| Branch | R-BR (2911), SW-BR (2960-24TT), PCBR-1, PCBR-2 |
| Internet | R-ISP (2911), configured with no routes to private networks |
| Remote | SW-REM (2960-24TT), L-REM (laptop) |

### Connections

| Link | From | To | Subnet |
| --- | --- | --- | --- |
| HQ WAN | R-HQ Gi0/1 | R-ISP Gi0/0 | 203.0.113.0/30 |
| Branch WAN | R-BR Gi0/1 | R-ISP Gi0/1 | 198.51.100.0/30 |
| Remote WAN | SW-REM Gi0/1 | R-ISP Gi0/2 | 192.0.2.0/29 |
| Remote laptop | L-REM Fa0 | SW-REM Fa0/1 | 192.0.2.0/29 |
| HQ transit | R-HQ Gi0/0 | SW-HQ Gi0/1 (routed port) | 10.1.0.0/30 |
| HQ server | SRVR-HQ Fa0 | SW-HQ Fa0/1 | VLAN 20 |
| HQ PCs | PCHQ-1, PCHQ-2 | SW-HQ Fa0/2, Fa0/3 | VLAN 10 |
| Branch LAN | R-BR Gi0/0 | SW-BR Gi0/1 | 10.2.10.0/24 |
| Branch PCs | PCBR-1, PCBR-2 | SW-BR Fa0/1, Fa0/2 | 10.2.10.0/24 |

### Addressing

| Network | Subnet | Gateway |
| --- | --- | --- |
| HQ Users (VLAN 10) | 10.1.10.0/24 | 10.1.10.1 (SVI) |
| HQ Servers (VLAN 20) | 10.1.20.0/24 | 10.1.20.1 (SVI) |
| HQ transit | 10.1.0.0/30 | R-HQ .1, SW-HQ .2 |
| Branch Users | 10.2.10.0/24 | 10.2.10.1 |
| VPN client pool | 10.1.30.0/24 | assigned by R-HQ |

SRVR-HQ (10.1.20.10) provides DHCP for HQ and NTP for all sites. Pre-shared keys, group keys and passwords are left out of this document and shown as placeholders.

## Implementation

### 1. HQ Layer 3 switching (SW-HQ)

SW-HQ routes between VLANs with SVIs and connects to R-HQ over a routed point-to-point link. The default route sends all other traffic to R-HQ, and a route for the VPN pool lets server replies return to remote clients.

```
ip routing
vlan 10
vlan 20

interface Fa0/1
 switchport mode access
 switchport access vlan 20
interface range Fa0/2 - 3
 switchport mode access
 switchport access vlan 10

interface Vlan10
 ip address 10.1.10.1 255.255.255.0
 ip helper-address 10.1.20.10
interface Vlan20
 ip address 10.1.20.1 255.255.255.0

interface Gi0/1
 no switchport
 ip address 10.1.0.2 255.255.255.252

ip route 0.0.0.0 0.0.0.0 10.1.0.1
ip route 10.1.30.0 255.255.255.0 10.1.0.1
```

The `ip helper-address` on the VLAN 10 SVI is still required. DHCP discovery is a broadcast, and the SVI is the Layer 3 boundary that must relay it to the server as unicast.

### 2. WAN routing (R-HQ, R-BR, R-ISP)

```
! R-HQ
interface Gi0/0
 ip address 10.1.0.1 255.255.255.252
interface Gi0/1
 ip address 203.0.113.1 255.255.255.252
ip route 0.0.0.0 0.0.0.0 203.0.113.2
ip route 10.1.0.0 255.255.0.0 10.1.0.2

! R-BR
interface Gi0/0
 ip address 10.2.10.1 255.255.255.0
interface Gi0/1
 ip address 198.51.100.1 255.255.255.252
ip route 0.0.0.0 0.0.0.0 198.51.100.2

! R-ISP (no routes to private networks)
interface Gi0/0
 ip address 203.0.113.2 255.255.255.252
interface Gi0/1
 ip address 198.51.100.2 255.255.255.252
interface Gi0/2
 ip address 192.0.2.1 255.255.255.248
```

### 3. DHCP

**HQ:** a pool named HQ-USERS on SRVR-HQ (gateway 10.1.10.1, DNS 10.1.20.10, 10.1.10.50 to 10.1.10.249). Clients reach it through the relay on the VLAN 10 SVI.

**Branch:** a local pool on R-BR.

```
ip dhcp excluded-address 10.2.10.1 10.2.10.20
ip dhcp pool BRANCH-POOL
 network 10.2.10.0 255.255.255.0
 default-router 10.2.10.1
 dns-server 10.1.20.10
```

### 4. Site-to-site IPsec VPN (HQ to Branch)

The crypto ACLs are exact mirrors of each other. The HQ side matches all of 10.1.0.0/16 so HQ LANs and the transit link are protected, plus a host-to-host entry that carries NTP.

```
! R-HQ
access-list 110 permit ip 10.1.0.0 0.0.255.255 10.2.10.0 0.0.0.255
access-list 110 permit ip host 10.1.20.10 host 198.51.100.1

crypto isakmp policy 10
 encryption aes
 authentication pre-share
 group 2
crypto isakmp key <PSK> address 198.51.100.1
crypto ipsec transform-set TS esp-aes esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set TS
 match address 110
interface Gi0/1
 crypto map CMAP

! R-BR (mirror image)
access-list 110 permit ip 10.2.10.0 0.0.0.255 10.1.0.0 0.0.255.255
access-list 110 permit ip host 198.51.100.1 host 10.1.20.10

crypto isakmp policy 10
 encryption aes
 authentication pre-share
 group 2
crypto isakmp key <PSK> address 203.0.113.1
crypto ipsec transform-set TS esp-aes esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set TS
 match address 110
interface Gi0/1
 crypto map CMAP
```

### 5. NTP with authentication

SRVR-HQ is the time source with MD5 authentication enabled. R-HQ, R-BR and SW-HQ synchronize to it, and R-BR reaches it through the tunnel.

```
ntp authentication-key 1 md5 <NTP-KEY>
ntp authenticate
ntp trusted-key 1
ntp server 10.1.20.10
```

Branch NTP packets leave R-BR from its WAN address, so the host-to-host ACL 110 entries shown above are what bring them into the tunnel.

![NTP Synchronization](../Screenshots/NTP-synchronization.png)

### 6. Remote access VPN (Easy VPN)

A remote laptop connects to R-HQ with the Cisco VPN client and receives an address from the 10.1.30.0/24 pool. Both VPNs share one crypto map on Gi0/1: sequence 10 for the Branch peer and sequence 20 for dynamic remote clients.

```
aaa new-model
aaa authentication login VPN-AUTH local
aaa authorization network VPN-GROUP local
username vpnuser secret <PASSWORD>

ip local pool VPN-POOL 10.1.30.10 10.1.30.50

crypto isakmp client configuration group REMOTE
 key <GROUP-KEY>
 pool VPN-POOL

crypto dynamic-map DYN 10
 set transform-set TS
 reverse-route

crypto map CMAP client authentication list VPN-AUTH
crypto map CMAP isakmp authorization list VPN-GROUP
crypto map CMAP client configuration address respond
crypto map CMAP 20 ipsec-isakmp dynamic DYN
```

`reverse-route` installs a host route for each connected client, so replies enter the tunnel without a static route for the pool on R-HQ. The remote client uses a full tunnel, because split-tunnel ACLs inside the ISAKMP group are not supported in Packet Tracer.

### 7. SSH management

SSH version 2 is enabled on both routers with local user authentication.

```
! R-HQ
ip domain-name <domain>
username <admin> secret <PASSWORD>
aaa authentication login default local
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login authentication default

! R-BR (no AAA model, so login local)
ip domain-name <domain>
username <admin> secret <PASSWORD>
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
```

## Verification and Results

| Test | Method | Result |
| --- | --- | --- |
| HQ clients receive DHCP leases | `ipconfig` on HQ PCs (10.1.10.x) | Pass |
| Branch clients receive DHCP leases | `ipconfig` on Branch PCs (10.2.10.x) | Pass |
| IKE Phase 1 | `show crypto isakmp sa` shows QM_IDLE | Pass |
| IPsec Phase 2 | `show crypto ipsec sa` shows encaps and decaps rising | Pass |
| HQ to Branch connectivity | Ping from an HQ PC to a Branch PC through the tunnel | Pass |
| NTP on R-HQ and R-BR | `show ntp status` and `show ntp associations` show synchronized | Pass |
| Remote VPN | Laptop receives a 10.1.30.x tunnel address | Pass |
| Remote access to HQ | Laptop pings the HQ server (10.1.20.10) and an HQ PC | Pass |
| SSH to both routers | SSH from an HQ PC and the VPN-connected laptop to R-HQ, and from an HQ PC to R-BR through the tunnel | Pass |

### Connectivity & Application Tests

![Ping Test on Both Buildings from Remote](../Screenshots/Ping-test-on-both-building-from-remote.png)

![Web Connectivity on HQ Server](../Screenshots/Web-connectivity-on-HQ-server.png)

### SSH Verification

![SSH Connectivity on Branch Building](../Screenshots/SSH-connectivity-on-branch-building.png)

![SSH from HQ to Branch Building](../Screenshots/SSH-from-HQ-to-branch-building.png)

![SSH from Remote to Branch Building](../Screenshots/SSH-from-remote-to-branch-building.png)

## Challenges and Solutions

| Problem | Root cause | Solution |
| --- | --- | --- |
| Crypto map would not apply to the interface | The map was applied before it was defined | Create the ACL and transform-set first, then the crypto map, then apply it to the interface |
| HQ PCs got "destination host unreachable" toward the Branch | SW-HQ had no default route to R-HQ, so traffic never reached the VPN router | Added a default route on SW-HQ via 10.1.0.1 |
| VPN client connected but could not reach HQ hosts | SW-HQ had no route back to the 10.1.30.0/24 client pool | Added the pool route and a default route on SW-HQ |
| Remote laptop could not reach the ISP or HQ | Laptop had no default gateway | Set the gateway to the ISP interface, 192.0.2.1 |
| `acl` command rejected in the ISAKMP group | Split tunneling is not supported in Packet Tracer's IOS | Used a full tunnel for remote clients |
| NTP did not synchronize across the tunnel | NTP packets from R-BR use its WAN address, which the crypto ACL did not match, and the first ACL entries were not exact mirrors (a UDP port match on one side only) | Added matching host-to-host entries (permit ip host) to ACL 110 on both routers and key 1 to R-HQ's ntp server line. Both routers now synchronize |
| SSH to R-BR failed | Connecting to the wrong address, a WAN address not covered by the tunnel | Used the LAN address (10.2.10.1), which matches the crypto ACL |

## Troubleshooting Quick Reference

| Fault | Symptom | Diagnostic command |
| --- | --- | --- |
| Wrong pre-shared key | Tunnel never forms | `show crypto isakmp sa` (MM_NO_STATE) |
| Mismatched crypto ACL | Phase 1 up, no traffic encrypted | `show crypto ipsec sa` (zero encaps) |
| Transform-set mismatch | Phase 2 fails | `debug crypto ipsec` |
| Missing `ip helper-address` | Clients get 169.254.x.x | `ipconfig /all` |
| Excluded range overlaps or pool exhausted | Duplicate IP or no lease | `show ip dhcp binding`, `show ip dhcp conflict` |
| Crypto map not applied to the interface | No VPN | `show crypto map` |
| Wrong default route | Site cannot reach the ISP | `show ip route` |
| NTP server unreachable or not permitted through the tunnel | Clock unsynchronized | `show ntp associations` |
| `ip routing` missing or SVI down | Clients lose their gateway | `show ip interface brief` |
| NAT does not exclude VPN traffic | Tunnel passes no traffic | `show ip nat translations` |
| No return route on the L3 switch | VPN connects but nothing is reachable | `show ip route` |
| Missing domain name or RSA key | SSH fails | `show ip ssh` |

## Key Takeaways

- Crypto ACLs must be exact mirrors, and any traffic that should be encrypted, including NTP, must match them.
- Moving routing to a Layer 3 switch changes where return routes and relay agents are needed, even though the router's IPsec configuration stays the same.
- Checking each layer in order (interface, route, tunnel state, service) finds faults faster than changing configuration at random.