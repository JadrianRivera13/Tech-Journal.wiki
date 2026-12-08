## **Static Routing**
Sets the routes for the router manually. This is good for smaller networks as there aren’t as many routers, but for bigger networks you’ll want to use a different method

## **Router Metrics**
To determine the best path, a router will consider certain metrics. These metrics include (but are not limited to) bandwidth, load, path cost, hop count, and delay

## **IGP**
Interior Gateway Protocols are protocols that route within systems. Examples are OSPF and RIPv2

## **OSPF** 
Open Shortest Path First is a routing protocol that segments the network into different areas and maps the network. Used path cost as a routing metric

## **RIPv2**
Routing by rumor, every router talks to another router it’s connected to to get its routing table. This protocol does not see the whole network map, just the routing table of its network. Rip considers the hop count for the best path

