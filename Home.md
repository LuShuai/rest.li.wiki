# Home

# What is Pegasus?

Pegasus is a REST+JSON framework for building robust, scalable service architectures using dynamic discovery and simple asynchronous APIs.

Pegasus fills a niche for building RESTful service architectures at scale, offering a developer workflow for defining data and REST APIs that promotes uniform interfaces, consistent data modeling, type-safety, and compatibility checked API evolution.

# No, Really.  What is Pegasus?

Oh, you want to see some code, don't you?

Basically, pegasus is a framework where you define schema's for your data:

    {
      "name" : "Greeting", "namespace" : "com.example.greetings", "type" : "record",
      "fields" : [
        { "name" : "message", "type" : "string" }
      ]
    }

Write servers:

    @RestLiCollection(name = "greetings")
    class GreetingsResource extends CollectionResourceTemplate<Long, Message> {
      public Greeting get(Long key) {
        return new Greeting().setMessage("Good morning!");
      }
    }

And then write clients:

    Response<Greeting> response = restClient.sendRequest(new GreetingsBuilders.get().id(1L).build()).get();
    System.out.println(response.getEntity().getMessage());

And get all the benefits of a robust, scalable REST+JSON framework.

# Quickstart Guides and Examples

* [Quickstart Guide - a step-by-step tutorial on the basics](wiki/Quickstart:-A-Tutorial-Introduction-to-RestLi)

# Design Principles
* Promote uniform interfaces through consistent data modeling and REST conventions
* Seamlessly integrate a JSON serializable data layer including a data schema language and generated language bindings
* Provide published interface definitions, generated from server code
* Make calling services dead simple with generated type-safe client bindings
* Versioning with automated compatibility checking
* Simple asynchronous API
* Dynamic discovery with load balancing

# Requirements

* Java 1.6+
* Gradle 1.2+

# Documentation

* [Rest.li](wiki/Rest.li-User-Guide)
    * [Server](wiki/Rest.li-User-Guide#wiki-Server)
        * [Resources](wiki/Rest.li-User-Guide#wiki-WritingResources)
        * [Resource Types](wiki/Rest.li-User-Guide#wiki-ResourceTypes)
        * Base Operations
            * [Create](wiki/Rest.li-User-Guide#wiki-CREATE)
            * [Get](wiki/Rest.li-User-Guide#wiki-GET)
            * [Update](wiki/Rest.li-User-Guide#wiki-UPDATE)
            * [Delete](wiki/Rest.li-User-Guide#wiki-DELETE)
        * [Finders](wiki/Rest.li-User-Guide#wiki-FINDER)
        * [Actions](wiki/Rest.li-User-Guide#wiki-ACTION)
    * [Client](wiki/Rest.li-User-Guide#wiki-Client)
    * [Projections](wiki/Projections)
    * Tools
        * [IDL generation](wiki/Rest.li-User-Guide#wiki-IDLGeneratorTool)
        * [Client binding generation](wiki/Rest.li-User-Guide#wiki-ClientCodeGeneratorTool)
* [Data Schema and Templates](wiki/DATA-Data-Schema-and-Templates)
* [Dynamic Discovery](wiki/Dynamic-Discovery) (D2)
* [Request/Response](wiki/Request-Response-Framework) (R2)
* FAQs
    * [Data FAQ](wiki/Data-FAQ)
* [How to Contribute](wiki/How-To-Contribute)