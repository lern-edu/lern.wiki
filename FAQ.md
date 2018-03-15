# Running Tests
## Problem with mongo
### *Error: $MONGO_OPLOG_URL must be set to the 'local' database of a Mongo replica set*
- Issue [#28](https://github.com/lern-edu/lern/issues/28)
- **References**:
  - https://github.com/RocketChat/Rocket.Chat/issues/5300
- **Solution**:
  - Run `sudo pkill -9 -f mongo` **before** run tests

## Problem with youtube
### Search video always return undefined
![](https://camo.githubusercontent.com/332fea86247016a6a5e8128b664bcff67355de68/68747470733a2f2f696d616765732e7a656e68756275736572636f6e74656e742e636f6d2f3538333837383030623964633363363232303232383139642f34656330366638332d316361392d346562342d383239642d666133356564333136353735)
- Issue [#122](https://github.com/lern-edu/lern/issues/122)
- **Solution**:
  - Update IP config on google cloud console

## Login does nothing
### When I login fb or g+, new window appears but don't do nothing
- Issue [#130](https://github.com/lern-edu/lern/issues/130)
- **Solution**:
  - Allow browser open popus