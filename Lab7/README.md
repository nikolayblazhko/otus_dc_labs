# VXLAN. Multihoming
# Цель:
* Настроить отказоустойчивое подключение клиентов с использованием EVPN Multihoming.


# Описание/Пошаговая инструкция выполнения домашнего задания:
В этой самостоятельной работе мы ожидаем, что вы самостоятельно:

1. Подключите клиентов 2-я линками к различным Leaf
2. Настроите агрегированный канал со стороны клиента
3. Настроите multihoming для работы в Overlay сети. Если используете Cisco NXOS - vPC, если иной вендор - то ESI LAG (либо MC-LAG с поддержкой VXLAN)
4. Зафиксируете в документации - план работы, адресное пространство, схему сети, конфигурацию устройств
5. Опционально - протестировать отказоустойчивость - убедиться, что связнность не теряется при отключении одного из линков



# Выполнение:

## Таблица адресации:

Будем использовать iBGP AS 65000

| Device  | Interface    | IP Address     | Description                |
|:--------|:-------------|:---------------|:---------------------------|
| Spine1  | Loopback0    | 10.0.0.1/32    | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.1/32    | VTEP        |
|         | Eth1  | 10.0.2.0/31    | P2P линк к Leaf1-1          |
|         | Eth2  | 10.0.2.2/31    | P2P линк к Leaf2          |
|         | Eth3  | 10.0.2.4/31    | P2P линк к Leaf3          |
|         | Eth4  | 10.0.2.12/31    | P2P линк к Leaf1-2          |
|         |              |                |                            |
| Spine2  | Loopback0    | 10.0.0.2/32    | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.2/32    | VTEP       |
|         | Eth1  | 10.0.2.6/31    | P2P линк к Leaf1-1          |
|         | Eth2  | 10.0.2.8/31    | P2P линк к Leaf2          |
|         | Eth3  | 10.0.2.10/31   | P2P линк к Leaf3          |
|         | Eth4  | 10.0.2.14/31   | P2P линк к Leaf1-2          |
|         |              |                |                            |
| Leaf1-1   | Loopback0    | 10.0.0.11/32   | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.11/32   | VTEP address  |
|         | Eth1  | 10.0.2.1/31    | P2P линк к Spine1         |
|         | Eth2  | 10.0.2.7/31    | P2P линк к Spine2         |
| Leaf1-2   | Loopback0    | 10.0.0.14/32   | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.14/32   | VTEP address  |
|         | Eth1  | 10.0.2.13/31    | P2P линк к Spine1         |
|         | Eth2  | 10.0.2.15/31    | P2P линк к Spine2         |
|         |              |                |                            |
| Leaf2   | Loopback0    | 10.0.0.12/32   | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.12/32   | VTEP address  |
|         | Eth1  | 10.0.2.3/31    | P2P линк к Spine1         |
|         | Eth2  | 10.0.2.9/31    | P2P линк к Spine2         |
|         |              |                |                            |
| Leaf3   | Loopback0    | 10.0.0.13/32   | Underlay BGP Router-ID     |
|         | Loopback1    | 10.0.1.13/32   | VTEP address   |
|         | Eth1  | 10.0.2.5/31    | P2P линк к Spine1         |
|         | Eth2  | 10.0.2.11/31   | P2P линк к Spine2         |
| Client   | Eth1  | 172.16.100.2/24 |                          |
| VPC_2   | Eth1  | 172.16.200.4/24 |                          |


## Схема:

![Схема](images/map.png)



## Конфигурации устрайств(Также в формате файлов в папке проекта):

### Конфигурация Spine1:

