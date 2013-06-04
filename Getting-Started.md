## Demo Application

The best place to get started is by looking at the [Android version of the GrocerySync application](https://github.com/couchbaselabs/GrocerySync-Android).  

## Using Couchbase Lite in your own application

- Create a new Android Studio project

- Update the gradle dependency to be `classpath 'com.android.tools.build:gradle:0.4.2'`, since by default it might be an older version, and things will be broken.

- Add the repositories section to your build.gradle file so that it can resolve dependencies through Maven Central and the Couchbase Maven repo.  (NOTE: macbuild.local will be replaced with a public URL, stay tuned).  If you have existing repositories, then merge these together.

```
repositories {
    mavenCentral()
    maven {
        url "http://macbuild.local:8081/nexus/content/repositories/releases/"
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

- That's it!  You are ready to start writing your first Couchbase-Lite app.  See [GrocerySync](https://github.com/couchbaselabs/GrocerySync-Android)

