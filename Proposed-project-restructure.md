Many users want to use Couchbase Lite Android in a pure java scenario (eg, a non-Android scenario), so the plan is to split the library into two parts and restructure the repositories accordingly.

This architecture has been validated via the [stubworld](https://github.com/tleyden/stubworld-app-android) experiment.

## Application Repos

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

### Android LiteServ

Wrapper/Example which runs an Android App that runs LiteServ.

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android-liteserv.png)

### Java LiteServ

Wrapper/Example which runs LiteServ on the command line.

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-liteserv.png)

### Android GrocerySync Example

Example GrocerySync Android App 

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android-grocerysync.png)

## Core Repos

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

## couchbase-lite-android

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-android.png)

* Implementation of couchbase-lite-java-core that runs on Android
* Contains the code that interfaces to the Android API for:
  * SQLite libraries
  * Logging libraries

## couchbase-lite-java

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java.png)

* Implementation of couchbase-lite-java-core that runs on OS'es such as Linux, OSX, etc.
* Contains the code that interfaces to a soon-to-be-published module which will contain a custom native bridge from Java->SQLite.

## couchbase-lite-java-listener

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-listener.png)

* Allows you to talk to the Couchbase Lite REST API over HTTP
* This contains the glue code between TJWS and the Couchbase Lite core
* Has dependencies on TJWS
* Can be used in either pure java or Android context

## couchbase-lite-java-javascript

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-javascript.png)

* Allows you to write views in Javascript
* This contains the glue code between the Mozilla Rhino JS engine and the Couchbase Lite core
* Has dependencies on Mozilla Rhino
* Can be used in either pure java or Android context

## couchbase-lite-java-core

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-java-core.png)

* The code that is currently in [couchbase-lite-android-core](https://github.com/couchbase/couchbase-lite-android-core), with all of the Android specific code ripped out and moved to couchbase-lite-core-android
* Can be used in either pure java or Android context
* Not able to do anything on its own, since it has no storage engine implementation.

# Restructuring - Tactical issues

![](http://tleyden-misc.s3.amazonaws.com/couchbase-lite/couchbase-lite-restructure.png)

## couchbase-lite-android-core -> couchbase-lite-java-core

* Delete the android specific code from couchbase-lite-android-core
* Rename the repo to couchbase-lite-java-core
* Issues stay where they are
* Git history preserved

## couchbase-lite-android -> couchbase-lite-android 

This one is a bit odd, because couchbase-lite-android used to be a "wrapper" repo that tied in all the modules and served as something of a project home, but now it's becoming the android implementation of the java core, and just wraps the core code w/ android specific libs.  

### Option 1 - Force Push

* Create a brand new repo 
* Move android specific code from couchbase-lite-android-core -- history will be lost, but only 3 classes.
* Force push to master branch
* Previous repo history will be erased
* Issues will remain, though they probably belong in couchbase-lite-java-core

### Option 2 - Delete everything else

* Clone existing repo
* Delete everything that is there
* Move android specific code from couchbase-lite-android-core -- history will be lost, but only 3 classes.
* Previous repo history will be retained, although it's pretty useless
* Issues will remain, though they probably belong in couchbase-lite-java-core

## Jenkins changes

* Will need to use couchbase-lite-android-liteserv
* 


* couchbase-lite-android is going from an empty "wrapper" project to the project which provides the android implementation of the core code