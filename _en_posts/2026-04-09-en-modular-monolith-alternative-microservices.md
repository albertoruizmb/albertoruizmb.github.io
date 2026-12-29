---
layout: post
title: "The Modular Monolith as an Alternative to Microservices"
date: 2026-04-09
slug: modular-monolith-alternative-microservices
categories: [architecture, engineering]
tags: [modular-monolith, microservices, software-design, software-architecture]
author: "Alberto Ruiz"
excerpt: "How to design module boundaries, dependencies and data ownership without unnecessarily distributing application execution."
image: /assets/images/posts/modular-monolith-alternative-microservices/header.webp
image_alt: "Building cross-section with independent rooms under one roof and a shared utility core."
published: true
---

Reading time: 5 min

In [Monoliths, Microservices and the False Dichotomy](/en/blog/2026/01/02/monolith-vs-microservices/), I reflected on the importance of distinguishing between the logical separation of application responsibilities and their distribution into independently deployable units.

I would now like to explore one of the alternatives discussed there: the modular monolith. Although the concept is straightforward, designing this kind of application involves decisions that will significantly shape its evolution.

## Organising the application into modules

Consider an application for managing industrial equipment rental. Among other functions, it must maintain an equipment catalogue, manage rental contracts and schedule maintenance work.

We could organise the application into technical layers, placing all controllers in one project, business rules in another and persistence implementations in a third.

This separation can be useful, but it does not guarantee that the rules governing contracts can evolve independently of those determining when equipment needs maintenance.

Another possibility is to organise the application into modules that group responsibilities associated with different business capabilities. Each module could retain its own internal organisation and provide a limited set of operations to the rest of the application.

In his 1972 paper on [the criteria for decomposing systems into modules](https://doi.org/10.1145/361598.361623), David Parnas examines the importance of the decisions we use to establish these divisions. His proposal to conceal certain design decisions within modules remains highly relevant.

In a modular monolith, boundaries are established within an application that is generally deployed as a single unit. Separation depends not on the presence of a network between components, but on how we have designed their responsibilities and controlled their dependencies.

## Contracts between modules

In our application, the rental module may need to know whether a piece of equipment is fit for use during a given period. Some of that information comes from the maintenance module.

We could provide an operation to check equipment fitness for that interval, avoiding the need for the rental module to interpret maintenance records directly.

In .NET, for example, we could define a small project for maintenance contracts and another for their implementation. The rental module would depend on the contracts, while the project responsible for composing the application would know which implementations to use.

The contract could receive an equipment identifier and the proposed rental dates, returning a result that indicates whether any maintenance restrictions exist. The rules used to determine that result would remain within the responsible module.

Naturally, checking whether equipment is fit for use does not amount to reserving it. If two concurrent operations attempt to rent the same equipment, we need additional mechanisms to protect allocation capacity and coordinate possible changes to the maintenance schedule.

Separation between modules should help us identify where these responsibilities lie and what guarantees their contracts must provide.

## Data ownership

A particularly important question is how to organise persistence.

Modules can share a database instance without all of them needing to know about or modify every table. In a relational database, we could establish separate schemas and limit each module's operations on the data belonging to others.

The maintenance module should be responsible for changes to its maintenance work and for the rules governing equipment fitness. The rental module would be responsible for contractual conditions and equipment allocations.

If both directly use each other's tables, we have a dependency that may not be visible in the code contracts. A change to the data structure could require modifications in different modules, even though we have separated their projects.

Sharing a database also has advantages. We can perform transactional operations spanning several responsibilities when justified by consistency requirements. However, it is worth documenting these cases and coordinating changes through module contracts, rather than allowing direct access to other modules' tables to become the usual integration mechanism.

For queries combining information from different areas, it may be reasonable to build a dedicated read representation. The cost of keeping it up to date should be weighed against alternatives, especially when the data needs to reflect recent changes.

## Preserving boundaries

Project structure and visibility modifiers in a language such as C# allow us to limit access to certain parts of an application. We can also include tests to check that references between projects do not violate the dependency rules we have established.

However, these techniques do not guarantee modularity on their own. A public interface that exposes all the persistence details of a module can create as much coupling as direct access to its implementation.

It is worth periodically reviewing what information modules share, which modifications require changes across several areas and whether the responsibilities assigned to them still make sense as we learn more about the business.

## When to distribute the application

In his 2015 article [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html), Martin Fowler suggested considering an initially monolithic architecture when we do not yet understand the boundaries that should be established between services. He also warned about the difficulties of subsequently separating an application with too many internal dependencies.

A modular monolith need not represent an intermediate stage on the way to microservices. It can remain a suitable architecture throughout the application's lifetime.

In certain cases, needs will arise that justify extracting a module. For example, if processing maintenance schedules consumes substantially more resources than the rest of the application, we may wish to scale it independently. We may also need different deployment cycles or isolation from certain failures.

Extraction requires revisiting issues that we could previously address within a single process: remote communication, latency, network errors, contract compatibility and data consistency. A local transaction spanning two modules cannot simply be carried over to two services that manage their data independently.

Good internal boundaries therefore make architectural evolution easier, but do not eliminate the work involved in distributing the application.

I think one advantage of the modular monolith is that it allows us to devote much of our design effort to understanding application responsibilities and their relationships, while retaining a relatively straightforward operating model. The decision to distribute those responsibilities can be made when we have sufficient information about the benefits we expect to gain and the costs we are willing to accept.

## References

- David L. Parnas (1972). [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623).
- Martin Fowler (2015). [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html).
- Microsoft. [Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).
