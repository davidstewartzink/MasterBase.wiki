This is taken from: [Computer Architecture, Fifth Edition: A Quantitative Approach](https://www.inkling.com/read/computer-architecture-hennessy-5th/chapter-6/section-6-7):

Compute nodes and storage nodes. Compute nodes have:

1. 8 * 1-GB DDR2 DRAM at 533 MHz.
1. 2 * Dual-core 2.2 GHz AMD Opteron CPUs.
1. 1 * 1-Gbps ethernet uplink.
1. 1 * 1-TB Sata-2 Disk. (Why a disk at all? GFS sucks...)
1. Require 1 slot.

Storage nodes substitute:

1. 2 * 1-Gbps ethernet uplink. (A 2nd NIC because "12 disks can saturate a 1 Gbps NIC." In actual fact a single disk can use 0.9 Gbps if used correctly.)
1. 12 * 1-TB Sata-2 Disk.
1. Require 2 slots.

Some combination adding up to 40 slots are linked together into a "rack" sharing a 48-port Rack Switch. The Rack Switch then sends 2 to 8 * 1-Gbps uplinks to the Array Switch which has 480 * 1-Gbps ports handling racks, and a "few" 10-Gbps ports connecting to twinned Data-Container routers (These data centers are housed in shipping containers). A single Data Container holds 29 racks, which you'd think would only use 232 of the Array Switch ports even if every rack used 8 uplinks. Oh well.

The use of cheap materials has its downside: after automated "repairs" — i.e. reboot, reinstall, stress-test — machines are usually automatically diagnosed — e.g. "Disk 3 is bad" — and if so the automatic diagnosis is trusted. Otherwise failed machines are put in the manual repair queue. The net result is that it is considered "good" when only 1% of machines are in the manual repair queue.

It's interesting that Google spends so much money tweaking their servers to use less power, when they could halve the amount of power used by halving the number of servers needed. Bad software is the far larger cost.