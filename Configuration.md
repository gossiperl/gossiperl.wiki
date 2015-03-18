## Daemon

Configuring gossiperl daemon is done with an `/etc/gossiperl/settings.json` file. Example configuration:

```
{
  "rest_ssl": {
    "cacertfile": "/etc/gossiperl/ssl/ca.crt",
    "certfile": "/etc/gossiperl/ssl/server.crt",
    "keyfile": "/etc/gossiperl/ssl/server.key"
  },
  "superuser": {
    "username": "superuser",
    "password": "superpass"
  },
  "rest_user": {
    "username": "admin",
    "password": "admin"
  },
  "rest_num_acceptors": 100,
  "rest_port": 8080,
  "statictics_backend": {
    "enabled": true,
    "influxdb": {
      "host": "127.0.0.1",
      "port": 8086,
      "username": "root",
      "password": "root",
      "protocol": "http",
      "timeout": 5000
    }
  }
}
```

- `rest_ssl`: and object with 2 keys: `certfile` and `keyfile`, contains paths to the `crt` and `key` certificate files respectively; if `rest_ssl` property is removed, the REST API will run on HTTP
- `superuser`: Superuser basic authentication credentials
- `rest_user`: REST basic authentication credentials
- `rest_num_acceptors`: number of Cowboy acceptors
- `rest_port`: REST API port
- `rest_ip`: IP address to bind REST API to, IPv6 address can be given; default is `0.0.0.0`
- `statictics_backend`: configures statistics backend; currently only InfluxDB is supported; to switch statistics off, either remove the property or set `statictics_backend/enabled` to `false`

The location of the `settings.json` file can't be changed. Any change in this file can be reloaded by daemon with a [POST call to `/reconfigure`](rest-api-documentation#reconfigure); this call requires superuser credentials.

## Overlay configuration

Configurable options:

- `member_name`: name of your gossip member, should be unique, if not unique, strange things may happen; defaults to `<overlay_name><overlay-ip-address>:<overlay-port>@<random-uuid>`, *can't be changed while overlay is running*
- `ip`: IP address to bind gossip overlay on, use `<<"0,0,0,0">>` to bind on all interfaces, can't be changed while overlay is running, IPv6 is supported; default is `<<"0.0.0.0">>`
- `iface`: interface to bind on, if no interface with given name exists or interface does not have an IP address assigned, an error will be returned, *can't be changed while overlay is running*
- `ip_hint`: tell gossip overlay what is it's public IP address, some cloud providers (EC2 public IP is the most common example) do not provide public IP address in the interfaces list; `ip_hint` is used to tell gossip that an additional IP address should be included in `knownIps`; gossiperl uses `knownIps` to establish if an incoming gossip digest comes from the member itself, IPv6 addresses are supported
- `port`: which port to bind an overlay to, *can't be changed while overlay is running*
- `rack_name`: name of the rack this member belongs to; default is `default`
- `racks`: list of racks, each rack is a list of seeds, *please consult Racks below for information regarding this configuration option*
- `secret`: overlay secret, defaults to `<<"default-overlay-secret">>`
- `quarantine_after`: how long to wait for communication from a member until considering the member as quarantined; defaults to `20` seconds
- `max_quarantined`: set member as unreachable if no communication for the amount of time while member is quarantined; defaults to `10` seconds
- `drop_unreachable_after`: remove dead members after given number of seconds since it was last heard of, defaults to `180` seconds, set to `0` to disable member droopping
- `redelivery_retry_max`: how many times forwarded messages should be redelivered before dropping if no confirmation received; if `0`, messages will be redelivered until the member is detected as unreachable, defaults to `0`
- `redelivery_retry_every`: how often a messages is redelivered, this applies per message; defaults to `5` seconds
- `check_local_state_every`: how often local membership and stale subscriptions state are checked, , defaults to `2` seconds
- `drop_stale_subscriptions_after`: if a subscription has not been verified after this period of time it will be dropped, defaults to `20` seconds
- `incoming_data_buffer_size`: the size of the incoming UDP data buffer, in bytes, defaults to `16777216` (16MB)
- `outgoing_data_buffer_size`: the size of the outgoing UDP data buffer, in bytes, defaults to `16777216` (16MB)
- `read_packet_count`: configures erlang `inet read_packets` option; `read_packets`, from Erlang documentation (http://www.erlang.org/doc/man/inet.html#setopts-2): Sets the max number of UDP packets to read without intervention from the socket when data is available. When this many packets have been read and delivered to the destination process, new packets are not read until a new notification of available data has arrived. The default is 5, and if this parameter is set too high the system can become unresponsive due to UDP packet flooding.
- `symmetric_key`: symmetric key to be used for digest encryption
- `multicast`: multicast overlay settings, check [Multicast overlays](multicast-overlays) page for details

Additional internal configuration options:

- `name`: name of the overlay, `atom`, *can't be provided, nor reconfigured*

Other options, these will be provided by the overlay after successful start:

- `nameList`: name converted from an atom to string, used internally
- `names`: a record containing identifiers of the overlay components and ETS tables, used internally by the overlay
- `socket`: overlay UDP server socket
- `knownIps`: a list of all IP addresses on a given node, used to identify messages from the node itself, if `ip_hint` is given, it will be prepended to the list

### Notes

If using `iface`, do not set `ip`. It will be set automatically upon resolving first IP address of the interface.

## Racks

Gossiperl groups members into logical groups called `racks`. Racks are a representation of a location grouping.

Consider a scenario where one gossiperl group sits in EC2 us-east-1 and another one in sa-east-1.
All members deployed in us-east-1 could have `rack_name` set to `us-east-1`, members deployed in `sa-east-1` would have `sa-east-1` as their `rack_name`.

Members of `us-east-1` will be communicating with seeds of `us-east-1`, members of `sa-east-1` only with seeds of `sa-east-1`. Only the seeds of a given rack are going to communicate across locations.

To set racks up, considering locations mentioned above:

    ...
    "rack_name": "us-east-1",
    "racks": {
      "us-east-1": [ "ip1", "ip2", ... ],
      "sa-east-1": [ "ip1", "ip2", ... ]
    }
    ...

The minimal setting is as follows:

    "racks": {
      "default": [ "ip1", "ip2", ... ]
    }

Rack name defaults to `default`. Racks support IPv6 addresses.
