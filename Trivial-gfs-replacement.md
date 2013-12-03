To begin with GFS claims to be a remote filing system, but it is actually more of an HTTP variant. It's actually a bit like SMB (Samba) except that everyone always interacts with SMB using the remote file-system protocols instead of just accessing it as a network data service.

I'm designing this as I type, so this is a log of my thought processes.

Let us retain the idea that only a single client can write to a file at any given time. We _will_ implement an AppendRecord API, but this will be done outside the file system proper. The append record service will grab the write-lock, and thereafter be responsible for writing.

Let's implement our replacement using the model of a hash table.

I believe the only meta-data needed for individual files are the immutable name and the chunk size. Using the chunk size, for any desired byte range we can compute the chunk; individual requests are not allowed to span chunks. If we force chunk sizes to be constant, this is unnecessary. The "immutable name" would allow the path-name of files to be changed without disturbing the hash system. If we don't support this feature then: no metadata.

The first step to finding the server to contact to fetch a chunk is to compute the hash of the immutable name and the chunk number. This hash is used to determine a bucket number. The normal mask to a power of two will be used to reduce the hash to a bucket. Each bucket number is assigned to some number of servers; one of the assigned servers is chosen at random and the client does its PUT or GET request to that server.

The number of buckets dwarfs the number of servers by perhaps 100 :: 3. Three represents the at-this-point-fixed number of replicas of each piece of data. Each server would therefore be responsible for approximately 100 to 200 buckets. Two different servers should not be responsible for substantially the same buckets, as this could cause trouble when synchronization is necessary.

Growing the server pool should not be too difficult: a new server would come online and synch onto itself some list of buckets. When a bucket is fully synchronized then if there are too many replicas of that bucket then the most loaded server holding that bucket would delete it. This seems to be a special case of rebalancing, so perhaps the more general case should be implemented: pick an underutilized server (such as the brand new one) assign to it an under-replicated bucket, let it synchronize that.

Growing the bucket pool is simply a matter of increasing the power of two mask used to reduce the hash value to a bucket number, while at the same time doubling the number of buckets handled by each existing server.

I think my tendency would be to always use 64K buckets, which unfortunately limits the number of servers to 192K; but this is orders of magnitude larger than what is currently supported, and is likely to expose more fundamental data and network management scale issues. This also means that in a set of N servers, each server is required to support 192K/N buckets.