This guide will help you get started with Couchbase-Lite-Android and perform your first replication.

1.  Follow the steps in [[Getting Started]]
2.  Add the following static initializer block to the Application's main activity:

```java
  {
      CBURLStreamHandlerFactory.registerSelfIgnoreError();
  }
```
3.  Add the following code to the onCreate() method of the Application's main activity:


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