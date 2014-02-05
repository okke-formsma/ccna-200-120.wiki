# Access lists (ACL)

* *Standard access list*: filter on source address. 
* *Extended access list*: filter on many layer3 and layer4 header fields

On border routers:
* Deny source addresses from internal networks
* Deny localhost addresses (127.0.0.0/8)
* Deny reserved private addresses (RFC 1918)
* Deny any addresses in the IP multicast range (224.0.0.0/4)

## Standard access lists
* range 1-99 and 1300-1999

`R(config)#access-list 10 deny 172.16.24.0 0.0.3.255` blocks from 172.16.24.0 through 172.16.27.255
