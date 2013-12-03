There's a 2003 paper which describes it in detail: [Original GFS Paper (2003)](http://research.google.com/archive/gfs.html), and then a 2009 Q&A about its evolution: [ACM Q&A: Kirk McKusick and Sean Quinlan](http://queue.acm.org/detail.cfm?id=1594206)

It's interesting to compare the claims in the original paper with the claims in the Q&A. Obviously GFS was forced to evolve over time. For instance, in the original paper they tend to crow about their originality in addressing issues, and then defend obscure decisions such as "single master" and the 64 MB block size. They are proud to serve 100s of TB from their largest cluster:
> The file system has successfully met our storage needs. It is widely deployed within Google as the storage platform for the generation and processing of data used by our service as well as research and development efforts that require large data sets. The largest cluster to date provides hundreds of terabytes of storage across thousands of disks on over a thousand machines, and it is concurrently accessed by hundreds of clients.

By the time of the later Q&A they have reached 10s of PB, and the single master (which must contain a list of every file in GFS) is untenable; they've sharded the data, of course, and then elaborated a "distributed multi master model" which is apparently an "entirely new design" — though I think Quinlan only means "new code" — and which enables them to shrink the block size down to 1 MB. Or at least that's what they appear to be saying.

It's interesting how insider Quinlan seems quite confused about some basic principles. In the original system the block size is 64 MB, and the average file size is hundreds or thousands of blocks. Quinlan states that they are reducing the block size from 64 MB to 1 MB to enable "small files", but he actually phrases it like this:
> My gut feeling is that if you design for an average 1-MB file size, then that should provide for a much larger class of things than does a design that assumes a 64-MB average file size.

It's a bad idea in general to make your block size equal to your average file size (i.e. to guarantee that half your files don't fit in one block). Which he actually means or if he is just fundamentally confused I could not determine.

In any case the end result is a system for handling "small" (1 MB) "files" (chunks?) that uses "hundreds of masters" with each master handling roughly 100 million files.

In reality it looks like the best way to store small files on GFS is to use a overlay file system on top of GFS, such as the typical filename-filedata key-value storage in BigTable. In which case the change in block size would not be meaningful — though I'd argue that it is probably meaningful in the sense that 64 MB reads tie up the disk for too long; smaller blocks make the file system more agile.

What's interesting about the following re-iteration of 1990s priorities:
> Because GFS was designed initially to enable a crawling and indexing system, throughput was everything. In fact, the original paper written about the system makes this quite explicit: "High sustained bandwidth is more important than low latency. Most of our target applications place a premium on processing data in bulk at a high rate, while few have stringent response-time requirements for an individual read and write."
But then Google either developed or embraced many user-facing Internet services for which this is most definitely not the case.
One GFS shortcoming that this immediately exposed had to do with the original single-master design. A single point of failure may not have been a disaster for batch-oriented applications, but it was certainly unacceptable for latency-sensitive applications, such as video serving. The later addition of automated failover capabilities helped, but even then service could be out for up to a minute.
The other major challenge for GFS, of course, has revolved around finding ways to build latency-sensitive applications on top of a file system designed around an entirely different set of priorities.

But here is the paper's benchmark information:
> We measured performance on a GFS cluster consisting of one master, two master replicas, 16 chunkservers, and 16 clients. Note that this configuration was set up for ease of testing. Typical clusters have hundreds of chunkservers and hundreds of clients.
All the machines are configured with dual 1.4 GHz PIII processors, 2 GB of memory, two 80 GB 5400 rpm disks, and a 100 Mbps full-duplex Ethernet connection to an HP 2524 switch. All 19 GFS server machines are connected to one switch, and all 16 client machines to the other. The two switches are connected with a 1 Gbps link.

resulting in the following summary:
>The limit peaks at an aggregate of 125 MB/s when the 1 Gbps link between the two switches is saturated, or 12.5 MB/s per client when its 100 Mbps network interface gets saturated, whichever applies.

Just to begin with, a 1 Gbps link saturates at well below 125 MB/s of actual data, due to the overhead of Ethernet, IP, and OSI Layer 4 frames. So this is just a bullshit estimated report. But still:

How is this "fast"? How fast is this? It doesn't specify the data connection to the disks (i.e. IDE, SATA, SATA-II, SCSI, or SAS?) so it's hard to directly compare, but my single hard disk right here yields 116 MB/s. So this complex of 19 servers hosting 2.6 GB of data can in 2013 be easily surpassed by a pair of directly attached disk drives! My experience with disks in that era suggests a disk bandwidth of 30 MB/s, however it appears that each GFS disk in 2003 yielded an average of 10 MB/s; this is may be due to the bizarre (but documented...) decision to implement the chunk storage on top of a Linux file-system, which negates much of the advantage of the very large block size. So the aggregate bandwidth of the 32 disks was around 320 MB/s, giving us an efficiency of 39%, bottlenecked by the network hardware. However it is likely that the actual aggregate disk bandwidth was closer to 960 MB/s and the efficiency a measly 13%.

Since the switch represents another single-point-of-failure (after the master; surprisingly master replicas do *not* failover for the master, they merely speed master recovery) and since even in 2003 dual ethernet ports were common, duplicating the switch configuration could well have doubled the throughput.

**TL;DR** GFS is not really an example of a high-throughput system but rather represents the typical intersection of the two curves of moderate capability and diminished expectation.

**GFS DESIGN**

GFS (2003) is a lot like a standard Unix file-system, with the following hacks:
* Implemented in User Space — easy enough since it is a network file system.
* 64 MB blocks — trying to escape the disk-seek problem; also shrinks file metadata.
* Entire directory & inode structure stored on single master — simple design, terrible contention issues.
* Master's data is not persistent: at startup chunk servers attach to it and report their contents; at restart data is retrieved from Master replicas.
* Three level hierarchy:

1. GFS Client: contacts master & gets file chunk locations (a mapping of byte ranges in the file to chunk server IDs); then contacts chunk servers directly.
* GFS Master: Maintains directory, and chunk mapping; assigns new chunks to chunk servers, other management tasks.
* GFS Chunk Server: maintains assigned chunks, services client requests, replicates new chunk data to assigned chunk replicas.
