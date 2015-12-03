## Pre-requisites

1. Your project should build under Android Studio / Gradle
1. Make sure your `gradle/wrapper/gradle-wrapper.properties` file has `distributionUrl=http\://services.gradle.org/distributions/gradle-1.11-all.zip` (use **1.11** - other versions may not work)  

## Steps

1. $ cd `<project_root>`
1. $ mkdir libraries
1. $ git submodule add https://github.com/couchbase/couchbase-lite-android.git libraries/couchbase-lite-android
1. $ git submodule add https://github.com/couchbase/couchbase-lite-java-core.git libraries/couchbase-lite-java-core
1. $ git submodule add https://github.com/couchbaselabs/couchbase-lite-java-forestdb.git libraries/couchbase-lite-java-forestdb
1. $ git submodule add https://github.com/couchbase/couchbase-lite-java-native.git libraries/couchbase-lite-java-native
1. Edit settings.gradle to add `':libraries:couchbase-lite-android', ':libraries:couchbase-lite-java-core',        ':libraries:couchbase-lite-java-forestdb', ':libraries:couchbase-lite-java-native:sqlite-system', ':libraries:couchbase-lite-java-native:sqlite', ':libraries:couchbase-lite-java-native:sqlcipher'`
1. Open `<project_root>/app/build.gradle` and add:

```
compile project(':libraries:couchbase-lite-android')
compile project(':libraries:couchbase-lite-java-core')
compile project(':libraries:couchbase-lite-java-forestdb')
``` 
1. Run Tools / Android / Sync Project with Gradle files

## Example

See [this commit](https://github.com/tleyden/office-radar-android/commit/2e1b361e045148d874f823f1124ffe7d6271f2d6) from the office-radar-android sample project.