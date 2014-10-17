## Pre-requisites

1. Your project should build under Android Studio / Gradle
1. Make sure your `gradle/wrapper/gradle-wrapper.properties` file has `distributionUrl=http\://services.gradle.org/distributions/gradle-1.11-all.zip` (use **1.11** - other versions may not work)  

## Steps

1. $ cd `<project_root>`
1. $ mkdir libraries
1. $ git submodule add https://github.com/couchbase/couchbase-lite-android.git libraries/couchbase-lite-android
1. $ git submodule add https://github.com/couchbase/couchbase-lite-java-core.git libraries/couchbase-lite-java-core
1. Edit settings.gradle to add `':libraries:couchbase-lite-android', ':libraries:couchbase-lite-java-core'`