```
hostname spine1
vdc spine1 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

nv overlay evpn
feature ospf
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay

username admin password 5 $5$PDMDDA$FZOlhY7DR3luhGv4P.EflLoo25/ilOyPrGAvc90vst5  role network-admin
ip domain-lookup
copp profile strict
snmp-server user admin network-admin auth md5 0143F22DBBD5929C4CAEBAF2C4229904BBAF priv aes-128 057BA22CC2E0A6BA4FD2D290CE2A931ED69F localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

vlan 1

vrf context management

interface Vlan1

interface Ethernet1/1
  description p2p-leaf1
  no switchport
  mtu 9216
  ip address 10.0.2.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  description p2p-leaf2
  no switchport
  mtu 9216
  ip address 10.0.2.2/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  description p2p-leaf3
  no switchport
  mtu 9216
  ip address 10.0.2.4/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/4

interface Ethernet1/5

interface Ethernet1/6

interface Ethernet1/7

interface Ethernet1/8

interface Ethernet1/9

interface Ethernet1/10

interface Ethernet1/11

interface Ethernet1/12

interface Ethernet1/13

interface Ethernet1/14

interface Ethernet1/15

interface Ethernet1/16

interface Ethernet1/17

interface Ethernet1/18

interface Ethernet1/19

interface Ethernet1/20

interface Ethernet1/21

interface Ethernet1/22

interface Ethernet1/23

interface Ethernet1/24

interface Ethernet1/25

interface Ethernet1/26

interface Ethernet1/27

interface Ethernet1/28

interface Ethernet1/29

interface Ethernet1/30

interface Ethernet1/31

interface Ethernet1/32

interface Ethernet1/33

interface Ethernet1/34

interface Ethernet1/35

interface Ethernet1/36

interface Ethernet1/37

interface Ethernet1/38

interface Ethernet1/39

interface Ethernet1/40

interface Ethernet1/41

interface Ethernet1/42

interface Ethernet1/43

interface Ethernet1/44

interface Ethernet1/45

interface Ethernet1/46

interface Ethernet1/47

interface Ethernet1/48

interface Ethernet1/49

interface Ethernet1/50

interface Ethernet1/51

interface Ethernet1/52

interface Ethernet1/53

interface Ethernet1/54

interface Ethernet1/55

interface Ethernet1/56

interface Ethernet1/57

interface Ethernet1/58

interface Ethernet1/59

interface Ethernet1/60

interface Ethernet1/61

interface Ethernet1/62

interface Ethernet1/63

interface Ethernet1/64

interface mgmt0
  vrf member management

interface loopback0
  description Router-ID
  ip address 10.0.0.1/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.1/32
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.1
router bgp 65000
  template peer LEAF
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
  neighbor 10.0.1.11
    inherit peer LEAF
    address-family l2vpn evpn
  neighbor 10.0.1.12
    inherit peer LEAF
    address-family l2vpn evpn
  neighbor 10.0.1.13
    inherit peer LEAF
    address-family l2vpn evpn

```

### Конфигурация Spine2:

