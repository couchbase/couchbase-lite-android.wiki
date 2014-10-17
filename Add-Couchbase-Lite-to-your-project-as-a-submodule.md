1. $ cd <project_root>
1. $ mkdir libraries
1. $ git submodule add https://github.com/couchbase/couchbase-lite-android.git libraries/couchbase-lite-android
1. $ git submodule add https://github.com/couchbase/couchbase-lite-java-core.git libraries/couchbase-lite-java-core
2. Edit settings.gradle to add `':libraries:couchbase-lite-android', ':libraries:couchbase-lite-java-core'`
