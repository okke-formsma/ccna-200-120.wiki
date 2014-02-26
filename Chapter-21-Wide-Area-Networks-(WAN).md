* WAN is leased from SP, LAN is owned

# Serial 
* *DCE* Data Communication Equipment requires clockrate to be set
* *DTE* Data Terminal Equipment does not require clockrate to be set
* `R#sh controllers s0/0/0` shows if it's DCE or DTE.

# PPP Point-to-Point Protocol
Session establishment
* *Link establishment phase* 
* *Authentication phase*
* *Network layer protocol phase* 
```
R(config)#int s0
R(config-if)#encapsulation ppp
```
ppp authentication
```
R(config)#hostname R1
R1(config)#username R2 password CaseSensitive
R1(config)#int s0/0
R1(config-if)#ip address 10.0.1.1 255.255.255.0
R1(config-if)#clock rate 64000
R1(config-if)#bandwidth 512
R1(config-if)#encapsulation ppp
R1(config-if)#ppp authentication chap   ! checks passwords, pap does not
```
* Line protocol down? check encapsulation, passwords, hostname, ip addresses. `debug ppp authentication`

# Frame relay
```
R(config)#int s0
R(config-if)#encapsulation frame-relay [ietf]
R(config-if)#frame-relay interface-dlci 124    ! use manual DLCI
```
## Debugging
* `show frame-relay map` shows inverse arp (IP-to-DLCI mapping)
* `(config-if)#frame-relay lmi-type` can be set if it's non-cisco
* `sh frame map` in FECN forward packet congestion = local pvc congested, in BECN backward congestion = remote pvg congested

## LMI statuses
* *active* all ok
* *inactive* router or switch config issue
* *deleted* local DCE switch does not recognise DLCI

## Split horizon
OSPF & Eigrp can't send updates over point-to-multipoint links. Create subinterfaces:
```
BAD:
int s0/0
 ip address 192.168.10.1 255.255.255.0
 encapsulation frame-relay
 frame-relay interface-dlci 101
 frame-relay interface-dlci 102
!
GOOD:
int s0/0
 no ip address
 encapsulation frame-relay
int s0/0.101 point-to-point
 ip address 192.168.10.1 255.255.255.252
 frame-relay interface-dlci 101
int s0/0.102 point-to-point
 ip address 192.168.10.5 255.255.255.252
 frame-relay interface-dlci 102
```

# VPN
* *security* encryption & authentication
* *cost savings* no p2p service required
* *scalability* easy to scale, users on the move
* *compatbility* use any internet connection

## Tunnel
```
R(config)#int tunnel 0
R(config-if)#tunnel mode gre ip
R(config-if)#ip address 192.168.10.1 255.255.255.0
R(config-if)#tunnel source 63.1.1.1
R(config-if)#tunnel destination 63.1.1.2
```
 