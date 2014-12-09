Gossiperl allows applications creating their own overlays. Every overlay is secured with a separate set of encryption keys and separate secret. This allows two or more applications using their own, separate, potentially coming from different vendors, overlays without having to expose credentials to each other.

Every application intending connecting to an overlay needs to know the encryption keys and the secret of such overlay. For example, a distributed system configuration application may choose to create an overlay called `configuration` running on port `15000`. Another application, a presence mechanism may choose to run an overlay called `presence` on port `16000`. Messages exchanged on the `configuration` overlay are never seen by the `presence` and vice versa. Each of the overlays can also elect their own seeds, implement different gossip round times and different timeouts depending on the needs of such application.

Overlays can be added, modified and removed at runtime using provided [REST API](rest-api-documentation).

There is no limit, in theory, on how many overlays gossiperl can handle.