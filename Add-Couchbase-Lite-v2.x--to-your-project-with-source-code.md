
## Steps

1) Clone couchbase-lite-android
```
cd <project_root>
mkdir -p libs
cd libs
git clone https://github.com/couchbase/couchbase-lite-android.git
cd couchbase-lite-android/
git checkout feature/2.0
git submodule update --init --recursive
```

2) Open settings.gradle (<project_root>/settings.gradle) and add 
```
':libs:couchbase-lite-android:android:CouchbaseLite'
```

3) Edit top level build file= `<project_root>/build.gradle` and add:
```
classpath 'com.jfrog.bintray.gradle:gradle-bintray-plugin:1.7.3'
```
Note: This is just to avoid the build error. So you could remove `bintrary` related settings from module level build file.

4) Edit module level build file `<project_root>/app/build.gradle` and add:
```
compile project(':libs:couchbase-lite-android:android:CouchbaseLite')
```

5) Run Tools / Android / Sync Project with Gradle files

**Note about Android NDK**

When building the project, you may receive the following error message in the Android Studio console:
```
A problem occurred starting process 'command 'null/ndk-build''
```
To fix it, you must ensure that:
- NDK Android is installed (see [instructions](http://developer.android.com/ndk/guides/setup.html))
- In `local.properties` of the project, specify the path to the NDK libraries (for example `ndk.dir=/Users/hideki/java/android-ndk-r14b`)
