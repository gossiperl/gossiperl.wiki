# An overlay supervisor

Every overlay consists of four components: `gossiperl_messaging`, `gossiperl_membership`, `gossiperl_encryption` and `gossiperl_subscriptions`. All of these run under a supervision of a single process - `gossiperl_overlay_sup`.

<!---
Comment
--->

## Messaging

This is the part responsible for UDP communication. Its task is to send digests out and receive them from other members. This component is where the identification of the incoming message happens. Supported messages are either dispatched to either `gossiperl_membership` or `gossiperl_subscriptions` workers (forwarded to other members who have subscriptions for them). If case of any failure and the messaging part being terminated, a supervisor will restart it.

## Membership

Module responsible for managing membership. Only the member processes are tracked within this module. Every member is handled by a separate process - `gossiperl_member_fsm`.

## Encryption

Every overlay uses its own gossiperl_encryption worker. This is because each overlay uses separate set of symmetric keys and iv. To exclude any possibility of encryption keys being mismatched, an overlay uses separate encryption module.

## Subscriptions

A gossip member may want to subscribe to events happening within an overlay. This is a method for local applications to exchange their own data within an overlay. Subscribe / unsubscribe packets are processed by gossip members only when subscriptions originate from `127.0.0.1`.

All these subscriptions are managed by subscription worker - `gossiperl_subscriptions`. This component manages all subscription information.

### Built-in local subscriptions

Every local application (subscriber) may subscribe to these presence events.

- `member_in`: new member connected
- `member_quarantine`: member became quarantined
- `member_unreachable`: member became unreachable
- `member_drop`: member dropped and no longer considered part of an overlay
- `member_out`: member left or dropped (if dropped, `member_drop` will happen first)
- `member_rejoin`: member came back from quarantine or unreachable state

### Distributed subscriptions

Any member may want to send their own domain specific digests. Any digest not included in the [list of internal digests](gossiperl-digests) can be subscribed to. Such digests can be provided by, either, sending a custom digest wrapped inside of a `digestEnvelope` or by sending a REST API call to an overlay member.

Every gossip member shares its subscriptions with other gossip members. Each gossip member stores an up to date list of subscriptions of every other gossip member. When a digest arrives, gossip member checks what other gossip members expect this type of digest. All members will have this digest forwarded with quality of service 1: at least once delivery. If no acknowledgement of receiving is returned, a message stays in retry state until the member becomes unreachable or maximum number of retries is reached (depending on the [Configuration](configuration#overlay-configuration)). It is very important to reply to these events. Please be aware, the message may be delivered more than once to your client.