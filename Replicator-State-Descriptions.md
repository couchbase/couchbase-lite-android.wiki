**One shot replication**

Scenario | isRunning() | getStatus()
--- | --- | ---
new Replication object | false | REPLICATION_STOPPED
immediately after .start() | true | REPLICATION_ACTIVE
once all revisions are pushed/pulled | false | REPLICATION_STOPPED
fatal error (e.g. `_revs_diff` fails) | false | REPLICATION_STOPPED

**Continuous replication**

Scenario | isRunning() | getStatus()
--- | --- | ---
new Replication object | false | REPLICATION_STOPPED
immediately after .start() | true | REPLICATION_ACTIVE
once all revisions are pushed/pulled | true | REPLICATION_IDLE
once another revision becomes available to push/pull | true | REPLICATION_ACTIVE
replication fails due to network failure | true | REPLICATION_OFFLINE
fatal error (e.g. `_revs_diff` fails) | false | REPLICATION_STOPPED

 