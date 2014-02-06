## Cisco Express Forwarding (CEF)
Many caches which are updated on change.

## Configuring a cisco router
```
R>en
R#config t
R(config)#hostname <hostname>
H(config)#enable secret <some password>
H(config)#no ip domain-lookup       #don't lookup hostnames for wrong typed commands

#configure interface
H(config)#int f0/0
H(config-if)desc <description>
H(config-if)ip address <ip> <subnet mask>
H(config-if)no shut

#set password on console, set console settings
H(config)#line con 0
H(config-line)#password <console password>
H(config-line)#login #?
#don't print informative messages over the command prompt
H(config-line)#logging sync
H(config-line)#exit

#set password on telnet
H(config)#line vty 0 <last line number when pressing ?>
H(config-line)#password <telnet password>
H(config-line)#login
H(config-line)#exit
H(config)#exit

#save config
H#copy run start
```

## Serial connections
DCE connections need a Clock rate to be set,  DTE connections don't. Check with `sh controllers s0/0/0` if it's DCE or DTE.

## Configuring DHCP
```
H#config t
H(config)#ip excluded-address 192.168.10.1
H(config)#ip dhcp pool LAN1
H(dhcp-config)#network 192.168.10.0 255.255.255.0
H(dhcp-config)#default-router 192.168.10.1
H(dhcp-config)#dns-server 4.4.4.4
H(dhcp-config)#exit
```
Don't forget to add `ip helper-address` config to the remote router interfaces!

## Troubleshooting DHCP
```
sh ip dhcp pool <poolname>

sh ip dhcp conflict
```

## Static ip routes
```
ip route [destination network] [mask] [next hop address or exit interface] [administrative distance] [permanent]
```
for leave-routers ('stubs'), set up a default route:
```
ip route 0.0.0.0 0.0.0.0 <next hop>
```

# Routing Information Protocol (RIP)
Interior Gateway Protocol (IGP) and Exterior Gateway Protocols (EGP). RIP is IGP, BGP is EGP.

## Routing protocols
* Distance vector: hop-counting.
* Link state: also consider bandwidth and other metrics
* Hybrid: any combination

## RIP
* does not work with variable bandwidths
* only hop-count
* only classful routing (everything in one subnet)

```
config t
>router rip
>>network 10.0.0.0
>>network 172.16.0.0
>>version 2
>>no auto-summary #don't 'collapse' subnets
>>passive-interface FastEthernet 0/1 #disable this port for RIP
>>default-information originate #advertise the default route from this router to the network
```

