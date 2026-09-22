# Varya's Tech Journal

## Course Journal
* [NET-150](#net-150)

***

## Labs

### Lab 1 – Network Discovery

**Summary:**
I disabled the firewall, then used `ipconfig`, `ping`, `tracert` and `nslookup` to discover my VM's network configuration and test connectivity to my local gateway and to Google.

**Commands Used / Useful for Future Reference:**
All the commands in this lab were useful, since they're basic networking commands I'll likely need again for troubleshooting and diagnostics in the future.
- `ipconfig` – shows basic network config (IP, subnet mask, gateway)
- `ipconfig /all` – shows extended info including MAC address and DNS servers
- `ping [IP or hostname]` – tests connectivity
- `tracert [hostname]` – shows the route/hops packets take to reach a destination
- `nslookup` – queries DNS to obtain domain name or IP address mapping or for any other specific DNS record

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

**Questions+Answers:**
- **IPv4 Address: 10.0.17.12** 
- **Subnet Mask: 255.255.255.0** 
- **Default Gateway: 10.0.17.2** 
- **Physical (MAC) Address: BC-24-11-F7-19-84** 
- **DNS Servers: 10.0.17.2** 

**Q: Ping the IP address of the person to your right or left. How are the results different from pinging Google?**
- *A: Pinging my neighbor's IP (10.0.17.31) had very low latency (0–1ms), since we're on the same local network, while pinging www.google.com had higher latency (8–9ms) since the packets had to travel outside the local network.*

**Q: How many hops were there between you and google? What are the names of the routers?**
- *A: There were 10 hops. Most showed only IP addresses, but three had named routers: hundredge-0-0-0-23.1082.core1.alba.net.internet2.edu, fourhundredge-0-0-0-4.4079.core2.newy32aoa.net.internet2.edu, and fourhundredge-0-0-0-65.4079.agg1.newa.net.internet2.edu.*

**Q: How many IP addresses are assigned to bing.com?**
- *A: 4 addresses.*

**Q: How many IP addresses are assigned to champlain.edu?**
- *A: 3 addresses.*

***

### Lab 2
## Part 1 – Intro to Packet Tracer and Deploying/Pinging Devices

**Summary:**
In this lab, I was introduced to Packet Tracer, which I installed and used to deploy and cable 6 PCs and 2 switches, then configured static IPs on two of the PCs and tested connectivity between them with `ping`.

**Commands Used / Useful for Future Reference:**
- `ping [IP or hostname]` – tests connectivity

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

**Questions+Answers:**

**Q: How do you deploy workstations and switches in Packet Tracer?**
- *A: You can find devices in the bottom-left toolbar (the top row of icons represents categories of devices, and the bottom row represents subcategories). Select the specific model, then click on the workspace to place it, or drag it to a specific location.*

**Q: How do connect these devices with cables?**
- *A: Click on the category that looks like a lightning bolt, labeled Connections. In the Device-Specific Selection Box, a series of cable types will appear; select the appropriate cable type. Now point at the center of the device and click on it - a pop-up menu will appear showing the cable connection types. Select the correct port, then click the second device and its port to complete the connection. The cable will now be connected, and two blinking link lights will appear: one green and one amber. After a while, the amber light will turn green.*

**Q: How do you access the command-line terminal on a Packet Tracer PC?**
- *A: Click the PC, go to the Desktop tab in the device configuration window, and click Command Prompt.*

## Part 2 - Observing LAN Activity

**Summary:**
In this lab, I observed traffic in a simple LAN, pinged my default gateway and an external website (www.timeslive.co.za) using Wireshark, and compared the source/destination MAC addresses in each capture.

**Commands Used / Useful for Future Reference:**
- `ip route show` – shows the routing table, including the default gateway IP
- `ping [IP or hostname]` – tests connectivity 

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

**Questions+Answers:**

**Q: What is a MAC address and what are its components?**
- *A: A MAC address is a unique 6-byte (48-bit) address assigned to a network interface card (NIC), used to identify devices on a local network (Layer 2). It is displayed as 12 hexadecimal digits (six pairs separated by colons, e.g. bc:24:11:4d:2c:f4). The first 6 hexadecimal digits indicate the vendor of the network interface, while the last 6 hexadecimal digits are unique numbers assigned by the vendor.*

**Q: How to get a MAC address?**
- *A: I used `ip route show` to find the default gateway's IP address, then pinged the gateway and inspected the captured packets in Wireshark. Inspecting the Ethernet layer showed me the Source MAC address and Destination MAC address.*

**Q: What is Wireshark and how to use it?**
- *A: Wireshark is a free, open-source network protocol analyzer and a popular tool for "capturing" network traffic, which captures traffic to and from the local host. It parses packet "headers" and displays the info in an organized way, and gives the opportunity to filter results to show specific sessions, protocols, hosts, etc.*

**Q: How to find a protocol in Whireshark?**
- *A: Type the protocol name in lowercase (e.g., icmp) into the Wireshark Display Filter bar at the top of Wireshark, then press Enter or click the arrow to apply it.*

***

### Lab 3

## Part 1 - ARP Observation

**Summary:**
In this lab, I cleared my ARP cache and used Wireshark to capture and analyze the ARP requests/replies generated when pinging my default gateway, a neighbor's system, and Google's Public DNS server (8.8.8.8).

**Commands Used / Useful for Future Reference:**
- `arp -d` – clears the ARP cache
- `sudo ip -s -s neigh flush all` – alternate way to flush the ARP cache if `arp -d` doesn't work
- `arp -a` – displays the current ARP cache
- `ping [IP or hostname]` – tests connectivity 

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

## Part 2 - Exploring Broadcast Domains

**Summary:**
In this lab, I used Wireshark to capture ping traffic and identify source/destination MAC addresses, as well as communication between my and partner`s computer.  

**Commands Used / Useful for Future Reference:**
- `ping [IP or hostname]` – tests connectivity 

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

### Lab 4

## Part 1 - Subnetting Charts

**Summary:**
In this lab, I divided the network 192.168.1.0 /24 into 5 subnets that all use the same subnet mask, then found the new subnet mask, converted the network address and mask to binary, and calculated the network address, broadcast address, lowest/highest hosts for each subnet.

**How to work out the subnet mask:**
1. Find the largest subnet. Ireland and Skiff each need 30 hosts.
2. Add 2 for the network and broadcast addresses: 30 + 2 = 32 addresses needed.
3. Find the number of host bits: 2^5 = 32, so I need **5 host bits**.
4. Subnet bits = 32 − 5 = 27, so the new prefix is **/27**.
5. Write 27 ones followed by 5 zeros: `11111111.11111111.11111111.11100000`.
6. Convert the last octet to decimal: 128 + 64 + 32 = 224, so the mask is **255.255.255.224**.

The block size is 256 − 224 = 32, so the subnets start every 32 addresses (0, 32, 64, 96, 128). Every subnet uses this same mask!

**Translation to binary:**
- Network address 192.168.1.0 = `11000000.10101000.00000001.00000000`
- New netmask 255.255.255.224 = `11111111.11111111.11111111.11100000`
- Each octet is converted separately using the place values 128, 64, 32, 16, 8, 4, 2, 1 (for example 192 = 128 + 64 = 11000000).

**Formulas used:**
- Network address = first address of the block
- Broadcast address = next network address − 1
- Lowest host = network address + 1
- Highest host = broadcast address − 1

**Results:**

| Subnet | Department | Network Address | Broadcast | Lowest Host | Highest Host |
|---|---|---|---|---|---|
| 1 | Ireland (30 hosts) | 192.168.1.0 | 192.168.1.31 | 192.168.1.1 | 192.168.1.30 |
| 2 | Joyce (20 hosts) | 192.168.1.32 | 192.168.1.63 | 192.168.1.33 | 192.168.1.62 |
| 3 | Skiff (30 hosts) | 192.168.1.64 | 192.168.1.95 | 192.168.1.65 | 192.168.1.94 |
| 4 | Ireland to Skiff (2 hosts) | 192.168.1.96 | 192.168.1.127 | 192.168.1.97 | 192.168.1.126 |
| 5 | Joyce to Skiff (2 hosts) | 192.168.1.128 | 192.168.1.159 | 192.168.1.129 | 192.168.1.158 |

**Commands Used / Useful for Future Reference:**
No commands were used in this part.

**Problems / Troubleshooting:**
At first I mixed up the network address and the lowest host address, and forgot that the broadcast address is the last address in the block.

## Part 2 – Intro to Subnetting

**Summary:**
In this lab, I replaced the labels in the topology with PCs, connected each one to the correct switch, and configured static IP settings using the subnets from Part 1. Then, I tested connectivity between PCs by sending PDUs in Packet Tracer.

**How I configured each PC:**
1. Click the PC, then open the **Config** tab.
2. In **Global Settings**, enter the **Default Gateway** under IPv4 (leave DNS Server blank).
3. Select **FastEthernet0** on the left, choose **Static**, and enter the **IP Address** and **Subnet Mask**.

**How to use PDUs:**
1. Click the **Add Simple PDU** button (the closed envelope with a plus) in the right toolbar.
2. Left-click the source device, then left-click the destination device.
3. The result appears in the **PDU List Window** at the bottom right. The Last Status column shows **Successful** or **Failed**.
4. To resend the same PDU, double-click the red button in the **Fire** column.
5. The **Delete** button in the PDU List Window clears the list of PDUs in the current scenario.

**Commands Used / Useful for Future Reference:**
No commands were used in this part.

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

### Lab 5

## Part 1 - Routing Lab

**Summary:**
In this lab, I built and configured a simple routed network in Packet Tracer. I configured three different subnets and assigned IP addresses, subnet masks, and default gateways to the router interfaces and PCs.

**How I configured the router:**
1. Open the router and go to the Physical tab.
2. Turn the router off and add three PT-ROUTER-NM-1CFE modules to the available slots.
3. Turn the router back on.
4. Configure the three Fast Ethernet interfaces with IP addresses and subnet masks from the assigned subnets.
5. Configure each PC with an IP address, subnet mask, and default gateway. The default gateway must be in the same network as the PC.
6. Save the router configuration using Config → Save.
7. Turn the router off and back on to verify that the interface IP addresses were saved.

**Commands Used / Useful for Future Reference:**
- `ping [IP or hostname]` – tests connectivity
- `show ip route` – displays the router's routing table
- `netstat -r` – displays the routing table on a PC

**Problems / Troubleshooting:**
I did not run into any problems during this lab.
