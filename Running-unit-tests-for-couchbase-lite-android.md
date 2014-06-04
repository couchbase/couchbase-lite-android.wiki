This document outlines the steps to run unit tests for couchbase-lite-android from Android Studio.  Currently some of the unit test cases still requires sync gateway to run.<br><br>
 
### Clone from git
In your working directory, do the following:<br>
`git clone https://github.com/couchbaselabs/couchbase-lite-android-liteserv.git`  
`cd couchbase-lite-android-liteserv`<br>
`git submodule init`<br>
`git submodule update`<br>

### Import into Android Studio
1. Open Android Studio
1. From File menu select import project
1. Navigate to /\<your working dir\>/couchbase-lite-android-liteserv/build.gradle
1. Click OK to import the project

### Configuration 
1. Configure Android Studio SDK directory<br>
`cd /\<your working dir\>/couchbase-lite-android-liteserv`<br>
`cp local.properties.example local.properties`<br>
change the following line in local.properties from<br> 
`sdk.dir=/Applications/Android Studio.app/sdk`<br> 
to       
`sdk.dir=/Applications/Android\ Studio.app/sdk`
1. Create the test configuration file<br>
`cd /\<your working dir\>/couchbase-lite-android-liteserv/libraries/couchbase-lite-android/src/instrumentTest/assets/test.properties`<br>
`cp  test.properties local-test.properties` <br>
If you are using the GenyMotion Emulator, change the following line in local-test.properties from<br>
`replicationServer=10.0.2.2`<br>
to <br>
`replicationServer=10.0.3.2`<br>
1. Add a new test configuration
  1. Go to Run / Edit Configurations menu
  1. Click the + button and choose "Android Tests"
  1. Module: couchbase-lite-android
  1. Test: all in module (you can also create a target for running a single test case here)

### Install Sync Gateway
 
See [Getting Started With Sync Gateway](http://developer.couchbase.com/mobile/develop/guides/sync-gateway/index.html) 

[Example config file](https://friendpaste.com/5Xkuwge1Qx1D6DoIdFiQfc).

### Run tests
1. Make sure your "Android Tests" target is selected in the pull-down to the left of the green arrow Run button.
1. Press Run (green arrow icon on tool bar)
1. Choose a running device/emulator
1. Hit OK button to start running tests.  
