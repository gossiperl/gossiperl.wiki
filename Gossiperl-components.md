Gossiperl consists of the following main modules:

- `gossiperl_web`: REST API
- `gossiperl_serialization`: Thrift serialization module
- `gossiperl_statistics`: statistics recording and serving module
- `gossiperl_overlay_sup`: overlay supervisor

### Rest API

The main way of communicating with gossiperl is through a built-in REST API. REST API allows executing every possible operation on any overlay. [Detailed REST API documentation is available here](rest-api-documentation).

### Thrift serialization module

Used by every overlay to serialize and deserialize data into and from Thrift. Gossiperl handles a number of its own internal digest types, any non-internal digest type can be subscribed to. The list 

### Statistics recording and serving

Gossiperl has the capability of recording and serving usage statistics via provided InfluxDB driver. Gossiperl can be started with and without statistics support. Details are available in [Configuration](configuration#daemon). Currently only InfluxDB is supported, other time-series databases will be supported at a later stage. Statistics can be accessed [via the REST API](rest-api-documentation#get-statistics).

### Overlay supervisor

And overlay is a standalone entity within gossiperl. Every overlay consists of a number of modules providing messaging capabilities to applications. Detailed description of overlay components [is available here](anatomy-of-an-overlay).