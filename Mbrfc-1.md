MasterBase Request For Comments #1

Start by attempting to describe the all-in-one, all-things-to-all-developers Scalable Database.

Google has a million servers. Probably only a third of those are storage servers, but that is still a lot. Therefore we need to support up to several million storage servers.

**ASSUMPTION** Deploying lots of servers in 2014 typically involves a pattern that is replicated at different scales, of a number of units that are behind some sort of switch or other communication nexus, such that the units can communicate with each other faster and / or at higher bit rates then they can communicate through the switch to the greater network. This is similar to the LAN / WAN distinction, except that in large installations it is repeated at many scales within the LAN level. It could be repeated at the WAN level as well, of course.

Examples of this would include a number of blades inside a blade server; a number of servers in a rack connected to a Rack Switch; a number of racks in a cage connected to a Cage Switch; a number of Cages connected into a Data Center network; a number of Data Centers linked together by the Internet.

This is not the only model, of course. It is easy to configure a Rack Switch to have as much upstream bandwidth as the aggregate of all its downstream bandwidth, as for instance a Rack Switch with 40 * 1-Gbps connections to 40 servers, and 4 * 10-Gbps connections to its Cage Switch. If Servers ever talk to each other, however, some portion of that 40-Gbps link from the Rack Switch to the Array Switch will go unused, and typically it is not provisioned at that level. In any case there will be some level at which this bandwidth disparity holds true for any large installation.

**ASSUMPTION — REFINED** We define a _Cell_ as an network object with a certain amount of bandwidth, that either is composed of smaller cells that interconnect with greater bandwidth or lesser latency, or has no network addressable components. We design our services such that they may be linearly (nearly?) scaled by adding _Cells_.

A _Cell_ may expose any number of IP addresses or Ports — that doesn't matter — which may offer different services. A NAT / router _may_ be a cell, but only if the bandwidth on a network is greater than the bandwidth between networks. The important point is that _Cells_ affect the network topology in such a way that the optimal high-performance service must take those topological effects into account. Therefore we _must_ have a _Cell_—aware design.
