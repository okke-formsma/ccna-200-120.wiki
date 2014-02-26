* Classless
* Only sends updates on topology changes
* Advertises cost of reaching networks from perspective of advertising router to neighbors
* Load balances up to four equal-cost networks

## Neighbor discovery
1. Hello or ACK received
2. Same AS
3. Identical metrics

# Words
* *Advertised distance* (AD) Distance to a network, as reported by a neighbor
* *Feasible distance* (FD) AD + cost to neighbor
* *Feasible successor* (FS) second..32nd best route to network
* *Successor route* Best route to network

# Reliable Transport Protocol (RTP)
* Cisco 
* Used by EIGRP to communicate
* "Reliable Multicast":
* Send message to mc 224.0.0.10
* If neighbor does not respond, try with unicast 16x
* No response? Neighbor dead.

# Packet types
* *Hello* discover neighbors
* *ACK* response to update
* *Update* contains route information. 
* *Query* requests a specific route
* *Reply* reponse to query