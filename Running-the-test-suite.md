# Running the test suite against Apache CouchDB

This assumes you are running in "admin party mode" (eg, no authentication / access control)

* Install Apache CouchDB (recommended: version 3.x or later) on the same workstation where you have Android Studio installed

* Start an emulator via Android Studio / Tools / Android / AVD Manager

* From the CouchbaseLiteProject directory, run:

```bash
$ ./gradlew clean && ./gradlew connectedInstrumentTest
```

## Using non admin party mode

* Add an admin user on CouchDB with a password

* Edit `CBLite/src/instrumentTest/assets/local-test.properties` and `CBLiteEktorp/src/instrumentTest/assets/local-test.properties` to set replicationAdminUser and replicationAdminPassword to the admin user/pass you created in previous step

* Repeat the steps above to start an emulator and kick off the tests


# Running the test suite against the Sync Gateway

* Start the sync gateway with the following configuration stored in config.json:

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

* Delete the cblite-test database via curl using the admin port: 

```bash
$ curl -v -X DELETE 'http://127.0.0.1:4985/cblite-test/'
```

* Restart the sync gateway:

```bash
$ ./bin/sync-gateway config.json
```

* Update `CBLite/src/instrumentTest/assets/local-test.properties` and `CBLiteEktorp/src/instrumentTest/assets/local-test.properties` to change the port: 

```
replicationPort=4984
```

* Start an emulator via Android Studio / Tools / Android / AVD Manager

* From the CouchbaseLiteProject directory, run:

```bash
$ ./gradlew clean && ./gradlew connectedInstrumentTest
```
