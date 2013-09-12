The following are instructions on how to create an app from scratch which depends on Couchbase Lite.  

If you just want to play with a demonstration app, you can download and run [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android).  


## Prerequisites

* [Download Android Studio](http://developer.android.com/sdk/installing/studio.html) 

* Under Tools / Android / Android SDK Manager install the following:

 * Android 4.2.2 (API 17) SDK Platform
 * Android SDK Tools
 * Android SDK Platform-tools
 * Android SDK Build-tools
 * Extras/Google Repository 
 * Extras/Android Support Repository

## Create project 

- Open Android Studio, and in the "Welcome to Android Studio" screen, choose "New Project..".  Set the module name, package name, and project location to whatever makes sense for you. The API level should be Android 3.0 Honeycomb (API level 11) or above.

## Add Couchbase-Lite dependencies 

- Open the `build.gradle` file.  (_note:_ if you named your project module as MyProject, you should see a directory called MyProject and a non-empty `build.gradle` file.  If your build.gradle file is empty, you are looking at the wrong one.)

- Add the repositories section to your build.gradle file so that it can resolve dependencies through Maven Central and the Couchbase Maven repo.

```java
repositories {
    mavenCentral()
    maven {
        url "http://files.couchbase.com/maven2/"
    }
    mavenLocal()
}
```

- Create a libs directory in the `MyProject/MyProject` directory if it does not already exist. Example: 

```bash
$ cd MyProject/MyProject
$ mkdir libs
```

- Download [td_collator_so.jar](http://cl.ly/Pr1r/td_collator_so.jar) into the newly created `libs` directory.  

```bash
$ cd libs
$ wget http://cl.ly/Pr1r/td_collator_so.jar
or
$ curl -OL http://cl.ly/Pr1r/td_collator_so.jar
```

- Use the following dependencies to the top-level of the `build.gradle` file (not under the buildscript section).

```groovy
dependencies {
    ...
    compile fileTree(dir: 'libs', include: 'td_collator_so.jar')  // hack to add .so objects (bit.ly/17pUlJ1)
    compile 'com.couchbase.cblite:CBLite:1.0.0-beta'

}
```

Make sure that your dependency on the Android Support library looks like this:

```
    compile 'com.android.support:support-v4:13.0.+'
```

If not, change it to that.  (Note: since these instructions were written, a new version of the support library has been released - com.android.support:support-v4:18.0.0 - and that is known to work as well)

## Advanced users: Alternate ways of including dependencies (optional)

If you are a "casual user" and just starting to play with Couchbase Lite, *skip this section*.

Here are a few alternate ways of including the Couchbase Lite dependencies in your project:

* [Direct code dependency](Direct Code Dependency) - if you need to debug/hack Couchbase Lite
* [Direct Jar dependency](Direct Jar Dependency) - if you cannot use the Maven artifacts for some reason

## Build the empty project via command line (optional)

- Run `$./gradlew clean && ./gradlew build` to make sure the code builds

## Add code and verify that it works

- Add the following code snippet to your `onCreate` method in `MainActivity.java`:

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

- After pasting the code, Android Studio should prompt you to import new classes via Option-Enter.

- Run the app via the Android Studio UI by hitting the "play" button.

- You should see "Got this far, woohoo!" somewhere in the logcat, and the app should not crash.

- That's it!  You are ready to start writing your first Couchbase-Lite app. 