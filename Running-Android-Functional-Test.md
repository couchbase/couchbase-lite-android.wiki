### Functional Test repository
- [Sync Gateway REST API Functional Tests](https://github.com/couchbaselabs/sync-gateway-tests)

### How to run iOS functional test on local computer

##### 1) Setup Sync Gateway (Git clone master branch version of Sync Gateway and build it.)
```
$ git clone https://github.com/couchbase/sync_gateway.git
$ cd sync_gateway
$ git submodule update --init --recursive
$ ./build.sh
```
NOTE: Or you can download compiled sync gateway from Couchbase Download site or Jenkins build server
 
##### 2) Setup CBL iOS
- Download latest enterprise CBL iOS build from  http://latestbuilds.hq.couchbase.com/couchbase-lite-ios/0.0.0/ios/
- Unzip package

##### 3) Setup Environment Variables
- Added following env variables in .bash_profile and call `source .bash_profile`
```
export LITESERV_PATH=~/couchbase-lite-ios-enterprise_0.0.0-560/LiteServ.app/Contents/Tools/LiteServ
export SYNCGATE_PATH=~/github/sync_gateway/bin/sync_gateway
```
NOTE: Path could be different. .bash_profile is example, you can set these env variables in any other way

##### 4) Setup Sync Gateway Functional Test
- git clone test codes from github, and install dependents.
```
$ git clone https://github.com/couchbaselabs/sync-gateway-tests.git
$ cd sync-gateway-tests
$ npm install
```
##### 5) Run individual test or test suite
- Run individual test
````
node tests/<test file>.js
```
Example
```
node tests/cbl-database.js
```
- Run test suite
````
npm test
```
