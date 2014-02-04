# Written lab 10
1. show mac address-table
2. flood it out of all interfaces except the source interface
3. filter/forward, address learning, loop avoidance
4. It will add the source mac in the address table for the source port.
5. --- maximum 1, violation shutdown 

# Review questions
1. A
2. ? -- `mac address-table static aaaa.bbbb.cccc vlan 1 int fa0/7`
3. B, D, E
4. sh mac address-table
5. --- 3 switch fucntions: loop avoidance, address learning, forward/filter decisions
6. A, D
7. port-security limit 2 --- `switchport port-security maximum 2`
8. B
9. B
10. A
11. B,C
12. STP
13. ? -- `ip default-gateway`
14. C
15. A? --- B 
16. ? `switchport port-security mac-address sticky`
17. C&D? --- B, D
18. A --- D
19. D
20. --- `switchport port-security violation shutdown`