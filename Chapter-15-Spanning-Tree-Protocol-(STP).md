* STP prevents loop in layer 2.

# STP types
* IEEE 802.1d original standard, also Common Spanning Tree (CST)
* PVST+ (Per-Vlan Spanning Tree) cisco 802.1d with vlan-specifics
* IEEE 802.1w Rapid Spanning Tree Protocol - fast convergence times
* Rapid PVST+ - fast and per-vlan

# Some words
* *Root Bridge* bridge with lowest ID.
* *Non root bridge* all other bridges
* *BPDU* Bridge Protocol Data Unit, STP messages

# Port roles
* *Root port* Port on bridge with lowest path cost to the root bridge
* *Designated port* Port that connects a subnetwork (other than root port)
* *Non-designated port* All other ports (disabled)
* *Forwarding port* Root or designated port
* *Blocked port* Drops all frames except BPDU, never sends.
* *Alternate port* 802.1w (CRSTP) term for blocked port (designated port is on some other switch)
* *Backup port* 802.1w term for blocked port (designated is on this switch)

# Spanning-tree port states 802.1d (802.1w)
* *disabled* (discarding)
* *blocking* (discarding)
* *listening* (discarding)
* *learning* (learning)
* *forwarding* (forwarding)

# Link costs
* 10 Mbps 100
* 100 Mbps 19
* 1000 Mbps 4
* 10,000 Mbps 2

# Designated port choice
1. Cheapest path to root
2. Lowest bridge ID
3. Lowest port priority (manual)
4. Lowest port number

# Commands
* `show spanning-tree [vlan 1]`
* `spanning-tree [vlan 1] [priority 16384]`
* `spanning-tree mode rapid-pvst`

# PortFast
* Makes STP much faster on these ports (from blocking to forwarding)
* `S(config)#spanning-tree portfast default` sets all non-trunk ports to portfast
* `S(config-if)#spanning-tree portfast` sets one interface to portfast
* Always enable BPDU guard. This disables the port if a BPDU packet is received.
* `S(config)#spanning-tree portfast bpduguard default`
* `S(config-if)#spanning-tree bpduguard enable`

# Etherchannel
* Cisco's version: Port Aggregation Protocol (PAgP) (auto/desirable modes)
* IEEE 802.3ad: Link Aggregation Control Protocol (LACP) (passive/active modes)
* All ports in the trunk must be configured the same 
```
S(config)#int range g0/1 - 2
S(config-if-range)#switchport trunk encapsulation dot1q
S(config-if-range)#switchport mode trunk
S(config-if-range)#channel-group 1 mode active
S(config)#int port-channel 1
S(config-if)#switchport trunk encapsulation dot1q
S(config-if)#switchport mode trunk
S(config-if)#switchport trunk allowed vlan 1,2,3
```
* `show etherchannel port-channel`