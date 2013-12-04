MasterBase Request For Comments #1

Start by attempting to describe the all-in-one, all-things-to-all-developers Scalable Database.

Google has a million servers. Probably only a third of those are storage servers, but that is still a lot. Therefore we need to support up to several million storage servers.

**ASSUMPTION** We define a _Cell_ as an network object with a certain amount of bandwidth, that either is composed of smaller cells that interconnect with greater bandwidth or lesser latency, or has no network addressable components. We design our services such that they may be linearly (nearly?) scaled by adding _Cells_.

A _Cell_ may expose any number of IP addresses or Ports — that doesn't matter — which may offer different services. A NAT / router _may_ be a cell, but only if the bandwidth on a network is greater than the bandwidth between networks. The important point is that _Cells_ affect the network topology in such a way that the optimal high-performance service must take those topological effects into account. Therefore we _must_ have a _Cell_—aware design.

Bandwidth need only by _effective_; for instance one of two identical networked sub-nets can form a cell if traffic across it does not need encryption when traffic between them does; or if it allows jumbo packets or reduces packet TTL; or a non-standard protocol; or it experiences any other similar effect.

_Alternatively_: A _Cell_ is a group of servers or _Cells_ such that communication within the _Cell_ is preferred (even if only for policy reasons) to equivalent communication out of the _Cell_.

* **Rationale** Deploying lots of servers in 2014 typically involves a pattern that is replicated at different scales, of a number of units that are behind some sort of switch or other communication nexus, such that the units can communicate with each other faster and / or at higher bit rates then they can communicate through the switch to the greater network. This is similar to the LAN / WAN distinction, except that in large installations it is repeated at many scales within the LAN level. It could be repeated at the WAN level as well, of course.

Examples of this would include a number of blades inside a blade server; a number of servers in a rack connected to a Rack Switch; a number of racks in a cage connected to a Cage Switch; a number of Cages connected into a Data Center network; a number of Data Centers linked together by the Internet.

This is not the only model, of course. It is easy to configure a Rack Switch to have as much upstream bandwidth as the aggregate of all its downstream bandwidth, as for instance a Rack Switch with 40 * 1-Gbps connections to 40 servers, and 4 * 10-Gbps connections to its Cage Switch. If Servers ever talk to each other, however, some portion of that 40-Gbps link from the Rack Switch to the Array Switch will go unused, and typically it is not provisioned at that level. In any case there will be some level at which this bandwidth disparity holds true for any large installation.

**ASSUMPTION** Cell Identification (Network Topology) should not be discovered automatically; _Cells_ may be initialized by a discovery process and potential issues of incorrect identification should be detected and reported, but the _Cells_ themselves must be (defined and) managed by IT staff.

* **Rationale** _Cells_ may be defined by policy which is not discoverable. Discovered parameters may become stale, implying that they need to be re-discovered, however situations may be temporary and badly timed rediscovery may lead to system thrashing. Finally, it is difficult to verify communication bandwidth limits in a manner that necessarily does not reduce system performance.
 
**ASSUMPTION** Network Services are reached through Service Endpoints which are IP-Address + Port combinations. A Service is communicated with using a Protocol; the distinction is that the HTTP Protocol used to communicate with the Service `<http://www.google.com/...>` is the same as the Protocol used to communicate with `<http://www.yahoo.com/...>`, but they represent distinct Services. A Service invocation may involve a specific _Resource_ or _Resources_, e.g. `<http://www.example.com/UnitaryResource.md>`; in our system Resources may be associated with a specific Service Endpoint or Endpoints: a client contacting a different endpoint may be redirected to the associated one(s).

* **Rationale** Clients will tend naively to connect to the Service Endpoint which they estimate to be closest (have the lowest cost to connect to). In some cases the Endpoint will be coincident with the Resource and this connection is ideal. However in many cases it will be deemed "cheaper" for the client to connect directly to another Endpoint. There are innumerable reasons why this might be so: the simplest is that a Resource such as a file may be stored coincident with a different Endpoint _and_ the cost of proxying for the other Endpoint is higher than the cost of opening another connection.

**ASSUMPTION** Any data worth storing can be represented as a Key-Value (KV) pair.

* **Rationale** A file can be paired with its path. An RDBMS row can be paired with its primary key. An RDBMS index pairs a key with a primary key from some table. There is nothing about this assumption that excludes recursion: a column in a row is also a KV pair. Technically for the global state there is no key, but we will allow in that case the only correct use of the nil key.

**ASSUMPTION** Sometimes a Key is a subset of the Value; sometimes they are disjoint.

* **Rationale** A file is disjoint from its path name; an RDBMS row includes (typically) its primary key and all index keys as values, but the columns in an RDBMS row get their keys from the table schema.