```
hostname spine2
vdc spine2 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

nv overlay evpn
feature ospf
feature bgp
feature vn-segment-vlan-based

username admin password 5 $5$OGMJAP$9RHIN44HoXSOsqG.t1QGgaA1fGh6PxBm.YB9tRtxDNB  role network-admin
ip domain-lookup
copp profile strict
snmp-server user admin network-admin auth md5 01564371F4AD7ECFEC136F31472AB5F2B3F2 priv aes-128 481E4372F7F17CD3CB5B7A33582083ACF6F7 localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

vlan 1

vrf context management

interface Ethernet1/1
  description p2p-leaf1
  no switchport
  mtu 9216
  ip address 10.0.2.6/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  description p2p-leaf2
  no switchport
  mtu 9216
  ip address 10.0.2.8/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  description p2p-leaf3
  no switchport
  mtu 9216
  ip address 10.0.2.10/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/4

interface Ethernet1/5

interface Ethernet1/6

interface Ethernet1/7

interface Ethernet1/8

interface Ethernet1/9

interface Ethernet1/10

interface Ethernet1/11

interface Ethernet1/12

interface Ethernet1/13

interface Ethernet1/14

interface Ethernet1/15

interface Ethernet1/16

interface Ethernet1/17

interface Ethernet1/18

interface Ethernet1/19

interface Ethernet1/20

interface Ethernet1/21

interface Ethernet1/22

interface Ethernet1/23

interface Ethernet1/24

interface Ethernet1/25

interface Ethernet1/26

interface Ethernet1/27

interface Ethernet1/28

interface Ethernet1/29

interface Ethernet1/30

interface Ethernet1/31

interface Ethernet1/32

interface Ethernet1/33

interface Ethernet1/34

interface Ethernet1/35

interface Ethernet1/36

interface Ethernet1/37

interface Ethernet1/38

interface Ethernet1/39

interface Ethernet1/40

interface Ethernet1/41

interface Ethernet1/42

interface Ethernet1/43

interface Ethernet1/44

interface Ethernet1/45

interface Ethernet1/46

interface Ethernet1/47

interface Ethernet1/48

interface Ethernet1/49

interface Ethernet1/50

interface Ethernet1/51

interface Ethernet1/52

interface Ethernet1/53

interface Ethernet1/54

interface Ethernet1/55

interface Ethernet1/56

interface Ethernet1/57

interface Ethernet1/58

interface Ethernet1/59

interface Ethernet1/60

interface Ethernet1/61

interface Ethernet1/62

interface Ethernet1/63

interface Ethernet1/64

interface mgmt0
  vrf member management

interface loopback0
  description Router-ID
  ip address 10.0.0.2/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.2/32
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.2
router bgp 65000
  template peer LEAF
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
  neighbor 10.0.1.11
    inherit peer LEAF
    address-family l2vpn evpn
  neighbor 10.0.1.12
    inherit peer LEAF
    address-family l2vpn evpn
  neighbor 10.0.1.13
    inherit peer LEAF
    address-family l2vpn evpn

no logging console

```

### Конфигурация Leaf1-1:

```



!Command: show running-config
!Running configuration last done at: Mon Feb 23 09:31:46 2026
!Time: Mon Feb 23 09:32:01 2026

version 10.5(2) Bios:version  
hostname leaf1-1
vdc leaf1-1 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

cfs eth distribute
nv overlay evpn
feature ospf
feature bgp
feature pim
feature interface-vlan
feature vn-segment-vlan-based
feature lacp
feature vpc
feature nv overlay

username admin password 5 $5$MAIGLD$D0bL5CZfbUF795Paye.3nuVr55iV3l5ABZ18FctQDI4  role network-admin
ip domain-lookup
copp profile strict
hardware access-list tcam region racl 0
hardware access-list tcam region arp-ether 256
snmp-server user admin network-admin auth md5 482F0C7824295A29FCF6FC084E0F33D5102D priv aes-128 174C7C292C3D4D28C4C1FB5F080618C20023 localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

fabric forwarding anycast-gateway-mac 0001.0001.0001
ip pim rp-address 10.0.0.99 group-list 224.0.0.0/4
ip pim ssm range 232.0.0.0/8
vlan 1,100,300,1000,3100
vlan 100
  name VLAN_Clients
  vn-segment 10100
vlan 300
  name VLAN_Servers
  vn-segment 10300
vlan 3100
  vn-segment 50100

route-map fabric-rmap permit 10
  match tag 12345 
vrf context Clients-VRF
  vni 50100
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
vrf context management
switching-mode store-forward
vpc domain 1
  peer-keepalive destination 192.168.0.2 source 192.168.0.1
  peer-gateway
  auto-recovery
  ip arp synchronize


interface Vlan1
  no ip redirects
  no ipv6 redirects

interface Vlan100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip address 172.16.100.1/24 tag 12345
  no ipv6 redirects
  fabric forwarding mode anycast-gateway

interface Vlan300
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip address 172.16.200.1/24 tag 12345
  no ipv6 redirects
  fabric forwarding mode anycast-gateway

interface Vlan3100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip forward
  no ipv6 redirects

interface port-channel1
  switchport mode trunk
  spanning-tree port type network
  vpc peer-link

interface port-channel2
  description Client
  switchport mode trunk
  switchport trunk allowed vlan 100
  vpc 2

interface nve1
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10000
    ingress-replication protocol bgp
  member vni 10100
    suppress-arp
    mcast-group 239.1.1.100
  member vni 10300
    suppress-arp
    mcast-group 239.1.1.200
  member vni 30100 associate-vrf
  member vni 30300 associate-vrf
  member vni 50100 associate-vrf

interface Ethernet1/1
  description p2p-spine1
  no switchport
  mtu 9216
  ip address 10.0.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  description p2p-spine2
  no switchport
  mtu 9216
  ip address 10.0.2.7/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  description Client
  switchport mode trunk
  switchport trunk allowed vlan 100
  channel-group 2 mode active

interface Ethernet1/4

interface Ethernet1/5

interface Ethernet1/6
  description VPC peer-link
  switchport mode trunk
  channel-group 1 mode active

interface Ethernet1/7
  description VPC peer-link
  switchport mode trunk
  channel-group 1 mode active



interface mgmt0
  vrf member management
  ip address 192.168.0.1/24

interface loopback0
  description Router-ID
  ip address 10.0.0.11/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.11/32
  ip address 10.10.1.0/32 secondary
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.11
router bgp 65000
  address-family l2vpn evpn
  template peer SPINE
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.1.1
    inherit peer SPINE
  neighbor 10.0.1.2
    inherit peer SPINE
  vrf Clients-VRF
    address-family ipv4 unicast
      redistribute direct route-map fabric-rmap
evpn
  vni 10100 l2
    rd auto
    route-target import auto
    route-target export auto
  vni 10300 l2
    rd auto
    route-target import auto
    route-target export auto


!


!end



```

