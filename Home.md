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
