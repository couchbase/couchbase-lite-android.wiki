### Description:
Under an unstable wifi environment with SSL enabled Peer to Peer, an application could hang in the middle of handshaking on the listener server. This hang could be caused by the 5 minute timeout setting set in the `Acme.Serve.SSLAcceptor` class of TJWS that Couchbase Lite Java Listener uses. This document explains how to reconfigure this timeout value.

### Solution:
To reduce the timeout value in TJWS/Couchbase Listener when using SSL, the `ARG_ACCEPTOR_CLASS` parameter needs to be adjusted (the `Acme.Serve.SSLAcceptor` is default TJWS acceptor implementation for SSL). 
```java
listenerProperties.setProperty(Serve.ARG_ACCEPTOR_CLASS, "Acme.Serve.SSLAcceptor");
```
The `SSLAcceptor` class works fine in regular network environments. However under unstable wifi conditions, there is a 5 min timeout setting which could have the appearance of the application hanging for this timeout period.

One approach to avoid the 5 minute hang state during the handshake is to customize the timeout value. To do this, you need to overwrite the `accept()` method of the `SSLAcceptor` class, and set an appropriate timeout value for your application and runtime environment. Following is sample code to set a timeout value for 30 seconds.
```java
package com.com.couchbase.lite;

import java.io.IOException;
import java.net.Socket;
import Acme.Serve.SSLAcceptor;

public class CustomSSLAcceptor extends SSLAcceptor {
    public Socket accept() throws IOException {
        Socket result = socket.accept();
        if (result != null)
            result.setSoTimeout(30 * 1000); // 30 sec instead of 5 min
        return result;
    }
}
```

Once you overwrite the SSLAcceptor class with your implementation, you need to call it instead of TJWS default SSLAcceptor class.
```java
Properties listenerProperties = new Properties();
listenerProperties.setProperty(Serve.ARG_ACCEPTOR_CLASS, "com.com.couchbase.lite.CustomSSLAcceptor");
...
...
LiteListener listener = new LiteListener(manager, suggesterPort, new Credentials("", ""), listenerProperties);
```

We (Couchbase engineering) tested this solution internally. We hope this solves your SSL enabled Peer to Peer application issues.

Note: A suitable timeout value for your application and runtime environment may be different from our sample. Please figure out an appropriate timeout value for your application.

Link: [Using SSL in P2P Replications](http://developer.couchbase.com/documentation/mobile/1.2/develop/guides/couchbase-lite/tech-notes/p2p-replications-ssl/index.html)

