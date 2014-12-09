This is the implementation of a process implemented in `gossiperl_member_fsm` module.

Every member sends out a digest in every local state loop to `<<at least one>>` / `<<the most three>>` other random members. When the other member receives a digest:

- If a new member, add him to a membership list and reply with `digestAck`
- Otherwise update last seen timestamp for that client, reply with `digestAck`

If a member was not heard of for last `quarantine after` seconds, the member becomes quarantined. From now on, there's no further communication with this member until it becomes reachable again.

If there is no further communication for `unreachable after` seconds, a member is marked as unreachable.

After another `drop unreachable after` seconds, the member is dropped from an overlay unless `drop unreachable after` is set to `0`.

Gossiperl only shares reachable members with `digestAck`. If a member became unreachable, every other member will figure this fact out anyway so there is no point sending notifications about them.