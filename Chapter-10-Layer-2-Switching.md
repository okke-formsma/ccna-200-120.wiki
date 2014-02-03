# port security

```
S# config t
S(config)#int f0/1
S(config-if)#switchport mode access
S(config-if)#switchport port-security
S(config-if)#switchport port-security ?
S(config-if)#switchport port-security maximum 1
S(config-if)#switchport port-security violation shutdown
S(config-if)#switchport port-security mac-address sticky
S(config-if)#switchport port-security violation restrict
S(config-if)#switchport port-security mac-address aa.bb.cc.dd.ee.ff
```

```
show port-security int f0/3
```

re-enable port
```
S(config-if)#shutdown 
S(config-if)#no shutdown 
```

# catalyst switches
page 438 & 439 config

management settings for switch:

```
int vlan 1
ip address 192.168.10.17 255.255.255.240
```

random commands
```
sh int vlan 1 #check management settings
sh mac address-table
mac addres-table static aaaa.bbbb.cccc vlan 1 int fa0/7 #set mac manually
```
