## Demo Applications

* [HelloCBLite.zip](http://cl.ly/1u2H0f2V2X1s/download/HelloCBLiteProject.zip) - this was created using the instructions below 

* [GrocerySync-Android](https://github.com/couchbaselabs/GrocerySync-Android)

## Using Couchbase Lite in your own application

- Create a new Android Studio project

- Edit the build.gradle file to update the gradle dependency to be `classpath 'com.android.tools.build:gradle:0.4.2'`, since by default it might be an older version, and things will be broken.  If your build.gradle file is empty, you probably need to look in the subdirectory.

- Add the repositories section to your build.gradle file so that it can resolve dependencies through Maven Central and the Couchbase Maven repo.

```
repositories {
    mavenCentral()
    maven {
        url "http://maven.hq.couchbase.com:8081/nexus/content/repositories/releases/"
    }
}
```

- Use the following dependencies. If you have existing dependencies, then merge them in (except for the android support library, which should be replaced by the one below)

```
dependencies {

    compile 'com.android.support:support-v4:13.0.0'

    compile 'com.couchbase.cblite:CBLite:0.7'
    compile 'com.couchbase.cblite:CBLiteEktorp:0.7'

}
```

- Unzip the [native-libs.zip](http://cl.ly/3C1k2x2J0W2I/download/native-libs.zip) so that there is a native-libs directory which is a sibling to the src and libs directories.  This is required because Android Studio does not yet have NDK support, and Couchbase Lite requires a few .so objects.

- Add the following snippet to the end of your build.gradle file. This is another workaround needed due to the fact that Android Studio does not yet have NDK support.

```
task copyNativeLibs(type: Copy) {
    from(new File(project(':GrocerySync-Android').getProjectDir(), 'native-libs')) { include '**/*.so' }
    into new File(buildDir, 'native-libs')
}

tasks.withType(Compile) { compileTask -> compileTask.dependsOn copyNativeLibs }

clean.dependsOn 'cleanCopyNativeLibs'

tasks.withType(com.android.build.gradle.tasks.PackageApplication) { pkgTask ->
    pkgTask.jniDir new File(buildDir, 'native-libs')
}
```

- In the above snippet, you will need to replace `:GrocerySync-Android` with the name of your project.

- Run `$./gradlew clean && ./gradlew build` to make sure the code builds

- Restart Android Studio so that it knows about the new dependencies and things like autocomplete work.

- Add the following code snippet to your `onCreate` method:

```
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

- That's it!  You are ready to start writing your first Couchbase-Lite app.  See [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android) for a more thorough example.

