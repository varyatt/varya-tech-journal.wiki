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

### ARP and Broadcast Domains

**ARP (Address Resolution Protocol)** is used to map an IP address to a MAC address on a local network. Before a device can send an Ethernet frame, it must know the destination MAC address. If the MAC address is unknown, the device sends an ARP broadcast asking which device owns the target IP address.

A **broadcast domain** is a group of devices that receive the same Layer 2 broadcasts -> ARP broadcasts remain within the local LAN.

### Capturing and Analyzing Traffic with Wireshark

To analyze a packet:

1. Start a packet capture.
2. Generate traffic (such as using `ping`).
3. Stop the capture.
4. Select a packet and expand the Ethernet and IP headers.
5. Examine the source and destination MAC addresses in the Ethernet header.
6. Examine the source and destination IP addresses in the IP header.

### Importance of Routing

When communicating with a device on a different network, a host does not send frames directly to the remote device's MAC address. Instead, it sends frames to the MAC address of the default gateway (router). The router then forwards the packet toward the destination network.

As packets move between networks:
- The source and destination **IP addresses remain the same**.
- The source and destination **MAC addresses change at each hop**.

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

## Networking Fundamentals Reference Notes

### OSI Model

**Purpose:**
The OSI (Open Systems Interconnection) model is a seven-layer framework used to standardize network communications and ensure compatibility between different networking technologies.

| Layer | Name | Function |
|---------|---------|---------|
| 7 | Application | Interfaces with user applications |
| 6 | Presentation | Translation, compression, encryption |
| 5 | Session | Establishes and manages sessions |
| 4 | Transport | End-to-end delivery and reliability |
| 3 | Network | Routing and logical addressing |
| 2 | Data Link | MAC addressing and frame delivery |
| 1 | Physical | Transmission of bits over media |

**Useful Mnemonics:**
- Top → Bottom: *All People Seem To Need Data Processing*
- Bottom → Top: *Please Do Not Throw Sausage Pizza Away*

### Network Topologies

**Bus Topology**
- All devices share a single cable.
- Simple but vulnerable to cable failures.

**Ring Topology**
- Devices form a loop and communicate using a token.
- Predictable access but less flexible.

**Mesh Topology**
- Every device connects directly to every other device.
- Highly redundant but expensive.

**Star Topology**
- All devices connect to a central hub or switch.
- Most common topology used today.

**Star-Mesh Hybrid**
- End devices connect in a star configuration while backbone devices are meshed.
- Common in modern enterprise networks.

### MAC Addresses

**Purpose:**
A MAC (Media Access Control) address is a unique Layer 2 identifier assigned to a network interface card.

**Key Facts:**
- 48 bits (6 bytes)
- Written as 12 hexadecimal digits
- First half identifies the vendor (OUI)
- Second half is a unique device identifier
- Broadcast MAC address: FF-FF-FF-FF-FF-FF

**Role in Networking:**
- Used for communication on the local network.
- MAC addresses change at every hop while IP addresses remain constant end-to-end.

### Hubs vs. Switches

