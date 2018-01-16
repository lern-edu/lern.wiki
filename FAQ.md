# Running Tests
## Problem with mongo
### *Error: $MONGO_OPLOG_URL must be set to the 'local' database of a Mongo replica set*
- Issue [#28](https://github.com/lern-edu/lern/issues/28)
- **References**:
  - https://github.com/RocketChat/Rocket.Chat/issues/5300
- **Solution**:
  - Run `sudo pkill -9 -f mongo` **before** run tests
