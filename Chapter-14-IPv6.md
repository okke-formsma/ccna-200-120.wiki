# IPv6 header
* Only 40 bytes. Contains Version, traffic class, flow label, payload length, next heaer, hop limit, SA, DA

# Address types
* *Global unicast (2000::/3)* Publicly routable. /23 = registry, /32 = isp prefix, /48 = company, /64 = subnet, /128 = interface ID
* *Link-local addresses (FE80::/10)* Not-routed local network.
* *Unique local addresses (FC00::/7)* ?
* *Anycast* "one-to-nearest address". Top 128 addresses of any /64.

# Reserved addresses
* *::* equal to 0.0.0.0, address before DHCP
* *::1* 127.0.0.1
* *0:0:0:0:0:0:192.168.100.1* IPv4 address in IPv6 environment
* *2000::/3* Global unicast range
* *FC00::/7* Unique local unicast range
* *FE80::/10* Link-local unicast range
* *FF00::/8* Multicast range
* *2001:0DB8::/32* Reserved for examples
* *3FFF:FFF::/32* Reserved for examples
* *2002::/16* IPv6-to-4 tunneling

# IPv6 base config
* `(config)#ipv6 unicast-routing` enables routing
* `(config-if)#ipv6 address 2001:db8:3c4d::1987/64` sets ip address
* `(config-if)#ipv6 address 2001:db8:3c4d:1::/64 eui-64` sets ip address interface ID to MAC address
* `(config-if)#ipv6 enable` picks link-local address

# EUI 64
* 0060:d673:1987 -> 0260:d6FF:FE73:1987 (FFFE inserted in middle, 7th bit flipped)

# Autoconfiguration
1. Router Sollicitation (RS) request to FF02::2 (all-router multicast). ICMP type 133.
2. Router Advertisement (RA) answer to FF02::1 (all-nodes multicast). ICMP type 134. Includes prefix. Is also sent periodically.
* `(config-if)#ipv6 address autoconfig default` configs IPv6 address & default route automatically

# DHCPv6
* Still needed for DNS & address pools
* No RA? DHCP solicit message to multicast ff02::1:2 (all dhcp servers & relays)

# ICMPv6
* Used for MTU discovery on the path
* Used for neighbor discovery (= IPv6 ARP)
* Router Solicitation (RS) FF02::2
* Router Advertisemetns (RA) FF02::1
* Neighbor Solicitation (NS)
* Neighbor Advertisement (NA)
* Duplicate Address Detection (DAD)

# Static routing
* `ipv6 route ::/0 gi0/0` sets up default route to gi0/0
* `ipv6 route 2001:1234:4321:1::/64 2001:db8:43:91::1` sets up route to /64 network to next-hop ...91::1

# OSPFv3
* `R(config)#ipv6 router ospf 10` 
* `R(config-rtr)#router-id 1.1.1.1` set RID in global config
* `R(config-if)#ipv6 ospf 10 area 0` set interface to ospf process 10, area 0

* `sh ipv6 route ospf` shows ospf routes
* `sh ipv6 protocols` shows shows which interfaces run which routing protocols
* `sh ipv6 ospf neighbor`
* `sh ipv6 interfaces [brief]`

* `debug ipv6 ospf packet` (`un all` removes all debugging output)
* `debug ipv6 ospf hello`