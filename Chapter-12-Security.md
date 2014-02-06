# Access lists (ACL)

* *Standard access list*: filter on source address. 
* *Extended access list*: filter on many layer3 and layer4 header fields
* *Named access list*: Can be both, with a name.
* Only two access lists per interface: one incoming, one outgoing

On border routers:
* Deny source addresses from internal networks
* Deny localhost addresses (127.0.0.0/8)
* Deny reserved private addresses (RFC 1918)
* Deny any addresses in the IP multicast range (224.0.0.0/4)

## Standard access lists
* range 1-99 and 1300-1999

block 172.16.24.0 through 172.16.27.255 outgoing from 0/1
```
R(config)#access-list 10 deny 172.16.24.0 0.0.3.255
R(config)#int fa0/1
R(config-if)#ip access-group 10 out
```

## Extended access lists
* range 100-199 and 2000-2699

```
R(config)#access-list 110 remark Block TCP on port 3 to Bob
R(config)#access-list 110 deny tcp any host 172.16.30.2 eq 3 
R(config)#access-list 110 deny tcp any 172.16.30.2 0.0.0.0 eq 3 #same
#always add the following line; last line is always deny all!
R(config)#access-list 100 permit ip any any
...
R(config-if)#ip access-group 110 out
```

## Named access list
* start with `ip access-list`!

```
R(config)#ip access-list standard FinanceLAN
R(config-std-nacl)#deny 172.16.40.0 0.0.0.255
R(config-std-nacl)#permit any
```

Add a line after `show access-list`
```
ip access-list standard FinanceLAN
11 deny udp any host 172.16.30.5 eq 69
```

