* STP prevents loop in layer 2.

# STP types
* IEEE 802.1d original standard, also Common Spanning Tree (CST)
* PVST+ (Per-Vlan Spanning Tree) cisco 802.1d with vlan-specifics
* IEEE 802.1w Rapid Spanning Tree Protocol - fast convergence times
* Rapid PVST+ - fast and per-vlan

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

# Verifying STP
* `show spanning tree [vlan 1]`
* 