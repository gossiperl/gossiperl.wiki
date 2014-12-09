We're executing following tests:

- 25 members
- 50 members
- 100 members
- 200 members

Each test lasts 1800 seconds, measurements are taken every 10 seconds. Every 10 seconds a random seed and a random member is checked for the following data:

- membership
- subscriptions
- statistics
- RSS memory usage of the container is read using memory.info file of the given container

### Test setup

All tests execute on r3.4xlarge instance running on Amazon EC2 Ireland. We do not measure the network latency, only if the overlay will hold. Seeds and members run as docker containers.

Describe how the test is configured.

### Results