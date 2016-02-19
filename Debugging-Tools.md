### Inspecting the database (emulator + non encrypted only)
1. Download https://github.com/couchbaselabs/CouchbaseLiteViewer/releases
1. Copy application to /Applications  
1. Run ```adb pull /data/data/com.couchbase.packagename/files/ .``` The database file will be pulled to your current directory
1. Double click the database file and it should open in the CouchbaseLiteViewer