# Varya's Tech Journal

## Course Journal
* [NET-150](#net-150)

***

## Labs

***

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

### Lab 2-1 – Intro to Packet Tracer and Deploying/Pinging Devices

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

