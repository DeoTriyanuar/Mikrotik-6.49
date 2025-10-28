# How to Configuration Mikrotik-6.49

## [Basic Configuration]
```bash
/system identity set name=[HOSTNAME]
```
## [Interface Configuration]
/Interface LOOPBACK
```bash
Interface bridge add name=[lo0pback]
Ip address add address=[IP-LO0PBACK/32] interface=[lo0pback] comment=[DESCRIPTION]
```
/Interface PORT
```bash
ip address add address=[IP_ADDRESS/30] interface=[PORT] comment=[DESCRIPTION]
ip address add address=[IP_ADDRESS/30] interface=[PORT] comment=[DESCRIPTION]
ip address add address=[IP_ADDRESS/30] interface=[PORT] comment=[DESCRIPTION]
```
/interface VLAN
```bash
add interface=[PORT] name=[vlan10] vlan-id=[VLAN-ID]
add interface=[PORT] name=[vlan20] vlan-id=[VLAN-ID]
add address=[IP-ADDRESS] interface=vlan10 comment=[DESCRIPTION]
add address=[IP-ADDRESS] interface=vlan20 comment=[DESCRIPTION]
```
## [Routing Static Configuration]
```bash
Ip route add dst-address=[IP-DESTINATION/32] gateway=[PORT-NEIGHBOR]
Ip route add dst-address=[NETWORK-ADDRESS/30] gateway=[PORT-NEIGHBOR]
```
## [Routing OSPF Configuration]
/OSPF Interface
```bash
routing ospf instance set default router-id=[IP_LOOPBACK]
routing ospf interface add cost=1 interface=lo0 network-type=point-to-point passive=yes
routing ospf interface add authentication=md5 authentication-key=mikrotik123 cost=1 dead-interval=10s hello-interval=5s interface=[PORT] network-type=point-to-point
```
/OSPF Network Backbonne
```bash
routing ospf network add network=[NETWORK_ADDRESS] area=backbone <- [AREA=0.0.0.0] 
routing ospf network add network=[NETWORK_ADDRESS] area=backbone
routing ospf network add network=[NETWORK_ADDRESS] area=backbone
```
/OSPF Network Multi Area
```bash
routing ospf area add name=[OSPF_ID_A] area-id=[OSPF_ID_A]
routing ospf area add name=[OSPF_ID_B] area-id=[OSPF_ID_B]
routing ospf area add name=[OSPF_ID_C] area-id=[OSPF_ID_C]
routing ospf network add network=[NETWORK_ADDRESS] area=backbone
routing ospf network add network=[NETWORK_ADDRESS] area=[OSPF_ID_A]
routing ospf network add network=[NETWORK_ADDRESS] area=[OSPF_ID_B]
routing ospf network add network=[NETWORK_ADDRESS] area=[OSPF_ID_C]
```
## [Advertise BGP Configuration]
/Add IP Interface
```bash
Int bridge add name=lo01
Int bridge add name=lo02
Int bridge add name=lo03
Ip address add address=[NETWORK-ADDRESS/24] interface=lo01
Ip address add address=[NETWORK-ADDRESS/24] interface=lo02
Ip address add address=[NETWORK-ADDRESS/24] interface=lo03
```
/BGP Instance
```bash
routing bgp instance set default as=[AS-NUMBER] router-id=[IP-LO0PBACK]
routing bgp peer add name=[DESCRIPTION] remote-address=[IP-ADDRESS] remote-as=[AS-NUMBER] update-source=[PORT]
routing bgp peer add name=[DESCRIPTION] remote-address=[IP-ADDRESS] remote-as=[AS-NUMBER] update-source=[PORT]
```
/Advertise Network BGP
```bash
routing bgp network add network=[NETWORK-ADDRESS/24]
routing bgp network add network=[NETWORK-ADDRESS/24]
routing bgp network add network=[NETWORK-ADDRESS/24]
```
## [MPLS LDP Configuration]
```bash
mpls ldp interface add interface=[PORT]
mpls ldp interface add interface=[PORT]
mpls ldp set enabled=yes lsr-id=[IP_LOOPBACK] transport-address=[IP_LOOPBACK]
```
## [MPLS Service Configuration]
/VPLS Configuration
```bash
@$NODE A
interface vpls add disabled=no name=vpls-R2-To-R3 pw-type=tagged-ethernet remote-peer=2 vpls-id=2024:0
interface bridge add mtu=1500 name= vpls-R2-To-R3
interface bridge port add bridge= vpls-R2-To-R3 interface=ether2
interface bridge port add bridge=bridge-vpls interface= vpls-R2-To-R3 horizon=1

@$NODE B
interface vpls add disabled=no name=vpls-R2-To-R3 pw-type=tagged-ethernet remote-peer=2 vpls-id=2024:0
interface bridge add mtu=1500 name= vpls-R2-To-R3
interface bridge port add bridge= vpls-R2-To-R3 interface=ether2
interface bridge port add bridge=bridge-vpls interface= vpls-R2-To-R3 horizon=1
```
## [Routingg Filter]
```bash
routing filter add action=accept chain=ospf-out prefix[NETWORK-ADDRESS]
routing filteradd action=discard chain=ospf-out
routing filteradd action=accept chain=ospf-in prefix=[NETWORK-ADDRESS]
routing filteradd action=discard chain=ospf-in
routing filteradd action=accept chain=bgp-out prefix=[NETWORK-ADDRESS]
routing filteradd action=discard chain=bgp-out
routing filteradd action=accept chain=bgp-out prefix=[NETWORK-ADDRESS] set-bgp-prepend=2
routing filteradd action=discard chain=bgp-out
```
## [setup DHCP-Server]
/IP Pool
```bash
ip pool add name=dhcp_pool0 ranges=[IP ADDRESS - IP ADDRESS]
ip pool add name=dhcp_pool1 ranges=[IP ADDRESS - IP ADDRESS]
ip pool add name=dhcp_pool2 ranges=[IP ADDRESS - IP ADDRESS]
```
/IP DHCP-Server
```bash
ip dhcp-server add address-pool=dhcp_pool0 disabled=no interface=[PORT] name=[DESCRIPTION]
ip dhcp-server add address-pool=dhcp_pool1 disabled=no interface=[PORT] name=[DESCRIPTION]
ip dhcp-server add address-pool=dhcp_pool2 disabled=no interface=[PORT] name=[DESCRIPTION]
```
/Setup DHCP-Client for Uplink
```bash
ip dhcp-client add disabled=no interface=[PORT]
ip dhcp-client add interface=[PORT]
```
## [setup DNS manual]
```bash
ip dns set allow-remote-requests=yes servers=8.8.8.8
```
## [setup NAT]
```bash
ip firewall nat add action=masquerade chain=srcnat out-interface=[PORT]
```
## [Verification]
```bash
int print
ip address print
ip route print
ip dhcp-client print
ip dns print
ip firewall nat print
```
