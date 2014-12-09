To install gossiperl an Erlang release has to be generated. To generate the release a working installation of Erlang and OpenSSL is needed. Once satisfied, clone sources of gossiperl and ensure `rebar` in the root gossiperl directory.

To generate the release:

    cd <gossiperl-root-directory>
    cd rel
    rm -Rf gossiperl
    ../rebar create-node nodeid=gossiperl
    cd ..
    ./rebar clean
    ./rebar delete-deps
    ./rebar get-deps
    ./rebar compile
    ./rebar generate

When finished, copy the `rel/gossiperl` directory to where gossiperl should reside on the system. Follow [Configuration](configuration) instructions. When configured, gossiperl can be started with the following command:

    <gossiperl-directory>/bin/gossiperl start

To stop:

    <gossiperl-directory>/bin/gossiperl stop

In the future a distributable package will be provided.