I recently worked with an "experienced" programmer who is now working to make Google even more most excellent. This was around 2009 and we were using the Ext3 file system on an embedded device. He showed me in the Ext3 source where it claimed that it would allocate sequential blocks for files, allowing the file contents to be retrieved rapidly with large reads from disk. I told him that I had demonstrated in my previous job (on Mail) that this was absolute bull-hockey. Eventually, he actually tested it, and found out I was right.

Since then the good people at Linux have replaced their super-high-performance Ext3 file system with a new super-high-performance file system: Ext4. I have only begun to play with Ext4; when I have a better sense of its foibles I will report them here. But until then, some general observations universally true about Linux file systems, mostly true about other Unix variants, and even kind of true about Windows.

You should already understand that the key to squeezing performance out of your disks is minimizing seeks (see [[optimizing disk access]]), though of course any disk activity you can eliminate is worthwhile.

What actually happens when you access a file?

Common to all files in unix is the concept of the "inode", which is a data structure describing an individual file. inodes are kept in an array so that each inode has an identifying number. Directories consist of lists of names and their associated inode numbers. Now you or I may know about file-systems that don't use this inode model: but [[Linux]] doesn't so we'll ignore them. 

The point of this cache is that whenever you go to open a file, the kernel can look up whether you have 

Files can be roughly divided into two sorts: small files and large files. In general a small file will be read entirely into memory — so a typical pattern is a quick "open => read => close" — whereas a large file like a movie encoding or DB file will be opened once, held open for a very long time, and eventually closed. If the large file is a movie then usually we'll read a big chunk — say a megabyte — and then a while later we'll read another big chunk. If the large file is a DB file then usually we'll spend the time that the file is open seeking around reading blocks, and occasionally writing one or two.

