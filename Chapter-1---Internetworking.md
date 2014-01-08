* Collision domain (broken up by switch)
* Broadcast domain (broken up by router)

A router ('layer 3 switch') does
* packet switching
* Packet filtering
* Internetwork communication
* Path selection

OSI layers ("**A**ll **P**eople **Seem** to **N**eed **D**ata **P**rocessing")
* Application  [telnet / ftp / ssh / interface for browser]
* Presentation [compression / encryption]
* Session   [http?]
* Transport [tcp/udp]
* Network   [routing / locations / addressing ]
* Data Link [switches / photonic layer?]
* Physical  [hubs]

Connection-oriented services (in the transport layer) support:
* Virtual circuit established (three-way handshake)
* Sequencing (numbering)
* Acknowledgements
* Flow control (Buffering / windowing / congestion avoidance)

Network layer:
* Data packets / Route update packets (Rip, Rip2, EIGRP, OSPF)
* Routing
* IP address

Data link layer:
* Physical transmission
* Error notification
* Network topology (unique identification of devices)
* Two subs: Mac (Media Access Control) / LLC (Logical Link Control)
* Transparent bridging: only retransmitting to the right network segment (switch port)

Physical layer:
* Transmission of bits
* Hubs