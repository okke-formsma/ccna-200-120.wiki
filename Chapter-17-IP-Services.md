# Proxy ARP
Router responds to ARP for ip address as if it has multiple interfaces to a local subnet. 

# First Hop Redundancy Protocols (FHRP)
Share one IP over multiple devices (and a virtual MAC)

## Hot Standby Router Protocol (HSRP)
* Cisco proprietary
* Standby group: Virtual & Active & Standby (&standby 2, ...)
* Hello timer (3 sec), Hold timer (10 sec), active timer, standby timer.
* HSRP mac: 24*vendor ID (0000.0c) + 16*HSRP id (07.ac) + 8*Group no (0a) => 0000.0c07.ac0a

```
R1(config-if)#standy 1 ip 10.1.1.10
R1(config-if)#standy 1 name HSRP_test
R1(config-if)#standy 1 priority 110
```
`show standby`

## Virtual Router Redundancy Protocol (VRRP)
* Open protocol
* Allows load sharing

## Gateway Load Balancing Protocol (GLBP)
* 