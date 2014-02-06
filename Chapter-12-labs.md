# Written lab 12
1. `access-list 110 deny ip 172.16.0.0 0.0.255.255` + `access-list 110 permit any` ---
2. `ip access-group 10 out`
3. `access-list 111 deny ip host 192.168.15.5` + `access-list 111 permit any` ---
4. `sh access-list`
5. ?? --- IDS and IPS mitigate DoS attacks
6. `ip access-list 210 deny tcp host 172.16.10.1 host 172.16.30.5 eq telnet` ++ `access-list 110 permit ip any any` ---
7. `line vty 0 4` + `access-class 110 in` ---
8. `ip access-list standard 110` + `deny ip 172.16.0.0 0.0.255.255 any` ---
9. `ip access-group 110 out` (?)
10. `sh interfaces` -- `sh ip interfaces`