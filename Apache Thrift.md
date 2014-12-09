Binary protocol ensures savings on the amount of data sent by wire. Binary protocols are smaller and faster to transport over the network.

Gossiperl uses Apache Thrift as a binary protocol for all of its communication.

The Apache Thrift is a software framework for scalable cross-language services development, combines a software stack with a code generation engine to build services that work efficiently and seamlessly between C++, Java, Python, PHP, Ruby, Erlang, Perl, Haskell, C#, Cocoa, JavaScript, Node.js, Smalltalk, OCaml and Delphi and other languages.

During the development of gossiperl, a number of other serialisation protocols have been tested:

- `Apache Avro`: state of a working implementation for Erlang is unknown. Discarded as a viable option even before the project started.
- `messagepack`: tested in the initial version of the code. There are discrepancies in how different languages receive the data. This would most likely lead to managing different mechanism of serialising/deserialising data in different client libraries, something what was to be avoided. This was the main reason to eliminate `messagepack` usage.
- `Google Protocol Buffers`: `Protocol Buffers` does not support complex types. Only lists of simple types are supported. This was not sufficient enough for what gossiperl needs.
- `Apache Thrift`: slightly more complex to introduce without using the built-in RPC framework. `Apache Thrift` allows for complex types and nested complex types. This was a perfect fit for gossiperl.

Gossiperl does not use built-in RCP framework. Gossiper is based on UDP rather than TCP, `Apache Thrift` seems to favour TCP.

- [Apache Thrift](https://thrift.apache.org/)
- [Thrift: The missing guide](http://diwakergupta.github.io/thrift-missing-guide/)