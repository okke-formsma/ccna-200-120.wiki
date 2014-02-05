* vlan's make broadcast domains smaller
* vlan's make security possible

# Frame tagging
* 802.1q tag is a field in ethernet header. CRC needs to be recalculated
* ISL is an alternative to 802.1q, but eol.
* Vlans 1, 1002-1005, 4000+ are reserved
* Vlan 1 is default

# Inter-vlan routing (IVR)
* Router on a stick (single interface, many vlans)
* Switchted Virtual Interface (IVR) does this within a switch

# Dynamic Trunk Protocol (DTP)
* Cisco protocol for trunking automatically, picks between dot1q or ISL.
* `show interfaces trunk`

# Commands
* Create vlan `vlan 2`
* Name vlan `name xxx`
* Show access ports `sh vlan`
* Show port info `sh interfaces fastEthernet 0/15 switchport`
* Show port info `sh interfaces fastEthernet 0/15 trunk`

## configuring switch ports
Access port
```
S#config t
S(config)#int fa0/3
S(config-if)#switchport mode access
S(config-if)#switchport access vlan 3
```

Trunking
```
S(config)#int range f0/15-18
S(config-if-range)#switchport trunk encapsulation dot1q
S(config-if-range)#switchport mode trunk 
S(config-if-range)#switchport nonegotiate
```

Remove vlan from trunk
```
S(config)#int range f0/15-18
S(config-if-range)#switchport trunk allowed vlan remove 4,6,12-15
```

Change native vlan
`switchport trunk native vlan 4`

Set IP address on switch
```
S(config)#int vlan 1
S(config-if)#ip address 192.168.10.2 255.255.255.0
S(config-if)#no shutdown
S(config-if)#exit
S(config-if)#ip default-gateway 192.168.10.1
```

## Configure router for vlan routing
```
R(config)#int fa0/0
R(config-if)#ip address 192.168.10.1 255.255.255.240
R(config-if)#no shutdown
R(config-if)#int f0/0.2
R(config-subif)#encapsulation dot1q 2
R(config-subif)#ip address 192.168.10.17 255.255.255.240
R(config-subif)#int f0/0.3
R(config-subif)#encapsulation dot1q 3
R(config-subif)#ip address 192.168.10.33 255.255.255.240
```

## Configure IVR in multilayer switch
```
ip routing
int vlan 10
 ip address 192.168.10.1 255.255.255.0
int vlan 20
 ip address 192.168.20.1 255.255.255.0
```