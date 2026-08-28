# Varya`s Tech Journal
## Course Journal
* [[NET-150]]

***

# Varya's Tech Journal

## Course Journal
* [NET-150](#net-150)

***

## Labs

### Lab 1 – Network Discovery Lab 1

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
A: Pinging my neighbor's IP (10.0.17.31) had very low latency (0–1ms), since we're on the same local network, while pinging www.google.com had higher latency (8–9ms) since the packets had to travel outside the local network.

**Q: How many hops were there between you and google? What are the names of the routers?**
A: There were 10 hops. Most showed only IP addresses, but three had named routers: hundredge-0-0-0-23.1082.core1.alba.net.internet2.edu, fourhundredge-0-0-0-4.4079.core2.newy32aoa.net.internet2.edu, and fourhundredge-0-0-0-65.4079.agg1.newa.net.internet2.edu.

**Q: How many IP addresses are assigned to bing.com?**
A: 4 addresses.

**Q: How many IP addresses are assigned to champlain.edu?**
A: 3 addresses.