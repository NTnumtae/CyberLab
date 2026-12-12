<<<<<<< HEAD:Network/ARP Spoofing/NAT setup/Explain.md
# NAT Lab Explanation
This Lab applies NAT mode in vmware to perform ARP Spoofing. The reason I used NAT(Network Address Translation) mode is it is easy to understand and it allows me to have full control with the ability to access to the internet.
## Lab Setup
![Lab setup topology](./images/nat_topology.jpg)
NAT mode Setup explanation:
1. Target machine is a window 11 with ip address `192.168.221.131` and mac address `00:0c:29:93:4B:1B`
2. Virtual Gateway(Virtual Router)  has ip address `192.168.221.2` and mac address `00:50:56:e6:16:ae`
3. Attacker machine is a kali linux with ip address `192.168.221.128` and mac address `00:0c:29:af:db:be`

Target
`ipconfig` to see network information.
![Target's network info](./images/target_info.png)

`arp -a` to see arp cache.

![arp cache](./images/target_arp_cache.png)

Attacker
`ip a` to see network information.
`ip route` to see default gateway.
![attacker info](./images/attacker_info.png)

## Perform attack
The tools we used is Ettercap. Noted that in my kali there are some problem about this tool so I can't used the GUI mode. That's not the problem because we can use in Text mode.
`sudo ettercap -T -q -i eth0 --mitm arp /192.168.221.2// /192.168.221.131//` is the command to make kali to continuously send fake ARP Reply to both Router and Target.
`-T` Text mode
`-q` tells ettercap not to show information about the packet it send so it will not overwhelm our terminal.
`-i <interface>` tells ettercap which interface we want to perform the attack, namely, which interface our targets are.
`--mitm <method>` which method will be used to perform a mitm attack.
`/<target1>// /<target2>//` specify the target.
![attack_command](./images/attack_cmd.png)

In the target machine, open wireshark we'll see that the target recieve the fake ARP Reply that tells 192.168.221.2 is at 00:0c:29:af:db:be which is attacker mac address.
![wireshark on target](./images/target_wireshark.png)

## Result
In target's arp cache something changed. The mac address of router(192.168.221.2) now is the mac address of attacker!!! The attack work!!!
![arp_poison](./images/target_arp_poison.png)

Before going to the next step, we have to change the value of `net.ipv4.ip_forward` from 0 to 1 so the packet from target can pass through attacker machine to router.
`sudo sysctl net.ipv4.ip_forward=1`
![ip_forward](./images/ip_forward.png)

Now let's try making a request from target machine and see what we caught with wireshark in attacker machine.
After target visit google.com and filter dns in wireshark, we'll see the query packet for www.google.com send from target to router.
![attack_wireshark](./images/attack_snif.png)

Because of encryption if attacker can't decrypt the packet, they could see only the website the target visit via dns not any credential. But what happen if the communication was not encrypted at all.
Let's target make a request to google.com again but now with http protocol which is not encrypted and send the credential username and password.
Noted that I can't find any website to try sending packet with a plain text so I used request module in python to do it instead and here is the source code.
```import requests

url = "http://google.com"
req = requests.post(url,{'username':'ttaenum','pwd':'supertae'})
```
Inspecting with wireshark in attacker machine again, the packet also has `username` and `pwd`.
![http request](./images/target_http_req.png)

## Unpoisoned windows
Ettercap send the spoofed ARP Reply packet by packet instead of locking the cache forever so there might be sometime the arp cache was unpoisoned. However, this gaps are very short so it rarely affect overall attack.
![unpoisoned windows](./images/not_permanent_arp.png)
||||||| b5ad698:Network/ARP Spoofing/NAT setup.md
# NAT Lab Explanation
This Lab applies NAT mode in vmware to perform ARP Spoofing. The reason I used NAT(Network Address Translation) mode is it is easy to understand and it allows me to have full control with the ability to access to the internet.
## Lab Setup
![Lab setup topology](./images/nat_topology.jpg)
NAT mode Setup explanation:
1. Target machine is a window 11 with ip address `192.168.221.131` and mac address `00:0c:29:93:4B:1B`
2. Virtual Gateway(Virtual Router)  has ip address `192.168.221.2` and mac address `00:50:56:e6:16:ae`
3. Attacker machine is a kali linux with ip address `192.168.221.128` and mac address `00:0c:29:af:db:be`

Target
`ipconfig` to see network information.
![Target's network info](./images/target_info.png)

`arp -a` to see arp cache.

![arp cache](./images/target_arp_cache.png)

Attacker
`ip a` to see network information.
`ip route` to see default gateway.
![attacker info](./images/attacker_info.png)

## Perform attack
The tools we used is Ettercap. Noted that in my kali there are some problem about this tool so I can't used the GUI mode. That's not the problem because we can use in Text mode.
`sudo ettercap -T -q -i eth0 --mitm arp /192.168.221.2// /192.168.221.131//` is the command to make kali to continuously send fake ARP Reply to both Router and Target.
`-T` Text mode
`-q` tells ettercap not to show information about the packet it send so it will not overwhelm our terminal.
`-i <interface>` tells ettercap which interface we want to perform the attack, namely, which interface our targets are.
`--mitm <method>` which method will be used to perform a mitm attack.
`/<target1>// /<target2>//` specify the target.
![attack_command](./images/attack_cmd.png)

In the target machine, open wireshark we'll see that the target recieve the fake ARP Reply that tells 192.168.221.2 is at 00:0c:29:af:db:be which is attacker mac address.
![wireshark on target](./images/target_wireshark.png)

## Result
In target's arp cache something changed. The mac address of router(192.168.221.2) now is the mac address of attacker!!! The attack work!!!
![arp_poison](./images/target_arp_poison.png)

Before going to the next step, we have to change the value of `net.ipv4.ip_forward` from 0 to 1 so the packet from target can pass through attacker machine to router.
`sudo sysctl net.ipv4.ip_forward=1`
![ip_forward](./images/ip_forward.png)

Now let's try making a request from target machine and see what we caught with wireshark in attacker machine.
After target visit google.com and filter dns in wireshark, we'll see the query packet for www.google.com send from target to router.
![attack_wireshark](./images/attack_snif.png)

Because of encryption if attacker can't decrypt the packet, they could see only the website the target visit via dns not any credential. But what happen if the communication was not encrypted at all.
Let's target make a request to google.com again but now with http protocol which is not encrypted and send the credential username and password.
Noted that I can't find any website to try sending packet with a plain text so I used request module in python to do it instead and here is the source code.
```import requests

url = "http://google.com"
req = requests.post(url,{'username':'ttaenum','pwd':'supertae'})
```
Inspecting with wireshark in attacker machine again, the packet also has `username` and `pwd`.
![http request](./images/target_http_req.png)

## Unpoisoned windows
Ettercap send the spoofed ARP Reply packet by packet instead of locking the cache forever so there might be sometime the arp cache was unpoisoned. However, this gaps are very short so it rarely affect overall attack.
![unpoisoned windows](./images/not_permanent_arp.png)
=======
# NAT Lab Explanation
This Lab applies NAT mode in vmware to perform ARP Spoofing. The reason I used NAT(Network Address Translation) mode is it is easy to understand and it allows me to have full control with the ability to access to the internet.
## Lab Setup
![Lab setup topology](./images/nat_topology.jpg)
NAT mode Setup explanation:
1. Target machine is a window 11 with ip address `192.168.221.131` and mac address `00:0c:29:93:4B:1B`
2. Virtual Gateway(Virtual Router)  has ip address `192.168.221.2` and mac address `00:50:56:e6:16:ae`
3. Attacker machine is a kali linux with ip address `192.168.221.128` and mac address `00:0c:29:af:db:be`

Target
`ipconfig` to see network information.
![Target's network info](./images/target_info.png)

`arp -a` to see arp cache.

![arp cache](./images/target_arp_cache.png)

Attacker
`ip a` to see network information.
`ip route` to see default gateway.
![attacker info](./images/attacker_info.png)

## Perform attack
The tools we used is Ettercap. Noted that in my kali there are some problem about this tool so I can't used the GUI mode. That's not the problem because we can use in Text mode.
`sudo ettercap -T -q -i eth0 --mitm arp /192.168.221.2// /192.168.221.131//` is the command to make kali to continuously send fake ARP Reply to both Router and Target.
- `-T` Text mode
- `-q` tells ettercap not to show information about the packet it send so it will not overwhelm our terminal.
- `-i <interface>` tells ettercap which interface we want to perform the attack, namely, which interface our targets are.
- `--mitm <method>` which method will be used to perform a mitm attack.
- `/<target1>// /<target2>//` specify the target.

![attack_command](./images/attack_cmd.png)

In the target machine, open wireshark we'll see that the target recieve the fake ARP Reply that tells 192.168.221.2 is at 00:0c:29:af:db:be which is attacker mac address.
![wireshark on target](./images/target_wireshark.png)

## Result
In target's arp cache something changed. The mac address of router(192.168.221.2) now is the mac address of attacker!!! The attack work!!!
![arp_poison](./images/target_arp_poison.png)

Before going to the next step, we have to change the value of `net.ipv4.ip_forward` from 0 to 1 so the packet from target can pass through attacker machine to router.
`sudo sysctl net.ipv4.ip_forward=1`
![ip_forward](./images/ip_forward.png)

Now let's try making a request from target machine and see what we caught with wireshark in attacker machine.
After target visit google.com and filter dns in wireshark, we'll see the query packet for www.google.com send from target to router.
![attack_wireshark](./images/attack_snif.png)

Because of encryption if attacker can't decrypt the packet, they could see only the website the target visit via dns not any credential. But what happen if the communication was not encrypted at all.
Let's target make a request to google.com again but now with http protocol which is not encrypted and send the credential username and password.
Noted that I can't find any website to try sending packet with a plain text so I used request module in python to do it instead and here is the source code.
```
import requests

url = "http://google.com"
req = requests.post(url,{'username':'ttaenum','pwd':'supertae'})
```
Inspecting with wireshark in attacker machine again, the packet also has `username` and `pwd`.
![http request](./images/target_http_req.png)

## Unpoisoned windows
Ettercap send the spoofed ARP Reply packet by packet instead of locking the cache forever so there might be sometime the arp cache was unpoisoned. However, this gaps are very short so it rarely affect overall attack.
![unpoisoned windows](./images/not_permanent_arp.png)
>>>>>>> 78a28e87204a025fa334bc47510b8cdf7df70475:Network/ARP Spoofing/NAT setup.md
