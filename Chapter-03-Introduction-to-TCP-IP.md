## DoD (Department of Defence) vs OCI

DoD Model | OSI model
--- | ---
Process / Application | Application, Session, Presentation
Host-to-Host | Transport
Internet | Network
Network Access | Data Link, Physical

### DoD model
Process/Application: Telnet, FTP, LPD, SNMP, TFTP, SMTP, NFS, HTTP

Host-to-Host: TCP, UDP

Internet: ICMP, ARP, RARP

Internet: IP

Network Access: Ethernet, Fast Ethernet, Gigabit Ethernet, 10Gig Ethernet

## Process/Application level:
### Simple Network Management Protocol (SNMP) 
Polls info from devices. SNMP Trap = alert from watchdog to management on abbreviation from normal.

### Dynamic Host Configuration Protocol (DHCP)
Assigns IP addresses, subnet masks, domain names, gateways, DNS addresses, etc to hosts. The host first sends out a broadcast at level 2 and 3.

### Automatic Private IP Addressing (APIPA)
Self-configured IP address from windows machine if DHCP does not work. IP in range 169.254.x.x. 

## Host-to-host level
### Transmission Control Protocol (TCP)
* Source port
* Destination port
* Sequence number
* Acknowledgement number
* ... many more fields ... 
* window
* checksum
* urgent
* options
* Data

Notice: no IP, no mac, ...! Made reliable through sequencing, acknowledgements and flow control.

### User Datagram Protocol (UDP)
* Source port
* Destination port
* Length
* Checksum
* Data

## Internet level
### Internet Protocol (IP)
* Version
* Header length
* Priority and Type of Service
* Length
* Identification (used for fragmenting)
* Flags (used in fragmenting)
* Fragmented offset
* Time to live (TTL)
* Protocol (1 for ICMP, 6 for TCP, 17 for UDP)
* Header checksum
* Source IP
* Destination IP
* Options
* Data

### Internet Control Message Protocol (ICMP)
* Used for network information and troubleshooting (echo, messaging, etc)
* Encapsulated in IP packet.

### Address Resolution Protocol (ARP)
* finds hardware address for an IP

# Addressing
all 0's is local

all 1's is global

"network address"."node address":

### Class A
* Network address: 0xxxxxxx
* Private: 10

### Class B:
* Network address: 10xxxxxx.xxxxxxx
* Private: 172.16 through 172.31

### Class C:
* Network address: 110xxxxx.xxxxxxxx.xxxxxxxx
* Private: 192.168.0 through 192.168.255
