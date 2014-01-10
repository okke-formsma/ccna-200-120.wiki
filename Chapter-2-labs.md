## 2.1


### 2.1.1
```
192.168.10.15 in binary
192 = 128 + 64 = 11000000
168 = 128 + 32 + 8 = 10101000
10  = 8 + 2 = 00001010
15 = 8 + 4 + 2 + 1 = 00001111

172.16.20.55 in binary
172 = 128 + 32 + 8 + 4 = 10101100
16 = 16 = 00010000
20 = 16 + 4 = 00010100
55 = 32 + 16 + 4 + 2 + 1 = 00110111

10.11.12.99 in binary
10 = 8 + 2 = 00001010
11 = 8 + 2 + 1 = 00001011
12 = 8 + 4 = 00001100
99 = 64 + 32 + 2 + 1 = 01100011
```

### 2.1.2
```
11001100.00110011.10101010.01010101 in decimal
128+64+8+4 = 204
32+16+2+1 = 51
128+32+8+2 = 170
64+16+4+1 = 85

enough of this !
```

## 2.2
1. Jam informs collision occurred
1. Collision invokes random backoff
1. Each device stops transmitting 
1. All hosts have equal priority after their timer has expired

## 2.3
1. cross
2. straight
3. straight ------- cross
4. cross
5. cross ------- straight
6. cross
7. cross
8. rolled

## 2.4
1. user info to data
1. data to segments
1. segments to packets
1. packets to frames
1. frames to bits


# Review
1. ? D OUI = organizationally unique identifier
2. A backoff
3. A hub
4. B
5. B
6. D?
7. A, C ---------- D
8. B ------- B C
9. B
0. ? ---- D
1. ? --- D U/L = universal / local bit for mac address
2. B 
3. B? (none?) --- B
4. A? (none?) --- A
5. D ----- B
6. ```
   10 Base T -> 802.3, 100Base-Tx -> IEEE 802.3u, 1000Base-T 802.3z, 1000Base-TX 802.3ab
   (faster -> higher number?)
   ----- switch TX and T ==> 
   10 Base T -> 802.3, 100Base-Tx -> IEEE 802.3u, 1000Base-TX 802.3z, 1000Base-T 802.3ab   
   (faster -> higher number?)
```
7. B
8. B
9. A
0. A