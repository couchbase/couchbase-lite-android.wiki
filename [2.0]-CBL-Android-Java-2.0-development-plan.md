# Developer Build 1
## Features
* CRUD operations
* Document with property type accessors [ObjC property](https://github.com/couchbase/couchbase-lite-ios/blob/feature/2.0/Objective-C/CBLProperties.h)
* Blob data type

#### Not includes
* Database and Document Change Notification
  * NOTE: Notification requires to utilize [Looper](https://developer.android.com/reference/android/os/Looper.html). This could be implemented with DB2
* Query

## Tasks
* [ ] Figure out best project structure for both CBL Android and Java [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1083)
  * Problems of CBL Android/Java v1.x is too many submodules and separated git repositories for CBL Android and Java.
  * For 2.x, One git repository should contain both CBL Android and Java projects, and one submodule dependency to LiteCore. LiteCore could have nested submodules.
* [ ] Port LiteCore native C4Test unit tests to LiteCore Java [LiteCore Ticket](https://github.com/couchbase/couchbase-lite-core/issues/43)
* [ ] Implement LiteCore JNI binding based on existing cbforest codes [LiteCore Ticket](https://github.com/couchbase/couchbase-lite-core/issues/58)
* [ ] Define 2.0 Java API interface from the spec. [couchbase-lite-apiv2](https://github.com/couchbaselabs/couchbase-lite-apiv2) [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1084)
* [ ] API should have JavaDoc friendly comments and write Gradle scripts to generate JavaDoc from API. [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1085)
* [ ] Figure out best way to isolate API and internal implementation [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1086)
  * Another big problem of CBL Android/Java v1.x, the developers can access internal methods. Also, IDE can list internal methods automatically
* [ ] Implement CBL Android/Java internal codes for DB1. [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1087)
* [ ] Port CBL iOS v2.0 unit tests to CBL Android/Java for DB1 [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1088)
* [ ] Setup CI for CBL Android 2.x [ticket](https://github.com/couchbase/couchbase-lite-android/issues/1089)