### Конфигурация Leaf1-2:

```


!Command: show running-config
!Running configuration last done at: Mon Feb 23 09:32:12 2026
!Time: Mon Feb 23 09:32:13 2026

version 10.5(2) Bios:version  
hostname leaf1-2
vdc leaf1-2 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

cfs eth distribute
nv overlay evpn
feature ospf
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature lacp
feature vpc
feature nv overlay

username admin password 5 $5$IODFPJ$qgK9VgMBaQ/s/w5e/7Ad8tLV1zhW6Zro/FnL/VTTItC  role network-admin
ip domain-lookup
copp profile strict
hardware access-list tcam region racl 0
hardware access-list tcam region arp-ether 256
snmp-server user admin network-admin auth md5 366EFBEE80B9A311A91FBE99616D0B4830BA priv aes-128 364EA6A5D5E9F619B706C68D7837401873A3 localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

fabric forwarding anycast-gateway-mac 0001.0001.0001
vlan 1,100,300,1000,3100
vlan 100
  name VLAN_Clients
  vn-segment 10100
vlan 300
  name VLAN_Servers
  vn-segment 10300
vlan 3100
  vn-segment 50100

route-map fabric-rmap permit 10
  match tag 12345 
vrf context Clients-VRF
  vni 50100
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
vrf context management
switching-mode store-forward
vpc domain 1
  peer-keepalive destination 192.168.0.1 source 192.168.0.2
  peer-gateway
  auto-recovery
  ip arp synchronize


interface Vlan1
  no ip redirects
  no ipv6 redirects

interface Vlan100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip address 172.16.100.1/24 tag 12345
  no ipv6 redirects
  fabric forwarding mode anycast-gateway

interface Vlan300
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip address 172.16.200.1/24 tag 12345
  no ipv6 redirects
  fabric forwarding mode anycast-gateway

interface Vlan3100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip forward
  no ipv6 redirects

interface port-channel1
  switchport
  switchport mode trunk
  spanning-tree port type network
  vpc peer-link

interface port-channel2
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100
  vpc 2

interface nve1
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10000
    ingress-replication protocol bgp
  member vni 10100
    suppress-arp
    mcast-group 239.1.1.100
  member vni 10300
    suppress-arp
    mcast-group 239.1.1.200
  member vni 30100 associate-vrf
  member vni 30300 associate-vrf
  member vni 50100 associate-vrf

interface Ethernet1/1
  description p2p-spine1
  mtu 9216
  ip address 10.0.2.13/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  mtu 9216
  ip address 10.0.2.15/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  lacp rate fast
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100
  channel-group 2 mode active
  no shutdown

interface Ethernet1/4

interface Ethernet1/5

interface Ethernet1/6
  description VPC peer-link
  switchport
  switchport mode trunk
  channel-group 1 mode active
  no shutdown

interface Ethernet1/7
  description VPC peer-link
  switchport
  switchport mode trunk
  channel-group 1 mode active
  no shutdown


interface mgmt0
  vrf member management
  ip address 192.168.0.2/24

interface loopback0
  description Router-ID
  ip address 10.0.0.14/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.14/32
  ip address 10.10.1.0/32 secondary
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.14
router bgp 65000
  router-id 10.0.0.14
  address-family l2vpn evpn
  template peer SPINE
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.1.1
    inherit peer SPINE
  neighbor 10.0.1.2
    inherit peer SPINE
  vrf Clients-VRF
    address-family ipv4 unicast
      redistribute direct route-map fabric-rmap
evpn
  vni 10100 l2
    rd auto
    route-target import auto
    route-target export auto
  vni 10300 l2
    rd auto
    route-target import auto
    route-target export auto


!


!end


```

