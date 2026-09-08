## Helpful Linux commands

* Hostname: gets hostname of computer
* arp -d or sudo ip -s -s neigh flush all: clears ARP (Address Resolution Protocol)
****
## Steps on Kali to capture ARP broadcasts 
1. Open Wireshark and start a capture
2. Clear ARP cache
3. Ping someone/something within the LAN
4. Open Wireshark and use the ARP filter to analyze the packets
****
## Notes:
* ARP packets will only show you the MACs and IPs of things on your LAN, nothing external
* If missing broadcast packets, you must do the steps again 
  