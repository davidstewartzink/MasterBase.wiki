Welcome to the MasterBase wiki!

There are a plethora of database solutions in the air these days, none of which seem to satisfy my particular needs, none of which seem completely adequate to my partner's needs, and very few of which show convincing evidence of having been developed by knowledgable and experienced database developers. **MasterBase** answers questions and challenges that do not seem to be answered by existing solutions.

[[Why me? And Ruminations.]]

* **Simple and Scalable** — provides a single API covering cases from _tiny_ in-memory DBs to _huge_ mega-peta-byte distributed DBs, so that small systems can scale larger and larger without complete re-architecture.
* **Layered APIs**: The lowest level APIs (Modules) must scale smoothly from _tiny_ to _huge_ before any great concern will be devoted to higher level APIs — such as query languages. An application can act at the lowest level which is appropriate for its specific needs, avoiding the inevitable overhead of intervening layers.
* **Case-wise Performant**: Generic DB solutions compete with each other for performance bragging rights, however for any particular case an optimized and customized solution will generally out-perform them by orders of magnitude. **MasterBase** provides a toolkit for creating performant solutions.
* **Tested Performance** — will provide Best in Class performance within every supported case without excuses, but with documentation. It is not necessary to be the absolute best, but it will be within a tiny fraction of the absolute best performance.
* **ACID : Atomic** Actions against the data either happen or they don't happen — there is no "maybe".
* **ACID : Consistent** So long as the system remains up, it will always be self-consistent: if there are rules which describe a valid state, it will always move from one valid state to another.
* **Free Logging** Few things are more annoying than having a production system that has "issues", but when you turn on logging to find out what's going wrong performance drops to a crawl. Performance benchmarks should be performed at a useful level of logging. Turning on logging should be essentially "free".

When we discuss _regimes_, _domains_, or _cases_ there can be many things to which we refer; but primarily we mean to distinguish differentiators such as the following:
* **ACID : Isolated** Isolated means that two operations on the same data don't overlap destructively. This is useful for some purposes — e.g. Accounting — and less important for others, where we might use what are called "optimistic transactions". This is a very common hack for greater concurrency, and therefore could be a switch we enable and disable.
* **ACID : Durable** Durable means that the instant the system reports something in the data has been changed, a sudden power failure will not erase the change. It is to begin with a relative term, since a ten-mile wide meteorite would probably erase the data anyways. It is not always important to users or to me, and hence it is switchable.
* **In Memory Ephemeral** versus **In Memory Persistent**: Persistent data implies some sort of "write to storage", which will obviously take more time than not writing to storage, and thus may reduce performance. There is no reason to assume a significant performance reduction provided the rate of updates can be supported by the storage bandwidth.
* **In Memory** versus **Larger Than Memory**: An "In Memory" DB should have significantly faster performance versus random reads than a "Larger Than Memory" DB, since it would never need to access the disk. However localized access to a "smaller than memory" working set should produce comparable performance.
* **User Transactions** On any transactional database "beginning a transaction then selecting data from every row" freezes the entire database until the transaction is either committed or rolled back; if the transaction is
within the control of a user process, that may well be "never". One way to avoid this form of deadlock is "programmer education", a notoriously unreliable mechanism. Another way is to deny programmers that sort of low level control over transactions.

**Surveying the Competitive Landscape**

TL,DRs
* **[[GFS — Google File System]]** Surprisingly poor performance. Unreliable. Google survived it and prospered, therefore everyone wants to use it, except Google.
* **[[In Progress]]**

[[In Progress]]

**Proposals**

* **[[MBRFC 1]]** Start fleshing out requirements and related nonsense.
