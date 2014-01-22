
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
