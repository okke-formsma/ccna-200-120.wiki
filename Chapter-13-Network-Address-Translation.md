# Network Address Translation (NAT)
## Static NAT
```
ip nat inside source static 10.1.1.1 170.46.2.2
interface Ethernet0
 ip address 10.1.1.10 255.255.255.0
 ip nat inside
!
interface Serial0
 ip address 170.46.2.1 255.255.255.0
 ip nat outside
```

## Dynamic NAT
```
ip nat pool okke 170.168.2.3 170.168.2.254 netmask 255.255.255.0
ip nat inside source list 1 pool okke
!
interface Ethernet0
 ip address 10.1.1.10 255.255.255.0
 ip nat inside
!
interface Serial0
 ip address 170.168.2.1 255.255.255.0
 ip nat outside
!
access-list 1 permit 10.1.1.0 0.0.0.255
!
```

## Verifications
`show ip nat translations`
`debug ip nat`

