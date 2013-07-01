
# Running the test suite against Apache CouchDB

This assumes you are running in "admin party mode" (eg, no authentication / access control)

* Install Apache CouchDB (recommended: version 3.x or later) on the same workstation where you have Android Studio installed

* Start an emulator via Android Studio / Tools / Android / AVD Manager

* From the CouchbaseLiteProject directory, run:

```
$ ./gradlew clean && ./gradlew connectedInstrumentTest
```

## Using non admin party mode

* Add an admin user on CouchDB with a password

* Edit `CBLite/src/instrumentTest/assets/local-test.properties` and `CBLiteEktorp/src/instrumentTest/assets/local-test.properties` to set replicationAdminUser and replicationAdminPassword to the admin user/pass you created in previous step

* Repeat the steps above to start an emulator and kick off the tests


# Running the test suite against the Sync Gateway