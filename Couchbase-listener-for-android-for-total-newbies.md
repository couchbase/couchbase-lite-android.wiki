*The following was generously contributed by Yaron Goland on the Google Group.*

If you are not a total newbie then please move along. Or, better yet, if you actually know something please respond with the corrections to the outrageous mistakes I'm sure exist below.
 
The Listener is a project our dear friends at Couchbase mobile have put together for Android that lets one run a CouchDB server over HTTP. I need this because I'm working on a peer to peer project where both local apps as well as remote devices will need to talk over HTTP to the device's CouchDB Server.
 
In this mail I outline all the steps it took to get this all working.
I tried to build the listener in Android Studio but that caused endless problems. So instead I just built it on the command line as follows:

# Getting a complete build 

1. Point your Git client at from https://github.com/couchbase/couchbase-lite-android-listener.git and download.
2. Go download Gradle 1.8
3. Check the build.gradle file to make sure that "apply from: 'dependencies-test.gradle' is commented out and 'apply from: 'dependencies-archive.gradle' isn't commented. Now save.
4. Open a cmd line and issue "set UPLOAD_VERSION_CBLITE=1.0.0-beta".
5. If you don't already have it set then you need to issue "set ANDROID_HOME=.." On my machine it's "set ANDROID_HOME=c:\Program Files (x86)\android-studio-sdk" but your mileage may vary.
6. Now cd into the directory for the Listener project that contains build.gradle and issue the equivalent (for your platform) of " c:\couchbase-lite-android-listener>c:\gradle-1.8\bin\gradle.bat build"

# Build and go
 
1. Navigate down to build\libs and pick the .aar file of your choice. I use couchbase-lite-android-listener-debug.aar. I made a copy of it and changed the extension to .zip. Inside I found three jar file, classes.jar (in the root) and under 'libs' I found servlet-api-2.4.jar and webserver.jar.
2. I assume you have set up an Android Studio project to play with CouchDB following the instructions at http://developer.couchbase.com/mobile/develop/training/build-first-android-app/index.html.
3. Copy the three jar files to the libs directory you put td_collator_so.jar (see step 2).
4. Edit the build.gradle file for your CouchDB project (the one you built in step 2) and replace "compile fileTree(dir: 'libs', include: 'td_collator_so.jar')" with "compile fileTree(dir: 'libs', include: '*.jar')". This is arguably sleezy since it just sucks up anything in libs but that works for me. :)
5. Go to Tools->Android->Sync Project With Gradle files. This caused everything to download for me and set up the links to the jars.

Using the Listener is thankfully quite easy. Here is the code I currently use to start the listener up.

``` 
            String filesDir = getFilesDir().getAbsolutePath();
            CBLServer server = new CBLServer (filesDir);
            cblListener = new CBLListener(server, defaultCouchPort);
            cblListener.start();
 
            if (cblListener.getStatus().equals("0") == false)
            {
                throw new RuntimeException("CouchDB Server didn't start up correctly, alas you will have to check the log to see why.");
            }
```

At this point, unless something went wrong, it's up and running and ready to accept requests!
 
The Listener doesn't properly support Expect:100-Continue so just using Ektorp 'as is' will fail. However the fix is easy (if the cause of bad perf). See https://groups.google.com/forum/#!topic/mobile-couchbase/ht0kAw2QFpc for the details.

# Why do we have to manually crack the .aar files?
Because Android's Gradle support doesn't currently support local referring to local .aar files. What you have to do is either crack them or publish them into a Maven repository. This behavior is apparently intentional per https://code.google.com/p/android/issues/detail?id=55863. As noted in the bug there is a possible work around using a local Maven repository but the real work around is to get the Listener published to a public Maven repository.