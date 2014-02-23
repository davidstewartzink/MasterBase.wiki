MasterBase Request For Comments #1

Start by attempting to describe the all-in-one, all-things-to-all-developers Scalable Datastore.

**API STUFF API STUFF API STUFF**

* **ASSUMPTION** One of the most basic network services must be a KV (key-value) store, with no limits on keys or values, with the ability to access portions of values (by byte-range and possibly other ways).

**Rationale** It's not Insanely Huge™ if there are any limits. Just saying. But very large objects need to be accessible either as blocks, or with a streaming interface, i.e. get bytes, get more bytes, oops done.

* **ASSUMPTION** One of our most basic network services should be a file system, supporting files tiny to huge, writing and reading, creating and deleting, linking and renaming, overwrite versus append modes, directory listing, and some sort of permissions mechanism. Ideally this would be accessible through either network APIs or as a mountable file-system (similar to NFS, AFS, CIFS, etc.). It must provide standard file system guarantees, such as atomic-rename, transactional operations, owner and creation and modification information, etc.

**Rationale** To begin with, if you don't provide this service, someone will implement it on top of your Key-Value store, then complain if they can't make it as efficient as they imagine it should be. Secondly it requires only a few extensions from what the ideal KV store offers — primarily automatic directory listing and some metadata.

In fact the metadata issue is intense enough and of small enough utility that perhaps it should be punted out of consideration; however it is guaranteed that someone will then implement it using some insane dot-file schema similar to the way Apple metadata was stored on NFS partitions.

* **ASSUMPTION** We are going to need some sort of in-system processing language. Something that can operate on our servers to limit network bandwidth needed to perform tasks. Row filters most obviously; row validators, version updaters, column filters, who knows what.

**Rationale** For many tasks closest to home is fastest, and reducing network bandwidth will generally be a priority. If we are just going to reject any row that has all its fields filled out, it is generally better to do that on the server rather than on the client. We want the flexibility associated with a language-based solution. It should be a language such that we can tell things about what is accessed by the function using static analysis. For instance a Row Filter is a function that only accesses row data, and returns a scalar value. If this Row Filter is stored with the table then this value can be stored with the row — generated as needed.

* **ASSUMPTION** We're going to need a proxy, or even two: one linkable library-style, and one gateway-style.

**Rationale** Presumably we are giving to have objects so large they are not stored on single servers; not to mention we are going to have servers fail in action; while the protocol to switch to a new server to continue your work uninterrupted may be well defined, we don't want every client to need to know it in detail. Also, a client that knows is interrupted. It is especially complex when fetching blocks or streaming from very large objects. So we will need to provide library that internal clients can use to get correct access; and a gateway that external clients can use to get correct access (because the cost of re-establishing or switching connections for external clients is very high).

* **ASSUMPTION** Any File System layer should be Posix compliant. I think — since I haven't looked up what that means.

**Rationale** I'm tired of the blindly repeated crap found in documentations such as they for GFS and HDFS (Hadoop):

> HDFS is not fully POSIX-compliant, because the requirements for a POSIX file-system differ from the target goals for a Hadoop application. The tradeoff of not having a fully POSIX-compliant file-system is increased performance for data throughput and support for non-POSIX operations such as Append.

If supporting the O_APPEND flag (or `fopen(,"a")`) means POSIX noncompliance, then I have never used a POSIX system and don't need to. This is what I call, "not actually solving the problems" or "just punting". Besides, POSIX compliance could be a selling point. And the POSIX `FILE*` api could be a good model.

***

**SPACER —— PLEASE IGNORE**

This page intentionally left with unimportant text.

***

**DESIGN STUFF DESIGN STUFF DESIGN STUFF : INTERNALS**

* **ASSUMPTION** There is no point to this project if it cannot store yottabyte objects or larger with appropriate provisioning.

