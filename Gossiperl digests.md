## digest

The most basic and most common digest in gossiperl. Sent every `check_local_state_every` to a random seed, random reachable and random unreachable member. If the recipient receives `digest` type digest, it will reply with `digestAck`.

## digestAck

Sent as a reply to `digest`. Contains reachable membership info of a sender. After receiving `digestAck` a member will process received membership information and update its own membership information with the received information.

## digestSubscriptions

Second digest sent in reply to `digest`, right after `digestAck`. This digest is sent only when there is at least one shareable subscription (other than `member_in`, `member_quarantine`, `member_unreachable`, `member_drop`, `member_out` and `member_rejoin`) and only to overlay members. Applications do not know anything about subscriptions of other applications or members.

## digestExit

A member may send an explicit leave request. Such message is processed as if member became unreachable. All subscriptions are being cleared, `member_drop` and `member_out` is being sent to other subscribers. There is no confirmation digest for `digestExit`.

## digestSubscribe

Sent by an application to local overlay member. Announces an intent to subscribe for a certain digest type. It's possible to subscribe to a series on digest types.

## digestSubscribeAck

A confirmation of successful subscription. Contains a list of digests for which an application was successfully subscribed.

## digestUnsubscribe

Sent by an application to local overlay member. Announces an intent to unsubscribe from a certain digest type. It's possible to unsubscribe from a series on digest types.

## digestUnsubscribeAck

A confirmation of successful un-subscription. Contains a list of digests for which an application was successfully un-subscribed.

## digestEnvelope

Any digest transported between members of an overlay is wrapped inside of a `digestEnvelope`. Gossiper expects a `digestEnvelope` arriving via UDP. The member checks the value of `payload_type` to know what to do with the digest. If the `payload_type` is a known digest type, the attempt of deserialising `binary_payload` is being made. Otherwise the digest is treated like a forward digest.

## digestEvent

Used only for communication with subscribing applications. Notifies subscribers about following event types: `member_in`, `member_quarantine`, `member_unreachable`, `member_drop`, `member_out` and `member_rejoin`.

## digestError

Currently not used, reserved.

## digestForwardedAck

Any digest type other than digests described above will be forwarded to the subscribers of that type. After receiving such digest member will confirm receiving with `digestForwardedAck`. If no `digestForwardedAck` is received the digest will be redelivered until `digestForwardedAck` arrives, `redelivery_retry_max` is reached or, either, the subscriber unsubscribes from a message type or is found unreachable.

## Flow diagrams

### diagest and digestAck, serialization and encryption

### digestSubscribe and digestSubscribeAck

### digestUnsubscribe and digestUnsubscribeAck

### Subscription delivery
