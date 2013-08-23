# Creating a new application using direct code dependency

This guide is for developers who need to debug or hack on Couchbase Lite.

## Add submodules

Get into the right directory:

```
$ cd MyProject (note: this directory must contain the settings.gradle file)
```

Add required submodules:

```
$ git submodule add https://github.com/couchbase/couchbase-lite-android-core.git CBLite
```

Add any optional submodules you need:

```
$ git submodule add https://github.com/couchbase/couchbase-lite-android-listener.git CBLiteListener

$ git submodule add https://github.com/couchbase/couchbase-lite-android-javascript.git CBLiteJavascript

$ git submodule add https://github.com/couchbaselabs/couchbase-lite-android-ektorp.git CBLiteEktorp
```

You may need to do some extra steps to tell Android Studio about these new modules.

## Update settings.gradle

Edit settings.gradle as follows:

```groovy
include ':MyProject', ':CBLite'
```

_Note_: if you included optional submodules, include those as well.


## Update build.gradle

* Open the MyProject/MyProject/build.gradle file and set your dependencies to:

```groovy
dependencies {
    ... existing stuff ...
    compile project(':CBLite')
}
```
_Note_: if you included optional submodules, include those as well.


