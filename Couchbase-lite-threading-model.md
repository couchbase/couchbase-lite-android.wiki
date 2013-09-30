Here is an overview of the threading model used in Couchbase Lite Android.

### Runnable objects

* `CBLChangeTracker implements Runnable` - whenever a pull replication is created, a new thread is started in the `CBLChangeTracker.start() method`.  The thread's run() loop does a longpoll on the Sync Gateway _changes feed.  It creates a `TDPulledRevision` for every change it gets, and puts in the the CBLBatcher's inbox.  The CBLBatcher's inbox can be serviced by two different threads depending on the load:
    * The normal way: it will be serviced via one of the threads associated with the `ScheduledExecutorService` (which wraps a thread or threadpool) that is passed into the `CBLReplicator`'s constructor.
    * Special case: if objects are inserted faster than the `ScheduledExecutorService` can keep up, the CBLBatcher's inbox will be serviced by the `CBLChangeTracker`'s thread itself.  Eg, the sequence of events here is CBLPuller.run() -> CBLPuller.changeTrackerReceivedChange() -> CBPuller.addToInbox() -> CBLBatcher.queueObject() -> CBLBatcher.flush() -> CBLBatcher.processNow() -> CBLBatchProcessor.process()

* `CBLRemoteRequest implements Runnable` - this is mainly used in the context of the `CBLReplicator` communicating with the remote Sync Gateway.  `CBLRemoteRequest` objects are created and handed to the `CBLReplicator`'s `remoteRequestExecutor` (described below), which is an `ExectorService` thread pool of unlimited size and call's the `CBLRemoteRequest`'s `run()` method to perform the actual work.

### ExecutorService implementations (eg, Thread Pools)

* The `CBLReplicator` object is passed in a `ScheduledExecutorService` in it's constructor.  The `ScheduledExecutorService` is created in the `CBLServer` constructor via `Executors.newSingleThreadScheduledExecutor()`.  

* The `CBLReplicator` object has a field `remoteRequestExecutor`, which is created in its constructor via `Executors.newCachedThreadPool()`.

### AsyncTasks

* None.  There are no AsyncTasks (android.os.AsyncTask) in the Couchbase Lite codebase.  (this is not counting Ektorp, which is no longer considered a part of the core Couchbase Lite library.  Ektorp does indeed subclass AsyncTask and use it fairly heavily)

### Application responsibility

* None.  The library spawns the threads and ExecutorServices it needs internally.

### Risks of resource overusage

* The `CBLReplicator.remoteRequestExecutor` thread pool has no upper limit on the number of threads.  If the server was not servicing requests, and the replicator code continued to fire off requests, this could result in excess number of threads being created.

* Creating too many unique `CBLReplicators` will result in an excess number of threads being created.
