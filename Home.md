<p align="center"><img src=https://github.com/linkedin/rest.li/wiki/restli-logo-white-small.png></p>

What is Rest.li?
----------------

Rest.li is a REST+JSON framework for building robust, scalable service architectures using dynamic discovery and simple asynchronous APIs.

Rest.li fills a niche for building RESTful service architectures at scale, offering a developer workflow for defining data and REST APIs that promotes uniform interfaces, consistent data modeling, type-safety, and compatibility checked API evolution.

No, Really.  What is Rest.li?
-----------------------------

Oh, you want to see some code, don't you?

Basically, Rest.li is a framework where you define schemas for your data:

```json
    {
      "name" : "Greeting", "namespace" : "com.example.greetings", "type" : "record",
      "fields" : [
        { "name" : "message", "type" : "string" }
      ]
    }
```

Write servers:

```java
    @RestLiCollection(name = "greetings")
    class GreetingsResource extends CollectionResourceTemplate<Long, Greeting> {
      public Greeting get(Long key) {
        return new Greeting().setMessage("Good morning!");
      }
    }
```

And then write clients:

```java
    Greeting response = restClient.sendRequest(new GreetingsBuilders.get().id(1L)).getResponseEntity();
    System.out.println(response.getMessage());
```
And get all the benefits of a robust, scalable REST+JSON framework.

Using Rest.li JARs
------------------

If you are not modifying the rest.li source code, you don't need to build rest.li.  You can simply depend on the [artifacts in the maven central repository](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.linkedin.pegasus%22). The current latest version in Maven Central is 1.15.2.

To build from source, please see [this page](https://github.com/linkedin/rest.li/wiki/Building-Rest.li-from-Source).

Twitter Account
---------------
Follow us [@rest_li](https://twitter.com/rest_li)

Discussion Group
----------------
[Linkedin Rest.li Group](http://www.linkedin.com/groups/Restli-4855943)

Quickstart Guides and Examples
------------------------------

* [Quickstart Guide - a step-by-step tutorial on the basics](wiki/Quickstart:-A-Tutorial-Introduction-to-Rest.li)

Design Principles
-----------------

* Promote uniform interfaces through consistent data modeling and REST conventions
* Seamlessly integrate a JSON serializable data layer including a data schema language and generated language bindings
* Provide published interface definitions, generated from server code
* Make calling services dead simple with generated type-safe client bindings
* Versioning with automated compatibility checking
* Simple asynchronous API
* Dynamic discovery with load balancing

Requirements
------------

* Java 1.6+
* Gradle 1.8+ or SBT 0.13.0+

Documentation
-------------

Make sure to check out the [various wiki pages as well!](https://github.com/linkedin/rest.li/wiki/_pages)

* [Rest.li](wiki/Rest.li-User-Guide)
    * Getting Started
        * [Quickstart: A Tutorial Introduction to Rest.li](wiki/Quickstart:-A-Tutorial-Introduction-to-Rest.li)
    * [Architecture Intro](wiki/Rest.li-User-Guide#wiki-ArchitectureOverview)
        * [Server-side Data Flow](wiki/Rest.li-User-Guide#wiki-ServerDataFlow)
        * [Client-side Data Flow](wiki/Rest.li-User-Guide#wiki-ClientDataFlow)
        * [Development Flow](wiki/Rest.li-User-Guide#wiki-DevelopmentFlow)
    * [Server Framework](wiki/Rest.li-User-Guide#wiki-Server)
        * [Resources](wiki/Rest.li-User-Guide#wiki-WritingResources)
        * [Resource Types](wiki/Rest.li-User-Guide#wiki-ResourceTypes)
        * Base Operations - [Create](wiki/Rest.li-User-Guide#wiki-CREATE), [Get](wiki/Rest.li-User-Guide#wiki-GET), [Update](wiki/Rest.li-User-Guide#wiki-UPDATE), [Delete](wiki/Rest.li-User-Guide#wiki-DELETE)
        * [Finders](wiki/Rest.li-User-Guide#wiki-FINDER)
        * [Actions](wiki/Rest.li-User-Guide#wiki-ACTION)
    * [Client Framework](wiki/Rest.li-User-Guide#chapter-3-restli-client-framework)
        * [Generated client request builders](wiki/Rest.li-User-Guide#type-safe-builders)
        * [RestClient](wiki/Rest.li-User-Guide#restclient)
        * [Error Semantics] (wiki/Rest.li-User-Guide#error-semantics)
    * [Projections](wiki/Projections)
    * [Projections in Java](wiki/How-to-use-projections-in-Java)
    * [Partial Updates](wiki/Rest.li-User-Guide#wiki-creating-partial-updates) - How to create patches
    * [Dependency Injection](wiki/Rest.li-User-Guide#wiki-DependencyInjection) incl. Guice & Spring integration
    * [Compression](wiki/Compression) incl. snappy, deflate, gzip
    * [Validation](wiki/Rest.li-User-Guide#validation)
    * Language Support
        * Java - Native
        * [Scala](wiki/Scala-Integration)
    * Specifications
        * [Wire protocol](wiki/Rest.li-Protocol)
        * [.restspec.json format (aka "idl")](wiki/Rest.li-.restspec.json-Format)
    * Tools
        * [IDL generation](wiki/Rest.li-User-Guide#wiki-IDLGeneratorTool)
        * [Client binding generation](wiki/Rest.li-User-Guide#wiki-ClientCodeGeneratorTool)
        * [Gradle build integration](wiki/Gradle-build-integration)
        * [SBT build integration](https://github.com/linkedin/rest.li-sbt-plugin) (provided in a separate github project)
* [Data Schema and Templates](wiki/DATA-Data-Schema-and-Templates)
    * [Schema Language](wiki/DATA-Data-Schema-and-Templates#schema-definition)
    * [JSON Serialization](wiki/DATA-Data-Schema-and-Templates#how-to-serialize-data-to-json)
    * [Validation](wiki/DATA-Data-Schema-and-Templates#data-to-schema-validation)
    * [DataMaps](wiki/DATA-Data-Schema-and-Templates#the-data-layer)
    * [Data Templates](wiki/DATA-Data-Schema-and-Templates#the-data-template-layer)
* [Dynamic Discovery](wiki/Dynamic-Discovery) (D2)
* [Request/Response](wiki/Request-Response-Framework) (R2)
* Best Practices
    * [Modeling resources](wiki/Modeling-Resources-with-Rest.li)
* FAQs
    * [Data FAQ](wiki/Data-FAQ)
* [Checking Out/Building] (wiki/Building-with-Rest.li)
* [How to Contribute](wiki/How-To-Contribute)
