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
* Cisco protocol for trunking automatically
* `show interfaces trunk`

# Commands
* Create vlan `vlan 2`
* Name vlan `name xxx`
* Show access ports `sh vlan`
* Show port info `sh interfaces fastEthernet 0/15 switchport`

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
```