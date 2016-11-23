### Description:
Under unstable wifi environment, SSL enabled Peer to Peer application could hang middle of handshaking on the listener server. The hang state could be caused by setting 5 minute timeout to the accepted socket on the listener. The timeout is set in `Acme.Serve.SSLAcceptor` class of TJWS that Couchbase Lite Java Listener uses. This document explain how to configure this timeout value.

### Solution:
To enable SSL with TJWS/Couchbase Listener, it requires to configure `ARG_ACCEPTOR_CLASS` parameter. Usually use `Acme.Serve.SSLAcceptor`, which is default TJWS acceptor implementation for SSL. 
```java
listenerProperties.setProperty(Serve.ARG_ACCEPTOR_CLASS, "Acme.Serve.SSLAcceptor");
```
`SSLAcceptor` class works fine with the regular network environment. However, 5 min timeout setting by this class could causes 5 min hang state during SSL handshake under unstable wifi condition.

One approach to avoid 5 min hang state during handshake is to customize the timeout value. To do this, you need to overwrite `accept()` method of `SSLAcceptor` class, and set appropriate timeout value for your application and runtime environment. Following is our sample code, this set 30 seconds for timeout instead of 5 min.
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

Once you overwrite the SSLAcceptor class with your implementation, you need to specify it as acceptor implementation instead of TJWS default SSLAcceptor class.
```java
Properties listenerProperties = new Properties();
listenerProperties.setProperty(Serve.ARG_ACCEPTOR_CLASS, "com.com.couchbase.lite.CustomSSLAcceptor");
...
...
LiteListener listener = new LiteListener(manager, suggesterPort, new Credentials("", ""), listenerProperties);
```

We (couchbase engineers) tested this solution internally. Hope this solve your SSL enabled Peer to Peer application issue.

Note: Suitable timeout value for your application and runtime environment is different from our sample. Please figure out appropriate timeout value for your application.

Link: [Using SSL in P2P Replications](http://developer.couchbase.com/documentation/mobile/1.2/develop/guides/couchbase-lite/tech-notes/p2p-replications-ssl/index.html)