| Feature | Hub | Switch |
|----------|----------|----------|
| OSI Layer | Layer 1 | Layer 2 |
| Traffic Handling | Sends traffic to all ports | Sends traffic only to the correct port |
| Duplex | Half-duplex(can`t send and receive at the same time)| Full-duplex |
| Address Table | None | CAM/MAC table |
| Efficiency | Lower | Higher |

### ARP (Address Resolution Protocol)

**Purpose:**
ARP maps IP addresses to MAC addresses on a local network.

**Process:**
1. A device knows the destination IP but not its MAC address.
2. It sends an ARP broadcast.
3. The destination device replies with its MAC address.
4. Communication can then proceed using Ethernet frames.

**ARP Cache**
- Stores recently resolved IP-to-MAC mappings.
- Reduces the need for repeated broadcasts.

### Default Gateway

**Purpose:**
The default gateway is the router interface used when a destination is outside the local network.

**Key Facts:**
- Connects the LAN to other networks.
- Used whenever the destination is not local.
- Usually configured manually or provided through DHCP.

### Broadcast Domains

**Definition:**
A broadcast domain is a group of devices that receive the same Layer 2 broadcasts.

**Important Notes:**
- Switches forward broadcasts.
- Routers stop broadcasts.
- ARP requests never cross router boundaries.
- Large broadcast domains create unnecessary network traffic and are often segmented using routers and subnetting.

***

### Lab 4

## Part 1 - Subnetting Charts

**Summary:**
In this lab, I divided the network 192.168.1.0 /24 into 5 subnets that all use the same subnet mask, then found the new subnet mask, converted the network address and mask to binary, and calculated the network address, broadcast address, lowest/highest hosts for each subnet.

**How to work out the subnet mask:**
1. Find the largest subnet. Ireland and Skiff each need 30 hosts.
2. Add 2 for the network and broadcast addresses: 30 + 2 = 32 addresses needed.
3. Find the number of host bits: 2^5 = 32, so I need **5 host bits**.
4. Subnet bits = 32 − 5 = 27 - new prefix is **/27**.
5. Write 27 ones followed by 5 zeros: `11111111.11111111.11111111.11100000`.
6. Convert the last octet to decimal: 128 + 64 + 32 = 224, so the mask is **255.255.255.224**.

The block size is 256 − 224 = 32, so the subnets start every 32 addresses (0, 32, 64, 96, 128). Every subnet uses this same mask!

**Translation to binary:**
- Network address 192.168.1.0 = `11000000.10101000.00000001.00000000`
- New netmask 255.255.255.224 = `11111111.11111111.11111111.11100000`
- Each octet is converted separately using the place values 128, 64, 32, 16, 8, 4, 2, 1 (for example 192 = 128 + 64 = 11000000).

**For reference:**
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
I did not run into any problems during this lab.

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

***

### Lab 7

## Part 1 - Introduction to Traceroute

**Summary:**
In this lab, I used Wireshark to see how `tracert` finds the path of routers between my VM and 132.198.255.246 (one of Champlain's ISPs). I started a Wireshark capture, ran `tracert 132.198.255.246`, stopped the capture, and filtered the results with `icmp`. Then I analyzed the Echo Requests, the Time-to-live exceeded replies, and the final successful replies.

**How traceroute works:**
1. Every packet has a TTL (Time-to-Live) value, and each router it passes through lowers the TTL by 1.
2. When the TTL reaches 0, the router drops the packet and sends back an ICMP **Time-to-live exceeded** message with its own IP.
3. Traceroute sends its first Echo Requests with TTL 1, so the first router replies.
4. Each new round of pings starts with a TTL one higher, so the packet gets one router farther before it expires.
5. When the TTL is big enough to reach the destination, it sends a normal **Echo Reply**, and traceroute stops.

**Commands Used / Useful for Future Reference:**
- `tracert [IP]` – shows the path of routers to a destination (Windows)
- `ping [IP]` – tests connectivity

**Problems / Troubleshooting:**
At first I counted 6 packets from 10.0.17.2. Then I noticed that 3 of them were Destination unreachable messages, not Time-to-live exceeded, so the correct count was 3.

***

### Lab 6
## Part 1 - VLSM

**Summary:**
In this lab, I used my VLSM chart to configure the starter Packet Tracer network. I assigned the first usable address of each subnet to the router interface (the gateway) and configured the PCs with IPs. Then I tested connectivity with PDUs.

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

### Lab 8

## Part 1 - Packet Tracer: Static Routing

**Summary:**
In this lab, I configured static routes on R1, R2, and R3 so packets could cross multiple routers to remote networks. Then I verified connectivity with `ping`, checked the routing tables with `show ip route`, and saved each router's configuration.

**How to configure a static route:**
1. Click the router and open the **CLI** tab.
2. Type `enable` to enter privileged EXEC mode (`R1#`).
3. Type `configure terminal` to enter global config mode (`R1(config)#`).
4. Enter a route for every network the router is **not** directly connected to:
   `ip route [destination network] [subnet mask] [next-hop IP] -> neighboring router's interface.`
5. Check the routes with `show ip route`.
6. Save the config by pressing "Save" on the config tab. `[OK]` means it saved.

**Routes I configured:**

R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2
R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2

R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1
R2(config)#ip route 10.10.10.0 255.255.255.0 10.10.20.1
R2(config)#ip route 192.168.20.0 255.255.255.0 10.10.20.1

R3(config)#ip route 192.168.20.0 255.255.255.0 10.10.10.1
R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.10.1
R3(config)#ip route 10.10.20.0 255.255.255.0 10.10.10.1


**How to read `show ip route`:**
- **C** – a network directly connected to one of the router's interfaces
- **S** – a static route that was added manually
- **[1/0]** – administrative distance (1 for static routes) / metric
- **via [IP]** – the next-hop address the packet is sent to

**Commands Used / Useful for Future Reference:**
- `enable` – enters privileged EXEC mode
- `configure terminal` – enters global configuration mode
- `ip route [network] [mask] [next-hop]` – adds a static route
- `show ip route` – displays the router's routing table
- `ping [IP]` – tests connectivity

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

## Part 2 - Packet Tracer Static Routing Part II

**Summary:**
In this lab, I subnetted the network 154.103.16.0/21 into four subnets for a business with two sites (West and East), plus a /30 link between the routers. I built the network in Packet Tracer, configured the router interfaces and PCs, and then added static routes on the West and East edge routers so the two networks could communicate.

**Subnet Table:**

| Name | Network Address | Subnet Mask | Lowest Usable IP | Highest Usable IP | IP for Default Router |
|---|---|---|---|---|---|
| SalesWest (300) | 154.103.16.0/23 | 255.255.254.0 | 154.103.16.1 | 154.103.17.254 | 154.103.16.1 |
| FinanceWest (200) | 154.103.18.0/24 | 255.255.255.0 | 154.103.18.1 | 154.103.18.254 | 154.103.18.1 |
| SalesEast (100) | 154.103.19.0/25 | 255.255.255.128 | 154.103.19.1 | 154.103.19.126 | 154.103.19.1 |
| FinanceEast (50) | 154.103.19.128/26 | 255.255.255.192 | 154.103.19.129 | 154.103.19.190 | 154.103.19.129 |
| EAST-WEST | 192.168.0.0/30 | 255.255.255.252 | 192.168.0.1 | 192.168.0.2 | N/A |

**What happens when SalesWest1 pings SalesEast:**
1. SalesWest1 (154.103.16.1) checks the IP of SalesEast(154.103.19.1) to see if it is on the same network using subnet masks; they are on different networks.
2. Since SalesEast is on another network, SalesWest1 sends the ping to its default gateway.
3. The West router looks up 154.103.19.0/25 in its routing table and finds a static route pointing to next hop 192.168.0.2.
4. The West forwards the packet over the serial link to the East.
5. The East sees that 154.103.19.0/25 is directly connected and delivers the packet to SalesEast.
6. SalesEast sends a reply to 154.103.16.1 through its default gateway.
7. The East finds a static route to 154.103.16.0/23 via 192.168.0.1 and sends the reply to the West.
8. Once the West router delivers the reply to SalesWest1, the ping is successful!

**Routes I configured:**

West(config)#ip route 154.103.19.0 255.255.255.128 192.168.0.2
West(config)#ip route 154.103.19.128 255.255.255.192 192.168.0.2

East(config)#ip route 154.103.16.0 255.255.254.0 192.168.0.1
East(config)#ip route 154.103.18.0 255.255.255.0 192.168.0.1

**Commands Used / Useful for Future Reference:**
- `ip route [network] [mask] [next-hop]` – adds a static route
- `show ip route` – checks the routing table
- `ping [IP]` – tests connectivity between the sites

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

### Lab 9

## Part 1 - Packet Tracer - RIP Lab

**Summary:**
In this lab, I configured RIPv2 on three routers so they could automatically learn about each other's networks. I checked the routing tables, inspected RIP packets in Simulation mode, and saved and power-cycled each router.

**How to configure RIPv2 on a Cisco router:**
1. Click the router and open the **CLI** tab.
2. Type `enable` and then `configure terminal`.
3. Type `router rip` to enter router config mode.
4. Type `version 2`.
5. Type `network [network address]` for every network **directly connected** to the router.
6. Check the routes with `show ip route`.

**How to inspect RIP packets in Simulation mode:**
1. Switch to **Simulation** mode.
2. In **Event List Filters**, click **Show All/None**, then **Edit Filters** and select **RIP**.
3. Click **Capture/Forward** until RIP packets appear in the Event List.
4. Click the colored box in the **Type** column, then open **Inbound PDU Details**.
5. Scroll down to the **RIP Route Packet** sections.

**Commands Used / Useful for Future Reference:**
- `router rip` – enables RIP and enters router config mode
- `version 2` – sets RIP to version 2
- `network [network address]` – advertises a directly connected network
- `show ip route` – displays the routing table

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

## Part 2 - OSPF Routing

**Summary:**
In this lab, I configured OSPFv2 on three routers so they could learn routes automatically. I checked OSPF neighbors, routing tables, and route costs, viewed the OSPF full details, and saved and power-cycled each router.

**What is OSPF:**
- OSPF (Open Shortest Path First) is a link-state dynamic routing protocol.
- It chooses routes by **cost** (based on link speed), not by hop count like RIP.
- Neighbors exchange LSAs (link-state advertisements) to build a map of the network (LSDB), then each router calculates the shortest path.
- Updates are only sent when something changes in the network.
- Each router has a **Router ID**, usually its highest interface IP.
- **Area 0** is the backbone area, and all other areas must connect to it.

**Wildcard Mask:**
- The opposite of a subnet mask: 0 = must match, 1 = ignore.
- To get the wildcard mask, subtract the subnet mask from 255.255.255.255.
- Example: 255.255.255.0 → 0.0.0.255

**How to configure OSPFv2 on a Cisco router:**
1. Click the router and open the **CLI** tab.
2. Type `enable` and then `configure terminal`.
3. Type `router ospf [process ID]` (for example, `router ospf 1`).
4. For every directly connected network, type `network [network address] [wildcard mask] area [area number]`.

**How to read OSPF routes in `show ip route`:**
- **O** – the route was learned through OSPF
- **[110/x]** – 110 is the administrative distance of OSPF, x is the cost
- **via [IP]** – the next-hop router

**Commands Used / Useful for Future Reference:**
- `router ospf [process ID]` – enables OSPF
- `network [network] [wildcard] area [number]` – advertises a network in an area
- `show ip ospf neighbor` – shows directly connected OSPF neighbors and their state.
- `show ip route ospf` – shows only OSPF routes
- `show ip ospf [process ID]` – shows the Router ID, number of areas, interfaces and LSAs

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

### Lab 10

## Part 1 - Simple Routing Lab

**Summary:**
In this lab, I configured a simple routed network using a multilayer switch as the default gateway for three PCs on three different subnets. I tested connectivity, then used Simulation mode to watch how the MAC addresses change when a packet crosses the switch.

**Questions+Answers:**

**Q: How do you set the IP and subnet mask on different interfaces of a multilayer switch?**
- *A: Each port on a multilayer switch is a separate interface, so each one needs its own IP address. To set it:*
  1. *Click the multilayer switch and open the **Config** tab.*
  2. *Under **INTERFACE** on the left, select the port (for example, **FastEthernet0/1**).*
  3. *Make sure **Port Status** is checked **On**.*
  4. *Enter the **IPv4 Address** and the **Subnet Mask** (for example, 255.255.255.0 for /24).*
  5. *Repeat for each interface, giving each one its own IP. Each interface IP is the default gateway for the PC connected to it.*
  6. *To keep the settings after a restart, go to **Settings** in the Config tab and click **Save**.*

**Q: How do you enter simulation mode in Packet Tracer?**
- *A: Click the **Simulation** button in the bottom-right corner of the Packet Tracer window (next to Realtime). The Simulation Panel opens on the right side.*

**Q: How do you set which types of packets you want to see in Simulation Mode?**
- *A: In the Simulation Panel, click **Show All/None** to clear all protocols, then click **Edit Filters**. In the **IPv4** tab, check the protocols you want to see (for example, **ICMP**). Only those will appear in the Event List.*

**Commands Used / Useful for Future Reference:**
- `ping [IP]` – tests connectivity

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

## Part 2 - ARP Packet Tracer Lab

**Summary:**
In this lab, I built a small network with 4 PCs and a switch in Packet Tracer. I checked the PCs' MAC addresses and ARP tables before and after assigning IP addresses on the same network. Then I connected the PCs to the switch, tested connectivity with `ping`, and looked at the switch's MAC address table to see which MAC address was learned on which port.

**How a switch learns MAC addresses:**
- A switch starts with an empty MAC address table.
- When a frame arrives on a port, the switch records the **source MAC** and the **port** it came from.
- Entries are removed after about 5 minutes without traffic.

**Commands Used / Useful for Future Reference:**
- `arp -a` – displays the ARP table on a PC
- `ping [IP]` – tests connectivity
- `enable` – enters EXEC mode on the switch
- `show mac-address-table` – shows the MAC addresses the switch has learned and their ports

**Problems / Troubleshooting:**
At first, the switch's MAC address table was empty. A switch only learns MAC addresses when traffic passes through it, and apparently entries expire after about 5 minutes. I pinged between all the PCs in Realtime mode and then immediately ran `show mac-address-table`, and all 4 entries appeared.

## Part 3 - Simple 2-Network Packet Tracer Lab

**Summary:**
In this lab, I built a simple network in Packet Tracer with two networks, Foster (192.168.3.0/24) and Skiff (192.168.1.0/24), connected by the CNCS router. I configured the router interfaces, the laptop, and the server, then tested connectivity with a ping. I used Simulation Mode to watch HTTP packets travel, and I practiced saving the router configurations.

**How to use Simulation Mode:**
1. Click **Simulation** (bottom right).
2. Click **Edit Filters** and choose which protocols to show.
3. Start some traffic, for example by opening the Web Browser on the laptop and going to the server's IP.
4. Click **Capture/Forward** to move the packets one hop at a time.
5. Click a packet in the Event List to open **PDU Information**. It shows the layers, including source/destination MAC and IP.

**How to save a router configuration:**
- Router → **Config** tab → **Settings** → **Save** (NVRAM)
- If I don't save, the config is lost when the router reboots.

**Commands Used / Useful for Future Reference:**
- `ping [IP]` – tests connectivity

**Packet Tracer Tips/Tricks:**
- Use **Fast Forward Time** (bottom left) to get links green faster.
- Use **Edit Filters** in Simulation Mode to hide extra traffic and only see what you need.
- Click the **Port Status: On** box when setting up router interfaces, because they are off by default.

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

## Part 4 - DHCP and Sniffing HTTP Traffic

**Summary:**
In this lab, I set up a DHCP pool on a router so the PCs could get IP addresses automatically. Then I added two sniffers between the router and the switch to capture ARP, ICMP, and HTTP traffic.

**How to configure a DHCP pool on a Cisco router:**
1. Router → **CLI** → `enable` → `configure terminal`
2. `ip dhcp excluded-address 192.168.10.1` – excludes one IP (the gateway)
3. `ip dhcp excluded-address 192.168.10.3 192.168.10.11` – excludes a range of IPs
4. `ip dhcp pool Workstation_Network` – creates the pool
5. `network 192.168.10.0 255.255.255.0` – sets the network
6. `default-router 192.168.10.1` – sets the default gateway
7. `exit`, then `show ip dhcp pool` to check it
8. On each PC: **Desktop → IP Configuration → DHCP**

**How to set up sniffers in Packet Tracer:**
1. Add two sniffers from **End Devices → End Devices → Sniffer**.
2. Connect the switch to one sniffer and the router to the other.
3. Connect the two sniffers with a **copper cross-over** cable.
4. Click **Edit Filter → Show All/None**, then select ARP, DHCP, ICMP, and HTTP.
5. Click **Clear**, send traffic, and click packets to see their details.

**Legitimate reasons a company may use a sniffer:**
- **Troubleshooting** – finding out why the network is not working
- **Security/Protection** – spotting suspicious traffic or attacks

**Problems / Troubleshooting:**
At first, no ARP packets showed up because the devices already had each other's MAC addresses saved. I fixed this by clearing the ARP cache with `arp -d` on the PCs and `clear arp-cache` on the router, then pinging again.

***

***

### Lab 11

## Part 1 - VLANs in Packet Tracer

**Summary:**
In this lab, I created VLANs on three switches, configured access ports for each VLAN, and configured trunk ports to connect the switches.

**What is a VLAN:**
- A VLAN (Virtual LAN) logically splits one physical switch into separate networks.
- Each VLAN is its own broadcast domain and uses its own subnet.
- PCs on different VLANs need a router to communicate.

**How to create VLANs on a switch:**
1. Click the switch and open the **Config** tab.
2. Under **SWITCHING** on the left, click **VLAN Database**.
3. Enter the **VLAN Number** and **VLAN Name**, then click **Add**.

**How to configure an interface as an Access port:**
1. In the switch **Config** tab, under **INTERFACE**, click the port (for example, **FastEthernet0/1**).
2. Leave the mode set to **Access**.
3. In the **VLAN** drop-down, choose the VLAN for that port.
- An access port belongs to only **one** VLAN and connects to an end device (like a PC).

**How to configure an interface as a Trunk port:**
1. In the switch **Config** tab, under **INTERFACE**, click the port (for example, **GigabitEthernet0/1**).
2. Change the mode from **Access** to **Trunk**.
3. In the **VLAN** drop-down, check the VLANs the trunk should carry.
- A trunk port carries traffic for **multiple** VLANs between switches.

**Commands Used / Useful for Future Reference:**
- `ping [IP]` – tests connectivity

**Problems / Troubleshooting:**
I did not run into any problems during this lab.

***

## Routing & VLANs – Reference Notes

## Routing 

### Broadcast Domains and the Need for Routing
* **Broadcast domain** – all devices that receive the same Layer 2 broadcast (`FF-FF-FF-FF-FF-FF`)
* **Switches** forward broadcasts → one big broadcast domain
* **Routers** stop broadcasts → each router interface = its own broadcast domain (its own subnet / NET)
* **Flat network** – LANs connected only at Layer 2 (switches), so they share **one** broadcast domain → slow, avoid it
* **Routed (Layer 3) network** – routers / Layer 3 switches connect LANs, isolate broadcast domains, and let hosts on different LANs exchange data
* No routers = no post offices → one zip code for everyone, and ARP broadcasts reach every system

**How a host decides: local or gateway?**
* The host **ANDs** the subnet mask with the destination IP to get the destination network
* Same network → deliver inside the LAN
* Different network → send to the **default gateway**
* The default gateway **must be in the same subnet** as the host

**Example:** Host `10.10.20.2 /24`
* To `10.10.20.3` → network `10.10.20.0` = same → stays in the LAN
* To `10.10.1.1` → network `10.10.1.0` = different → sent to the default gateway

**How a packet travels:**
1. The router reads the **destination IP** (Layer 3 header)
2. It checks its routing table and picks the **next hop** (IP of the next router)
3. It forwards the packet hop by hop. The router doesn't need to know the whole path, only the next router.
4. At the last router (destination directly connected), it sends an **ARP request** for the host's MAC
5. **Routing happens at Layer 3; final delivery happens at Layer 2**

### Switching Table vs. Routing Table

| Feature | Switching (MAC/CAM) Table | Routing Table |
|---|---|---|
| OSI Layer | Layer 2 | Layer 3 |
| Looks at | MAC address in the frame | Net ID of the destination IP |
| Maps | MAC address → port | Network → next hop / interface |
| Built by | Learning source MACs | Connected, static, dynamic routes |
| Unknown destination | Floods all ports | Default route, or drops the packet |
| Command | `show mac-address-table` | `show ip route` |

### Contents of a Routing Table
**Minimum:**
* **Network address** – e.g. `192.168.30.0`
* **Subnet mask** – how many bits are in the Net ID
* **Next hop** – IP of a neighboring router
* **Interface** – the router's own port the packet leaves through

**May also have:**
* **Code** – `C` connected, `L` local, `S` static, `R` RIP, `O` OSPF, `D` EIGRP
* **[AD/metric]** – AD = trust (lower wins), metric = cost (lower wins)
* Distance (hops) and preference if there are multiple routes to the same network

**Example (Lab 8):** `S 192.168.30.0/24 [1/0] via 10.10.20.2` → static route, AD 1, next hop 10.10.20.2

**Administrative Distance:**

| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**Example:** The same network is learned by OSPF (110) and RIP (120) → the router uses **OSPF**

### Default Route / Gateway of Last Resort
* Used when the destination network is **not** in the routing table
* Command: `ip route 0.0.0.0 0.0.0.0 [next-hop]`
* Commonly sends all Internet traffic to the **ISP**, so Champlain's routers only need to know Champlain's internal networks
* `Gateway of last resort is not set` → the router **drops** packets for unknown networks
* On a PC, the **default gateway** is a static default route

### How Routing Tables Are Built
* **Direct connection** – added automatically (`C`)
* **Static** – typed in by the admin
* **Dynamic** – learned from neighbor routers via a routing protocol

### Static Routing
* Manually entered routes
* The admin basically **becomes the routing protocol**
* **Routing is bidirectional** → a route back must be configured on the other router
* The next-hop IP must be on a network **shared** by the two routers
* Each static route can use a different mask (**VLSM**)
* Good for small networks, a single path, or the default route to the ISP
* Doesn't scale: many entries, and old routes must be deleted by hand when paths change

**Static Routing Config Steps (Lab 8):**
1. Router → **CLI** → `enable` → `configure terminal`
2. List the networks the router is **not** directly connected to
3. `ip route [network] [mask] [next-hop]` for each one
4. Add routes back on the other routers
5. Verify with `show ip route` (look for **S**) and `ping`
6. Save: **Config → Settings → Save**

**Example (Lab 8):** `R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2`

### Dynamic Routing
* Routers update their tables automatically using info from neighbor routers

**A dynamic protocol decides:**
* What info is exchanged
* When updates are sent
* How to react to network changes
* How to choose the best route

**Key terms:**
* **Path determination** – how the best route is chosen
* **Metric** – a number used to rank routes; **smaller = better**
* **Convergence** – when all routers have a clear, agreed view of the routes
* **Load balancing** – using multiple paths to spread traffic

**Common metrics:** hop count, bandwidth, cost, delay, reliability, load, ticks (~55 ms), latency

**Benefits:**
* Discovers networks automatically
* Reroutes around failures
* Scales easily
* Fewer manual errors

**Example:** In Lab 8, R2 needed 3 routes typed by hand. In Lab 9 with RIP, each router listed only its **own** networks.

### Routing Protocols as a Protocol
* Routers use the protocol to send packets to each other about networks and how to reach them
* They use that info to build their routing tables
* **Example (Lab 9):** Simulation mode with the **RIP** filter showed a **RIP Route Packet** in the PDU details

### IGP vs. EGP
* **IGP** – inside one organization → RIPv2, OSPF, IS-IS, EIGRP
* **EGP** – between organizations / ISPs → **BGP**
* **Why EGP:** scaling with hierarchy, limiting the scope of failures, defining administrative boundaries, policy (controlling which networks are reachable), connecting multiple IGPs

### Distance Vector vs. Link State

| Distance Vector | Link State |
|---|---|
| Sends the **entire table** periodically (30–60 s) | Sends **LSAs only on change** + small Hellos |
| Knows distance + direction only | Knows the full map |
| Metric: hops | Advanced metrics (bandwidth/cost) |
| Easy to configure | More complex, more CPU |
| Noisy, slow convergence | Fast convergence, low bandwidth |
| Small networks | Large networks |
| RIP | OSPF, IS-IS |

* **Routing loop** – a packet is forwarded back to the router that sent it and bounces between them
* Directly connected networks have hop count **0**

### RIP / RIPv2
**How it works:**
* Distance vector IGP, open standard
* Metric = **hop count**, max **15** (16 = unreachable)
* Full table every **30 s** → slow convergence
* Ignores bandwidth, so it can pick a slow path with fewer hops
* AD **120**, code **R**

| RIPv1 | RIPv2 |
|---|---|
| Classful (no VLSM/CIDR) | Supports VLSM/CIDR |
| No authentication | Authentication |
| Broadcasts | Multicasts |
| Default if no version is set | Needs `version 2` |

* Both still have the 15-hop limit and hop-count-only metric
* RIPv1 needs **contiguous** networks (same class network address)
* **Example:** if LAN C is changed to `/25`, RIPv1 stops advertising it; RIPv2 shows `R 10.10.1.128/25`

**How to configure (Lab 9):**
1. `router rip`
2. `version 2`
3. `network [network]` for every directly connected network
4. Verify with `show ip route` (look for **R**)

**Example:**
* `R1(config)#router rip`
* `R1(config-router)#version 2`
* `R1(config-router)#network 192.168.3.0`
* `R1(config-router)#network 192.168.1.0`

### OSPF
**How it works:**
* Link state IGP, open standard (IETF)
* **Hello** packets check that neighbors and links are alive; no reply = link or router is down
* After the first flood of **LSAs**, updates are sent only on change
* Each router uses **Dijkstra (SPF)** to calculate the best routes
* Metric = **cost** (based on bandwidth)
* AD **110**, code **O**

**Areas:**
* Split a large network into smaller ones → fewer route calculations
* **Area 0** = backbone; all areas connect to it; area 0 **cannot be split**
* Area numbers range 0 to 4,294,967,295 and can be written like an IP (`0.0.0.0`)

| Advantages | Disadvantages |
|---|---|
| Open standard (any vendor) | Can be complicated |
| Fast convergence | CPU intensive |
| Low bandwidth use | **Route flapping** (a link going up/down → too many LSAs) |
| Supports VLSM (e.g. `/30` for router-to-router links) | |
| Areas limit calculations | |

**Wildcard Mask:**
* Inverse of the subnet mask: **0 = must match**, **255 = don't care**
* Shortcut: 255.255.255.255 − subnet mask
* `0.0.0.255` → the whole /24 network
* `0.0.0.0` → only that exact interface IP
* `0.255.255.255` → every `10.x.x.x` address

**How to configure (Lab 9 Part 2):**
1. `router ospf [process ID]`
2. `network [network] [wildcard] area [number]`
3. Verify with `show ip ospf neighbor` and `show ip route ospf`

**Examples:**
* `Router(config-router)#network 192.168.10.0 0.0.0.255 area 0` → whole network
* `Router(config-router)#network 10.10.20.250 0.0.0.0 area 0` → one interface
* `Router(config-router)#network 10.0.0.0 0.255.255.255 area 0` → all 10.x interfaces in one line

### IS-IS (Textbook only)
* Link state protocol like OSPF (Dijkstra, Hellos, VLSM, areas)
* Used mostly in **service provider** networks
* Level 1 (inside an area), Level 2 (between areas), L1/L2 (like an OSPF ABR)
* Uses a **NET** address, e.g. `49.0001.0014.a909.5201.00`

### EIGRP (Textbook only)
* Cisco **proprietary**, "advanced distance vector" (mix of DV and LS)
* Hellos, updates only on change, fast convergence, VLSM
* Routers must use the **same AS number** to share routes
* AD **90**, code **D**

***

### DHCP (Dynamic Host Configuration Protocol)
**What a client needs:** IP address, subnet mask, default gateway, DNS server
* DHCP assigns these automatically. A **DHCP server** assigns and tracks the addresses.

**DORA:**
1. **Discover** – client broadcasts "I need an IP!"
2. **Offer** – server offers an IP
3. **Request** – client asks to use that offer
4. **Acknowledge** – server confirms the lease

**Why 4 steps, not 2:**
* There may be several DHCP servers → the client picks one offer
* Without confirmation, an attacker could spoof many requests and use up every IP → **Denial of Service**

**Leases:**
* An IP is given only for a **lease time** and must be **renewed**
* Static subnets (lab PCs) → long leases (hours or days) → less broadcast traffic
* Dynamic subnets (Dining Hall Wi-Fi) → short leases (minutes) → IPs are freed quickly
* **Renewing** – the client asks the same server to keep its IP
* **Rebinding** – no answer from the original server → the client broadcasts to any DHCP server to keep the same IP

**How to configure (Lab 10 Part 4):**
* `ip dhcp excluded-address 192.168.10.1` → reserves the gateway IP
* `ip dhcp pool Workstation_Network`
* `network 192.168.10.0 255.255.255.0`
* `default-router 192.168.10.1`
* PC: **Desktop → IP Configuration → DHCP**

***

### VLANs

**Definition:**
* A **VLAN (Virtual LAN)** is a group of devices that communicate **as if they were on the same wire**, even when they are on different LAN segments (or even in different buildings)
* VLANs are based on **logical** connections, not physical ones, so they are very flexible
* Devices can be grouped by **department** (Sales, Engineering), **location** (1st floor, 2nd floor), or **purpose** (office, VoIP phones)

**VLANs and Broadcast Domains:**
* Each VLAN = its own **broadcast domain** at Layer 2
* A **broadcast domain** is the set of all devices that receive broadcast frames from any device in that set
* Broadcast domains are normally bounded by **routers**, because routers do not forward broadcasts
* Example: on one switch, ports 2–4 = **VLAN 2 (Sales)** and ports 6–8 = **VLAN 3 (Engineering)**. A Sales broadcast never reaches Engineering.

**VLANs Span Switches:**
* One VLAN can stretch across multiple switches
* Example: Switch A and Switch B each have VLAN A and VLAN B stations. All VLAN A stations act as one LAN, even though they're on different switches.

**Types of VLANs:**

| Type | How devices are assigned |
|---|---|
| **Port-based** | By the switch port the device is plugged into |
| **Tag-based** | By a VLAN ID tag added to the frame (**802.1Q**) |
| **Protocol-based** | By the protocol being used; traffic that matches no VLAN is dropped |

**VLAN Membership:**
* **Static VLAN** – port-based; the admin assigns each port to a VLAN (what we did in Lab 11)
* **Dynamic VLAN** – assigned by the device's **MAC address** or the **username** logged in, so the user keeps the same VLAN when they move

**Benefits:**
* Smaller broadcast domains → less traffic and congestion
* Security by logically separating groups
* Flexible grouping by role, not location
* Fewer switches needed

### VLANs and Layer 3
* Traffic **cannot pass directly** between VLANs, whether on the same switch or between two switches
* To connect different VLANs you need a **router** or a **Layer 3 switch** (**inter-VLAN routing**)
* Each VLAN is usually its own **IP subnet**, so all hosts in one subnet belong to the same VLAN
* Example: Engineering, Marketing, and Accounting = 3 VLANs = 3 different subnets; traffic between them must be routed

**How to set a gateway IP on a multilayer switch (Lab 10):**
1. Click the multilayer switch → **Config** tab
2. Under **INTERFACE**, select the port (e.g. **FastEthernet0/1**)
3. Check **Port Status: On**
4. Enter the **IPv4 Address** and **Subnet Mask**
5. Save: **Config → Settings → Save**

### Access vs. Trunk Ports
* With VLANs, every switch port must be configured for the right VLAN

| Access Port | Trunk Port |
|---|---|
| For **end devices** (PCs, printers) | Connects **switches** (or switch to router) |
| Only **one** VLAN | Carries **multiple** VLANs |
| Frames are **untagged** (normal Ethernet) | Frames are **tagged** with the VLAN ID (**802.1Q**) |

* **VLAN tagging** lets one link carry frames from many VLANs. The switch at the other end reads the tag and delivers the frame to the right VLAN.
* Both ends of a trunk must understand and agree on the tagging protocol (802.1Q)
* **VLAN IDs must be consistent across switches** (VLAN 10 must be VLAN 10 on every switch)
* Example: Blue PCs = **VLAN 10**, Red PCs = **VLAN 20** → their ports are **access** ports. The link between the two switches is a **trunk** carrying VLAN 10 and 20.

**VTP (VLAN Trunking Protocol):**
* Cisco's own protocol for sharing VLAN definitions
* A VLAN is created once on a **VTP server** and copied automatically to all VTP-capable switches → less admin work

### How to Configure VLANs in Packet Tracer (Lab 11)

**Create VLANs:**
1. Click the switch → **Config** tab
2. Under **SWITCHING**, click **VLAN Database**
3. Enter the **VLAN Number** and **VLAN Name** → **Add**
* Example: `10` / `Blue` → **Add**; `20` / `Red` → **Add**

**Set an Access port:**
1. **Config** → under **INTERFACE**, click the port (e.g. **FastEthernet0/1**)
2. Leave the mode as **Access**
3. Choose the VLAN in the **VLAN** drop-down
* Example: PC1 on **Fa0/1** → VLAN 10; PC2 on **Fa0/2** → VLAN 20

**Set a Trunk port:**
1. **Config** → under **INTERFACE**, click the port (e.g. **GigabitEthernet0/1**)
2. Change the mode to **Trunk**
3. Check the VLANs the trunk should carry
* Example: Switch1 **Gig0/1** ↔ Switch2 **Gig0/1** → Trunk with VLAN 10 and 20

***

### Commands Used in My Labs
* `enable` – privileged EXEC mode
* `configure terminal` – global config mode
* `ip route [network] [mask] [next-hop]` – static route
* `show ip route` – routing table
* `netstat -r` – routing table on a PC
* `router rip` / `version 2` / `network [network]` – RIPv2
* `router ospf [id]` / `network [network] [wildcard] area [#]` – OSPF
* `show ip ospf neighbor` – OSPF neighbors
* `show ip route ospf` – only OSPF routes
* `show ip ospf [id]` – Router ID, areas, LSAs
* `show mac-address-table` – switch MAC table
* `ip dhcp pool` / `show ip dhcp pool` – DHCP
* `ping [IP]` – connectivity

### Textbook Commands (NOT used in my labs)
* `ip route 0.0.0.0 0.0.0.0 [next-hop]` – default route/gateway of last resort
* `route print` – same as `netstat -r` on a PC
* `interface fa0/1` (`int fa0/1`) – enter an interface
* `ip address [IP] [mask]` – set an interface IP from the CLI
* `no shutdown` (`no shut`) – turn the interface on
* `show ip interface brief` (`sh ip int brief`) – interface IP, status (up/down), protocol
* `show ip route static` – only static routes
* `show ip protocol` – which routing protocol is running, update timers, AD
* `show running-config` (`sh run`) – current config (in RAM)
* `show startup-config` (`sh start`) – saved config (NVRAM)
* `copy running-config startup-config` (`copy run start`) – save config
* `write memory` (`wr m`) – same as `copy run start`
* `router eigrp [AS number]` – enables EIGRP

***

### Lab 12

## Part 1 - Building a WLAN in Packet Tracer

**Summary:**
In this lab, I built a simple and secure wireless LAN in Packet Tracer. I configured a wireless router with WPA2 security and DHCP, connected three laptops to the WLAN, and connected the network to a web server through a wired router.

**Key Terms:**
- **SSID** – the name of the wireless network
- **SSID Broadcast** – when disabled, the network is hidden and clients must enter the SSID manually
- **WPA2 Personal** – wireless security that uses a passphrase for authentication
- **DHCP** – automatically assigns IP addresses to devices that connect
- **192.168.0.0/24** – a private network range that can't be routed on the Internet

**How to configure the Internet connection on the Wireless Router:**
1. Click the **Wireless Router** and open the **GUI** tab.
2. Under **Internet Setup**, set **Internet Connection type** to **Static IP**.
3. Enter the **Internet IP Address**, **Subnet Mask**, and **Default Gateway**.

**How to configure the network setup and DHCP:**
1. Scroll down to **Network Setup**.
2. Set the **Router IP** and **Subnet Mask**.
3. Set **DHCP Server** to **Enabled**.
4. Scroll to the bottom and click **Save Settings**.

**How to configure wireless access:**
1. At the top, click **Wireless**.
2. Set **Network Mode** to **Wireless-N Only**.
3. Enter a name for the network in **Network Name (SSID)**.
4. Set **SSID Broadcast** to **Disabled**.
5. Click **Save Settings**.

**How to enable WPA2 security:**
1. Click **Wireless Security**.
2. Change **Security Mode** from **Disabled** to **WPA2 Personal**.
3. Enter a **Passphrase**.
4. Scroll to the bottom and click **Save Settings**.

**How to connect a laptop to the WLAN:**
1. Click the laptop and go to **Desktop → PC Wireless**.
2. Click the **Profiles** tab, then **New**, and name the profile **Wireless Access**.
3. Click **Advanced Setup**, leave **Infrastructure Mode**, enter the SSID in **Wireless Network Name**, and click **Next**.
4. Choose **Obtain network settings automatically (DHCP)** and click **Next**.
5. Choose **WPA2-Personal** and click **Next**.
6. Enter the passphrase and click **Next**.
7. Click **Save**, then **Connect to Network**.
8. Check **Link Information → More Information** to see the IP address.

**How to configure the wired Router:**
1. Click the **Router** and open the **Config** tab.
2. Under **INTERFACE**, click **FastEthernet0/0**, check **Port Status: On**, and enter first **IP / Subnet Mask**.
3. Click **FastEthernet0/1**, check **Port Status: On**, and enter second **IP / Subnet Mask**.
4. Go to **Settings** and click **Save**.

**How to connect the devices:**
1. Router **Fa0/0** to the Wireless Router's **Internet** port with a **Copper Cross-Over** cable.
2. Router **Fa0/1** to the Web Server's **FastEthernet0** with a **Copper Cross-Over** cable.

**How to access the Web Server from a laptop:**
1. Click the laptop and go to **Desktop → Web Browser**.
2. Type the server's IP address in the URL bar and click **Go**.

**Problems / Troubleshooting:**
At first, the cable between the wired router and the wireless router showed red. I fixed it with these steps:
1. Checked that the cable was plugged into the correct ports.
2. Opened the Router's **Config** tab and checked **Port Status: On**.
3. Clicked **Fast Forward Time** until the link turned green.

***

## NET-150 Final Exam Study Guide

**Mind Map:** [NET-150 Final Exam Mind Map (Lucidchart)](https://lucid.app/lucidchart/945004eb-eb5d-4c5c-85a7-ac2c8c7f0b9d/view)

### OSI Model – Layers 1-4

| Layer | Name | Unit (PDU) | Address | Devices | Protocols / Examples |
|---|---|---|---|---|---|
| 4 | Transport | Segment | Port number | Firewall (L4) | TCP, UDP, ports 80/443 |
| 3 | Network | Packet | IP address | Router, multilayer switch | IP, ICMP, RIPv2, OSPF |
| 2 | Data Link | Frame | MAC address | Switch, wireless AP | Ethernet, 802.11, ARP |
| 1 | Physical | Bits | None | Hub, cables, repeaters | Copper, fiber, radio waves |

* ARP works between Layer 2 and 3 (it maps an IP to a MAC)
* Layer 4 TCP = reliable, connection-oriented (3-way handshake); UDP = fast, no guarantee
* Mnemonic bottom → top: *Please Do Not Throw Sausage Pizza Away*

### Devices

| Device | OSI Layer | Function | Configuration Needed |
|---|---|---|---|
| **Hub** | 1 | Repeats bits out **every** port; one collision domain, half-duplex | None (plug and play) |
| **Switch** | 2 | Forwards frames by **MAC** address using a MAC/CAM table; each port = own collision domain, full-duplex; one broadcast domain (unless VLANs) | None for basic use; VLANs, access/trunk ports |
| **Multilayer Switch** | 2 + 3 | Switch that can also **route** between subnets/VLANs; each routed port gets an IP | IP + subnet mask on each interface, **Port Status On**, save config |
| **Router** | 3 | Forwards packets between **different networks** by destination IP using a routing table; stops broadcasts (each interface = own broadcast domain) | IP + mask on each interface, `no shutdown` / Port Status On, static or dynamic routes, save config |

* Hub → "yells to everyone"; Switch → "delivers to the right desk"; Router → "post office between zip codes"
* Interfaces on routers are **OFF by default** → turn them on!

***

### MAC Addresses

* **48 bits / 6 bytes**, written as **12 hexadecimal digits** (0-9, A-F)
* Formats: `BC-24-11-F7-19-84` (Windows), `bc:24:11:f7:19:84` (Linux), `bc24.11f7.1984` (Cisco)
* Burned into the NIC → **physical, Layer 2** address
* **First 24 bits (6 hex digits) = OUI** (Organizationally Unique Identifier) → identifies the **vendor/manufacturer**, assigned by the IEEE
* **Last 24 bits (6 hex digits) = UID** (NIC-specific / device ID) → unique number assigned by the vendor
* Example from Lab 1: `BC-24-11-F7-19-84`
  * OUI = `BC-24-11` → look it up with an OUI/MAC vendor lookup tool (BC:24:11 = Proxmox, the VM platform)
  * UID = `F7-19-84` → this specific interface
* Broadcast MAC: `FF-FF-FF-FF-FF-FF`
* Find it: `ipconfig /all` → **Physical Address** (Windows)

### IPv4 Addresses
* **32 bits**, written as **4 octets** in dotted decimal, each 0-255 → e.g. `192.168.1.10`
* **Logical, Layer 3** address; stays the same end to end (MACs change at every hop)
* Made of a **Network ID** + **Host ID**
* Each octet in binary uses place values **128 64 32 16 8 4 2 1**
  * Example: `192` = 128 + 64 = `11000000`

**How to find the Network ID and Host ID:**
* The **subnet mask** shows which bits are network (**1s**) and which are host (**0s**)
* **AND** the IP with the mask → result = **Network ID**
* Whatever is left under the 0s = **Host ID**
* Example: `192.168.1.10 /24` (255.255.255.0)
  * Network ID = `192.168.1.0`
  * Host ID = `.10`
  * Broadcast = `192.168.1.255`
* Example: `10.10.5.70 /26` (255.255.255.192)
  * Block size = 256 − 192 = 64 → subnets .0, .64, .128, .192
  * 70 is between 64 and 128 → Network ID = `10.10.5.64`, Broadcast = `10.10.5.127`, hosts .65 – .126

### Reserved / Private IP Ranges

| Range | CIDR | Use |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Private |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Private |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Private |
| 127.0.0.0 – 127.255.255.255 | 127.0.0.0/8 | Loopback (127.0.0.1 = "myself") |
| 169.254.0.0 – 169.254.255.255 | 169.254.0.0/16 | APIPA – self-assigned when DHCP fails |

* Private IPs are **not routable on the Internet** → the router uses **NAT** (Network Address Translation) to translate them to a public IP
* Seeing a **169.254.x.x** address = the PC couldn't reach a DHCP server

### Subnet Mask Allocation / VLSM

**Key formulas:**
* Usable hosts = **2^(host bits) − 2**
* Host bits = 32 − CIDR
* Block size = **256 − the last non-255 octet** of the mask
* Network address = first address of the block
* Broadcast = next network address − 1
* Usable range = network + 1 → broadcast − 1
* Gateway = usually the **first usable** address

**VLSM (Variable Length Subnet Masking):**
* Each subnet gets a **different mask** sized to its needs → fewer wasted addresses
* Steps:
  1. List the subnets from **largest to smallest**
  2. For each one, find the smallest power of 2 that fits (2^n) - (128 fits 100, which is 2^7, 32-7=/25)
  3. Assign the first block starting at the network address
  4. The next subnet starts right after the previous broadcast
  5. Router-to-router links get **/30** (2 usable hosts)

**VLSM Example:** `192.168.10.0/24` → 100 hosts, 50 hosts, 20 hosts, 2 router links

| Subnet | Hosts Needed | CIDR / Mask | Network | Usable Range | Broadcast |
|---|---|---|---|---|---|
| A | 100 | /25 – 255.255.255.128 | 192.168.10.0 | .1 – .126 | 192.168.10.127 |
| B | 50 | /26 – 255.255.255.192 | 192.168.10.128 | .129 – .190 | 192.168.10.191 |
| C | 20 | /27 – 255.255.255.224 | 192.168.10.192 | .193 – .222 | 192.168.10.223 |
| Link 1 | 2 | /30 – 255.255.255.252 | 192.168.10.224 | .225 – .226 | 192.168.10.227 |
| Link 2 | 2 | /30 – 255.255.255.252 | 192.168.10.228 | .229 – .230 | 192.168.10.231 |

**Better VLSM / CIDR Reference Table:**

| CIDR | Subnet Mask | Wildcard Mask | Block Size | Total Addresses | Usable Hosts |
|---|---|---|---|---|---|
| /8 | 255.0.0.0 | 0.255.255.255 | 1 (1st octet) | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 0.0.255.255 | 1 (2nd octet) | 65,536 | 65,534 |
| /17 | 255.255.128.0 | 0.0.127.255 | 128 (3rd octet) | 32,768 | 32,766 |
| /18 | 255.255.192.0 | 0.0.63.255 | 64 (3rd octet) | 16,384 | 16,382 |
| /19 | 255.255.224.0 | 0.0.31.255 | 32 (3rd octet) | 8,192 | 8,190 |
| /20 | 255.255.240.0 | 0.0.15.255 | 16 (3rd octet) | 4,096 | 4,094 |
| /21 | 255.255.248.0 | 0.0.7.255 | 8 (3rd octet) | 2,048 | 2,046 |
| /22 | 255.255.252.0 | 0.0.3.255 | 4 (3rd octet) | 1,024 | 1,022 |
| /23 | 255.255.254.0 | 0.0.1.255 | 2 (3rd octet) | 512 | 510 |
| /24 | 255.255.255.0 | 0.0.0.255 | 1 (3rd octet) | 256 | 254 |
| /25 | 255.255.255.128 | 0.0.0.127 | 128 (4th octet) | 128 | 126 |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 (4th octet) | 64 | 62 |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 (4th octet) | 32 | 30 |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 (4th octet) | 16 | 14 |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 (4th octet) | 8 | 6 |
| /30 | 255.255.255.252 | 0.0.0.3 | 4 (4th octet) | 4 | 2 |
| /31 | 255.255.255.254 | 0.0.0.1 | 2 (4th octet) | 2 | 2 (point-to-point only) |
| /32 | 255.255.255.255 | 0.0.0.0 | 1 (4th octet) | 1 | 1 (single host) |

**Quick Pick – "I need X hosts":**

| Hosts Needed | Use |
|---|---|
| 2 | /30 |
| 3 – 6 | /29 |
| 7 – 14 | /28 |
| 15 – 30 | /27 |
| 31 – 62 | /26 |
| 63 – 126 | /25 |
| 127 – 254 | /24 |
| 255 – 510 | /23 |
| 511 – 1,022 | /22 |
| 1,023 – 2,046 | /21 |

### Wildcard Mask

* The **inverse** of the subnet mask → **0 = must match**, **1 (255) = don't care**
* Formula: **255.255.255.255 − subnet mask**
  * 255.255.255.0 → `0.0.0.255`
  * 255.255.255.192 → `0.0.0.63`(255-192)
  * 255.255.255.252 → `0.0.0.3`
* Used in **OSPF** `network` commands 
* `0.0.0.0` = match one exact IP; `0.255.255.255` = match every 10.x.x.x address
* Example: `network 192.168.10.0 0.0.0.255 area 0`

***

### Switches and Routers

### Network Topologies

| Topology | Description | Pros / Cons |
|---|---|---|
| **Bus** | All devices on one shared cable | Cheap; one break takes down the network |
| **Ring** | Devices in a loop, pass a token | Predictable; one failure can break the ring |
| **Star** | All devices connect to a central switch/hub | **Most common**; central device = single point of failure |
| **Mesh** | Every device connects to every other | Very redundant; expensive, lots of cables |
| **Star-Mesh Hybrid** | End devices in a star, backbone meshed | Common in enterprise networks |

### MAC Address Tables (Switch)

* Also called **CAM table** / switching table → **Layer 2**
* Maps **MAC address → switch port**
* Built by **learning the SOURCE MAC** of every frame that arrives on a port
* Destination known → forward out that one port
* Destination unknown or broadcast → **flood** out all ports (except the one it came in on)
* Entries age out after ~**5 minutes** with no traffic
* Command: `show mac-address-table`

### Routing Tables (Router)

* **Layer 3** → maps **destination network → next hop / exit interface**
* Minimum fields: **Network address, Subnet mask, Next hop, Interface**
* May also have: route code, [AD/metric], hop count
* Codes: **C** connected, **L** local, **S** static, **R** RIP, **O** OSPF, **D** EIGRP
* Example: `S 192.168.30.0/24 [1/0] via 10.10.20.2`
* Unknown destination → use **default route** or **drop** the packet
* Commands: `show ip route` (router), `netstat -r` / `route print` (PC)

| | Switching (MAC) Table | Routing Table |
|---|---|---|
| Layer | 2 | 3 |
| Looks at | Destination MAC | Destination IP (Network ID) |
| Maps | MAC → port | Network → next hop / interface |
| Unknown dest | Floods | Default route or drops |

### Default Gateway

* The **router interface IP** a host sends traffic to when the destination is on a **different network**
* Must be in the **same subnet** as the host
* Host ANDs its mask with the destination IP → same network = deliver locally, different = send to gateway
* Set manually or given by **DHCP**
* Router equivalent = **default route / gateway of last resort**: `ip route 0.0.0.0 0.0.0.0 [next-hop]`
* Wrong/missing gateway = can ping local devices but **nothing outside the subnet**

### Static vs Dynamic Routing

| Static | Dynamic |
|---|---|
| Typed in manually by the admin | Learned automatically from neighbor routers |
| `ip route [network] [mask] [next-hop]` | `router rip` / `router ospf 1` |
| AD = 1 (most trusted after connected) | RIP AD 120, OSPF AD 110 |
| No overhead, secure, predictable | Uses bandwidth + CPU |
| Doesn't adapt to failures | Reroutes around failures automatically |
| Doesn't scale | Scales to large networks |
| Good for small networks, stub networks, default route to ISP | Good for medium/large networks |

* Static routing is **bidirectional** → you must add a route **back** on the other router
* Next-hop IP must be on a network **shared** by both routers
* Only add routes for networks the router is **NOT** directly connected to

### Wireless Routing

* A **wireless router** (home/SOHO) = **router + switch + access point + DHCP server** in one box
* **Internet (WAN) port** → connects to the ISP / outside router (public side)
* **LAN side + Wi-Fi** → private network (e.g. 192.168.0.0/24)
* Performs **NAT** between private LAN and public Internet
* Configured through the **GUI** tab in Packet Tracer (Internet Setup, Network Setup, Wireless, Wireless Security)

### VLANs

* **VLAN (Virtual LAN)** = logically splits one switch (or many switches) into separate networks
* Each VLAN = its **own broadcast domain** and usually its **own subnet**
* Group by department, floor, or purpose, not by physical location
* Traffic **can't** pass between VLANs without a **router or Layer 3 switch** (inter-VLAN routing)
* **Access port** → connects an **end device**, belongs to **one** VLAN, frames untagged
* **Trunk port** → connects **switch to switch** (or switch to router), carries **many** VLANs, frames **tagged** with the VLAN ID (**802.1Q**)
* VLAN IDs must be **consistent** on every switch (VLAN 10 = VLAN 10 everywhere)
* Benefits: smaller broadcast domains, security, flexibility, fewer switches

### Wireless Networking Terms

* **802.11** = the IEEE Wi-Fi standard (defines Layer 1 PHY + Layer 2 MAC)
* **SSID (Service Set Identifier)** → the **name** of the wireless network (e.g. "ChampStudent")
  * The AP uses it to decide if a client can join → joining = **association**
  * SSIDs are like **VLANs for wireless**
  * SSID broadcast **disabled** = hidden network, must type the name manually
* **Access Point (AP)** → transceiver that connects wireless clients to the **wired** network
  * Fat/standalone AP (configured individually), Thin/controller-based AP, cluster, cloud/controller-less (Meraki)
* **Channel** → the radio frequency slice the AP uses
  * **2.4 GHz**: 11 channels, 20 MHz wide, spaced 5 MHz apart → they **overlap**, only **1, 6, 11** don't overlap
  * **5 GHz**: many more non-overlapping channels, faster but shorter range
  * Neighboring APs should use different channels → **site surveys** help pick channels/placement
* **WPA2 (Wi-Fi Protected Access 2)** → provides **authentication + encryption** (AES)
  * **WPA2-Personal (PSK)** → one shared password (café Wi-Fi)
  * **WPA2-Enterprise** → individual username/password through the organization's directory (Champlain)
* **DHCP** → automatically gives wireless clients an IP, mask, gateway and DNS
* Wireless management: **Authentication** (who are you), **Association** (allocate resources), **Data Delivery**, **Privacy** (encryption)
* Standards: Wi-Fi 4 = 802.11n, Wi-Fi 5 = 802.11ac, Wi-Fi 6 = 802.11ax

***

### Commands

### ipconfig / ipconfig /all

* **Function:** shows the PC's IP configuration (Windows)
* `ipconfig` → **IPv4 address, subnet mask, default gateway**
* `ipconfig /all` → everything above **plus** host name, **Physical (MAC) address**, **DHCP enabled**, **DHCP server**, **DNS servers**, lease obtained/expires

### ping

* **Function:** tests **connectivity** to another host using **ICMP Echo Request → Echo Reply** (Layer 3)
* Windows sends **4** packets by default 
* First ping may time out while **ARP** resolves the MAC

### tracert

* **Function:** shows **every router (hop)** between you and a destination 
* Works by sending packets with **TTL = 1, 2, 3...**; each router that drops a packet at TTL 0 sends back **ICMP Time Exceeded** with its IP
* 3 probes per hop → 3 times in ms
* `*` = that router didn't reply (often a firewall), not always a problem
* Great for the **follow-the-path** troubleshooting approach

### nslookup

* **Function:** queries **DNS** → finds the **IP address of a domain name** (or the name of an IP)
* First shows **which DNS server** answered, then the result
* **Non-authoritative answer** = came from a DNS server's cache, not the domain's own server
* Can return **multiple addresses** 
* Example: `nslookup champlain.edu`, `nslookup 8.8.8.8`

***

### Protocols

| Protocol | OSI Layer | Port / Transport | Purpose |
|---|---|---|---|
| **ICMP** | 3 | None (inside IP) | Error + diagnostic messages (ping, tracert) |
| **ARP** | 2/3 | None | Finds the MAC address for a known IP |
| **DHCP** | 7 | UDP 67 (server) / 68 (client) | Auto-assigns IP config |
| **HTTP** | 7 | TCP 80 (HTTPS = 443) | Transfers web pages |
| **RIPv2** | 3 (runs over UDP 520) | Multicast 224.0.0.9 | Distance-vector routing protocol, old|
| **OSPF** | 3 | IP protocol 89 | Link-state routing protocol |

### ICMP (Internet Control Message Protocol)

* Layer 3 helper protocol for **errors and diagnostics**
* **Echo Request / Echo Reply** → `ping`
* **Time Exceeded** (TTL hit 0) → `tracert`
* **Destination Unreachable** → no route to the network/host
* Wireshark filter: `icmp`

### ARP (Address Resolution Protocol)

* Maps **IP → MAC** on the **local** network
* Steps:
  1. Host knows the destination IP but not the MAC
  2. Sends an **ARP Request** as a **broadcast** (FF-FF-FF-FF-FF-FF): "Who has 10.0.17.2?"
  3. Owner sends an **ARP Reply** as **unicast** with its MAC
  4. Result saved in the **ARP cache**
* For remote destinations, the host ARPs for the **default gateway's** MAC
* ARP never crosses a router
* Commands: `arp -a` (view), `arp -d` (clear), `clear arp-cache` (Cisco)

### DHCP (Dynamic Host Configuration Protocol)

* Automatically gives a client: **IP address, subnet mask, default gateway, DNS server**
* **DORA:**
  1. **Discover** – client broadcasts "I need an IP!"
  2. **Offer** – server offers an IP
  3. **Request** – client asks to use that offer
  4. **Acknowledge** – server confirms the lease
* Why 4 steps: multiple servers may offer; prevents an attacker from using up every IP (**DoS**)
* **Lease time** – short for busy Wi-Fi (minutes), long for lab PCs (hours/days)
* **Renewing** – ask the same server to keep the IP; **Rebinding** – broadcast to any server if the original doesn't answer

### HTTP (Hypertext Transfer Protocol)

* **Layer 7**, uses **TCP port 80**; **HTTPS** = encrypted, **TCP 443**
* Client (browser) sends a **request** (GET), server sends a **response** (200 OK, 404 Not Found)
* HTTP is **plain text** → a sniffer can read it (Lab 10 Part 4); HTTPS protects **confidentiality**
* Packet Tracer: laptop **Desktop → Web Browser → server IP**

### RIPv2 (Routing Information Protocol v2) - layer 7

* **Distance-vector IGP**, open standard
* Metric = **hop count**, max **15** (16 = unreachable)
* Sends the **full routing table every 30 seconds** → slow convergence, noisy
* v2 adds **VLSM/CIDR support**, **authentication**, **multicast** (v1 = classful, broadcasts)
* AD(administrative disctance) **120**, code **R**
* Config:
  * `router rip`
  * `version 2`
  * `network [directly connected network]` (for each one)

### OSPF (Open Shortest Path First) - layer 3

* **Link-state IGP**, open standard, most popular IGP
* Metric = **cost** (based on **bandwidth**)
* **Hello** packets find neighbors; **LSAs** build a full map (LSDB); **Dijkstra/SPF** picks the best path
* Updates only **when something changes** → fast convergence
* **Area 0** = backbone; all areas connect to it
* AD **110**, code **O**
* Config:
  * `router ospf 1`
  * `network [network] [wildcard] area 0`
  * Verify: `show ip ospf neighbor`, `show ip route ospf`

| | RIPv2 | OSPF |
|---|---|---|
| Type | Distance vector | Link state |
| Metric | Hop count (max 15) | Cost (bandwidth) |
| Updates | Whole table every 30 s | Only on change + Hellos |
| Convergence | Slow | Fast |
| AD | 120 | 110 |
| Best for | Small networks | Large networks |

### IGP vs EGP

* **IGP (Interior Gateway Protocol)** → routing **inside one organization**
  * RIPv2, OSPF
* **EGP (Exterior Gateway Protocol)** → routing **between organizations / ISPs**
  * **BGP** (Border Gateway Protocol) = the protocol of the Internet
* Why EGP: scaling, hierarchy, limit the scope of failures, administrative boundaries, **policy** (control which prefixes are reachable), connect multiple IGPs

### Administrative Distance (lower = more trusted)

| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

***

### Security

### CIA Foundations
* **Confidentiality** → only authorized people can read data
  * Threat: eavesdropping/sniffing
  * Protection: **encryption** (HTTPS, WPA2, IPsec, VPN), physical security of links
* **Integrity** → data isn't changed without authorization
  * Threat: tampering, man-in-the-middle
  * Protection: hashing, digital signatures, access control
* **Availability** → systems stay online and reachable
  * Threat: **DoS / DDoS** (resource exhaustion, bandwidth exhaustion, spoofing, amplification like DNS/NTP)
  * Protection: redundancy, firewalls, correctly configured services, anomaly-based IPS

**Network defense techniques:** Access control (routers, ACLs, NAT), Firewalls, IDS, IPS, VPN, secure wireless

### Firewall

* Device/software that **allows or blocks** traffic in and out of a network based on a **ruleset**
* **Layer 4 firewall** → rules based on **IP addresses (L3)** + **port numbers (L4)**
  * e.g. *Allow any → 129.170.20.101 on port 80*, *Deny any → 129.170.15.0/24 on port 3389*
* **Layer 7 / application firewall (next-gen)** → inspects the **whole packet including data**
  * Can block by **application, URL, user** regardless of port (e.g. allow HTTP but block Facebook)
  * Example: Palo Alto
* **ACLs** on routers can also drop certain traffic (spoofed addresses, protocols)
* **NAT** hides private internal addresses

### IDS vs IPS
| IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|
| **Monitors** traffic for attack patterns | Same monitoring **plus** can act |
| **Generates alerts** to admins | **Blocks / drops** malicious traffic |
| Passive (sits on the side, copy of traffic) | Active / inline (traffic flows through it) |
| Detect only | Detect + prevent |

**Types of detection:**
* **Signature-based** → looks for **known-bad** patterns (exploits, malware); needs updated signatures
* **Reputation-based** → blocks known-bad **IPs and domains** from frequently updated lists
* **Anomaly-based** → learns normal **traffic flows** and flags abnormal behavior (port scans, spam engines, DoS); e.g. Stealthwatch

***

### Packet Tracer

### Cables – Which One to Use

| Connection | Cable | Ports |
|---|---|---|
| PC → Switch | **Copper Straight-Through** | FastEthernet0 → Fa0/x |
| Switch → Router | **Copper Straight-Through** | Gig0/x → Gig0/0 or Fa0/0 |
| Router → Router | **Copper Cross-Over** (Ethernet) or **Serial DCE/DTE** | Gig/Fa ↔ Gig/Fa or Se ↔ Se |
| Switch → Switch | **Copper Cross-Over** (trunk) | Gig0/1 ↔ Gig0/1 |
| PC → Router (direct) | **Copper Cross-Over** | |
| Router → Wireless Router Internet port | Copper Cross-Over (as in Lab 12) or Straight-Through | Fa0/0 → Internet |

* Rule of thumb: **different** device types → straight-through; **same** type → cross-over

### Configure Router Interfaces

**Config tab:**
1. Click the router → **Config** tab → **INTERFACE** → select the port (e.g. GigabitEthernet0/0)
2. Check **Port Status: On**
3. Enter **IPv4 Address** + **Subnet Mask**
4. Repeat for each interface (each one = a different network)
5. **Settings → Save** (so it survives a reboot)
* If the router needs more ports: **Physical** tab → power off → add module (e.g. T-ROUTER-NM-1CFEPT-ROUTER-NM-1CFE) → power on

### Configure PCs / Host Devices

1. Click the PC →  **Config → FastEthernet0** or **Desktop → IP Configuration**
2. Choose **Static** (or **DHCP** if a DHCP server/pool exists)
3. Enter **IP Address**, **Subnet Mask**, **Default Gateway** (= router interface IP in the same subnet)
4. DNS server only if needed
* Check with `ipconfig` in **Desktop → Command Prompt**

### PDU vs Ping

| Simple PDU | ping |
|---|---|
| Tool: **envelope icon** → click source → click destination | Command typed in the PC's **Command Prompt** |
| Sends **one** ICMP packet | Sends **4** echo requests |
| Result shows in the **PDU List** as **Successful / Failed** | Shows replies, time, TTL, % loss |
| Quick test between any two devices; easy to watch in **Simulation mode** | More detail; same as on a real computer |
| Fire again by double-clicking; **Delete** clears the list | Repeat by retyping |

* Both use **ICMP**; the first attempt may fail while **ARP** resolves MACs → try again

### Configure Switch Ports with VLANs

1. Switch → **Config** → **SWITCHING → VLAN Database** → enter **VLAN Number + Name** → **Add**
2. **Access port:** INTERFACE → port (Fa0/1) → mode **Access** → choose the **VLAN** → for end devices
3. **Trunk port:** INTERFACE → port (Gig0/1) → mode **Trunk** → check the VLANs to carry → for switch-to-switch links
4. Do the same VLAN numbers on **every** switch

* PCs in the **same VLAN** (and same subnet) can ping each other, even across switches if the trunk carries that VLAN
* PCs in **different VLANs** can't ping without a router / Layer 3 switch

### Configure a Wireless Router and Join a Laptop

**Wireless router:**
1. **Setup → Internet Setup** → Static IP → Internet IP, mask, default gateway
2. **Network Setup** → Router IP + mask → **DHCP Server: Enabled** → **Save Settings**
3. **Wireless** → Network Mode (e.g. Wireless-N Only) → **SSID** → SSID Broadcast (Enabled/Disabled) → Save
4. **Wireless Security** → **WPA2 Personal** → **Passphrase** → Save

**Laptop:**
1. (If needed) Physical tab → power off → swap the wired NIC for a **wireless NIC** → power on
2. **Desktop → PC Wireless → Profiles → New**
3. **Advanced Setup** → Infrastructure Mode → enter the **SSID**
4. **Obtain network settings automatically (DHCP)**
5. Security **WPA2-Personal** → enter the **passphrase**
6. **Save → Connect to Network**
7. Verify: **Link Information** shows the IP from DHCP; ping / browse to the server

### Troubleshooting Methodology

**Troubleshooting process:**
1. **Gather** information (what's working, what's not, what changed)
2. **Analyze** the information
3. **Eliminate** possible causes
4. **Form a hypothesis** (most likely cause)
5. **Test** the hypothesis (easiest / most likely first)
6. **Solve** the problem (and document it!)

**6 Troubleshooting Approaches:**
* **Top-down** → start at **Layer 7** and work down; find the highest layer that still works
  * Other pages on the server? → port 80 open? → ping server? → ping router? → cable?
* **Bottom-up** → start at **Layer 1** (cable, link lights) and work up
* **Divide and conquer** → start in the **middle** (e.g. ping the router) to split the problem in half, then use another approach
* **Follow the path** → test **each hop** from source to destination (`tracert`)
* **Spot the differences** → compare a **working** vs **non-working** device's config (`show running-config`), versions, hardware
* **Move the problem** → **swap** a component (cable, switch port, AP/SSID, ISP) and see if the problem moves with it

**Common Packet Tracer problems checklist:**
* Red link → wrong cable type, wrong port, or **interface not turned on**
* Can ping local but not remote → **wrong/missing default gateway** or **missing route** (remember routes back!)
* Wrong subnet mask → hosts think they're on different networks
* VLAN mismatch / port not trunked → same subnet but no ping
* Config gone after reboot → forgot to **Save**
* First ping fails → ARP, try again

### Powers of 2 – Subnetting Reference

* **n = host bits**, CIDR prefix = **32 − n**
* Total addresses = **2^n**, usable hosts = **2^n − 2** (minus network + broadcast)

| n (host bits) | 2^n (total addresses) | Usable Hosts (2^n − 2) | Prefix |
|---|---|---|---|
| 0 | 1 | 1 (single host) | /32 |
| 1 | 2 | 2 (point-to-point only) | /31 |
| 2 | 4 | 2 | /30 |
| 3 | 8 | 6 | /29 |
| 4 | 16 | 14 | /28 |
| 5 | 32 | 30 | /27 |
| 6 | 64 | 62 | /26 |
| 7 | 128 | 126 | /25 |
| 8 | 256 | 254 | /24 |
| 9 | 512 | 510 | /23 |
| 10 | 1,024 | 1,022 | /22 |
| 11 | 2,048 | 2,046 | /21 |
| 12 | 4,096 | 4,094 | /20 |
| 13 | 8,192 | 8,190 | /19 |
| 14 | 16,384 | 16,382 | /18 |
| 15 | 32,768 | 32,766 | /17 |
| 16 | 65,536 | 65,534 | /16 |
| 24 | 16,777,216 | 16,777,214 | /8 |

**Device Addresses (all masks 255.255.255.0):**

| Device | Interface | IP | Gateway |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1 | – |
| R1 | G0/1 | 10.0.0.1 | – |
| R2 | G0/0 | 192.168.2.1 | – |
| R2 | G0/1 | 10.0.0.2 | – |
| R2 | G0/2 | 10.0.1.1 | – |
| PC-A1 | Fa0 | 192.168.1.10 | 192.168.1.1 |
| PC-A2 | Fa0 | DHCP | DHCP |
| PC-B1 | Fa0 | 192.168.2.10 | 192.168.2.1 |
| Server | Fa0 | 192.168.2.100 | 192.168.2.1 |
| Wireless Router | Internet | 10.0.1.2 | 10.0.1.1 |
| Wireless Router | LAN | 192.168.0.1 | – |

* Gateway = the router interface in the **same network** as the PC

**Cables:**
* PC → Switch, Switch → Router → **Copper Straight-Through**
* Router ↔ Router, Router → Wireless Router Internet port → **Copper Cross-Over**

**Static Routes:**

R1(config)#ip route 192.168.2.0 255.255.255.0 10.0.0.2
R2(config)#ip route 192.168.1.0 255.255.255.0 10.0.0.1

* Only for networks the router is **not** directly connected to
* A route is needed in **both directions**
* Remove: put `no` in front of the same command
* Verify: `show ip route` → **S**

**OSPF:**

R1(config)#router ospf 1
R1(config-router)#network 192.168.1.0 0.0.0.255 area 0
R1(config-router)#network 10.0.0.0 0.0.0.255 area 0

R2(config)#router ospf 1
R2(config-router)#network 192.168.2.0 0.0.0.255 area 0
R2(config-router)#network 10.0.0.0 0.0.0.255 area 0

* OSPF uses a **wildcard mask** (/24 → 0.0.0.255), not a subnet mask
* Static routes must be removed first, otherwise **S (AD 1)** beats **O (AD 110)**
* Verify: `show ip ospf neighbor` → **FULL**; `show ip route` → **O 192.168.2.0/24 [110/2] via 10.0.0.2**

**RIPv2:**

R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#network 192.168.1.0
R1(config-router)#network 10.0.0.0

R2(config)#router rip
R2(config-router)#version 2
R2(config-router)#network 192.168.2.0
R2(config-router)#network 10.0.0.0

* List every **directly connected** network, no mask needed
* Remove OSPF first (`no router ospf 1`), because **OSPF AD 110 < RIP AD 120**
* Verify: `show ip route` → **R [120/1]**

**DHCP on R1 (for LAN A):**

R1(config)#ip dhcp excluded-address 192.168.1.1 192.168.1.20
R1(config)#ip dhcp pool LAN-A
R1(dhcp-config)#network 192.168.1.0 255.255.255.0
R1(dhcp-config)#default-router 192.168.1.1

* Verify: `show ip dhcp pool`, `show ip dhcp binding`; on the PC run `ipconfig /all`
* PC-A2 should get an address from **.21** and up

| | Cisco Router | Wireless Router |
|---|---|---|
| Where | CLI | GUI → Setup → Network Setup |
| Turn on | `ip dhcp pool` + `network` + `default-router` | **DHCP Server: Enabled** |
| Exclude | `ip dhcp excluded-address` | **Start IP Address** |

**VLANs (Config tab):**

| PC | Switch / Port | VLAN | IP /24 |
|---|---|---|---|
| PC-V1 | SW-V1 Fa0/1 | 10 Blue | 192.168.10.11 |
| PC-V2 | SW-V1 Fa0/2 | 20 Red | 192.168.20.21 |
| PC-V3 | SW-V2 Fa0/1 | 10 Blue | 192.168.10.13 |
| PC-V4 | SW-V2 Fa0/2 | 20 Red | 192.168.20.22 |

1. On **both** switches: **Config → SWITCHING → VLAN Database** → add 10 Blue and 20 Red
2. Fa0/1 and Fa0/2 → mode **Access** → choose the VLAN
3. G0/1 on both switches → mode **Trunk** (Cross-Over cable between them)
* PC-V1 → PC-V3 works (same VLAN across the trunk)
* PC-V1 → PC-V2 fails (different VLANs, no router)э

**Wireless (GUI tab):**
1. **Setup** → Internet: Static IP 10.0.1.2, gateway 10.0.1.1
2. **Network Setup** → Router IP 192.168.0.1, **DHCP Enabled** → Save Settings
3. **Wireless** → SSID `NET150-Lab` → Save Settings
4. **Wireless Security** → **WPA2 Personal**, **AES**, passphrase → Save Settings

**Laptop:**
1. **Physical** → power off → insert **WPC300N** → power on
2. **Desktop → PC Wireless → Profiles → New**
3. Enter the SSID → **DHCP** → **WPA2-Personal** → passphrase → **Save → Connect**

**Verification:**
* `show ip interface brief` – interfaces up/up
* `show ip route` – C, L, S, O, R routes
* `show running-config` – full config (press **Space** at `--More--` to continue)
* `copy running-config startup-config` – save
* `tracert 192.168.2.100` from PC-A1 → **3 hops**: 192.168.1.1 (R1) → 10.0.0.2 (R2) → 192.168.2.100 (Server)
  * Each router replies from the interface the packet **arrived on**

***

