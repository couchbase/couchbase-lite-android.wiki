* `$ cd <project_root>`
* `$ mkdir libraries`
* `$ git submodule add https://github.com/couchbase/couchbase-lite-android.git libraries/couchbase-lite-android`
* `$ git submodule add https://github.com/couchbase/couchbase-lite-java-core.git libraries/couchbase-lite-java-core`
* Edit settings.gradle to add `':libraries:couchbase-lite-android', ':libraries:couchbase-lite-java-core'`