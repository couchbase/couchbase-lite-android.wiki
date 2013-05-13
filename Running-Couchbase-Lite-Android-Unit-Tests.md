First Follow the steps to [[Build Couchbase Lite Android]]

## Running the Unit Tests in Eclipse
1. Navigate to Couchbase-Lite-Android-TestApp -> src -> com -> couchbase.cblite.testapp
2. Right-click on tests, select Run As -> Android JUnit Test
3. Be sure to select an emulator running Android SDK 2.2 or newer

## Running the Unit Tests with Ant

1. `cd Couchbase-Lite-Android-TestApp`
2. `ant debug`
3. `ant installd`
4. `adb shell am instrument -w com.couchbase.cblite.testapp/com.neenbedankt.android.test.InstrumentationTestRunner`

## Common Problems

* To change the location of the CouchDB the tests try to replicate with see instructions in Junit config:
 **com.couchbase.cblite.testapp.tests.test.properties**