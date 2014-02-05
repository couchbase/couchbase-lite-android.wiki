Many users want to use Couchbase Lite Android in a pure java scenario (eg, a non-Android scenario), so the plan is to split the library into two parts and restructure the repositories accordingly.

# Architecture 

This architecture has been validated via the [stubworld](https://github.com/tleyden/stubworld-app-android) experiment.

After the project re-structuring, there would be the following git repos available.  

Note that:

* Each box is a self contained git repo
* Boxes that have nested boxes are including the nested repos as git submodules. (or maven artifacts)  
* The maven artifact dependency hierarchy would closely mirror this, and only the repos that have *core* in their name would have a corresponding maven artifact, whereas the outermost example repos would not.

### Android LiteServ

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android.png)

### Java LiteServ

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java.png)

### Android GrocerySync

![](http://cl.ly/image/1G3s1i3S1X2l/couchbase-lite-android-grocerysync.png)

# Example Repos

The following is true of all example repos:

* Includes settings.gradle and build.gradle files for building
* Importable into Android Studio or IntelliJ CE.
* The dependencies can be included via either:
   * Git submodule direct code dependency
   * Maven artifact dependencies 

## couchbase-lite-liteserv-android

* Wrapper/Example which runs an Android App that is runs LiteServ.

## couchbase-lite-liteserv-java

Wrapper/Example which runs LiteServ on the command line.

## couchbase-lite-android-grocerysync

Example GrocerySync Android App 

# Core Repos

The following is true of all core repos:

* Works standalone:
  * Lives in its git own repo
  * Has its own settings.gradle and build.gradle files 
  * Importable into Android Studio or IntelliJ CE
  * Declares its own dependencies
* The dependencies can be included via either:
   * Git submodule direct code dependency
   * Or maven artifact dependencies 
* There will be a corresponding maven artifact for the repo, which will depend on any nested repos.

## couchbase-lite-core-android

* Contains the code that interfaces to the Android API for:
  * SQLite libraries
  * Logging libraries

## couchbase-lite-core-sqlite-jni

* Contains the code that interfaces to a soon-to-be-published module which will contain a custom native bridge from Java->SQLite.

_Note: should this be renamed to couchbase-lite-core-jni_?

## couchbase-lite-core-java-listener

* Allows you to talk to the Couchbase Lite REST API over HTTP
* This contains the glue code between TJWS and the Couchbase Lite core
* Has dependencies on TJWS
* Can be used in either pure java or Android context

## couchbase-lite-core-java-javascript

* Allows you to write views in Javascript
* This contains the glue code between the Mozilla Rhino JS engine and the Couchbase Lite core
* Has dependencies on Mozilla Rhino
* Can be used in either pure java or Android context

## couchbase-lite-core-java

* The code that is currently in [couchbase-lite-android-core](https://github.com/couchbase/couchbase-lite-android-core), with all of the Android specific code ripped out and moved to couchbase-lite-core-android
* Can be used in either pure java or Android context