### Конфигурация Leaf2:

```



!Command: show running-config
!Running configuration last done at: Sun Feb 22 10:56:26 2026
!Time: Sun Feb 22 10:56:26 2026

version 10.5(2) Bios:version  
hostname leaf2
vdc leaf2 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

nv overlay evpn
feature ospf
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay

username admin password 5 $5$POGLGE$BkmJ3HTT.8lAeLbLepSyIcz25a9O.A84pemRG8mA/60  role network-admin
ip domain-lookup
copp profile strict
hardware access-list tcam region racl 0
hardware access-list tcam region arp-ether 256
snmp-server user admin network-admin auth md5 054ACF22495C9ABA83EC3C7A3F416AB46085 priv aes-128 5335917EC31ED7AB8CB0733F671F3BCA40FA localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

fabric forwarding anycast-gateway-mac 0001.0001.0001
vlan 1,100,300,3100
vlan 100
  name VLAN_Clients
  vn-segment 10100
vlan 300
  name VLAN_Servers
  vn-segment 10300
vlan 3100
  vn-segment 50100

route-map fabric-rmap permit 10
  match tag 12345 
vrf context Clients-VRF
  vni 50100
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
vrf context management


interface Vlan1

interface Vlan100
  no shutdown
  vrf member Clients-VRF
  ip address 172.16.100.1/24 tag 12345
  fabric forwarding mode anycast-gateway

interface Vlan300
  no shutdown
  vrf member Clients-VRF
  ip address 172.16.200.1/24 tag 12345
  fabric forwarding mode anycast-gateway

interface Vlan3100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip forward

interface nve1
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10100
    suppress-arp
    mcast-group 239.1.1.100
  member vni 10300
    suppress-arp
    mcast-group 239.1.1.200
  member vni 30100 associate-vrf
  member vni 30300 associate-vrf
  member vni 50100 associate-vrf

interface Ethernet1/1
  description p2p-spine1
  no switchport
  mtu 9216
  ip address 10.0.2.3/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  description p2p-spine2
  no switchport
  mtu 9216
  ip address 10.0.2.9/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  description PC-2
  switchport access vlan 300


interface mgmt0
  vrf member management

interface loopback0
  description Routed-ID
  ip address 10.0.0.12/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.12/32
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.12
router bgp 65000
  address-family ipv4 unicast
  address-family l2vpn evpn
  template peer SPINE
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.1.1
    inherit peer SPINE
  neighbor 10.0.1.2
    inherit peer SPINE
  vrf Clients-VRF
    address-family ipv4 unicast
      redistribute direct route-map fabric-rmap
evpn
  vni 10100 l2
    rd auto
    route-target import auto
    route-target export auto
  vni 10300 l2
    rd auto
    route-target import auto
    route-target export auto


!


!end



```

