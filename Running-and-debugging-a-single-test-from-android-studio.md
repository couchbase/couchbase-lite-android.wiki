Note: These instructions will work either with your own application unit tests, or the couchbase lite library code.  However in the case of the latter, you will need to depend on the couchbase lite code directly rather than using Maven artifacts.

Note: You may need to use the workaround described in [[Running Tests: workaround "already added" error]] to make this fully work.

1) Go to Run / Edit Configurations

2) Hit the Plus (+) button and choose Android Tests, and give it a name (eg, MyTest)

3) In the module pulldown menu, choose the module in which your test lives.  In my case, it was a test in the "cblite" library, so I had to choose cblite.  ([screenshot](http://cl.ly/image/040x31051g2V))

4) In the "Test" section, choose the Class radio button
  
5) Under class, add the fully qualified class name that you want to test, eg, "com.couchbase.cblite.testapp.tests.Router"

6) Hit apply / OK

7) Make sure MyTest is chosen in the configuration pulldown, and choose Run / Debug

8) Wait until it hits your breakpoint.