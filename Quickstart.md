Introduction

In this quickstart, we'll learn the basics of RestLi. We'll construct a server that dispenses "Fortune Cookies" and also create a client that talks to the server.

{info:title=Source}

Complete source code, along with build scripts, are in the source repository under example-standalone-app.

Step 1. Data definition

The first step is to define the data model or schema. All Pegasus data models are defined in Pegasus Schema files, which have a .pdsc suffix. We'll define a Fortune data model in Fortune.pdsc

{code:javascript|title=Greeting.pdsc (located in example-standalone-app/api/src/pegasus/com/linkedin/restly/example/Fortune.pdsc)}
{
  "type": "record",
  "name": "Fortune",
  "namespace": "com.linkedin.restli.example",
  "doc": "Generate a fortune cookie",
  "fields": [
    {
      "name": "id",
      "type": "long"
    },
    {
      "name": "fortune",
      "type": "string",
      "doc": "The Fortune cookie string"
    }
  ]
}
{code}

The file above is fairly self-explanatory and should be very familiar to anyone who's worked with Avro schemas, especially within our new Tracking system.
Generating Java record templates

Next, we'll need a Java representation of the schema for use in our server and client code. To do this, we run a code generator on the pdsc file to create a Java RecordTemplate, which is a type-safe data stub wrapping a generic, untyped DataMap.

In 1132 and later branches of network, the code generator has been integrated in to the ant targets. If your directory is janus/rest-api/, create a subdirectory named "r2-models" (it must be named r2-models) and put your *.pdsc files in there. To generate the Java Record Template classes, run: "ant codegen-r2", which will generate the java files in the
<buildhome>/_codegen/java/<namespace> directory. All generated classes will be kept here, do not move classes from here. In your IDE, simply add the _codegen/java directory as a source directory.

In pegasus, the code generator is also integrated into the gradle targets.

The resulting Java class has the following structure:

Interface definition

Next, we need to create a REST interaction layer to fetch and manipulate the data. The rest.li approach is to do this entirely in Java, via annotations and overridable template methods. rest.li models resources as collections and entities. For this trivial "Hello, world!" example, we'll define a collection of 'greetings':
GreetingsResource.java

package com.linkedin.greetings.server.rest.impl;

// ... imports ...

/**
 * A trivial REST endpoint
 */
@RestLiCollection(name="greetings")
public class GreetingsResource extends CollectionResourceTemplate<Long, Greeting>
{
  @Override
  public Greeting get(Long key)
  {
    return new Greeting().setId(key)
                         .setMessage("Hello, world!");
  }
}

In the class above, note:

    The @RestLiCollection annotation marks this calls as a REST collection. The name 'greetings' is used in the URI path (/greetings). By default, resources are located at the root of the path. In more complicated examples, you'll find nested resources that define a 'parent' resource class.
    We extend CollectionResourceTemplate, which defines a collection of canonical REST operations applicable to collection resources (learn more about this in the rest.li documentation).
        Note that this collection resource class is parameterized with a key (Long) and value (Greeting)
    We override just one of the available REST operations (get) to return a simple "Hello, world!" response. Other operations that can be overridden are create(), delete(), update(), and batchGet(). Special-purpose RPC-like actions are also available.

Booting up the server

Next, we need to boot up a server that hosts our GreetingsResource REST endpoint. rest.li currently integrates with LinkedIn's new R2 server, though we could conceivably plug in other servers/containers in the future (servlet-based, etc). Below, we define a simple main method that initializes the rest.li dispatcher and plugs into an R2 server. Note that this code goes away when running in /network within an li-spring container (see next example).
RestLiExamplesServer

package com.linkedin.rest.li.examples;

// ... imports ...

public class RestLiGreetingsServer
{
  public static final int PORT = 1338;

