---
layout: post
title: "Clean Architecture: Principles, Limits and Trade-offs"
date: 2026-05-03
slug: clean-architecture-principles-tradeoffs
categories: [architecture, engineering]
tags: [clean-architecture, software-architecture, dependency-inversion, software-design]
author: "Alberto Ruiz"
excerpt: "Dependency direction, the separation of policies from details, and the cost of preserving application boundaries."
image: /assets/images/posts/clean-architecture-principles-tradeoffs/header.webp
image_alt: "Cylindrical core surrounded by concentric layers of different materials, with separate samples of each layer."
published: true
---

Reading time: 4 min

When organising the software of an enterprise application, one of the decisions that can have the greatest influence on its maintainability is how to establish relationships between the rules that determine its behaviour and the technological mechanisms that enable it to operate.

In the [article on SOLID principles](/en/blog/2026/04/30/solid-principles-managing-software-complexity/), I discussed how dependency inversion can help limit the impact of certain technological changes.

I would like to explore this question further through Clean Architecture, an approach to organising software that I find particularly interesting when an application needs to evolve over a long period.

## The direction of dependencies

In 2012, Robert C. Martin published an [article on Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), bringing together ideas found in other architectural approaches, including Alistair Cockburn's Hexagonal Architecture and Jeffrey Palermo's Onion Architecture.

One of its fundamental elements is the Dependency Rule: source code dependencies must point towards the application's inner policies.

In his familiar representation using concentric circles, Martin distinguishes entities, use cases, interface adapters and infrastructure mechanisms. These divisions separate decisions concerning the business and the application from those concerning its surrounding technologies.

Each circle does not need to be represented by a separate software project. What matters is establishing the responsibilities of each part and which dependencies may be introduced between them.

## Business rules and use cases

Consider an application that allows an insurance company to process requests to amend the conditions of a policy.

The business establishes which changes are permitted, when they can take effect and under which circumstances they require additional review.

These rules can be represented through entities and other components of the domain model. Some operations also need to retrieve information, check the relevant authorisations and coordinate changes affecting different parts of the application.

The use case responsible for processing an amendment can undertake that coordination and ask the domain model to evaluate the policy conditions.

This distinction is important. A rule determining whether a policy can be amended should be preserved regardless of whether the operation is requested through a portal, a mobile application or an internal process. The way the requester is identified or the result is presented may differ between these channels.

Furthermore, authorisation policies and audit requirements affect the behaviour of the use case and must be preserved regardless of the access mechanism.

## Infrastructure mechanisms

Suppose the use case needs to retrieve the policy, assess the amendment and store the result.

If the component coordinating this operation depends directly on a persistence library, decisions concerning that technology may constrain its implementation.

We can define a contract in the inner part of the application that represents the persistence operations required by the use case. The implementation that accesses a relational database will depend on that contract.

At runtime, the use case requests operations from the external component. However, the source code dependency points in the opposite direction, from the implementation towards the contract defined by the application.

This arrangement allows us to use an implementation that supplies known policies in tests without configuring a database. Integration tests will still be needed to verify the behaviour of the real implementation.

It is also worth examining how information crossing these boundaries is represented. If a use case receives persistence entities with framework-specific behaviour or returns types belonging to a web library, some technological dependency remains even though interfaces have been introduced.

## The limits of technological independence

Separating policies from technological details does not imply that all technologies can be exchanged without changing the application.

Suppose that approving a policy amendment requires updating several conditions atomically and retaining a record of the operation.

A solution based on a transactional database may provide guarantees different from those of a combination of external services that manage their own data independently.

A common interface does not remove these differences. Application contracts must represent the guarantees required by the business, and the architecture must provide mechanisms capable of preserving them.

It may also be necessary to understand certain characteristics of the storage system to design efficient queries or manage concurrent operations.

The usefulness of abstractions depends on our ability to identify which details can be isolated without concealing properties that matter to system behaviour.

## The cost of maintaining boundaries

In applications with complex business rules and different ways of accessing them, the separation proposed by Clean Architecture can make evolution and testing considerably easier.

The situation may be different in an application that simply maintains a straightforward catalogue. Introducing several data models, persistence interfaces, coordinating classes and mapping mechanisms for each operation may increase development effort without delivering a proportionate improvement.

It is worth distinguishing abstractions that protect meaningful decisions from those that merely reproduce the structure of a particular template.

Hexagonal Architecture, described by Cockburn in 2005, shares the concern for isolating the application from external mechanisms. It pays particular attention to ports and adapters, whereas Martin's representation also helps analyse the organisation of internal policies.

Both perspectives can be used together. There is no need to introduce separate structures to satisfy each of them.

I think the value of Clean Architecture lies in the criteria it offers for organising responsibilities and controlling the direction of dependencies. The particular structure should reflect the software's need to evolve, our understanding of the domain and the difficulties we want to avoid, while also considering the effort needed to maintain it.

## References

- Robert C. Martin (2012). [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
- Alistair Cockburn (2005). [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
- Microsoft. [Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).
