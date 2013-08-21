
## Creating a new application using direct code dependency

* `cd MyProject` 

* `cd ..` to get to the parent directory of the *top level MyProject*

* `git clone https://github.com/couchbase/couchbase-lite-android.git` to get the Couchbase-Lite code in the place expected by CouchChat.  

Your directory structure on the filesystem should look like this:

```ascii
.
|-- MyProject
|   |-- MyProject
|   |   |-- build.gradle
|   |   |-- libs
|   |   `-- ...
|   |-- README.md
|   |-- build.gradle
|   |-- gradle
|   |-- gradlew
|   `-- settings.gradle
`-- couchbase-lite-android
    |-- CouchbaseLiteProject
    |   |-- CBLite
    |   |-- ...
    `-- README.md
```

* `cd` back into MyProject

* Edit settings.gradle:

```groovy
include ':MyProject', ':CBLite'
project(':CBLite').projectDir = new File(settingsDir, '../couchbase-lite-android/CouchbaseLiteProject/CBLite')
```

* Open the MyProject/MyProject/build.gradle file and set your dependencies to:

```groovy
dependencies {
    ... existing stuff ...
    compile project(':CBLite')
}
```

- Follow the steps under **Common steps, continued** below

- Follow the steps in the [[Enable browsing debugging Couchbase Lite source code via Android Studio]]

