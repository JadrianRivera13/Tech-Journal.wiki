## **ARP**

Address Resolution Protocol is on OSI layer 2, and it allows a machine with an IP address to discover the MAC address of another machine on the same LAN. You will not be able to view MAC addresses off of your LAN, as once you leave your LAN you are now at OSI layer 3 Network, and that is where IP comes in.

To capture a packet, open wireshark, start a capture, and then ping something. Wireshark will then capture all the packets sent in the ping, and depending on what type of data you want to see you can use a filter to see your desired data.

## **Lab Description**

I pinged my partner's VM, and then captured the packets in wireshark. I then made sure that the MAC addresses lined up, which they did. I couldn't ping her at first, but that was because she still had part of her firewall up.