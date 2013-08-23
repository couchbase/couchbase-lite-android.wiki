This guide is for developers who need to debug or hack on Couchbase Lite.  It documents how to include the Couchbase Lite code directly in a project, rather than using the Maven artifact dependencies.

## Add submodules

Get into the right directory:

```bash
$ cd MyProject 
```

(_Note:_ this is the *parent* MyProject directory and it must contain the settings.gradle file)

Add required submodules:

```bash
$ git submodule add https://github.com/couchbase/couchbase-lite-android-core.git CBLite
```

Add any optional submodules you need:

```bash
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

