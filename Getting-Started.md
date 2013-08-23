The following are instructions on how to create an app from scratch which depends on Couchbase Lite.  If you just want to play with a demonstration app, you can download and run [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android).  

There is a [screencast](http://www.youtube.com/watch?v=nfrBZ3KpHzo) available which walks through creating a project with direct code dependency.  Warning: the screencast is slightly out of date.

## Prerequisites

* [Download Android Studio](http://developer.android.com/sdk/installing/studio.html) 

* Under Tools / Android / Android SDK Manager and install "Extras/Google Repository" and "Extras/Android Support Repository" (future versions of Android Studio may make this step unnecessary)

## Create project 

- Open Android Studio, and in the "Welcome to Android Studio" screen, choose "New Project..".  Set the module name, package name, and project location to whatever makes sense for you. The API level should be Android 3.0 Honeycomb (API level 11) or above.

- Find the `build.gradle` file: if you name your application HelloWorld and set the project location as "/path/to/HelloWorldProject" your build.gradle file will be in /path/to/HelloWorldProject/HelloWorld. The build.gradle file should be non-empty. If your build.gradle file is empty, you are looking at the wrong one.

- Add the repositories section to your build.gradle file so that it can resolve dependencies through Maven Central and the Couchbase Maven repo.

```java
repositories {
    mavenCentral()
    maven {
        url "http://maven.hq.couchbase.com/nexus/content/repositories/releases/"
    }
}
```

**How do I find this directory? On my machine it was at `cd /Users/jchris/AndroidStudioProjects/YayAppProject `**

- Download [td_collator_so.jar](http://cl.ly/Pr1r/td_collator_so.jar) into your `libs` directory.  Example: 

```bash
$ mkdir libs
$ cd $YourProjectName/libs
$ wget http://cl.ly/Pr1r/td_collator_so.jar
or
$ curl -OL http://cl.ly/Pr1r/td_collator_so.jar
```

- Use the following dependencies to the top-level of the `build.gradle` file (not under the buildscript section). If you have existing dependencies, then merge them in (except for the android support library, which should be replaced by the one below)

```groovy
dependencies {
    ...
    compile fileTree(dir: 'libs', include: 'td_collator_so.jar')  // hack to add .so objects (bit.ly/17pUlJ1)
}
```

## Add Couchbase-Lite dependencies 

- Use the following dependencies to the top-level of the `build.gradle file` (not under the buildscript section). If you have existing dependencies, then merge them in (except for the android support library, which should be replaced by the one below)

```groovy
dependencies {
    ... existing stuff...
    compile 'com.couchbase.cblite:CBLite:0.7'
}
```

Note: While using Maven artifacts can be easier to get up and running quickly, it is not as easy to debug or hack on Couchbase Lite, or pull the latest code from the master branch.  If you plan on hacking on Couchbase Lite, you can instead include the dependencies via [Direct code dependency](Direct Code Dependency).

## Build the empty project

- Run `$./gradlew clean && ./gradlew build` to make sure the code builds

- Restart Android Studio so that it knows about the new dependencies and things like autocomplete work.

## Add code and build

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

- Run the app via the Android Studio UI by hitting the "play" button.

- You should see "Got this far, woohoo!" somewhere in the logcat, and the app should not crash.

- That's it!  You are ready to start writing your first Couchbase-Lite app.  See [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android) for an example application which may also help.