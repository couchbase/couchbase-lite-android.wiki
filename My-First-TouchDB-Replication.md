This guide will help you get started with TouchDB-Android and perform your first replication.

1.  Add the TouchDB Projects to your Eclipse workspace (as described here [Building-TouchDB-Android](https://github.com/couchbaselabs/TouchDB-Android/wiki/Building-TouchDB-Android))
2.  Create a new Android Project (targeting Android SDK 2.2 or newer)
3.  Add the Android Library references to TouchDB-Android and TouchDB-Android-Ektorp
4.  Add the following static initializer block to the Application's main activity:

```java
  {
      TDURLStreamHandlerFactory.registerSelfIgnoreError();
  }
```
5.  Add the following code to the onCreate() method of the Application's main activity:


```java
      // start TouchDB
      TDServer server = null;
      String filesDir = getFilesDir().getAbsolutePath();
      try {
        server = new TDServer(filesDir);
      } catch (IOException e) {
        Log.e(TAG, "Error starting TDServer", e);
      }

      // start TouchDB-Ektorp adapter
      HttpClient httpClient = new TouchDBHttpClient(server);
      CouchDbInstance dbInstance = new StdCouchDbInstance(httpClient);

      // create a local database
      CouchDbConnector dbConnector = dbInstance.createConnector("testdb", true);

      // pull this database to the test replication server
      ReplicationCommand pushCommand = new ReplicationCommand.Builder()
          .source("https://example.iriscouch.com/example_db")
          .target("testdb")
          .continuous(true)
          .build();

      ReplicationStatus status = dbInstance.replicate(pushCommand);
```