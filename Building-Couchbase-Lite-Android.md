## Getting the Code

Use Git to clone the Couchbase Lite repository to your local disk: 

```
$ git clone git://github.com/couchbase/couchbase-lite-android.git
```

## Prerequisites

* [Download Android Studio](http://developer.android.com/sdk/installing/studio.html) 

## Building code via Gradle

```
$ ./gradlew build
```

## Building from Android Studio

Hit the "Run" button (note: this won't actually run anything, but it should build the code)

## Running tests via Gradle

The tests require one of the following to be installed and running:

* CouchDB (recommended v1.3, but earlier versions will probably work)
* Sync-Gateway

### Configure local-test.properties to point to database

First copy the test.properties -> local-test.properties, eg:

```
$ cd CBLite/src/instrumentTest/assets/
$ cp test.properties local-test.properties 
```

Now customize local-test.properties to point to your database (URL and db name)

### Run tests via Gradle

```
$ ./gradlew clean && ./gradlew connectedInstrumentTest
```
 

## Common Problems

I see messages like:

`The method ... of type ... must override or implement a supertype method`

Fix:  Check that your project is building with a 1.6 compiler.