Here is an overview of the threading model used in Couchbase Lite Android, as it applies to the existing Native API (which is under heavy development).  

The following does *not* apply to code which uses the ReST API via [CBLiteEktorp](https://github.com/couchbaselabs/couchbase-lite-android-ektorp) or [LiteServAndroid](https://github.com/couchbaselabs/LiteServAndroid).

### Overview (tl;dr)

* Only the `CBLReplicator` performs operations asynchronously on it's own thread, everything else in the Native API currently happens synchronously on the calling thread.  

* Each `CBLReplicator` operating in *pull mode* creates a `CBLChangeTracker`, which creates and manages it's own thread.

* There is one single threaded `ScheduledExecutorService` created globally that all `CBLReplicator's` share, which hosts the following work:
    * When revisions are pulled from the _changes feed and determined to need further processing (for example to pull the latest revision and store locally), it will be put into a shared queue by the `CBLChangeTracker` and then processed by this `ScheduledExecutorService`.  (note: it is technically possible for some of that processing to happen on the `CBLChangeTracker` thread, see below for details)
    * When an outgoing request is sent to the Sync Gateway, the response will be be processed by a `CBLRemoteRequestCompletionBlock`, and that processing will be happening on this `ScheduledExecutorService`.

* Each `CBLReplicator` has its own `CachedThreadPool`, which creates threads on demand for outgoing requests to the Sync Gateway.

### Runnable objects

* `CBLChangeTracker` - whenever a pull replication is created, a new thread is started in the `CBLChangeTracker.start() method`.  The thread's run() loop does a longpoll on the Sync Gateway _changes feed.  It creates a `TDPulledRevision` for every change it gets, and puts in the the CBLBatcher's inbox.  The CBLBatcher's inbox can be serviced by two different threads depending on the load:
    * Typical case: it will be serviced via one of the threads associated with the `ScheduledExecutorService` (which wraps a thread or threadpool) that is passed into the `CBLReplicator's` constructor.
    * Special case: if objects are inserted faster than the `ScheduledExecutorService` can keep up, the CBLBatcher's inbox will be serviced by the `CBLChangeTracker's` thread itself.  Eg, the sequence of events here is CBLPuller.run() -> CBLPuller.changeTrackerReceivedChange() -> CBPuller.addToInbox() -> CBLBatcher.queueObject() -> CBLBatcher.flush() -> CBLBatcher.processNow() -> CBLBatchProcessor.process()

* `CBLRemoteRequest` - this is mainly used in the context of the `CBLReplicator` communicating with the remote Sync Gateway.  `CBLRemoteRequest` objects are created and handed to the `CBLReplicator's` `remoteRequestExecutor` (described below), which is an `ExecutorService` thread pool of unlimited size and calls the `CBLRemoteRequest's` `run()` method to perform the actual work.

### ExecutorService instances

* The `CBLReplicator` object is passed in a `ScheduledExecutorService` in it's constructor, and is saved in a field called `workExecutor`.  The `ScheduledExecutorService` is originally created in the `CBLServer` constructor via `Executors.newSingleThreadScheduledExecutor()`, so all `CBLReplicator` instances share the same `ScheduledExecutorService`.  

* The `CBLReplicator` object has a field `remoteRequestExecutor`, which is created in its constructor via `Executors.newCachedThreadPool()`.  This type of thread pool creates new threads as needed, but will reuse previously constructed threads when they are available.  Threads that have not been used for sixty seconds are terminated and removed from the cache. Thus, a pool that remains idle for long enough will not consume any resources.

### AsyncTasks

* None.  There are no AsyncTasks (android.os.AsyncTask) in the Couchbase Lite codebase.  (this is not counting Ektorp, which is no longer considered a part of the core Couchbase Lite library.  Ektorp does indeed subclass AsyncTask and use it fairly heavily)

### Application responsibility

* None.  The library spawns the threads and ExecutorServices it needs internally.  As the Native API evolves, this is subject to change.

### Known issues with threading

* [~~Issue #110~~](https://github.com/couchbase/couchbase-lite-android/issues/110) - writes can be lost if they happen from multiple threads.

### Risks of resource overusage

* The `CBLReplicator.remoteRequestExecutor` thread pool has no upper limit on the number of threads.  If the server was not servicing requests, and the replicator code continued to fire off requests, this could result in excess number of threads being created.