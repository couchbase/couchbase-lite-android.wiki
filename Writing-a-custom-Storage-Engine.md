The Java version of Couchbase Lite allows plugging in a custom Storage Engine.  This is done as follows:

# Implement the Storage Engine
1. Implement the [SQLiteStorageEngine](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/SQLiteStorageEngine.java) interface
2. Implement the results [Cursor](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/Cursor.java) interface to be used by the Storage Engine

# Register the Storage Engine

Custom Storage Engines are loaded using [java.util.ServiceLoader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html) and are register as follows:

1. Create the file META-INF/services/SQLiteStorageEngine
2. 