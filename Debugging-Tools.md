### Inspecting the database (emulator + non encrypted only)
1. Download https://github.com/couchbaselabs/CouchbaseLiteViewer/releases
1. Copy application to /Applications  
1. Run ```adb pull /data/data/com.couchbase.packagename/files/ .``` The database file will be pulled to your current directory
1. Double click the database file and it should open in the CouchbaseLiteViewer


### Inspecting the syncing inside the application (debug while running)
1. To implement in your application have a look on this [couchbase-lite-android-console](https://github.com/pkjvit/couchbase-lite-android-console)

### Inspecting the database inside the application (debug while running)
1. To implement in your application have a look on this [couchbase-lite-android-viewer](https://github.com/pkjvit/couchbase-lite-android-viewer)