The Java version of Couchbase Lite allows plugging in a custom Storage Engine.  This is done as follows:

# Implement the Storage Engine

1. Implement the [SQLiteStorageEngine](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/SQLiteStorageEngine.java) interface.
2. Implement the results [Cursor](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/Cursor.java) interface to be used by the Storage Engine.

# Register the Storage Engine

Custom Storage Engines are loaded using [java.util.ServiceLoader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html) and are register as follows:

1. Create the file resource file META-INF/services/com.couchbase.cblite.storage.SQLiteStorageEngine
2. Add a single line at the top of the file specifying the fully-qualified binary name of concrete Storage Engine class.

# Write and/or Register a JSON Collator

A collator is required for sorting View indexes by key in the ordering defined by CouchDB.  The standard Storage Engine that we use with our Android build ships with a native collator.  This is written specifically for Android and its specific flavor of SQLite.  Storage Engines will need to implement and register a collator for their specific platform.

You can look at the following files for some direction:

1. [AndroidSQLiteStorageEngine.java](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/AndroidSQLiteStorageEngine.java) and its use of TDCollateJSON.registerCustomCollators
2. [TDCollateJSON.java](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/touchdb/TDCollateJSON.java)
3. [com_couchbase_touchdb_TDCollateJSON.cpp](/couchbase/couchbase-lite-android-core/blob/master/jni/com_couchbase_touchdb_TDCollateJSON.cpp)

# Deploy

When you run with the custom Storage Engine class, JSON Collator, and a properly configured META-INF/services/com.couchbase.cblite.storage.SQLiteStorageEngine file included on the classpath Couchbase Lite will use this Storage Engine for all data storage.