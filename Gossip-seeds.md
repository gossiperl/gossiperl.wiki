To spread the information, a gossip type communication requires existence of a seed. A seeds is a designated first point of contact for every joining overlay member. The seed doesn't differ in functionality from any other gossip member but its location / address has to be known to the members for a considerable amount of time.

When a member attempts to connect to an overlay, it needs a list of seeds. A common way of sharing addresses of the seeds is via DNS. Once a list of seeds is known, a member will pick one seed at random and try communicating with it. If the seed replies, the reply contains a list of members the seed already knows about.

During the next gossip round (gossip rounds happen every `gossip_round_every`), the member will attempt contacting with a reachable member. If the reachable member happens to be a seed, the member will attempt contacting one random unreachable member. If the reachable member was not a seed, the member will attempt contacting one random seed and one unreachable member. The communication is always:

    message out: digest
    response:    digestAck
                 digestSubscriptions if length(subscriptions) > 0

`DigestAck` always contains a list of reachable members known by the `message out` source, the node sending it out.

Seeds play very crucial role to the overlay. Without a seed, the members will never know about each other. Although a single seed is enough, it is not recommended. If the seed is lost, the nodes already in the overlay will continue working but new members will not be able to join. New joiners will never know who to talk to. The recommended number of seeds is minimum 3.

One of the ways of managing a list of seeds is DNS. When about to start an overlay, one would fetch the list of the seeds from a DNS server. Another control mechanism could be added to periodically check the DNS entry and verify that the seeds still exist in the membership list. If a seed is lost, elect another (preferably the longest running one) as a new seed. Modify the DNS for all the new joiners. When a designated seeds comes back online, revert to the original seed list.