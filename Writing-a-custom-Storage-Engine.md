The Java version of Couchbase Lite allows plugging in a custom Storage Engine.  This is done as follows:

# Implement the Storage Engine

1. Implement the [SQLiteStorageEngine](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/SQLiteStorageEngine.java) interface.
2. Implement the results [Cursor](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/Cursor.java) interface to be used by the Storage Engine.

# Register the Storage Engine

Custom Storage Engines are loaded using [java.util.ServiceLoader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html) and are register as follows:

1. Create the resource file META-INF/services/com.couchbase.cblite.storage.SQLiteStorageEngine
2. Add a single line inside the file specifying the fully-qualified binary name of concrete Storage Engine class.

# Write and/or Register a JSON Collator

A collator is required for sorting View indexes by key in the ordering defined by CouchDB.  The standard Storage Engine that we use with our Android build ships with a native collator.  This is written specifically for Android and its specific flavor of SQLite.  Storage Engines will need to implement and register a collator for their specific platform.

You can look at the following files for some direction:

1. [AndroidSQLiteStorageEngine.java](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/cblite/storage/AndroidSQLiteStorageEngine.java) and its use of TDCollateJSON.registerCustomCollators
2. [TDCollateJSON.java](/couchbase/couchbase-lite-android-core/blob/master/src/main/java/com/couchbase/touchdb/TDCollateJSON.java)
3. [com_couchbase_touchdb_TDCollateJSON.cpp](/couchbase/couchbase-lite-android-core/blob/master/jni/com_couchbase_touchdb_TDCollateJSON.cpp)

# Deploy

When you run with the custom Storage Engine class, JSON Collator, and a properly configured META-INF/services/com.couchbase.cblite.storage.SQLiteStorageEngine file included on the classpath, Couchbase Lite will use this Storage Engine for all data storage.

# Example Storage Engine

