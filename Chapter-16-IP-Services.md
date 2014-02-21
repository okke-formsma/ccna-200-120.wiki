* Virtual Router Redundancy Protocol (VRRP)
* Gateway Load Balancing Protocol (GLBP)
* First Hop Redundancy Protocol (FHRP)

# Proxy ARP
Router responts to ARP for ip address as if it's in the local subnet. 

# First Hop Redundancy Protocols (FHRP)
Share one IP over multiple devices (and a virtual MAC)

## Hot Standby Router Protocol (HSRP)
* Cisco proprietary
* Standby group: Virtual & Active & Standby (&standby 2, ...)
* Hello timer (3 sec), Hold timer (10 sec), active timer, standby timer.
* HSRP mac: 24*vendor ID (0000.0c) + 16*HSRP id (07.ac) + 8*Group no (0a) => 0000.0c07.ac0a

## Virtual Router Redundancy Protocol (VRRP)
* Open protocol

## Gateway Load Balancing Protocol (GLBP)
