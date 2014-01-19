## Router and switch boot sequence
1. POST initializes hardware (ROM)
2. Bootstrap (ROM) loads IOS (flash)
3. IOS loads startup-config from NVRAM
4. Run startup-config as running-config, or do carrier detect (CD) or start setup config

* Verifying: `show running-config` or `show startup-config`
* Copy config: `copy running-config startup-config`
* Backing up: `copy startup-config tftp` or `copy running-config tftp`
* Restore: `copy tftp running-config`
* Erase: `erase startup-config`, then `reload`

## DHCP
Required settings:
* Network and mask for each LAN
* Reserved addresses
* Default router for each LAN
* DNS address

```
s(config)#ip dhcp excluded-address 192.168.10.1 192.168.10.10
s(config)#ip dhcp pool Sales_Wireless
s(dhcp-config)#network 192.168.10.0 255.255.255.0
s(dhcp-config)#dns-server 4.4.4.4
s(dhcp-config)#lease 3 12 15
```

### DHCP relay
Configure a router to forward DHCP requests as unicast:

```
Router#config t
Router(config)#interface fa0/0
Router(config-if)#ip helper-address 10.10.10.254 #<= DHCP server
```

### Dynamic Host Configuration Protocol (DHCP) troubleshooting
* `show ip dhcp binding` list of leases
* `show ip dhcp pool [poolname]` ip addresses and statistics 
* `show ip dhcp server statistics` lots of stats
* `show ip dhcp conflict` any conflicts

## Syslog
Setup logging to remote host:
```
s(config)#logging host 172.16.10.1
s(config)#service timestamps log datetime msec
```

## Network Time Protocol (NTP)
* client: `ntp server 172.16.10.1 version 4`
* server: `ntp master`
* check: `sh ntp status` and `sh ntp associations`

## Cisco Discovery Protocol (CDP)
* enable: `cdp run`
* disable: `no cdp run`
* show neighbors: `show cdp neighbors`
* more info `show cdp neighbors details` (same as `show cdp entry *`)

## Link Layer Discovery Protocol (LLDP)
Like CDP, but IEEE: 802.1AB. LLDP and LLDP-MED (for voice) are incompatible.

## Telnet
* list open sessions `sh session`
* disconnect session `disconnect 2`

# Host table & dns resolution on router
* create entry `ip host <host_name> [tcp_port_number] <ip_address>
* delete `no ip host <host_name>
* list `show hosts`
* enable dns resolution on router`ip domain-lookup`, `ip name-server 4.4.4.4`, `ip domain-name formsma.nl`

# Debugging
* Enable: `debug ...`
* disable: `no debug all` or `un[debug] all`
* `sh processes`
* `terminal monitor` to enable debug messages for telnet.