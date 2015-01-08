
#### Q: Which versions of Android are supported

Android 2.3 Gingerbread (API level 9) and above.

#### Q: How can I build Couchbase-Lite projects with Eclipse?

See [Getting started with Eclipse](http://developer.couchbase.com/mobile/develop/training/build-first-android-app/get-started-eclipse/index.html)

#### Q: Which backends can Couchbase Lite Android sync with?

* Sync Gateway - this is the target backend sync platform for Couchbase Lite
* Apache CouchDB - this is known to generally work, but receives less attention and bug fixes will happen at a lower priority.  
* BigCouch (Cloudant) - this is also known to generally work, but has received even less attention and is more likely to have compatibility issues.

#### Q: Does it come with an ORM?

No, this is planned, but work has not been started yet.  

* [Related discussion thread](https://forums.couchbase.com/t/is-there-any-orm-for-android/2501)
* [Community contributed ORM in incubation](https://github.com/BraisGabin/couchbase-lite-orm)

#### Q:  I have an app that has several different activities.  Should I create a couchDbConnector for every activity, or one should create a single couchDbConnector for the whole app?

A: Create the couchDbConnector once in the application, and have the different activities reference it via:

```
    couchDbConnector = ((MyApplication)getApplication()). couchDbConnector;
```
It's pretty much the exact same answer as what is described in this [stack overflow post](http://stackoverflow.com/questions/3900740/android-sqlite-database-shared-between-activities)

#### Q: How can I add fields to my JSON documents without getting the error: `UnrecognizedPropertyException: Unrecognized field .., not marked as ignorable`

A:  The Jackson JSON parser supports an annotation `@JsonIgnoreProperties(ignoreUnknown=true)` which will allow older coder to parse and ignore unknown fields in the JSON.

#### Q: Why do I see this message when I build Couchbase-Lite-Android `The method ... of type ... must override or implement a supertype method`

A:  Typically this happens when you're not using a 1.6 compiler.  Check your Java Compiler settings in Eclipse and choose a 1.6 compiler.

#### Q: How can I be notified when a document is updated as a result of replicating against a remote server?

A:  The CBLDatabase object implements Observable, so if you add an Observer you will get notifications in the form of a Map<String,Object> changeNotification, which will have `{"rev": $revIdOfNewlyAddedRevision, "seq": $seqNumberOfNewlyAddedRevision, "source": $urlOfReplicationIfApplicable}`

#### Q: Why is couchbase lite running in the emulator not able to connect to my sync gateway running on 127.0.0.1?

A: It is running on a different network interface, so to connect to the "host" which launched the emulator, you must use the special ip address: 10.0.2.2.

#### Q: How can I connect to a Sync Gateway via HTTPS which does not have an SSL cert signed by a root authority?

A: The HttpClient used by Couchbase Lite has some pluggability support for the SSL certificate trust.  See this [pull request](https://github.com/couchbase/couchbase-lite-android-core/pull/9) for an example on how to do this.

#### Q: Why do I see these messages when I run my application `[2012-05-15 15:27:32 - Couchbase-Lite-Android] Could not find Couchbase-Lite-Android.apk!`

A:  Remove the preset "Is Libary" from the projects (Projects->Properties->Android->Library) and run each of them (Run As->Android Application). Eclipse might prompt an error message saying there was not found an "Launcher activity" but it has synced the android application package. Do not forget to set the library as "Is Library" afterwards again or you will get another error message when using the packages for example with the TestApp.

#### Q: Why do I see this message when I run my application `java.lang.NoSuchMethodError: android.database.sqlite.SQLiteDatabase.insertWithOnConflict`

A:  This happens when you run with an SDK < 2.2.  Couchbase-Lite-Android requires SDK 2.2 or newer.

#### Q: Why do I see a message like `java.net.MalformedURLException: Unknown protocol: cblite`

A:  When using the Ektorp adapter we need to install a URL handler for the `cblite` protocol.  This needs to be done early in your application life-cycle prior to using Couchbase Lite or accessing any other URLs.  Currently I recommend you place the following static initialization block in your application's main Activity:

    {
        CBLURLStreamHandlerFactory.registerSelfIgnoreError();
    }

#### Q: Why do I see messages like `Dx warning: Ignoring InnerClasses attribute for an anonymous inner class (Acme.Serve.Main$1) that doesn't come with an associated EnclosingMethod attribute.`

A: This has to do with the packaging of the HTTP Server library we're using in the Listener module.  I think we can fix this by repackaging it properly in the future.  For now it does not seem to cause any other problems and can be ignored.

#### Q: I see code defining views at runtime.  Are views persisted in the database?

A: Because Couchbase Lite defines views using native code, they must be provided to Couchbase Lite at runtime.  However, the results of the map function are stored and re-used.  When registering your view with Couchbase Lite they are given a name and version number.  Views with the same name and version will reuse data already generated.  So, when changing the implementation of your views it is important to bump the version number.  See [[Couchbase Lite Ektorp Views]] for more information.

#### Q: I cloned the GrocerySync App from GitHub and got the project references updated. Am I supposed to see a splash screen that says "Starting Couchbase-Mobile"?

A:  No.  This indicates you are using the wrong source base.

#### Q: How do I rebuild the JNI libs for the JSON and RevID native collators?

See the [JNI README](https://github.com/couchbase/couchbase-lite-android/tree/master/src/main/jni)