  public static void main(String[] args) throws IOException
  {
    BasicConfigurator.configure();
    StandaloneLauncher launcher =
        new StandaloneLauncher(PORT, "com.linkedin.greetings.server.rest.impl");
    launcher.start();

    System.out.println("HttpServer running on port " + PORT + ". Press any key to stop server");
    System.in.read();

    launcher.stop();
  }
}

rest.li will scan all resource classes in the specified package and initialize REST endpoints/routes for these resources. Now that the server is running, let's see if it works...
curl'ing the server

> curl -v http://localhost:1338/greetings/1
* About to connect() to localhost port 1338 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 1338 (#0)
> GET /greetings/1 HTTP/1.1
> User-Agent: curl/7.19.6 (i386-apple-darwin9.8.0) libcurl/7.19.6 OpenSSL/0.9.8k zlib/1.2.3
> Host: localhost:1338
> Accept: */*
>
< HTTP/1.1 200 OK
< X-LinkedIn-Type: com.linkedin.greetings.api.Greeting
< Content-Type: application/json
< Content-Length: 52
< Server: Jetty(6.1.26)
<
* Connection #0 to host localhost left intact
* Closing connection #0
{"id":1,"message":"Hello, world!"}

In the output above, we have

    a GET request is made to the /greetings/1 resource. /greetings is a collection of greeting entities and the "/1" identifies a single greeting entity within the greetings collection. Again, this obviously a contrived example.
    The server responds with an application/json response.

Generate the IDL and client stubs

Now, we're probably not going to be using curl or Apache HttpClient to interact with RESTful services in production, so we're going to need some client stubs. rest.li, in conjunction with data schemas, generates an intermediary REST IDL off the server source code. This IDL is exported from the server as a versioned artifact and is the only artifact shared between the client and server.

To generate the IDL, add code to the gradle build script, you can see the generateIdl task in the example build script, which specifies, among other things, the input resources and output dir. In this case, it looks at the GreetingsResource.java file to generate the REST IDL, in the src/codegen/greetings/ directory.
greetings.restspec.json (REST IDL)

{
  "name" : "greetings",
  "path" : "/greetings",
  "schema" : "com.linkedin.greetings.api.Greeting",
  "doc" : "A trivial REST endpoint",
  "collection" : {
    "identifier" : {
      "name" : "id",
      "type" : "long"
    },
    "supports" : [ "get" ],
    "entity" : {
      "path" : "/greetings/{id}"
    }
  }
}

To generate Java client stubs off the IDL, TODO!

The generated client is composed of typed "URIBuilders", which are generated to mirror the resource hierarchy and expose IDL-declared operations on each resource. Here's
Write a client app

Our code-generated "URI builders" build URIs for rest.li's RestClient, which, like rest.li server, is backed by R2. In the app below, we first use the client to execute a GET request on the /greetings/1 resource, followed by a POST request to change the message.
A Hello, world client

public class GreetingApp
{
  private static final GreetingsBuilders GREETINGS_BUILDERS = new GreetingsBuilders();

  public static void main(String[] args) throws Exception
  {
    BasicConfigurator.configure();
    Client r2Client = new TransportClientAdapter(new HttpClientFactory().getClient(Collections.<String, String>emptyMap()));
    RestClient restClient = new RestClient(r2Client, "http://localhost:1338/");

    // GET
    Request<Greeting> request = GREETINGS_BUILDERS.get().id(1L).build();
    ResponseFuture<Greeting> future = restClient.sendRequest(request);
    Response<Greeting> greetingResponse = future.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // POST{warning:title=Stale Content}

This document is out-of-date and no longer maintained. It is kept for historical purposes.

See the rest.li multiproduct quick start
{warning}
Introduction

rest.li is a JAX-RS-inspired REST framework, focusing on building standardized REST APIs with "type-safe" client bindings. It is distinguished by:

    Server-code-driven API definition via annotations and class structure
    Simple, code-generated IDL. Not as generic as WADL, but we believe this to be a good thing
    Rich, code-generated clients (driven off IDL: no server binary dependencies)
    Packaged REST solution: transport (R2), discovery/load balanacing (D2) and data model (DataMap/Avro)

This document shows you how to get started with the framework, glossing over design decisions and deeper framework documentation. We'll walk setting up through a trivial "Hello, world!" app, along with a richer "Greetings" REST interface that is integrated into /network (container, li-spring).
{info:title=Source}

You'll find all this source, along with build scripts and scaffolding in our pegasus repository. You'll need to install gradle to run the build.

> svn co svn+ssh://svn.corp.linkedin.com/netrepo/pegasus/trunk pegasus
> cd pegasus/restli-server-examples
> cat README.txt

{info}
Hello World, rest.li style

This is a minimal, contrived example demonstrating just how easy it is to get a REST interface up and running. It is located (currently) in the pegasus branch, in the rest-framework-server-example module.
Data definition

All rest.li endpoints export schema-driven data models. Thus, the first step in building an endpoint is to define your data schema. We'll be using this one for our example:
Greeting.pdsc (located in restli-server-examples/src/main/pegasus/com/linkedin/restli/examples/greetings/api)

{
  "type": "record",
  "name": "Greeting",
  "namespace": "com.linkedin.restli.examples.greetings.api",
  "doc": "A greeting",
  "fields": [ {"name": "id", "type": "long"},
              {"name": "message", "type": "string", "doc": "A Message"}]
}

The file above is fairly self-explanatory and should be very familiar to anyone who's worked with Avro schemas, especially within our new Tracking system.
Generating Java record templates

Next, we'll need a Java representation of the schema for use in our server and client code. To do this, we run a code generator on the pdsc file to create a Java RecordTemplate, which is a type-safe data stub wrapping a generic, untyped DataMap.

In 1132 and later branches of network, the code generator has been integrated in to the ant targets. If your directory is janus/rest-api/, create a subdirectory named "r2-models" (it must be named r2-models) and put your *.pdsc files in there. To generate the Java Record Template classes, run: "ant codegen-r2", which will generate the java files in the
<buildhome>/_codegen/java/<namespace> directory. All generated classes will be kept here, do not move classes from here. In your IDE, simply add the _codegen/java directory as a source directory.

In pegasus, the code generator is also integrated into the gradle targets.

The resulting Java class has the following structure:

Interface definition

Next, we need to create a REST interaction layer to fetch and manipulate the data. The rest.li approach is to do this entirely in Java, via annotations and overridable template methods. rest.li models resources as collections and entities. For this trivial "Hello, world!" example, we'll define a collection of 'greetings':
GreetingsResource.java

package com.linkedin.greetings.server.rest.impl;

// ... imports ...

/**
 * A trivial REST endpoint
 */
@RestLiCollection(name="greetings")
public class GreetingsResource extends CollectionResourceTemplate<Long, Greeting>
{
  @Override
  public Greeting get(Long key)
  {
    return new Greeting().setId(key)
                         .setMessage("Hello, world!");
  }
}

In the class above, note:

    The @RestLiCollection annotation marks this calls as a REST collection. The name 'greetings' is used in the URI path (/greetings). By default, resources are located at the root of the path. In more complicated examples, you'll find nested resources that define a 'parent' resource class.
    We extend CollectionResourceTemplate, which defines a collection of canonical REST operations applicable to collection resources (learn more about this in the rest.li documentation).
        Note that this collection resource class is parameterized with a key (Long) and value (Greeting)
    We override just one of the available REST operations (get) to return a simple "Hello, world!" response. Other operations that can be overridden are create(), delete(), update(), and batchGet(). Special-purpose RPC-like actions are also available.

Booting up the server

Next, we need to boot up a server that hosts our GreetingsResource REST endpoint. rest.li currently integrates with LinkedIn's new R2 server, though we could conceivably plug in other servers/containers in the future (servlet-based, etc). Below, we define a simple main method that initializes the rest.li dispatcher and plugs into an R2 server. Note that this code goes away when running in /network within an li-spring container (see next example).
RestLiExamplesServer

package com.linkedin.rest.li.examples;

// ... imports ...

public class RestLiGreetingsServer
{
  public static final int PORT = 1338;

  public static void main(String[] args) throws IOException
  {
    BasicConfigurator.configure();
    StandaloneLauncher launcher =
        new StandaloneLauncher(PORT, "com.linkedin.greetings.server.rest.impl");
    launcher.start();

    System.out.println("HttpServer running on port " + PORT + ". Press any key to stop server");
    System.in.read();

    launcher.stop();
  }
}

rest.li will scan all resource classes in the specified package and initialize REST endpoints/routes for these resources. Now that the server is running, let's see if it works...
curl'ing the server

> curl -v http://localhost:1338/greetings/1
* About to connect() to localhost port 1338 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 1338 (#0)
> GET /greetings/1 HTTP/1.1
> User-Agent: curl/7.19.6 (i386-apple-darwin9.8.0) libcurl/7.19.6 OpenSSL/0.9.8k zlib/1.2.3
> Host: localhost:1338
> Accept: */*
>
< HTTP/1.1 200 OK
< X-LinkedIn-Type: com.linkedin.greetings.api.Greeting
< Content-Type: application/json
< Content-Length: 52
< Server: Jetty(6.1.26)
<
* Connection #0 to host localhost left intact
* Closing connection #0
{"id":1,"message":"Hello, world!"}

In the output above, we have

    a GET request is made to the /greetings/1 resource. /greetings is a collection of greeting entities and the "/1" identifies a single greeting entity within the greetings collection. Again, this obviously a contrived example.
    The server responds with an application/json response.

Generate the IDL and client stubs

Now, we're probably not going to be using curl or Apache HttpClient to interact with RESTful services in production, so we're going to need some client stubs. rest.li, in conjunction with data schemas, generates an intermediary REST IDL off the server source code. This IDL is exported from the server as a versioned artifact and is the only artifact shared between the client and server.

To generate the IDL, add code to the gradle build script, you can see the generateIdl task in the example build script, which specifies, among other things, the input resources and output dir. In this case, it looks at the GreetingsResource.java file to generate the REST IDL, in the src/codegen/greetings/ directory.
greetings.restspec.json (REST IDL)

{
  "name" : "greetings",
  "path" : "/greetings",
  "schema" : "com.linkedin.greetings.api.Greeting",
  "doc" : "A trivial REST endpoint",
  "collection" : {
    "identifier" : {
      "name" : "id",
      "type" : "long"
    },
    "supports" : [ "get" ],
    "entity" : {
      "path" : "/greetings/{id}"
    }
  }
}

To generate Java client stubs off the IDL, TODO!

The generated client is composed of typed "URIBuilders", which are generated to mirror the resource hierarchy and expose IDL-declared operations on each resource. Here's
Write a client app

Our code-generated "URI builders" build URIs for rest.li's RestClient, which, like rest.li server, is backed by R2. In the app below, we first use the client to execute a GET request on the /greetings/1 resource, followed by a POST request to change the message.
A Hello, world client

public class GreetingApp
{
  private static final GreetingsBuilders GREETINGS_BUILDERS = new GreetingsBuilders();

  public static void main(String[] args) throws Exception
  {
    BasicConfigurator.configure();
    Client r2Client = new TransportClientAdapter(new HttpClientFactory().getClient(Collections.<String, String>emptyMap()));
    RestClient restClient = new RestClient(r2Client, "http://localhost:1338/");

    // GET
    Request<Greeting> request = GREETINGS_BUILDERS.get().id(1L).build();
    ResponseFuture<Greeting> future = restClient.sendRequest(request);
    Response<Greeting> greetingResponse = future.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // POST
    Greeting greeting = new Greeting(greetingResponse.getEntity().data().copy());
    greeting.setMessage("This is a new message!");

    Request<EmptyRecord>  writeRequest = GREETINGS_BUILDERS.update().id(1L).input(greeting).build();
    restClient.sendRequest(writeRequest).getResponse();

    // GET again, to verify that our POST worked.
    Request<Greeting> request2 = GREETINGS_BUILDERS.ge{warning:title=Stale Content}

This document is out-of-date and no longer maintained. It is kept for historical purposes.

See the rest.li multiproduct quick start
{warning}
Introduction

rest.li is a JAX-RS-inspired REST framework, focusing on building standardized REST APIs with "type-safe" client bindings. It is distinguished by:

    Server-code-driven API definition via annotations and class structure
    Simple, code-generated IDL. Not as generic as WADL, but we believe this to be a good thing
    Rich, code-generated clients (driven off IDL: no server binary dependencies)
    Packaged REST solution: transport (R2), discovery/load balanacing (D2) and data model (DataMap/Avro)

This document shows you how to get started with the framework, glossing over design decisions and deeper framework documentation. We'll walk setting up through a trivial "Hello, world!" app, along with a richer "Greetings" REST interface that is integrated into /network (container, li-spring).
{info:title=Source}

You'll find all this source, along with build scripts and scaffolding in our pegasus repository. You'll need to install gradle to run the build.

> svn co svn+ssh://svn.corp.linkedin.com/netrepo/pegasus/trunk pegasus
> cd pegasus/restli-server-examples
> cat README.txt

{info}
Hello World, rest.li style

This is a minimal, contrived example demonstrating just how easy it is to get a REST interface up and running. It is located (currently) in the pegasus branch, in the rest-framework-server-example module.
Data definition

All rest.li endpoints export schema-driven data models. Thus, the first step in building an endpoint is to define your data schema. We'll be using this one for our example:
Greeting.pdsc (located in restli-server-examples/src/main/pegasus/com/linkedin/restli/examples/greetings/api)

{
  "type": "record",
  "name": "Greeting",
  "namespace": "com.linkedin.restli.examples.greetings.api",
  "doc": "A greeting",
  "fields": [ {"name": "id", "type": "long"},
              {"name": "message", "type": "string", "doc": "A Message"}]
}

The file above is fairly self-explanatory and should be very familiar to anyone who's worked with Avro schemas, especially within our new Tracking system.
Generating Java record templates

Next, we'll need a Java representation of the schema for use in our server and client code. To do this, we run a code generator on the pdsc file to create a Java RecordTemplate, which is a type-safe data stub wrapping a generic, untyped DataMap.

In 1132 and later branches of network, the code generator has been integrated in to the ant targets. If your directory is janus/rest-api/, create a subdirectory named "r2-models" (it must be named r2-models) and put your *.pdsc files in there. To generate the Java Record Template classes, run: "ant codegen-r2", which will generate the java files in the
<buildhome>/_codegen/java/<namespace> directory. All generated classes will be kept here, do not move classes from here. In your IDE, simply add the _codegen/java directory as a source directory.

In pegasus, the code generator is also integrated into the gradle targets.

The resulting Java class has the following structure:

Interface definition

Next, we need to create a REST interaction layer to fetch and manipulate the data. The rest.li approach is to do this entirely in Java, via annotations and overridable template methods. rest.li models resources as collections and entities. For this trivial "Hello, world!" example, we'll define a collection of 'greetings':
GreetingsResource.java

package com.linkedin.greetings.server.rest.impl;

// ... imports ...

/**
 * A trivial REST endpoint
 */
@RestLiCollection(name="greetings")
public class GreetingsResource extends CollectionResourceTemplate<Long, Greeting>
{
  @Override
  public Greeting get(Long key)
  {
    return new Greeting().setId(key)
                         .setMessage("Hello, world!");
  }
}

In the class above, note:

    The @RestLiCollection annotation marks this calls as a REST collection. The name 'greetings' is used in the URI path (/greetings). By default, resources are located at the root of the path. In more complicated examples, you'll find nested resources that define a 'parent' resource class.
    We extend CollectionResourceTemplate, which defines a collection of canonical REST operations applicable to collection resources (learn more about this in the rest.li documentation).
        Note that this collection resource class is parameterized with a key (Long) and value (Greeting)
    We override just one of the available REST operations (get) to return a simple "Hello, world!" response. Other operations that can be overridden are create(), delete(), update(), and batchGet(). Special-purpose RPC-like actions are also available.

Booting up the server

Next, we need to boot up a server that hosts our GreetingsResource REST endpoint. rest.li currently integrates with LinkedIn's new R2 server, though we could conceivably plug in other servers/containers in the future (servlet-based, etc). Below, we define a simple main method that initializes the rest.li dispatcher and plugs into an R2 server. Note that this code goes away when running in /network within an li-spring container (see next example).
RestLiExamplesServer

package com.linkedin.rest.li.examples;

// ... imports ...

public class RestLiGreetingsServer
{
  public static final int PORT = 1338;

  public static void main(String[] args) throws IOException
  {
    BasicConfigurator.configure();
    StandaloneLauncher launcher =
        new StandaloneLauncher(PORT, "com.linkedin.greetings.server.rest.impl");
    launcher.start();

    System.out.println("HttpServer running on port " + PORT + ". Press any key to stop server");
    System.in.read();

    launcher.stop();
  }
}

rest.li will scan all resource classes in the specified package and initialize REST endpoints/routes for these resources. Now that the server is running, let's see if it works...
curl'ing the server

> curl -v http://localhost:1338/greetings/1
* About to connect() to localhost port 1338 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 1338 (#0)
> GET /greetings/1 HTTP/1.1
> User-Agent: curl/7.19.6 (i386-apple-darwin9.8.0) libcurl/7.19.6 OpenSSL/0.9.8k zlib/1.2.3
> Host: localhost:1338
> Accept: */*
>
< HTTP/1.1 200 OK
< X-LinkedIn-Type: com.linkedin.greetings.api.Greeting
< Content-Type: application/json
< Content-Length: 52
< Server: Jetty(6.1.26)
<
* Connection #0 to host localhost left intact
* Closing connection #0
{"id":1,"message":"Hello, world!"}

In the output above, we have

    a GET request is made to the /greetings/1 resource. /greetings is a collection of greeting entities and the "/1" identifies a single greeting entity within the greetings collection. Again, this obviously a contrived example.
    The server responds with an application/json response.

Generate the IDL and client stubs

Now, we're probably not going to be using curl or Apache HttpClient to interact with RESTful services in production, so we're going to need some client stubs. rest.li, in conjunction with data schemas, generates an intermediary REST IDL off the server source code. This IDL is exported from the server as a versioned artifact and is the only artifact shared between the client and server.

To generate the IDL, add code to the gradle build script, you can see the generateIdl task in the example build script, which specifies, among other things, the input resources and output dir. In this case, it looks at the GreetingsResource.java file to generate the REST IDL, in the src/codegen/greetings/ directory.
greetings.restspec.json (REST IDL)

{
  "name" : "greetings",
  "path" : "/greetings",
  "schema" : "com.linkedin.greetings.api.Greeting",
  "doc" : "A trivial REST endpoint",
  "collection" : {
    "identifier" : {
      "name" : "id",
      "type" : "long"
    },
    "supports" : [ "get" ],
    "entity" : {
      "path" : "/greetings/{id}"
    }
  }
}

To generate Java client stubs off the IDL, TODO!

The generated client is composed of typed "URIBuilders", which are generated to mirror the resource hierarchy and expose IDL-declared operations on each resource. Here's
Write a client app

Our code-generated "URI builders" build URIs for rest.li's RestClient, which, like rest.li server, is backed by R2. In the app below, we first use the client to execute a GET request on the /greetings/1 resource, followed by a POST request to change the message.
A Hello, world client

public class GreetingApp
{
  private static final GreetingsBuilders GREETINGS_BUILDERS = new GreetingsBuilders();

  public static void main(String[] args) throws Exception
  {
    BasicConfigurator.configure();
    Client r2Client = new TransportClientAdapter(new HttpClientFactory().getClient(Collections.<String, String>emptyMap()));
    RestClient restClient = new RestClient(r2Client, "http://localhost:1338/");

    // GET
    Request<Greeting> request = GREETINGS_BUILDERS.get().id(1L).build();
    ResponseFuture<Greeting> future = restClient.sendRequest(request);
    Response<Greeting> greetingResponse = future.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // POST
    Greeting greeting = new Greeting(greetingResponse.getEntity().data().copy());
    greeting.setMessage("This is a new message!");

    Request<EmptyRecord>  writeRequest = GREETINGS_BUILDERS.update().id(1L).input(greeting).build();
    restClient.sendRequest(writeRequest).getResponse();

    // GET again, to verify that our POST worked.
    Request<Greeting> request2 = GREETINGS_BUILDERS.get().id(1L).build();
    ResponseFuture<Greeting> future2 = restClient.sendRequest(request2);
    greetingResponse = future2.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // shut down client
    FutureCallback<None> futureCallback = new FutureCallback<None>();
    r2Client.shutdown(futureCallback);
    futureCallback.get();

  }
}

Analyzing the code above, we have

    A couple lines to initialize a RestClient. TODO This is already componentized in /network and will be simpler with D2 dynamic discovery integration
    We use the code-generated GreetingsCollectionRequestBuilder() to build an entity URI for the greeting with id=1.
    RestClient returns a Future, allowing the client to not block on the response
    In this case, we immediately get() the response, which includes the response entity, along with other metadata (status code, headers)
    Note that the entire invocation is type-safe: the URI builder is parameterized with the response entity type (Greeting). There are no casts.
t().id(1L).build();
    ResponseFuture<Greeting> future2 = restClient.sendRequest(request2);
    greetingResponse = future2.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // shut down client
    FutureCallback<None> futureCallback = new FutureCallback<None>();
    r2Client.shutdown(futureCallback);
    futureCallback.get();

  }
}

Analyzing the code above, we have

    A couple lines to initialize a RestClient. TODO This is already componentized in /network and will be simpler with D2 dynamic discovery integration
    We use the code-generated GreetingsCollectionRequestBuilder() to build an entity URI for the greeting with id=1.
    RestClient returns a Future, allowing the client to not block on the response
    In this case, we immediately get() the response, which includes the response entity, along with other metadata (status code, headers)
    Note that the entire invocation is type-safe: the URI builder is parameterized with the response entity type (Greeting). There are no casts.

    Greeting greeting = new Greeting(greetingResponse.getEntity().data().copy());
    greeting.setMessage("This is a new message!");

    Request<EmptyRecord>  writeRequest = GREETINGS_BUILDERS.update().id(1L).input(greeting).build();
    restClient.sendRequest(writeRequest).getResponse();

    // GET again, to verify that our POST worked.
    Request<Greeting> request2 = GREETINGS_BUILDERS.get().id(1L).build();
    ResponseFuture<Greeting> future2 = restClient.sendRequest(request2);
    greetingResponse = future2.get();

    System.out.println(greetingResponse.getEntity().getMessage());

    // shut down client
    FutureCallback<None> futureCallback = new FutureCallback<None>();
    r2Client.shutdown(futureCallback);
    futureCallback.get();

  }
}

Analyzing the code above, we have

    A couple lines to initialize a RestClient. TODO This is already componentized in /network and will be simpler with D2 dynamic discovery integration
    We use the code-generated GreetingsCollectionRequestBuilder() to build an entity URI for the greeting with id=1.
    RestClient returns a Future, allowing the client to not block on the response
    In this case, we immediately get() the response, which includes the response entity, along with other metadata (status code, headers)
    Note that the entire invocation is type-safe: the URI builder is parameterized with the response entity type (Greeting). There are no casts.
