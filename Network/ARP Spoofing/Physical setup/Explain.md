# Physical Lab setup Explaination
This lab setup I've tried to push everything include attacker machine, target machine, switch and router to real world. I used a wireless adapter ALFA AWUS036ACH as a network card for attack machine which is kali in vm. This give its the real mac address so it can communicate and perform attack in realworld. The target change from windows in vm to the host machine which is also windows. The router and switch is my real LAN router.
Here is the picture of network topology.

## Lab setup
![Network Topology](./images/physical_topology.jpg)

Setup information:
1. Target is the windows host machine with ip `192.168.1.40` and mac address `50:BB:B5:04:9E:E0`
2. Router/Gateway is a home physical router with ip `192.168.1.1` and mac address `14:13:46:d5:2b:80`
3. Attacker machine is the kali linux wire with wireless adapter ALFA AWUS036ACH with ip `192.168.1.41` and mac address(wireless adapter's mac address) `00:c0:ca:ba:f6:69`

### Target
`ipconfig /all` to see windows network information.

![target information](./images/target_info.png)

`arp -a`

![target arp cache](./images/target_arp.png)

### Router
To see arp cache of router we have to visit 192.168.1.1 on web browser.

![router arp cache](./images/router_arp.png)

### Attacker
`ip a` from this command there is a `wlan0` appear, this means we are connecting to the wireless network.

![attacker info](./images/attacker_info.png)

## Perform attack
- `sudo ettercap -T -q -i wlan0 --mitm arp /192.168.1.40// /192.168.1.1//` is the command to make kali to continuously send fake ARP Reply to both Router and Target. Notice that for now it is interface wlan0.
- `-T` Text mode
- `-q` tells ettercap not to show information about the packet it send so it will not overwhelm our terminal.
- `-i <interface>` tells ettercap which interface we want to perform the attack, namely, which interface our targets are.
- `--mitm <method>` which method will be used to perform a mitm attack.
- `/<target1>// /<target2>//` specify the target.

## Result
In target's arp cache the mac address of router is the same as attacker's mac address.

![target arp poison](./images/arp_poison.png)

In router's arp cache the mac address of target is the same as attacker's mac address.

![router_arp_poison](./images/router_arp_poison.png)

Now we can consider mitm attack work and our kali is in the middle between target and rotuer.
So let's the target visit httpbin.org and here is the packet captured by attacker using wireshark. We'll see that we can capture what the target visit in attacker machine.

![packet_snif](./images/dns_httpbin.png)

Try again by running this python code to make a plaintext http request and post the username and password.
```
import requests

url = "http://google.com"

req = requests.post(url,json={'username':'admin','password':'admin'})
```
From the picture we'll see that attacker can capture username and password if that communication was not decrypted.
![plaintext snif](./images/sniff.png)

Note: You can also set this lab in the bridge mode which the kali vm (attacker machine) will have its own mac address and ip address on LAN. But sometime the some rotuer might save kali's mac address exact same as host's mac address when doing in wireless connection. To fix this the ethernet connection on the physical wire was need.
