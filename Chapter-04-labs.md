# Labs
## 4.1 
### 1. 192.168.100.25/30
* Block size: 2^2 = 4
* Subnet: 192.168.100.24
* Mask: 192.168.100.252
* Broadcast address: 192.168.100.27
* Valid host range: 192.168.100.2.25 - 192.168.100.26

### 2. 192.168.100.37/28
* Block size: 2^4 = 16
* Subnet: 192.168.100.32
* Mask: 255.255.255.240
* Broadcast address: 192.168.100.47
* Valid host range: 192.168.100.33 - 46

### 3. 192.168.100.66/27
* Block size: 2^5 = 32
* Subnet: 192.168.100.64
* Mask: 255.255.255.224
* Broadcast address: 192.168.100.95
* Range: 192.168.100.65 - 94

### 4. 192.168.100.17/29
* Block size: 2^3 = 8
* Subnet: 192.168.100.16
* Mask: 255.255.255.248
* Broadcast: 192.168.100.23
* Range: 192.168.100.17 - 22

### 5. 192.168.100.99/26
* Block size: 2^6 = 64
* Subnet: 192.168.100.64
* Mask: 255.255.255.192
* Broadcast: 192.168.100.127
* Range: 192.168.100.65 - 126

### 6. 192.168.100.99/25
* Block size: 2^7 = 128
* Subnet: 192.168.100.0
* Mask: 255.255.255.128
* Broadcast: 192.168.100.127
* Range: 192.168.100.1 - 126

### 7. 29 subnets on class B
For 32 subnets we need 5 subnet bits. Class B has /16 base, so we can use subnet /21. Mask = 255.255.248.0
128 + 64 + 32 + 16 + 8 = 192+32 = 224 + 16 + 8 = 240 + 8 = 248.

### 8. Broadcast of 192.168.192.10/29
block size = 8. So, subnet is 192.168.192.8. Broadcast for that address is 192.168.192.15.

### 9. Hosts in a Class C /29 mask
block size = 8. Minus 2 = 6 hosts.

### 10. Subnet for host 10.16.3.65/23
/23 = 255.255.254.0. Subnet 10.16.2.0

# Review questions
1. D
2. D
3. C
4. F
5. A, B ----- B, D
6. D
7. D
8. C
9. A
0. C
1. A
2. B
3. C
4. A
5. A
6. C
7. E
8. E
9. B, C ---- D, E
0. C