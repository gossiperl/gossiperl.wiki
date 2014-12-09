After [wikipedia](http://en.wikipedia.org/wiki/Gossip):

> Gossip is idle talk or rumour, especially about personal or private affairs of others.

> Gossip has been researched in terms of its evolutionary psychology origins. This has found gossip to be an important means by which people can monitor cooperative reputations and so maintain widespread indirect reciprocity. Indirect reciprocity is defined here as "I help you and somebody else helps me." Gossip has also been identified by Robin Dunbar, an evolutionary biologist, as aiding social bonding in large groups.

Psychology is not the only domain where gossip was researched. In computer science, a term *gossip protocol* is widely used and has been a topic of extensive research for the past years.

In computer science, *gossip* is a communication mechanism in which computers form groups and exchange the distributed state information amongst each other. The exchange happens on a random basis, a bit like in human social groups. When the computer groups become large, getting the shared state of the information within a system becomes difficult due to the amount of data being enclosed in such a system. The way *gossip* solves the problem is sharing the information, instead of with every member os the system, only with a randomly selected member. As this pattern is applied by every member of a system, *eventually*, the whole system is aware of the full distributed state.

The core principles of gossip are:

- periodic notification/acknowledgement inter-process communication
- exchanged information of the known, well-formed type
- system member A communicating with system member B evolves to a state of B and vice-versa
- reliability is not assumed
- the frequency of communication is low enough to not get impacted by latency
- member selection for communication is random

There are three main styles of Gossip protocols — after [wikipedia](http://en.wikipedia.org/wiki/Gossip_protocol):

- *Dissemination protocols*: (or rumour-mongering protocols). These use gossip to spread information; they basically work by flooding agents in the network, but in a manner that produces bounded worst-case loads:
    - *Event dissemination protocols*: use gossip to carry out multicasts. They report events, but the gossip occurs periodically and events don’t actually trigger the gossip. One concern here is the potentially high latency from when the event occurs until it is delivered.
    - *Background data dissemination protocols*: continuously gossip about information associated with the participating nodes. Typically, propagation latency isn’t a concern, perhaps because the information in question changes slowly or there is no significant penalty for acting upon slightly stale data.
- *Anti-entropy protocols*: for repairing replicated data, which operate by comparing replicas and reconciling differences.
- *Aggregate protocols*: These compute a network-wide aggregate by sampling information at the nodes in the network and combining the values to arrive at a system-wide value — the largest value for some measurement nodes are making, smallest, etc. The key requirement is that the aggregate must be computable by fixed-size pairwise information exchanges; these typically terminate after a number of rounds of information exchange logarithmic in the system size, by which time an all-to-all information flow pattern will have been established. As a side effect of aggregation, it is possible to solve other kinds of problems using gossip; for example, there are gossip protocols that can arrange the nodes in a gossip overlay into a list sorted by node-id (or some other attribute) in logarithmic time using aggregation-style exchanges of information. Similarly, there are gossip algorithms that arrange nodes into a tree and compute aggregates such as "sum" or "count" by gossiping in a pattern biased to match the tree structure.

## Gossip communication in practice

In a *gossip system* every member is equal. A number of members are elected as, so called, *seeds*. A member should be considered *a seed* if it is known to exist for a rather extensive period of time. The duration of *extensive period* depends on the type of the system but it should be long enough to allow its discovery. The address of *a seed* is well known to other members. DNS could be used to provide such information. When a member comes up online, the first action it takes is initialising communication with *a seed*. If *the seed* is online, it replies to *the member* with an information containing states of all members, *the seed* is already aware of. Upon the next round of communication, the member will attempt communication with *a random online member*           and *a seed*, unless the contacted random member was *a seed*. This process happens on every member, even on *a seed*.

Every fixed interval, a *gossip member* invalidates its internal state by checking when was *a communicated member* last heard of. If *a communicated member* has not communicated for some specified amount of time, it becomes quarantined. After another specified interval, if no further activity from *a member* is received or propagated, it becomes inactive. A *gossip* implementation may choose to drop inactive members after further inactivity. I will touch on this again point a bit later.

There are two immediate consequences of such communication process:

- *a seed* is always a first point of contact; in real-world system there is always more than one seed available; this ensures *fault tolerance*
- *gossip* is a presence mechanism

A usual communication pattern for the *gossip protocol* is as follows:

    Digest -> DigestAck -> DigestAckAck

where *Digest* is a *Hello* type message. Contacted member replies with *DigestAck* digest. *DigestAck* contains known membership state of the *Digest* target. The system may choose to implement *DigestAckAck*, which is nothing more than a confirmation of receiving *DigestAck* message. For example, Apache Cassandra implements *DigestAckAck* for certain types of messages.

## Research and application

*Gossip communication* and its application to the real-world problems has been an active area of academical and practical research for years. Just to mention a few white papers:

- **Exploiting Gossip for Self-Management in Scalable Event Notification Systems**: [Ken Birman, Anne-Marie Kermarrec, Krzystof Ostrowski, Marin Bertier, Danny Dolev, Robbert Van Renesse; Cornell University, Ithaca; INRIA/IRISA and IRISA/INSA, Rennes; Hebrew University, Jerusalem](http://www.cs.huji.ac.il/~dolev/pubs/DEPSA-07-v5.pdf)
- **A Gossip-Style Failure Detection Service**: [Robbert van Renesse, Yaron Minsky, and Mark Hayden*; Dept. of Computer Science, Cornell University; 4118 Upson Hall, Ithaca, NY 14853](https://www.cs.cornell.edu/home/rvr/papers/GossipFD.pdf)
- **A Middleware for Gossip Protocols**: [Michael Chow, Robbert van Renesse; Cornell University](http://www.usenix.org/event/iptps10/tech/full_papers/Chow.pdf)
- **Astrolabe: A Robust and Scalable Technology For Distributed System Monitoring, Management, and Data Mining**: [Robert van Renesse, Kenneth P. Birman, and Werner Vogels; Department of Computer Science; Cornell University, Ithaca, NY 14853](https://www.cs.cornell.edu/home/rvr/papers/astrolabe.pdf)

The best known commercial and open source applications of *gossip* are:

- **Apache Cassandra**: Apache Cassandra, a top level Apache project born at Facebook and built on Amazon’s Dynamo and Google’s BigTable, is a distributed storage system for managing very large amounts of structured data spread out across many commodity servers, while providing highly available service with no single point of failure. Cassandra aims to run on top of an infrastructure of hundreds of nodes (possibly spread across different data centers in multiple geographic areas). At this scale, small and large components fail continuously. The way Cassandra manages a persistent state in the face of these failures drives the reliability and scalability of the software systems relying on this service. [[source](http://planetcassandra.org/what-is-apache-cassandra/)]
- **Basho Riak**: Riak is an open source, distributed database. Riak is architected for:
    - Low-Latency: Riak is designed to store data and serve requests predictably and quickly, even during peak times.
    - Availability: Riak replicates and retrieves data intelligently, making it available for read and write operations even in failure conditions.
    - Fault-Tolerance: Riak is fault-tolerant so you can lose access to nodes due to network partition or hardware failure and never lose data.
    - Operational Simplicity: Riak allows you to add machines to the cluster easily, without a large operational burden.
    - Scalability: Riak automatically distributes data around the cluster and yields a near-linear performance increase as capacity is added. [[source](http://basho.com/riak/)]

Recently, Netflix released a project called [Dynomite](http://techblog.netflix.com/2014/11/introducing-dynomite.html).

> In the age of high scalability and big data, Dynomite’s design goal is to turn those single-server datastore solutions into peer-to-peer, linearly scalable, clustered systems while still preserving the native client/server protocols of the datastores, e.g., Redis protocol.

Dynomite aims at turning traditional RDBMS systems into distributed storage systems.

> It is apparent that gossip had a profound influence on how distributed systems are built.