## Pre-requisites

1. Your project should build under Android Studio / Gradle
1. Make sure your `gradle/wrapper/gradle-wrapper.properties` file has `distributionUrl=http\://services.gradle.org/distributions/gradle-1.11-all.zip` (use **1.11** - other versions may not work)  

## Steps
1) Set submodules
```
cd <project_root>
mkdir -p libraries
git submodule add https://github.com/couchbase/couchbase-lite-android.git libraries/couchbase-lite-android
git submodule add https://github.com/couchbase/couchbase-lite-java-core.git libraries/couchbase-lite-java-core
git submodule add https://github.com/couchbaselabs/couchbase-lite-java-forestdb.git libraries/couchbase-lite-java-forestdb
git submodule add https://github.com/couchbase/couchbase-lite-java-native.git libraries/couchbase-lite-java-native
git submodule update --init --recursive
```
2) Edit settings.gradle to add 
```
        ':libraries:couchbase-lite-android',
        ':libraries:couchbase-lite-java-core',
        ':libraries:couchbase-lite-java-forestdb',
        ':libraries:couchbase-lite-java-native:sqlite-default',
        ':libraries:couchbase-lite-java-native:sqlite-custom',
        ':libraries:couchbase-lite-java-native:sqlcipher'
```
3) Open `<project_root>/app/build.gradle` and add:
```
    compile project(':libraries:couchbase-lite-android')
    compile project(':libraries:couchbase-lite-java-core')
    compile project(':libraries:couchbase-lite-java-native:sqlite-default')
    //compile project(':libraries:couchbase-lite-java-forestdb') // if you plan to use forestdb as store, please remove "//" and comment out previous line
``` 
4) Run Tools / Android / Sync Project with Gradle files

## Example

See [this commit](https://github.com/tleyden/office-radar-android/commit/2e1b361e045148d874f823f1124ffe7d6271f2d6) from the office-radar-android sample project.