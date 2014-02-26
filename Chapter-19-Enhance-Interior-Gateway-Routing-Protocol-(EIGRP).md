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

## Route discovery and maintenance
* Gossip protocol: routing by rumor
* *Neighbor table*stores neighbor info & hello timers …
* *Topology table* stores route advertisements
* *Route table* stores current routes
* problem: automatic summarization goes by default on classful boundaries (leading to trouble)
 
```
R(config)#router eigrp 20
R(config-router)#no auto-summary     ! important for troubleshooting
R(config-router)#network 172.16.0.0
R(config-router)#network 10.0.0.0
R(config-router)#passive interface fa0/0
```
 
 