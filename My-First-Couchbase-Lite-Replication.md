This guide will help you get started with Couchbase-Lite-Android and perform your first replication.

1.  Add the Couchbase Lite Projects to your Eclipse workspace as described in [[Building Couchbase Lite Android]]
2.  Create a new Android Project (targeting Android SDK 2.2 or newer)
3.  Add the Android Library references to Couchbase-Lite-Android and Couchbase-Lite-Android-Ektorp
4.  Add the following static initializer block to the Application's main activity:

```java
  {
      TDURLStreamHandlerFactory.registerSelfIgnoreError();
  }
```
5.  Add the following code to the onCreate() method of the Application's main activity:


```java
      // start Couchbase Lite
      CBLServer server = null;
      String filesDir = getFilesDir().getAbsolutePath();
      try {
        server = new CBLServer(filesDir);
      } catch (IOException e) {
        Log.e(TAG, "Error starting CBLServer", e);
      }

      // start Ektorp adapter
      HttpClient httpClient = new CBLiteDBHttpClient(server);
      CouchDbInstance dbInstance = new StdCouchDbInstance(httpClient);

      // create a local database
      CouchDbConnector dbConnector = dbInstance.createConnector("testdb", true);

      // pull this database to the test replication server
      ReplicationCommand pullCommand = new ReplicationCommand.Builder()
          .source("https://example.iriscouch.com/example_db")
          .target("testdb")
          .continuous(true)
          .build();

      ReplicationStatus status = dbInstance.replicate(pullCommand);
```