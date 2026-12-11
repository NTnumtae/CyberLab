# ARP Spoofing
ARP Spoofing or ARP posioning is some kind of MITM(Man In The Middle) attack. It allows attacker to intercept the communication between the target. If that communication was not encrypted or some how attacker can crack the key and decrypt the messages, they can see the entire traffic and credential sent from target. In some cases, attacker can also modify the traffic and can lead to deeper exploitation.
## How ARP work?
To understand the attack methodology, we have to understand what is ARP and how it works first. 
ARP(Address Resolution Protocol) is the protocol used to resolve mac address from ip address. This protocol works in Layer 2(Data Link Layer) in OSI model. 
![OSI_model](./images/OSI_model.jpeg)

When the host want to create and send traffic to another host within LAN or to the internet, it needs to resolve for mac address for that specific host. This is where ARP comes in.
![ARP](./images/arp.jpg)
Let say Target want to communicate with Router.
1. Target check whether there exists mac address for 192.168.221.2 in its arp cache. If yes, use it. If not, do Address Resolve.
2. Target send an ARP Request, which is broadcast, to ask everyone within the same LAN. Who has 192.168.221.2 Tell 192.168.221.168. This frame also contains Target's mac address.
3. Router who is 192.168.221.2 send an ARP Reply to Target along with its mac address. Router also update its arp cache to map Target's ip to Target's mac address.
4. Target recieve ARP Reply and update its arp cache to map Router's ip to Router's mac address.

## How attack work?
![ARP Spoofing](./images/arp_spoofing.jpg)
What happend if attacker also send an ARP Reply to tells Router that Target is at (attacker's mac address) and tells Target that Router is at (attacker's mac address). In arp cache Target will save attacker's mac address belong to Router's ip address. In the same way, Router will save attacker's mac address belong to Target's ip address.
After this, whenever Router and Target talk to each other, Every packet will pass attacker first. This is Man In The Middle attack.
