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
