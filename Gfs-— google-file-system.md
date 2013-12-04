There's a 2003 paper which describes it in detail: [Original GFS Paper (2003)](http://research.google.com/archive/gfs.html), and then a 2009 Q&A about its evolution: [ACM Q&A: Kirk McKusick and Sean Quinlan](http://queue.acm.org/detail.cfm?id=1594206). Also a [2010 presentation](http://static.googleusercontent.com/media/research.google.com/en/us/university/relations/facultysummit2010/storage_architecture_and_challenges.pdf). Finally, a discussion of [[GFS Hardware]].

Notably the 2009 interview proclaims a major rewrite of GFS, the 2010 presentation refers to it by the name GFS/Colossus, and the Wikipedia in 2014 in [Colossus disambiguation](http://en.wikipedia.org/wiki/Colossus), says: "Colossus, the codename for a new version of the Google File System" without further link, implying that this project was never finished or possibly that no details are available — though you'd think they'd leak.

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

**BIZARRE CONTRASTS plus a SIMPLE TRANSLATION**

*GFS is GrrrrrrrATE!*
> All in all, the report card on GFS nearly 10 years later seems positive. There have been problems and shortcomings, to be sure, but there's surely no arguing with Google's success and GFS has without a doubt played an important role in that. What's more, its staying power has been nothing short of remarkable given that Google's operations have scaled orders of magnitude beyond anything the system had been designed to handle, while the application mix Google currently supports is not one that anyone could have possibly imagined back in the late '90s.
Still, there's no question that GFS faces many challenges now. For one thing, the awkwardness of supporting an ever-growing fleet of user-facing, latency-sensitive applications on top of a system initially designed for batch-system throughput is something that's obvious to all.

Translation: GFS did not kill Google. Google search was _never_ latency sensitive; or Google search was _never_ done over GFS and the true hard-core high-performance file system of Google is elsewhere.

> Still, there are some at Google who wonder whether that was the right call if only because people can sometimes obtain different data in the course of reading a given file multiple times, which tends to be so strongly at odds with their whole notion of how data storage is supposed to work.

Translation: GFS is really bad at the basics.

> Client failures have a way of fouling things up. Basically, the model in GFS is that the client just continues to push the write until it succeeds. If the client ends up crashing in the middle of an operation, things are left in a bit of an indeterminate state.
Early on, that was sort of considered to be OK, but over time, we tightened the window for how long that inconsistency could be tolerated, and then we slowly continued to reduce that. Otherwise, whenever the data is in that inconsistent state, you may get different lengths for the file. That can lead to some confusion.

Translation: they never addressed basic problems, like handling client failures. Instead they allow inconsistency to develop and then try to clean it up.

A particular issue was multiple clients appending to the same log file. So they added the RecordAppend method to enable multiple writers to append to the same log, *BUT* (without a client crash or anything):
> There were even situations where you could get the data in a different order. It might appear multiple times in one chunk replica, but not necessarily in all of them. If you were reading the file, you could discover the data in different ways at different times. At the record level, you could discover the records in different orders depending on which chunks you happened to be reading.

**Provided Examples**

Examples provided in 2003 include:
1. a server farm with 342 chunk servers handling 72 TB of disk (210 GB of disk per server) with 735,000 files averaging 75 MB including replicas. So you would think that the average file size was (already) only 25 MB, making the choice of 64 MB block size seem a bit strange, though apparently 257,000 additional chunks were required beyond one-per-file.
1. a server farm with 227 chunk servers handling 180 TB of disk (1261 GB of disk per server) with 737,000 files averaging 210 MB including replicas. Implying that the average file size was 70 MB, making the choice of 64 MB block size seem a bit more reasonable, and with 813,000 additional blocks.


**GFS DESIGN**

GFS (2003) is a lot like a standard Unix file-system, with the following hacks:
* Implemented in User Space — easy enough since it is a network file system.
* 64 MB blocks — trying to escape the disk-seek problem; also shrinks file metadata.
* Entire directory & inode structure stored on single master — simple design, terrible contention issues.
* Master's data is not persistent: at startup chunk servers attach to it and report their contents; at restart data is retrieved from Master replicas.
* Only one client allowed to write to a file at one time.
* BUT, added RecordAppend to work around the one-client-at-a-time limitation. BUT, RecordAppend sucks and it is recommended that applications co-ordinate their own single-writer to meet their own needs.
* Three level hierarchy:

1. GFS Client: contacts master & gets file chunk locations (a mapping of byte ranges in the file to chunk server IDs); then contacts chunk servers directly.
* GFS Master: Maintains directory, and chunk mapping; assigns new chunks to chunk servers, other management tasks.
* GFS Chunk Server: maintains assigned chunks, services client requests, replicates new chunk data to assigned chunk replicas.

**GFS Design Commentary**

*Potential Issues:* these may not be real issues, but I do not understand yet why they would not be.

* **Masters and Replicas:** The master logs important actions and forwards those logs to replicas which duplicate the master's data. Upon the master's restart the data is retrieved from the replicas and used to initialize the master.

There are really only two options: the master waits for the replicas to confirm receipt of log data, or the master does not wait.

If the master does not wait for confirmed receipt, then log entries can be lost (presumably in the operating system's outgoing IP buffers, though there are other options) upon a master restart. Presumably log entries were important; for instance when a new chunk is allocated for a file and replicas assigned, if that log information were lost then a different client could cause a new chunk to be allocated once again on different chunk servers, and the system could have two chunks representing the same byte range.

If the master waits for confirmed receipt, then any sort of issue with a replica of the master could block the entire system; i.e. the locus of triggering a single point of failure is triplicated.

* **The Master and the Directory** If the directory is initialized by all chunk servers reporting which chunks they are responsible for, then there is no direct record of the proper sizes of files.

If by happenstance all three (usually) chunk servers maintaining replicas of the last chunk of a file were to be partitioned, slow coming up, or otherwise unavailable, then the system would not know that there was additional data in the file. Clients reading data could believe they had read all the data; clients appending data could duplicate an already existing byte range.

Note that the system could be restarted later and both copies of the byte range become active.

* **The Master Directory and the Reliable File Store** If GFS were a reliable file store, it seems like the simplest way to maintain the directory would be to store it in GPS.

A typical mechanism would be to log changes as a file, then upon some trigger to start a new log file at the same time that one (or more) of the replicas create a new file representing the entire state of the directory. Then accurate directory recovery becomes a matter of reading & restoring the most recent state and applying subsequent logs.

*General Comments*

This is an amateurish "discover issues late and then punt on them" system — it does not seem to reliably store data, take advantage of the servers it has assigned to it, or reason about the problems it addresses in more than the most primitive ways. Its design process did *not* include examining free file system source or common textbooks to identify likely issues and protect against them. Previously existing systems could have been easily adapted to provide superior service. It scales by sharding, just like everyone else. Its primary innovations are support of files larger than 2 GB and a large block size in order to (optimistically) decrease seeking and improve throughput. Its primary shortcomings include failures of throughput optimization (its alleged focus) including: a failure of networking design to be able to exploit disk bandwidth fully, a failure to use raw disk access to take advantage of disk bandwidth and to exploit the large block size and prevent fragmentation, and a centralized directory limiting concurrency and activity; and the latency sacrificed to do a poor job increasing throughput proved consequential for subsequent Google applications such as Gmail.

[[Trivial GFS replacement]]