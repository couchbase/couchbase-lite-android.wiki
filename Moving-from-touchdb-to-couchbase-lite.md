The plan is that all new development will happen in this repository, and the [TouchDB-Android](https://github.com/couchbaselabs/TouchDB-Android) repository will be left as-is.  There have been some pull requests recently (thanks!) and one of those made it into both repositories since it got merged before the Couchbase Lite repo was created.  Any new pull requests should go into the Couchbase Lite repo.

**Renaming**: The biggest change in this new repository so far is that all of the classes, packages, and Android SDK projects have been renamed accordingly.  

* Classes that start with TD now need to start with CBL, eg, TDServer -> CBLServer.

* Class rename special cases: TouchDBHttpClient -> CBLiteHttpClient

* Packages that contain touchdb now contain cblite, eg: com.couchbase.touchdb.TDServer -> com.couchbase.cblite.CBLServer;;

*Caveat*: There are a few classes and packages related to TDCollateJson that have not been renamed yet, due to a dependency on an .so file that is missing a makefile at the moment.  

**File extension**: The sqlite file extension has not changed, it's still .touchdb.

**URI prefix**: The uri prefix has been renamed from touchdb:// -> cblite://, however this should be opaque to the application anyway.

**Github issues**: The current plan w/ regards to the github issues is to leave the current ones on the [TouchDB-Android](https://github.com/couchbaselabs/TouchDB-Android) github project, and any new issues should go into this project.

## How to convert your project

* Update your code to point to the new classnames

* Add the td_collator_so.jar into the libs directory.  See [[Getting Started]] for details. 