### Конфигурация Leaf3:

```




!Command: show running-config
!Running configuration last done at: Sun Feb 22 10:46:19 2026
!Time: Sun Feb 22 10:46:22 2026

version 10.5(2) Bios:version  
hostname leaf3
vdc leaf3 id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

nv overlay evpn
feature ospf
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay

username admin password 5 $5$DJGBNO$MwliiDJyQmsKhwnWk0FG0DaNBsvVaWk3Tu9VM7C.uC6  role network-admin
ip domain-lookup
copp profile strict
hardware access-list tcam region racl 0
hardware access-list tcam region arp-ether 256
snmp-server user admin network-admin auth md5 21408A6F77888DEE927F4C9E4B81F8BED30F priv aes-128 174DA52E3B8F948EE90E1F9D409AF4E48B25 localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

fabric forwarding anycast-gateway-mac 0001.0001.0001
vlan 1,10,100,300,3100
vlan 10
  vn-segment 10000
vlan 100
  name VLAN_Clients
  vn-segment 10100
vlan 300
  name VLAN_Servers
  vn-segment 10300
vlan 3100
  vn-segment 50100

route-map fabric-rmap permit 10
  match tag 12345 
vrf context Clients-VRF
  vni 50100
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
vrf context management


interface Vlan1

interface Vlan100
  no shutdown
  vrf member Clients-VRF
  ip address 172.16.100.1/24 tag 12345
  fabric forwarding mode anycast-gateway

interface Vlan300
  vrf member Clients-VRF
  ip address 172.16.200.1/24 tag 12345
  fabric forwarding mode anycast-gateway

interface Vlan3100
  no shutdown
  vrf member Clients-VRF
  no ip redirects
  ip forward

interface nve1
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10100
    suppress-arp
    mcast-group 239.1.1.100
  member vni 10300
    suppress-arp
    mcast-group 239.1.1.200
  member vni 30100 associate-vrf
  member vni 30300 associate-vrf
  member vni 50100 associate-vrf

interface Ethernet1/1
  description p2p-spine1
  no switchport
  mtu 9216
  ip address 10.0.2.5/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  description p2p-spine2
  no switchport
  mtu 9216
  ip address 10.0.2.11/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  description Server
  switchport access vlan 300


interface mgmt0
  vrf member management

interface loopback0
  description Router-ID
  ip address 10.0.0.13/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  description VTEP
  ip address 10.0.1.13/32
  ip router ospf 1 area 0.0.0.0
icam monitor scale

line console
line vty
router ospf 1
  router-id 10.0.0.13
router bgp 65000
  address-family ipv4 unicast
  address-family l2vpn evpn
  template peer SPINE
    remote-as 65000
    update-source loopback1
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.1.1
    inherit peer SPINE
  neighbor 10.0.1.2
    inherit peer SPINE
  vrf Clients-VRF
    address-family ipv4 unicast
      redistribute direct route-map fabric-rmap
evpn
  vni 10100 l2
    rd auto
    route-target import auto
    route-target export auto
  vni 10300 l2
    rd auto
    route-target import auto
    route-target export auto


!


!end



```

### Конфигурация Client:

