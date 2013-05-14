## Getting the Code

* Use Git to clone the Couchbase Lite repository to your local disk. For example: 

`git clone git://github.com/couchbase/couchbase-lite-android.git`

## Building with Eclipse
1. Import the projects into your Eclipse workspace (File -> Import... -> Existing projects into Workspace)
2. Repeat this step for all sub-projects (Couchbase-Lite-Android, Couchbase-Lite-Android-Ektorp, Couchbase-Lite-Android-JavaScript, Couchbase-Lite-Android-Listener, Couchbase-Lite-Android-TestApp)
3. Projects should build automatically (unless configured not to in your Eclipse settings)
4. If any errors are reported in these projects, select Project -> Clean... then choose the projects to clean

## Building with Ant
1. cd Couchbase-Lite-Android
2. ant debug
3. Repeat this step for all sub-projects (Couchbase-Lite-Android, Couchbase-Lite-Android-Ektorp, Couchbase-Lite-Android-JavaScript, Couchbase-Lite-Android-Listener, Couchbase-Lite-Android-TestApp)

## Common Problems

I see messages like:

`The method ... of type ... must override or implement a supertype method`

Fix:  Check that your project is building with a 1.6 compiler.