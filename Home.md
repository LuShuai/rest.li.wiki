<p align="center"><img src=https://github.com/linkedin/rest.li/wiki/restli-logo-white-small.png></p>

Rest.li is an open source REST framework for building robust, scalable RESTful
architectures using type-safe bindings and asynchronous, non-blocking IO. Rest.li
fills a niche for applying RESTful principals at scale with an end-to-end developer
workflow for buildings REST APIs that promotes clean REST practices, uniform
interface design and consistent data modeling.

<p align="center"><a href="https://github.com/linkedin/rest.li">Source</a> | <a href="https://github.com/linkedin/rest.li/wiki">Documentation</a> | <a href="http://www.linkedin.com/groups/Restli-4855943">Discussion Group</a></p>

Features
--------

* [End-to-end framework](https://github.com/linkedin/rest.li/wiki/Rest.li-User-Guide#development-flow) for building RESTful APIs
* Approachable APIs for writing non-blocking client and server code using [ParSeq](http://rest.li/github.com/linkedin/parseq)
* Type-safe development using generated data and client bindings
* [JAX-RS](http://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services) inspired annotation driven server side resource development
* Engineered and battle tested for high scalability and high availability
* Optional [Dynamic Discovery](https://github.com/linkedin/rest.li/wiki/Dynamic-Discovery) subsystem adds client side load balancing and fault tolerance
* Backward compatibility checking to ensure all API changes are safe
* Support for batch operations, partial updates and projections
* [Web UI](https://github.com/linkedin/rest.li-api-hub) for for browsing and searching a catelog of rest.li APIs.

Website
-------
[http://rest.li](http://rest.li)

Community
---------
* Discussion Group: [Linkedin Rest.li Group](http://www.linkedin.com/groups/Restli-4855943)
* Follow us on twitter: [@rest_li](https://twitter.com/rest_li)
* Issue Tracking: [github issue tracking](https://github.com/linkedin/rest.li/issues)

Using Rest.li JARs
------------------

If you are not modifying the rest.li source code, you don't need to build rest.li.  You can simply depend on the [artifacts in the maven central repository](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.linkedin.pegasus%22). The current latest version in Maven Central is 1.15.9.

To build from source, please see [this page](https://github.com/linkedin/rest.li/wiki/Building-Rest.li-from-Source).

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
        * [Asynchronous APIs](wiki/Rest.li-User-Guide#asynchronous-resources) - How to write non-blocking request handling
    * [Client Framework](wiki/Rest.li-User-Guide#chapter-3-restli-client-framework)
        * [Generated client request builders](wiki/Rest.li-User-Guide#type-safe-builders)
        * [RestClient](wiki/Rest.li-User-Guide#restclient)
        * [Asynchronous APIs](wiki/parseq-integrated-rest-client) - How to make non-blocking REST requests using ParSeq
        * [Error Semantics](wiki/Rest.li-User-Guide#error-semantics)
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