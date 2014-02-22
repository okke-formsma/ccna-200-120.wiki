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
* Hello messages every 3 seconds to mc 224.0.0.102 UDP 3222
* *Active Virtual Gateway* (AVG) assigns mac address to each member
* *Active Virtual Forwarder* (AVF) forwards packets sent to their mac address

* AVG responds to ARP requests for the virtual router with a virtual mac assigned to the AVFs

```
R1(config-if)#glbp 1 ip 10.1.1.10
R1(config-if)#glbp 1 name HSRP_test
R1(config-if)#glbp 1 priority 110
```
`show glbp`

# Syslog
```
logging 172.16.10.1
service timestamps log datetime msec
logging trap warnings
```

* 0. Emergencies
* 1. Alerts
* 2. Critical
* 3. Errors
* 4. Warnings
* 5. Notifications
* 6. Informational
* 7. Debugging

# Simple Network Management Protocol (SNMP)
* Gathers data from devices. RW-config (without traps):
```
snmp-server community Okke rw
snmp-server location Utrecht
snmp-server contact Okke Formsma
ip access-list standard SNMP_access_NMS
 permit host 192.168.1.24
```

## Netflow
* IP traffic information
blah