
These instructions describe how to include the Couchbase Lite dependencies via the Zip Archive distribution file, which contains all Couchbase Lite jars and dependent jars.

This approach may be useful for developers who are unable to use the Maven artifacts or include the code directly.

## Download zip archive

* Download the [1.0.0-beta release zip archive](http://qa.hq.northscale.net/job/build_cblite_android-artifacts/lastSuccessfulBuild/artifact/couchbase-lite-android/CouchbaseLiteProject/zip_release_archive.zip).

* Extract to libs directory.  (you should have a file MyProject/MyProject/libs/CBLite-1.0.0-beta.jar)

## Modify build.gradle file

Modify your `build.gradle` file to include all jars in the libs directory.

**Before**

```bash
dependencies {
    ...
    compile fileTree(dir: 'libs', include: 'td_collator_so.jar')  
}
```

**After**

```bash
dependencies {
    ...
    compile fileTree(dir: 'libs', include: '*.jar')
}
```

## Continue with Gettting Started guide 

At this point you should be able to continue with the rest of the steps in the [[Getting Started]] guide.
