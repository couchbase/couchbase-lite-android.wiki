This explains how to setup a Coucchbase Lite development environment from scratch.  The [official docs](http://developer.couchbase.com/mobile/develop/training/build-first-android-app/get-started-studio/index.html) have a less up-to-date version of nearly the same thing.

* Download latest beta release of [Android Studio](https://developer.android.com/sdk/installing/studio.html) (big blue button)
  * Note: after you run it, it will want to update itself to the bleeding edge version -- you can try it, but you may run into issues.  The known working versions are listed in the [Android Studio Compatibility Table](https://github.com/couchbase/couchbase-lite-android#android-studio-compatibility-table).

* Run Android Studio and go to Configure / SDK Manager and make sure the following are installed:
  * Tools
     * Android SDK Tools 23.0.2 or later
     * Android SDK Platform Tools 20 or later
     * Android SDK Build Tools 19.1
  * Android 4.4.2 (API 19) 
     * SDK Platform
     * ARM EABI v7a System Image
     * Google APIs (ARM System Image)
  * Extras
     * Android Support Repository
     * Android Support Library

* [Install Genymotion and integrate with Android Studio](http://tleyden.github.io/blog/2013/11/22/android-studio-plus-genymotion-emulator/)
    * This step is **optional**, however you will get much faster performance with the Genymotion Emulator.

* Clone [ToDoLite-Android](https://github.com/couchbaselabs/ToDoLite-Android)
    * Follow [README](https://github.com/couchbaselabs/ToDoLite-Android/blob/master/README.md) instructions to clone and import into Android Studio.
    * With ToDoLite you'll have the ability to edit the Couchbase Lite core library, run unit tests, and send PR's.
    * If you want the REST API, clone the [couchbase-lite-android-liteserv](https://github.com/couchbase/couchbase-lite-android-liteserv) project instead.