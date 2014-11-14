Rest.li is asynchronous and non-blocking under the hood - 

* R2: On the client side R2 uses a [Netty](http://netty.io/) based asynchronous client. On the server side if you are using our experimental Netty server is async and non-blocking. If you are using [Jetty](http://www.eclipse.org/jetty/) you need to configure it to run in async mode.
* D2: All communication with [ZooKeeper](http://zookeeper.apache.org/) uses the async APIs.
* Rest.li: Rest.li does not handle I/O. All I/O work is done by R2, which is async and non-blocking as explained above. Rest.li uses [ParSeq](https://github.com/linkedin/parseq) to interact with and delegate to server application code. The `RestClient` used to make Rest.li requests on the client-side has several options in order to write async non-blocking code.

# Async Server Implementations

As shown above the Rest.li framework is async and non-blocking under the hood.

As a result of this, if you do any blocking work in your method implementation it can negatively impact your application throughput as threads are held up by your application which are needed by Rest.li. **(if you are using Rest.li in async mode)**

There are two main options available to write async server implementations in Rest.li - 

1. Using `com.linkedin.common.Callback`s (included in Rest.li)
2. Using ParSeq

## Using Callbacks

## Using ParSeq

# Async Client Implementations