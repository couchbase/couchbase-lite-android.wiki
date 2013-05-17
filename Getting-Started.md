## Demo Application

The best place to get started is by looking at the [Android version of the GrocerySync application](https://github.com/couchbaselabs/AndroidGrocerySync/tree/touchdb).  **Note: this has not yet been renamed to Couchbase Lite packages/classes**

Keep in mind to use the --branch=touchdb flag on the git clone command or else you'll end up with the master branch that has the couchbase-mobile codebase in it.

## Using Couchbase Lite in your own application

As we do not have precompiled binary packages yet, the following assume that you have the Couchbase-Lite-Android projects imported into your workspace.

1.  Create a new Android application using SDK 2.2 or newer (or select an existing project meeting this requirement)
2.  Select the Android tab within your project's properties.
3.  In the Library section, press Add, select **Couchbase-Lite-Android** from the list and press OK.
4.  Press Add again, select **Couchbase-Lite-Android-Ektorp** from the list and press OK.
5.  Press OK again closing the project's properties.
6.  Open your projects main Activity
7.  Add the following static initilization block:
```java
    {
        CBLURLStreamHandlerFactory.registerSelfIgnoreError();
    }
```
8.  Add the following to start an instance of TDServer:
```java
    CBLServer server = null;
    String filesDir = getFilesDir().getAbsolutePath();
    try {
        server = new CBLServer(filesDir);
    } catch (IOException e) {
        Log.e(TAG, "Error starting CBLServer", e);
    }
```
9.  Add the following code to connect Ektorp to this TDServer instance:
```java
        HttpClient httpClient = new CBLiteDBHttpClient(server);
        CouchDbInstance dbInstance = new StdCouchDbInstance(httpClient);
```
10.  You can now interact with this CouchDbInstance just as you would any other CouchDB, the only difference being this one is backed by Couchbase Lite on your device (and not using any sockets).  For the full capabilities of Ektorp see [the Ektorp website](http://ektorp.org/)