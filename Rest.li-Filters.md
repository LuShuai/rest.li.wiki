On the server side, Rest.li provides a mechanism to intercept
incoming requests and outgoing responses via filters. Rest.li
filters are primarily of two kinds: 

1. request filters and
2. response filters.  

As the name suggests, request filters
intercept incoming requests, and response filters intercept
outgoing responses. Request filters can be used for a wide range
of use cases, including request validation, admission control,
and throttling. 

Similarly, response filters can be used for a
wide range of use cases, including augmentation of response body
and encrypting sensitive information in the response payload.

# Request Filters

Creating a concrete request filter is simple. All you need to do
is implement the `com.linkedin.RestLi.server.filter.RequestFilter`
interface. The `com.linkedin.RestLi.server.filter.RequestFilter`
interface has only one method -- `onRequest`, which is invoked
before the actual resource is invoked. The implementation of the
`onRequest` method is free to modify the incoming request and/or
reject the incoming request by throwing an exception.

The request filter has access to the `FilterRequestContext`, an
interface that abstracts information regarding the incoming
request, including the request URI, projection mask, request
query parameters, and request headers. Please see documentation
of `FilterRequestContext` for more info.

## Example Request Filter

```java
import com.linkedin.RestLi.server.filter.RequestFilter;

public class Rest.liExampleRequestFilter implements RequestFilter
{
  @Override
  public void onRequest(FilterRequestContext requestContext)
  {
    log.debug(String.format("Received %s request for %s resource.", requestContext.getMethodType(),
                                     requestContext.getFilterResourceModel().getResourceName()));
  }
}
```

This simple filter print the request type and resource name for
every incoming request.

# Response Filters

Creating a concrete response filter is simple. All you need to do
is implement the `com.linkedin.RestLi.server.filter.ResponseFilter`
interface. The `com.linkedin.RestLi.server.filter.ResponseFilter`
interface has only one method -- `onResponse`, which is invoked
AFTER the actual resource is invoked and BEFORE the response is
handed to the underlying R2 stack. The implementation of the
`onResponse` method can inspect and modify the outgoing response body, HTTP status, and headers. Moreover, the response filter can return an error to the
client by throwing an exception in the implementation of the
`onResponse` method.

The response filter has access to the `FilterRequestContext` and
`FilterResponseContext`. The `FilterResponseContext` is an interface
that abstracts information regarding the outgoing response,
including the response HTTP status, response body, and response
headers. Please see documentation of `FilterResponseContext` for
more info.  Rest.li guarantees that for a given request-response
pair, the same instance of `FilterRequestContext` is made available
to both the request filter and response filter.

## Example Response Filter

```java
import com.linkedin.RestLi.server.filter.ResponseFilter;

public class Rest.liExampleResponseFilter implements ResponseFilter
{
  @Override
  public void onResponse(FilterRequestContext requestContext, FilterResponseContext responseContext)
  {
    System.out.println(String.format("Responding to %s request for %s resource with status code %d.", requestContext.getMethodType(),
                                     requestContext.getFilterResourceModel().getResourceName(), responseContext.getHttpStatus().getCode()));
  }
}
```
This simple filter print the HTTP response code along with request
type and resource name for every outgoing response.

# Configuring Filters

Configuring filters is done via `Rest.liConfig`. `Rest.liConfig`
provides a couple of methods to configure request and response
filters. These are `addRequestFilter`, `setRequestFilters`,
`addResponseFilter`, and `setResponseFilters`.

Example Java configuration:
```java
    final Rest.liConfig config = new Rest.liConfig();
    ...
    ...
    // Add request and response filters to the config.
    config.addRequestFilter(new RestLiExampleRequestFilter());
    config.addResponseFilter(new RestLiExampleResponseFilter());
    ...
    ...
```

Example Spring Configuration:
```xml
<bean class="com.linkedin.restli.server.RestLiConfig">
	<property name=“requestFilters>
		<list>
		    <bean class="RestLiExampleRequestFilter”/>
		</list>
	</property>
	<property name=“responseFilters>
		<list>
		    <bean class=“RestLiExampleResponseFilter”/>
		</list>
	</property>
</bean>
```

When a RestLiServer is configured to use filters, the filters
will be invoked for ALL incoming requests and outgoing responses
of ALL resources hosted by that server. Therefore, when
implementing filters, please keep in mind that filters are
cross-cutting and should be applicable to all resources that are
hosted by the given Rest.li server.

