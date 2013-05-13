## Getting the Code

* Use Git to clone the TouchDB repository to your local disk. For example: 

`git clone git@github.com:couchbaselabs/TouchDB-Android.git`

## Building with Eclipse
1. Import the projects into your Eclipse workspace (File -> Import... -> Existing projects into Workspace)
2. Repeat this step for all sub-projects (TouchDB-Android, TouchDB-Android-Ektorp, TouchDB-Android-JavaScript, TouchDB-Android-Listener, TouchDB-Android-TestApp)
3. Projects should build automatically (unless configured not to in your Eclipse settings)
4. If any errors are reported in these projects, select Project -> Clean... then choose the projects to clean

## Building with Ant
1. cd TouchDB-Android
2. ant debug
3. Repeat this step for all sub-projects (TouchDB-Android, TouchDB-Android-Ektorp, TouchDB-Android-JavaScript, TouchDB-Android-Listener, TouchDB-Android-TestApp)

## Common Problems

I see messages like:

`The method ... of type ... must override or implement a supertype method`

Fix:  Check that your project is building with a 1.6 compiler.