```



!Command: show running-config
!Running configuration last done at: Mon Feb 23 09:29:37 2026
!Time: Mon Feb 23 09:29:38 2026

version 10.5(2) Bios:version  
hostname client
vdc client id 1
  limit-resource vlan minimum 16 maximum 4094
  limit-resource vrf minimum 2 maximum 4096
  limit-resource port-channel minimum 0 maximum 511
  limit-resource m4route-mem minimum 58 maximum 58
  limit-resource m6route-mem minimum 8 maximum 8

feature interface-vlan
feature lacp

username admin password 5 $5$KELCFG$yX9wX5EzApVJQ58ak8CmbdZ12AsOwMAOC.vZcgGiXK.  role network-admin
ip domain-lookup
copp profile strict
snmp-server user admin network-admin auth md5 21457E1E8659C2C8F22423FBF35BC3E1FDF7 priv aes-128 175C1A079B5CA5FECD2279BFBE1F9BD5F4E9 localizedV2key
rmon event 1 log trap public description FATAL(1) owner PMON@FATAL
rmon event 2 log trap public description CRITICAL(2) owner PMON@CRITICAL
rmon event 3 log trap public description ERROR(3) owner PMON@ERROR
rmon event 4 log trap public description WARNING(4) owner PMON@WARNING
rmon event 5 log trap public description INFORMATION(5) owner PMON@INFO

ip route 0.0.0.0/0 172.16.100.1
vlan 1,100

vrf context management

interface Vlan1

interface Vlan100
  no shutdown
  ip address 172.16.100.2/24

interface port-channel2
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100

interface Ethernet1/1
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100
  channel-group 2 mode active
  no shutdown

interface Ethernet1/2
  lacp rate fast
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100
  channel-group 2 mode active
  no shutdown

interface Ethernet1/3

interface Ethernet1/4

interface Ethernet1/5

interface Ethernet1/6

interface Ethernet1/7

interface Ethernet1/8

interface Ethernet1/9

interface Ethernet1/10

interface Ethernet1/11

interface Ethernet1/12

interface Ethernet1/13

interface Ethernet1/14

interface Ethernet1/15

interface Ethernet1/16

interface Ethernet1/17

interface Ethernet1/18

interface Ethernet1/19

interface Ethernet1/20

interface Ethernet1/21

interface Ethernet1/22

interface Ethernet1/23

interface Ethernet1/24

interface Ethernet1/25

interface Ethernet1/26

interface Ethernet1/27

interface Ethernet1/28

interface Ethernet1/29

interface Ethernet1/30

interface Ethernet1/31

interface Ethernet1/32

interface Ethernet1/33

interface Ethernet1/34

interface Ethernet1/35

interface Ethernet1/36

interface Ethernet1/37

interface Ethernet1/38

interface Ethernet1/39

interface Ethernet1/40

interface Ethernet1/41

interface Ethernet1/42

interface Ethernet1/43

interface Ethernet1/44

interface Ethernet1/45

interface Ethernet1/46

interface Ethernet1/47

interface Ethernet1/48

interface Ethernet1/49

interface Ethernet1/50

interface Ethernet1/51

interface Ethernet1/52

interface Ethernet1/53

interface Ethernet1/54

interface Ethernet1/55

interface Ethernet1/56

interface Ethernet1/57

interface Ethernet1/58

interface Ethernet1/59

interface Ethernet1/60

interface Ethernet1/61

interface Ethernet1/62

interface Ethernet1/63

interface Ethernet1/64

interface mgmt0
  vrf member management
icam monitor scale

line console
line vty


!


!end


```

### Проверка:

1. Проверим настройки VPC:

    1.1. На Leaf1-1:

    ![Схема1](images/vpc_leaf1.png)

    1.2.  На Leaf1-2:

    ![Схема2](images/vpc_leaf2.png)

2. Убедимся что есть ping от Client(172.16.100.2) к VPC_2(172.16.200.4):

    2.1. Client:

    ![Схема3](images/ping1.png)


3. Проверка что есть пинг при одном выключенном интерфейсе в port-channel :
   2.1. с VPC_1 на VPC2:

    ![Схема4](images/ping2.png)





