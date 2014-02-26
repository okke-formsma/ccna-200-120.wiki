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
R(config-router)#no auto-summary         ! otherwise summary to classful route
R(config-router)#network 172.16.0.0
R(config-router)#network 10.0.0.0
R(config-router)#passive interface fa0/0 ! does not participate in eigrp
R(config-router)#neighbor 172.16.10.1    ! explicit neighbor only uses unicast (no multicast)
R(config-router)#maximum-paths 16        ! load balance over max 16 routes
R(config-router)#variance 2              ! maximum cost *factor* between routes to load balance over
                                         ! route with lowest will get more traffic (relative to cost)
R(config-router)#metric weights 0 1 0 1 0 0 !default weights
```

```
R#sh ip protocols
R#sh ip eigrp topology
R#sh ip eigrp neighbors
R#sh ip eigrp interfaces
R#sh ip eigrp traffic
R#sh ip route
R#sh ip route eigrp
```
 
## Troubleshooting
* make sure the K values are identical and bandwidth and delay (default) are identical on routes
* check with `sh ip eigrp topo` and `sh int`
* `sh proto s0/0`
* discontiguous networks?
* ACLs on routing or interfaces?

# EIGRPv6
* MC FF02::A

```
R(config)#ipv6 unicast-routing
R(config)#ipv6 router eigrp 10
R(config-rtr)#router-id 1.1.1.1    ! required
R(config-rtr)#no shutdown
R(config)#int s0/0/0
R(config-if)#ipv6 eigrp 10
```

```
sh ipv6 protocols
sh ipv6 eigrp topology
```