```java
package my.custom.storage;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;

import com.couchbase.cblite.util.Log;

public class XerialSQLiteStorageEngine implements SQLiteStorageEngine {
    public static final String TAG = "StorageEngine";
    
    private static final String[] CONFLICT_VALUES = new String[]
            {"", " OR ROLLBACK ", " OR ABORT ", " OR FAIL ", " OR IGNORE ", " OR REPLACE "};

    private Connection database;
    private boolean transactionSuccessful = false;
    
    @Override
    public boolean open(String path) {
        if(database != null || isOpen()) {
            return true;
        }
        
        Throwable error = null;
        try {
            Class.forName("org.sqlite.JDBC");
            
            database = DriverManager.getConnection("jdbc:sqlite:" + path);
        } catch(ClassNotFoundException e) {
            error = e;
        } catch (java.sql.SQLException e) {
            error = e;
        }
        
        if (error != null) {
            Log.e(TAG, "Error opening", error);

            if (database != null) {
                try {
                    database.close();
                } catch (java.sql.SQLException e) {
                    Log.e(TAG, "Error closing", e);
                }
            }

            return false;
        }

        return isOpen();
    }

    @Override
    public int getVersion() {
        ResultSet recordSet = null;
        Statement statement = null;
        
        try {
            statement = database.createStatement();
            recordSet = statement.executeQuery("PRAGMA user_version;");
            
            if(recordSet.next())
            {
                return recordSet.getInt(1);
            }
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error getting version", e);
        } finally {
            if (recordSet != null) {
                try {
                    recordSet.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing record set", e);
                }
            }
            
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
        
        return 0;
    }
    
    @Override
    public void setVersion(int version) {
        execSQL("PRAGMA user_version = " + version);
    }

    @Override
    public boolean isOpen() {
        return (database != null ? true : false);
    }

    @Override
    public void beginTransaction() {
        try {
            execSQL("BEGIN");
        } catch(SQLException e) {
            Log.e(TAG, "Error beginning transaction", e);
        }
    }

    @Override
    public void endTransaction() {
        try {
            if (transactionSuccessful) {
                execSQL("COMMIT");
            } else {
                execSQL("ROLLBACK");
            }
        } catch(SQLException e) {
            Log.e(TAG, "Error ending transaction", e);
        } finally {
            transactionSuccessful = false;
        }
    }

    @Override
    public void setTransactionSuccessful() {
        transactionSuccessful = true;
    }

    @Override
    public void execSQL(String sql) throws SQLException {
        Statement statement = null;
        
        try {
            statement = database.createStatement();
            statement.execute(sql);
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error executing sql", e);
        } finally {
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
    }

    @Override
    public void execSQL(String sql, Object[] bindArgs) throws SQLException {
        PreparedStatement statement = null;
        
        try {
            statement = database.prepareStatement(sql);
            _setBindArgs(statement, bindArgs);
            
            statement.execute(sql);
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error executing sql", e);
        } finally {
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
    }

    @Override
    public Cursor rawQuery(String sql, String[] selectionArgs) {
        try {
            PreparedStatement statement = database.prepareStatement(sql);
            _setBindArgs(statement, selectionArgs);
            
            // NOTE: Don't close the statement or the Cursor will not be able to move.
            return new ResultSetCursor(statement.executeQuery());
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error executing raw query", e);
            
            return null;
        }
    }

    @Override
    public long insert(String table, String nullColumnHack, ContentValues values) {
        try {
            return insertWithOnConflict(table, nullColumnHack, values, CONFLICT_NONE);
        } catch (SQLException e) {
            Log.e(TAG, "Error inserting " + values, e);
            return -1;
        }
    }

    // COPY: Partially copied from android.database.sqlite.SQLiteDatabase
    @Override
    public long insertWithOnConflict(String table, String nullColumnHack, ContentValues initialValues, int conflictAlgorithm) {
        StringBuilder sql = new StringBuilder();
        sql.append("INSERT");
        sql.append(CONFLICT_VALUES[conflictAlgorithm]);
        sql.append(" INTO ");
        sql.append(table);
        sql.append('(');

        Object[] bindArgs = null;
        int size = (initialValues != null && initialValues.size() > 0 ? initialValues.size() : 0);
        
        if (size > 0) {
            bindArgs = new Object[size];
            int i = 0;
            for (String colName : initialValues.keySet()) {
                sql.append((i > 0) ? "," : "");
                sql.append(colName);
                bindArgs[i++] = initialValues.get(colName);
            }
            sql.append(')');
            sql.append(" VALUES (");
            for (i = 0; i < size; i++) {
                sql.append((i > 0) ? ",?" : "?");
            }
        } else {
            sql.append(nullColumnHack + ") VALUES (NULL");
        }
        sql.append(')');
        
        PreparedStatement statement = null;
        try {
            statement = database.prepareStatement(sql.toString(), Statement.RETURN_GENERATED_KEYS);
            _setBindArgs(statement, bindArgs);
            statement.executeUpdate();
            
            ResultSet generatedKeys = statement.getGeneratedKeys();
            long lastInsertedRowId = -1;
            while (generatedKeys.next()) {
                lastInsertedRowId = generatedKeys.getLong(1);
            }
            
            return lastInsertedRowId;
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error inserting", e);
            return -1;
        } finally {
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
    }

    @Override
    public int update(String table, ContentValues values, String whereClause, String[] whereArgs) {
        return _updateWithOnConflict(table, values, whereClause, whereArgs, CONFLICT_NONE);
    }

    // COPY: Partially copied from android.database.sqlite.SQLiteDatabase
    private int _updateWithOnConflict(String table, ContentValues values, String whereClause, String[] whereArgs, int conflictAlgorithm) {
        if (values == null || values.size() == 0) {
            throw new IllegalArgumentException("Empty values");
        }

        StringBuilder sql = new StringBuilder(120);
        sql.append("UPDATE ");
        sql.append(CONFLICT_VALUES[conflictAlgorithm]);
        sql.append(table);
        sql.append(" SET ");

        // move all bind args to one array
        int setValuesSize = values.size();
        int bindArgsSize = (whereArgs == null) ? setValuesSize : (setValuesSize + whereArgs.length);
        Object[] bindArgs = new Object[bindArgsSize];
        int i = 0;
        for (String colName : values.keySet()) {
            sql.append((i > 0) ? "," : "");
            sql.append(colName);
            bindArgs[i++] = values.get(colName);
            sql.append("=?");
        }
        if (whereArgs != null) {
            for (i = setValuesSize; i < bindArgsSize; i++) {
                bindArgs[i] = whereArgs[i - setValuesSize];
            }
        }
        if (whereClause != null && whereClause.length() > 0) {
            sql.append(" WHERE ");
            sql.append(whereClause);
        }
        
        PreparedStatement statement = null;
        try {
            statement = database.prepareStatement(sql.toString());
            _setBindArgs(statement, bindArgs);
            
            return statement.executeUpdate();
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error doing update", e);
            return -1;
        } finally {
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
    }

    // COPY: Partially copied from android.database.sqlite.SQLiteDatabase
    @Override
    public int delete(String table, String whereClause, String[] whereArgs) {
        StringBuilder sql = new StringBuilder(120);
        sql.append("DELETE FROM " + table);
        
        if (whereClause != null && whereClause.length() > 0) {
            sql.append(" WHERE ");
            sql.append(whereClause);
        }
        
        PreparedStatement statement = null;
        try {
            statement = database.prepareStatement(sql.toString());
            _setBindArgs(statement, whereArgs);
            
            return statement.executeUpdate();
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error deleting", e);
            return -1;
        } finally {
            if (statement != null) {
                try {
                    statement.close();
                } catch (java.sql.SQLException e) {
                    Log.w(TAG, "Error closing statement", e);
                }
            }
        }
    }

    @Override
    public void close() {
        try {
            database.close();
        } catch (java.sql.SQLException e) {
            Log.e(TAG, "Error closing", e);
        } finally {
            database = null;
        }
    }

    private void _setBindArgs(PreparedStatement statement, Object[] bindArgs) throws java.sql.SQLException {
        if (bindArgs != null) {
            for (int i=0; i<bindArgs.length; i++) {
                Object bindArg = bindArgs[i];
                
                if (bindArg == null) {
                    statement.setString(i+1, (String)bindArg);
                } else if (bindArg instanceof String) {
                    statement.setString(i+1, (String)bindArg);
                } else if (bindArg instanceof Integer) {
                    statement.setInt(i+1, (Integer)bindArg);
                } else if (bindArg instanceof Long) {
                    statement.setLong(i+1, (Long)bindArg);
                } else if (bindArg instanceof Boolean) {
                    statement.setBoolean(i+1, (Boolean)bindArg);
                } else if (bindArg instanceof byte[]) {
                    statement.setBytes(i+1, (byte[])bindArg);
                }
            }
        }
    }

    private class ResultSetCursor implements Cursor {
        private ResultSet resultSet;

        public ResultSetCursor(ResultSet resultSet) {
            this.resultSet = resultSet;
        }

        @Override
        public boolean moveToNext() {
            try {
                return resultSet.next();
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error moving to next", e);
                return false;
            }
        }

        @Override
        public boolean isAfterLast() {
            try {
                return resultSet.isAfterLast();
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error getting is after last", e);
                return false;
            }
        }

        @Override
        public String getString(int columnIndex) {
            try {
                return resultSet.getString(columnIndex+1);
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error getting string at column index " + columnIndex, e);
                return null;
            }
        }

        @Override
        public int getInt(int columnIndex) {
            try {
                return resultSet.getInt(columnIndex+1);
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error getting int at column index " + columnIndex, e);
                return 0;
            }
        }

        @Override
        public long getLong(int columnIndex) {
            try {
                return resultSet.getLong(columnIndex+1);
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error getting long at column index " + columnIndex, e);
                return 0;
            }
        }

        @Override
        public byte[] getBlob(int columnIndex) {
            try {
                return resultSet.getBytes(columnIndex+1);
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error getting bytes at column index " + columnIndex, e);
                return null;
            }
        }

        @Override
        public void close() {
            try {
                resultSet.close();
            } catch (java.sql.SQLException e) {
                Log.e(TAG, "Error closing cursor", e);
            }
            
            resultSet = null;
        }
    }
}
```