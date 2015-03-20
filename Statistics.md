Starting with version `1.2`, gossiperl now supports pluggable time series backends for statistic recording. Gossiperl provides a `gossiperl_statistics` behaviour which allows adding new time series backends.

## Default backends

By default gossiperl ships with InfluxDB backend. To use the InfluxDB backend, in the gossiperl coniguration set the following:

    "statictics_backend": {
      "enabled": true,
      "engine": "gossiperl_statistics_influxdb",
      "gossiperl_statistics_influxdb": {
        "host": "127.0.0.1",
        "port": 8086,
        "username": "root",
        "password": "root",
        "protocol": "http",
        "timeout": 5000
      }
    }

## Adding custom backends

Custom backends must be have a `gossiperl_statistics` behaviour. Example would be:

    -module(custom_backend).
    -behaviour(gossiperl_statistics).
    -export([ supported_windows/0,
              configure/1,
              ensure_storage/2,
              record/4,
              summary/3 ]).

For a complete example, have a look at `gossiperl_statistics_influxdb.erl`.

If the custom backend requires additional configuration, it can be provided in the following manner:

    "statictics_backend": {
      "enabled": true,
      "engine": "custom_backend",
      "custom_backend": {
        "property": "value",
        ...
      }
    }
