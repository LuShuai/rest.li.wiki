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

* "Quickstart Guide - a step-by-step tutorial on the basics":wiki/Quickstart:-A-Tutorial-Introduction-to-RestLi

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

* [Rest.li](Rest.li-User-Guide)
    * [Server](Rest.li-User-Guide#wiki-Server)
        * [Resources](Rest.li-User-Guide#wiki-WritingResources)
        * [Resource Types](Rest.li-User-Guide#wiki-ResourceTypes)
        * Base Operations
            * [Create](Rest.li-User-Guide#wiki-CREATE)
            * [Get](Rest.li-User-Guide#wiki-GET)
            * [Update](Rest.li-User-Guide#wiki-UPDATE)
            * [Delete](Rest.li-User-Guide#wiki-DELETE)
        * [Finders](Rest.li-User-Guide#wiki-FINDER)
        * [Actions](Rest.li-User-Guide#wiki-ACTION)
    * [Client](Rest.li-User-Guide#wiki-Client)
    * [Projections](Projections)
    * Tools
        * [IDL generation](Rest.li-User-Guide#wiki-IDLGeneratorTool)
        * [Client binding generation](Rest.li-User-Guide#wiki-ClientCodeGeneratorTool)
* [Data Schema and Templates](DATA-Data-Schema-and-Templates)
* [Dynamic Discovery](Dynamic-Discovery) (D2)
* [Request/Response](Request-Response-Framework) (R2)
* FAQs
    * [Data FAQ](Data-FAQ)
* [How to Contribute](How-To-Contribute)