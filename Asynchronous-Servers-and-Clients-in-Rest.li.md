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

Consider the following implementation of a async GET method using `Callback`s. In this example we fetch data from ZooKeeper asynchronously, and based on the data that we get back either return a `404` to the user, or build a `Greeting` `RecordTemplate`. We will use this example to understand how to write `Callback` based Rest.li async method implementations - 

```java
@RestMethod.Get
public void get(final Long id, @CallbackParam final Callback<Greeting> callback) {
  String path = "/data/" + id;
  _zkClient.getData(path, false, new DataCallback() {
    public void processResult(int i, String s, Object o, byte[] b, Stat st) {
      if (b.length == 0) {
        callback.onError(new RestLiServiceException(HttpStatus.S_404_NOT_FOUND));
      }
      else {
        callback.onSuccess(buildGreeting(b));
      }
    }
  }, null);
}
```

### Signature

```java
@RestMethod.Get
public void get(final Long id, @CallbackParam final Callback<Greeting> callback) {
```

In order to use `Callback`s we need to set the return type of the function to be `void` and pass in a `Callback<T>` as a parameter to the function. `T` here is whatever type you would have returned from a synchronous implementation of the same function. In this case the synchronous implementation would have returned a `Greeting`, which is why we are returning a `Callback<Greeting>` here.

## Using ParSeq

# Async Client Implementations