# Filter Chaining

Rest.li supports chaining of request filters and response
filters. When a Rest.li server is configured to use multiple
request filters/response filters, the request/response filters
are invoked as per the order specified in the `Rest.liConfig`. All
request filters are invoked BEFORE the resource implementation is
invoked and all response filters are invoked AFTER the resource
implementation is invoked.

Approach 1 to chain three request and response filters.
```java
    final Rest.liConfig config = new Rest.liConfig();
    config.addRequestFilter(new ReqFilterOne(), new ReqFilterTwo(), new ReqFilterThree());
    config.addResponseFilter(new RespFilterOne(), new RespFilterTwo(), new RespFilterThree());
```
Approach 2 to chain three request and response filters.
```java
    final Rest.liConfig config = new Rest.liConfig();
    config.addRequestFilter(new ReqFilterOne());
    config.addRequestFilter(new ReqFilterTwo());
    config.addRequestFilter(new ReqFilterThree());
    config.addResponseFilter(new RespFilterOne());
    config.addResponseFilter(new RespFilterTwo());
    config.addResponseFilter(new RespFilterThree());
```
Approach 3 to chain three request and response filters.
```java
    final Rest.liConfig config = new Rest.liConfig();
    config.addRequestFilter(Arrays.asList(new ReqFilterOne(), new ReqFilterTwo(), new ReqFilterThree()));
    config.addResponseFilter(Arrays.asList(new RespFilterOne(), new RespFilterTwo(), new RespFilterThree()));
```

Approach 4 to chain three request and response filters.
```xml
<bean class="com.linkedin.restli.server.RestLiConfig">
	<property name=“requestFilters>
		<list>
		    <bean class=“ReqFilterOne”/>
		    <bean class=“ReqFilterTwo”/>
		    <bean class="ReqFilterThree”/>
		</list>
	</property>
	<property name=“responseFilters>
		<list>
		    <bean class=“RespFilterOne”/>
		    <bean class=“RespFilterTwo”/>
		    <bean class=“RespFilterThree”/>
		</list>
	</property>
</bean>
```

# Transferring State Between Filters

It is recommended that Rest.li filters be stateless. To
facilitate transfer of state between filters, Rest.li provides a
scratch pad in the form of a Java `Map`. This scratch pad can be
accessed via the `getFilterScratchpad` method on the
`FilterRequestContext`. See below for an example Rest.li filter
that computes the request processing time and print it to
standard out.

```java
import com.linkedin.RestLi.server.filter.Filter;

public class Rest.liExampleFilter implements Filter
{
  private static final String START_TIME = "StartTime";
  @Override
  public void onRequest(FilterRequestContext requestContext)
  {
    requestContext.getFilterScratchpad().put(START_TIME, System.nanoTime());
  }
  @Override
  public void onResponse(FilterRequestContext requestContext, FilterResponseContext responseContext)
  {
    final Long startTime = (Long) requestContext.getFilterScratchpad().get(START_TIME);
    System.out.println(String.format("Request processing time: %d us", (System.nanoTime() - startTime) / 1000));
  }
}
```
# Exception Handling and Filter Chains

The manner in which exceptions are handled in request filters and
response filters are different.

If an exception is thrown by a filter that's part of the request
filter chain, further processing of the request is terminated and
the error handling logic is invoked on the Rest.li callback. In
other words, in order for the incoming request to reach the
resource implementation, invocation of ALL request filters need
to be successful.

Exception/error handling in the context of response filters is a
little more involved than in the case of request filters. Response
filters can transform a successful response from the resource to an
error response and vice versa. In addition, successful resource from
an filter earlier in the filter chain can be transformed into a error
response and vice versa by filters that are subsequent in the filter
chain.

The exception/error handling behavior of response filters is
summarized as follows:

1. If the last filter in the response filter chain throws an
exception, an error response is returned to the client corresponding
to this exception.

2. If an exception is thrown by any filter except the last filter in
the filter chain, the exception is transformed to an error response
and subsequent filters are invoked with this error response. The
subsequent filters can 'handle/process' this error response.

3. The response that is generated as a result of executing the
response filter chain is the response that is forwarded to the client. Note that the
response filter chain can transform a successful/error response from the
resource to a error/successful response that's sent to the client.