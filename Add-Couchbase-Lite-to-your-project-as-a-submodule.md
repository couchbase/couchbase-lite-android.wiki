## When to use submodules

- Easier debugging: with the release version, you can step through the code with breakpoints. But if you'd like to modify the code then you will need to build from source and this guide explains how.
- Provide a fix/latest release: the [android-liteserv](https://github.com/couchbase/couchbase-lite-android-liteserv) repo is a practical Android application that includes the different components (Storage Types and Listener). By default, [build.gradle](https://github.com/couchbase/couchbase-lite-android-liteserv/blob/master/couchbase-lite-android-liteserv/build.gradle#L34-L37) pulls the specified version from the Couchbase Maven repo. The latest builds can be found on the [CI Server](http://latestbuilds.hq.couchbase.com/couchbase-lite-android/) and you can simply replace the version number. If the version you're after isn't available on the CI server, then you should build from source using submodules and this guide explains how.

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
4) Open `<project_root>/app/build.gradle` and add in `android{}`:
```
    // workaround for "duplicate files during packaging of APK" issue
    // see https://groups.google.com/d/msg/adt-dev/bl5Rc4Szpzg/wC8cylTWuIEJ
    packagingOptions {
        exclude 'META-INF/ASL2.0'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/NOTICE'
    }
```
5) Run Tools / Android / Sync Project with Gradle files

**Note about Android NDK**

When building the project, you may receive the following error message in the Android Studio console:
```
A problem occurred starting process 'command 'null/ndk-build''
```
To fix it, you must ensure that:
- NDK Android is installed (see [instructions](http://developer.android.com/ndk/guides/setup.html))
- In `local.properties` of the project, specify the path to the NDK libraries (for example `ndk.dir=/Users/johndoe/android-ndk-r10e`)

## Example

See [this commit](https://github.com/tleyden/office-radar-android/commit/2e1b361e045148d874f823f1124ffe7d6271f2d6) from the office-radar-android sample project.