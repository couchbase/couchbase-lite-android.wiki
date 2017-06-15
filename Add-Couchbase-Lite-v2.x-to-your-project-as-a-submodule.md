
## Steps

1) Set submodules
```
cd <project_root>
mkdir -p libs
git submodule add https://github.com/couchbase/couchbase-lite-android.git libs/couchbase-lite-android
cd libs/couchbase-lite-android/
git checkout feature/2.0
git pull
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