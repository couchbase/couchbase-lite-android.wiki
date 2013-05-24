
## Android screencast #1 -- Logging In

### Intro + Architecture overview 

Build an app which:

* Allows the user to login
* Records the fact that they logged in and sync's to Db (via Push replication)
* Shows a list of all users that have ever logged in (via Pull replication)

Show architecture diagram to demonstrate big picture and where Sync Gateway and Couchbase Server fit into things.

### Install Sync Gateway w/ Walrus

### Create empty project + Add jar dependencies

Problem: currently it's not as easy as it could be.  You have to download the android projects and build them, then add project dependencies or manually copy the jars.

Ideal: 

### Paste code for auth via (Google + | FB Connect | Mozilla Persona)

Rabbit hole: add Mozilla Persona support to Android.  Failing that, add Facebook Connect login support to Android.

### Write code to save the fact that they logged in

### Write code to kick off push/pull replications

### Write code to display a list of all the users who've logged in

