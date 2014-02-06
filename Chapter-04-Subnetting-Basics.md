### Classless Inter-domain Router (CIDR)
Subnet masks in slash notation. 255.0.0.0 = /8, 255.255.0.0 = /16, etc.

### IP subnet zero
Class C mask of 255.255.255.192 (=/24 + 2 = 26) gives only 2 networks because 11 and 00 are not allowed.

`ip subnet-zero` means that these subnets can be used.

## Subnetting
* *# Subnets* 2^x where x is number of masked bits
* *# hosts per subnet* 2^y where y is number of unmasked bits
* *Valid subnets* 256 - subnet mask = block size
* *Broadcast address for subnet* = unmasked bits all 1