**Rationale** The big guys support Yottabytes (IBM's GPFS). Opposing this proposal, 2^63 is only 9 exabytes, and it is not clear that there is any rationale _beyond bragging_ that justifies yottabytes. A yottabyte is 1M exabytes; an exabyte is 1M terabytes. A yottabyte is 250,000,000,000 4TB disks. It is possible that Google's total storage is around 5M disks, so somewhere from 5 exabytes to 20 EB total storage, not counting tape backups.

**Derived** Not only must we store enormous objects and allow access to them in scaled time, but we need to support enormous networks of storage and handle access to individual objects in transparently fast time. The tricky part is verifying this without getting caught (hacking Google's network and using their installed base).

* **ASSUMPTION** We define a _Cell_ as a network object with a certain amount of bandwidth, that either is composed of smaller cells that interconnect with greater bandwidth or lesser latency or have no network addressable components. We design our services such that they may be linearly (nearly?) scaled by adding _Cells_, and so that they use the same Protocol at any level.

A _Cell_ may expose any number of IP addresses or Ports — that doesn't matter — which may offer different services. A NAT / router _may_ be a cell, but only if the bandwidth on a network is greater than the bandwidth between networks. The important point is that _Cells_ affect the network topology in such a way that the optimal high-performance service must take those topological effects into account. Therefore we _must_ have a _Cell_—aware design.

Bandwidth need only be _effective_; for instance one of two identical networked sub-nets can form a cell if traffic across it does not need encryption when traffic between them does; or if it allows jumbo packets or reduces packet TTL; or a non-standard protocol; or it experiences any other similar effect.

_Alternatively_: A _Cell_ is a group of servers or _Cells_ such that communication within the _Cell_ is preferred (even if only for policy reasons) to equivalent communication out of the _Cell_.

**Rationale** Deploying lots of servers in 2014 typically involves a pattern that is replicated at different scales, of a number of units that are behind some sort of switch or other communication nexus, such that the units can communicate with each other faster and / or at higher bit rates then they can communicate through the switch to the greater network. This is similar to the LAN / WAN distinction, except that in large installations it is repeated at many scales within the LAN level. It could be repeated at the WAN level as well, of course.

Examples of this would include a number of blades inside a blade server; a number of servers in a rack connected to a Rack Switch; a number of racks in a cage connected to a Cage Switch; a number of Cages connected into a Data Center network; a number of Data Centers linked together by the Internet.

This is not the only model, of course. It is easy to configure a Rack Switch to have as much upstream bandwidth as the aggregate of all its downstream bandwidth, as for instance a Rack Switch with 40 * 1-Gbps connections to 40 servers, and 4 * 10-Gbps connections to its Cage Switch. If Servers ever talk to each other, however, some portion of that 40-Gbps link from the Rack Switch to the Array Switch will go unused, and typically it is not provisioned at that level. In any case there will be some level at which this bandwidth disparity holds true for any large installation.

Google has a million servers. Probably only a third of those are storage servers, but that is still a lot. Therefore we need to support up to several million storage servers.

* **ASSUMPTION** Cell Identification (Network Topology) should not be discovered automatically; _Cells_ may be initialized by a discovery process and potential issues of incorrect identification should be detected and reported, but the _Cells_ themselves must be (defined and) managed by IT staff.

**Rationale** _Cells_ may be defined by policy which is not discoverable. Discovered parameters may become stale, implying that they need to be re-discovered, however situations may be temporary and badly timed rediscovery may lead to system thrashing. Finally, it is difficult to verify communication bandwidth limits in a manner that necessarily does not reduce system performance.
 
* **ASSUMPTION** Network Services are reached through Service Endpoints which are IP-Address + Port combinations. A Service is communicated with using a Protocol; the distinction is that the HTTP Protocol used to communicate with the Service `<http://www.google.com/...>` is the same as the Protocol used to communicate with `<http://www.yahoo.com/...>`, but they represent distinct Services. A Service invocation may involve a specific _Resource_ or _Resources_, e.g. `<http://www.example.com/UnitaryResource.md>`; in our system Resources may be associated with a specific Service Endpoint or Endpoints: a client contacting a different endpoint may be redirected to the associated one(s).

**Rationale** Clients will tend naively to connect to the Service Endpoint which they estimate to be closest (have the lowest cost to connect to). In some cases the Endpoint will be coincident with the Resource and this connection is ideal. However in many cases it will be deemed "cheaper" for the client to connect directly to another Endpoint. There are innumerable reasons why this might be so: the simplest is that a Resource such as a file may be stored coincident with a different Endpoint _and_ the cost of proxying for the other Endpoint is higher than the cost of opening another connection.

* **ASSUMPTION** Any data worth storing can be represented as a Key-Value (KV) pair.

**Rationale** A file can be paired with its path. An RDBMS row can be paired with its primary key. An RDBMS index pairs a key with a primary key from some table. There is nothing about this assumption that excludes recursion: a column in a row is also a KV pair. Technically for the global state there is no key, but we will allow in that case the only correct use of the nil key.

* **ASSUMPTION** Sometimes a Key is a subset of the Value; sometimes they are disjoint.

**Rationale** A file is disjoint from its path name; an RDBMS row includes (typically) its primary key and all index keys as values, but the columns in an RDBMS row get their keys from the table schema.

* **ASSUMPTION** Sometimes keys need to be sortable; sometimes they do not need to be sortable. Keys that do not need to be sorted may be accessed more quickly than keys which need to be sorted, and therefore at least two disjoint storage methods are needed for maximal performance. Probably.

**Rationale** There are so many caveats it may be worth ignoring, but in general something like a hash-table can be more efficient than something like a Patricia-trie or B-Tree or binary search. In fact, the efficiency difference is often vast, especially on large data stores. For sortable variable-length textual keys it is difficult to improve on O(log2(N)) behavior, and a hash-table's O(N) performance will always be a large win. In cases where the key-table does not fit into memory, this effect is exaggerated.