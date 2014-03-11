Couchbase Lite Android is structured to work on both Android and non-Android (aka "Portable Java") platforms.  In other words, you can run Couchbase Lite on Linux or Windows.

## Application Repos

These are the outermost repos of the project, which are meant to serve as examples for people building applications on top of Couchbase Lite.

The following is true of all application repos:

* Works standalone:
  * Lives in its git own repo
  * Has its own settings.gradle and build.gradle files 
  * Importable into Android Studio or IntelliJ CE
  * Declares its own dependencies
* The dependencies can be included via either:
   * Git submodule direct code dependency 
   * Maven artifact dependencies 
* There will _not_ be a corresponding maven artifact for the repo, that is only true for core repos.

### Android GrocerySync Example

A typical Couchbase Lite application will look like [Grocery Sync](https://github.com/couchbaselabs/GrocerySync-Android).

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android-grocerysync.png)

### Android LiteServ

The [couchbase-lite-android-liteserv](https://github.com/couchbaselabs/couchbase-lite-android-liteserv) (aka "Android LiteServ") is a demonstration of an app that wraps Couchbase Lite with a REST Api.  It includes the TJWS webserver to do this.

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android-liteserv.png)

### Java LiteServ

The [couchbase-lite-java-liteserv](https://github.com/couchbaselabs/couchbase-lite-jvaa-liteserv) (aka "Java LiteServ") is a portable Java version of Android Liteserv.

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-liteserv.png)

## Core Repos

The Core Repos comprise the Couchbase Lite library, which is split into several modules.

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

## couchbase-lite-java-core

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-core.png)

* The code that is currently in [couchbase-lite-android-core](https://github.com/couchbase/couchbase-lite-android-core), with all of the Android specific code ripped out and moved to couchbase-lite-core-android
* Can be used in either pure java or Android context
* Not able to do anything on its own, since it has no storage engine implementation.

Github repo: https://github.com/couchbase/couchbase-lite-java-core

## couchbase-lite-android

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android.png)

* Implementation of couchbase-lite-java-core that runs on Android
* Contains the code that interfaces to the Android API for:
  * SQLite libraries
  * Logging libraries

Github repo: https://github.com/couchbase/couchbase-lite-android

## couchbase-lite-java

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java.png)

* Implementation of couchbase-lite-java-core that runs on OS'es such as Linux, OSX, etc.
* Contains the code that interfaces to a soon-to-be-published module which will contain a custom native bridge from Java->SQLite.

Github repo: https://github.com/couchbaselabs/couchbase-lite-java

## couchbase-lite-java-listener

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-listener.png)

* Allows you to talk to the Couchbase Lite REST API over HTTP
* This contains the glue code between TJWS and the Couchbase Lite core
* Has dependencies on TJWS
* Can be used in either pure java or Android context

Github repo: https://github.com/couchbase/couchbase-lite-java-listener

## couchbase-lite-java-javascript

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-javascript.png)

* Allows you to write views in Javascript
* This contains the glue code between the Mozilla Rhino JS engine and the Couchbase Lite core
* Has dependencies on Mozilla Rhino
* Can be used in either pure java or Android context

Github repo: https://github.com/couchbase/couchbase-lite-java-javascript
