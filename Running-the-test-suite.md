
## Pre-requisites

The tests require Sync Gateway to be installed and running.

* Follow the instructions on the [Sync Gateway](https://github.com/couchbase/sync_gateway) github page to install it.

## Configure Sync Gateway

* Use the following configuration stored in config.json:

```json
{
        "log": ["CRUD", "REST+"],
        "databases": {
                "cblite-test": {
                        "server": "walrus:data",
                        "sync": `
function(doc){
        channel(doc.channels);
}`,
                        "users": {
                                "GUEST": {"disabled": false, "admin_channels": ["*"]}
                        }

                }

        }
}
```

## Start the sync gateway

```bash
$ ./bin/sync-gateway config.json
```

## Update test properties

```
$ cd CBLite/src/instrumentTest/assets/
$ cp test.properties local-test.properties 
```

Now customize local-test.properties to point to your database (URL and db name).  For example:

```
replicationServer=10.0.2.2
replicationPort=4984
```

_Note:_ this step below of copying local-test.properties will need to be repeated for the all of the library projects that contain tests (eg, CBLite, CBLiteEktorp, CBLiteJavascript)

_Note:_ If you are running the tests on the android emulator, then you can use the special `10.0.2.2` address, which will have it use the IP address of the workstation which launched the emulator.  (assuming that's where your server is)

## Start emulator

This can be done via Android Studio / Tools / Android / AVD Manager

## Launch Test suite


### Tell gradle to run tests

```
$ ./gradlew clean && ./gradlew :CBLite:connectedInstrumentTest && ./gradlew :CBLiteJavascript:connectedInstrumentTest
```

_Note:_ the CBLiteListener tests are currenlty having an issue with dependencies.

_Note:_ unfortunately running the tests via Android Studio does not currently seem to work.  If anyone knows a fix please post to the CouchbaseMobile Google Group or a github pull request.
