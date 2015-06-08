# Installation on Ubuntu / Debian

Install dependencies:

    apt-get install -y curl jq

Download the `deb` file from Github (check available [gossiperl releases](https://github.com/gossiperl/gossiperl/releases) for the latest version):

    GOSSIPERL_VERSION=1.3.6
    curl -L -O https://github.com/gossiperl/gossiperl/releases/download/${GOSSIPERL_VERSION}/gossiperl-${GOSSIPERL_VERSION}_all.deb
    sudo dpkg -i gossiperl-${GOSSIPERL_VERSION}_all.deb

Start with:

    sudo /opt/gossiperl/bin/gossiperl start

Stop with:

    sudo /opt/gossiperl/bin/gossiperl stop

# Installation on Raspberry Pi Wheezy

Install dependencies:

    apt-get install -y curl checkinstall

`jq` has to be built from sources as it isn't available in packages:
    
    JQVER=1.4
    cd /tmp
    curl -L -O http://stedolan.github.io/jq/download/source/jq-${JQVER}.tar.gz
    tar xfvz jq-${JQVER}.tar.gz
    cd jq-${JQVER}
    ./configure
    make -j 4 # remove -j 4 if not running on the quadcore RPi
    sudo mkdir -p /usr/local/bin
    sudo mkdir -p /usr/local/share/doc/jq
    sudo mkdir -p /usr/local/share/man/man1
    sudo checkinstall
    # some questions have to answered here, just provide some reasonable defaults
    cd /tmp && sudo rm -Rf /tmp/jq*

And install gossiperl:
    
    cd /tmp
    GOSSIPERL_VERSION=1.3.6
    curl -L -O https://github.com/gossiperl/gossiperl/releases/download/${GOSSIPERL_VERSION}/gossiperl-${GOSSIPERL_VERSION}_rpi_wheezy.deb
    sudo dpkg -i gossiperl-${GOSSIPERL_VERSION}_rpi_wheezy.deb

Start with:

    sudo /opt/gossiperl/bin/gossiperl start

Stop with:

    sudo /opt/gossiperl/bin/gossiperl stop

**The earliest version available as a built `deb` package is `1.3.6`.**

# Other systems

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