
The unit tests can be run from the following projects:

* [couchbase-lite-android-liteserv](https://github.com/couchbase/couchbase-lite-android-liteserv)
* [couchbase-lite-android](https://github.com/couchbase/couchbase-lite-android)
* [ToDoLite-Android](https://github.com/couchbaselabs/ToDoLite-Android)

# Choose a project and set it up

Choose one of the projects listed above and set it up according to the README for that project.  Recommended: [couchbase-lite-android-liteserv](https://github.com/couchbase/couchbase-lite-android-liteserv)

## Run All Unit Tests

**One time configuration**

* Go to Run / Edit Configurations .. menu
* Click the + button
* Choose Android Tests
* **Name:** enter "All Tests"
* **Module:** Select `couchbase-lite-android`
* **Test:** All in module
* **Target device:** Show chooser dialog

**Run Tests**

* Go to Run / Run 'All Tests' or Run / Debug 'All Tests'

## Run a single Unit Test

**One time configuration**

* Go to Run / Edit Configurations .. menu
* Click the + button
* Choose Android Tests
* **Name:** enter Single Test
* **Module:** Select `couchbase-lite-android`
* **Test:** Class
* **Class:** Choose ApiTest from pick list
* **Target device:** Show chooser dialog

**Run Tests**

* Go to Run / Run 'Single Test' or Run / Debug 'Single Test'

