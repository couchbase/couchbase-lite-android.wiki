The following are instructions on how to create an app from scratch which depends on Couchbase Lite.  If you just want to play with a demonstration app, you can download and run [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android).  

## Decide which way to include Couchbase Lite

There are two ways to use Couchbase Lite in your project:

* Maven artifacts
* Direct code dependency

Using Maven artifacts can be easier to get up and running quickly, however it is not as easy to debug or hack on Couchbase Lite, or pull the latest code from the master branch.  

Both methods are described below. There is a [screencast](http://www.youtube.com/watch?v=nfrBZ3KpHzo) available which walks through creating a project with direct code dependency.  Warning: the screencast is slightly out of date.

## Common steps 

- Open Android Studio, and in the "Welcome to Android Studio" screen, choose "New Project..".  Set the module name, package name, and project location to whatever makes sense for you.

- Find the `build.gradle` file: if you named your project module as MyProject, you should see a directory called MyProject and a non-empty `build.gradle` file.  If your build.gradle file is empty, you are looking at the wrong one.

- Add the repositories section to your build.gradle file so that it can resolve dependencies through Maven Central and the Couchbase Maven repo.

```java
repositories {
    mavenCentral()
    maven {
        url "http://maven.hq.couchbase.com/nexus/content/repositories/releases/"
    }
}
```

- Download [td_collator_so.jar](http://cl.ly/Pr1r/td_collator_so.jar) into your `libs` directory.  Example: 

```bash
$ cd $YourProjectName/libs
$ wget http://cl.ly/Pr1r/td_collator_so.jar
```

- Use the following dependencies to the top-level of the `build.gradle file` (not under the buildscript section). If you have existing dependencies, then merge them in (except for the android support library, which should be replaced by the one below)

```groovy
dependencies {
    ...
    compile fileTree(dir: 'libs', include: 'td_collator_so.jar')  // hack to add .so objects (bit.ly/17pUlJ1)
}
```

## Creating a new application using direct code dependency

*Note*: You only need to follow these steps if you are depending directly on the couchbase-lite code.  If you are using Maven artifacts, you can skip these steps and skip straight to *Common steps, continued*

* `cd MyProject` 

* `cd ..` followed by `git clone https://github.com/couchbase/couchbase-lite-android.git` to get the Couchbase-Lite code in the place expected by CouchChat.  Your directory structure should look like this:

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

* `cd` back into YourProject

* Edit settings.gradle:

```groovy
include ':MyProject', ':CBLite', ':CBLiteEktorp'
project(':CBLite').projectDir = new File(settingsDir, '../couchbase-lite-android/CouchbaseLiteProject/CBLite')
project(':CBLiteEktorp').projectDir = new File(settingsDir, '../couchbase-lite-android/CouchbaseLiteProject/CBLiteEktorp')
```

* Open the MyProject/MyProject/build.gradle file and set your dependencies to:

```groovy
dependencies {
    compile 'com.android.support:support-v4:13.0.0'
    compile project(':CBLite')
    compile project(':CBLiteEktorp')
}
```

- Follow the steps under **Common steps, continued** below

- Follow the steps in the [[Enable browsing debugging Couchbase Lite source code via Android Studio]]

## Creating a new application using Maven artifacts

*Note*: either follow these steps, or follow the steps under **Creating a new application using direct code dependency**, but *do not do both*.

- Download [td_collator_so.jar](http://cl.ly/Pr1r/td_collator_so.jar) into your `libs` directory.  Example: 

```bash
$ cd $YourProjectName/libs
$ wget http://cl.ly/Pr1r/td_collator_so.jar
```

- Use the following dependencies to the top-level of the `build.gradle file` (not under the buildscript section). If you have existing dependencies, then merge them in (except for the android support library, which should be replaced by the one below)

```groovy
dependencies {
    compile 'com.android.support:support-v4:13.0.0'
    compile fileTree(dir: 'libs', include: 'td_collator_so.jar')  // hack to add .so objects (bit.ly/17pUlJ1)
    compile 'com.couchbase.cblite:CBLite:0.7'
    compile 'com.couchbase.cblite:CBLiteEktorp:0.7.2'
}
```

- Follow the steps under **Common steps, continued** below


## Common steps, continued

- Run `$./gradlew clean && ./gradlew build` to make sure the code builds

- Restart Android Studio so that it knows about the new dependencies and things like autocomplete work.

- Add the following code snippet to your `onCreate` method:

```java
String filesDir = getFilesDir().getAbsolutePath();
try {
    CBLServer server = new CBLServer(filesDir);
    server.getDatabaseNamed("hello-cblite");
} catch (IOException e) {
    Log.e("MainActivity", "Error starting TDServer", e);
}
Log.d("MainActivity", "Got this far, woohoo!");        
```

- Run the app via the Android Studio UI by hitting the "play" button.

- You should see "Got this far, woohoo!" somewhere in the logcat, and the app should not crash.

- That's it!  You are ready to start writing your first Couchbase-Lite app.  See [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android) for an example application which may also help.