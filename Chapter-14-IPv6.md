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