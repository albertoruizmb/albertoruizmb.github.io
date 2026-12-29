---
layout: post
title: "Design Patterns and Their Role in Software Engineering"
date: 2026-04-15
slug: design-patterns-software-engineering
categories: [engineering, architecture]
tags: [design-patterns, software-design, software-engineering, object-oriented-design]
author: "Alberto Ruiz"
excerpt: "The value of design patterns, their evolution, and the criteria for applying them in contemporary software engineering."
image: /assets/images/posts/design-patterns-software-engineering/header.webp
image_alt: "Different carpentry joints alongside a finished wooden bench."
published: true
---

Reading time: 5 min

A considerable part of software design involves solving problems that, although they arise in different applications, share common characteristics.

We may need to integrate a component whose interface differs from the one our application uses, introduce new ways of performing an operation, or determine how several components communicate without all depending directly on one another.

Design patterns allow us to draw on the knowledge gained from solving these kinds of problems. It is worth revisiting their foundations and considering their role in contemporary software engineering, more than thirty years after the publication of one of the most influential books on the subject.

## The origins of design patterns

One of the influences on software design patterns came from the architecture of buildings and urban spaces. In 1977, Christopher Alexander and his collaborators published [*A Pattern Language: Towns, Buildings, Construction*](https://christopher-alexander-ces-archive.org/book/a-pattern-language/), a work that collected solutions to recurring problems in the design of human environments.

In 1994, Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides, known as the *Gang of Four* (GoF), published [*Design Patterns: Elements of Reusable Object-Oriented Software*](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610).

The authors collected 23 object-oriented design patterns, describing the problems they addressed, the circumstances in which they might be appropriate, the organization of their components and the consequences of adopting each solution.

This way of presenting knowledge is particularly useful in software engineering. Two applications may implement the same pattern with different code structures, using different languages and addressing entirely unrelated business needs.

What they share is a particular design decision.

## Reusing design knowledge

Consider a company developing a shipment management application that needs to book services with several carriers.

Each carrier provides its own integration interface. One might require an HTTP request containing certain shipment details, while another uses a library with different operations and data types.

If the application components responsible for managing shipments incorporate the specifics of each carrier directly, replacing a carrier or modifying its integration may affect several parts of the system.

We can define a contract that represents the transport operations the application needs and develop adapters that translate those operations into each provider's model.

The *Adapter* pattern describes one way of addressing this kind of incompatibility. It allows us to retain a contract suited to our system's needs while making use of existing components with different interfaces.

There are, however, issues we will need to resolve when designing each integration. If one carrier confirms a booking immediately and another processes it asynchronously, the application's contract must represent that difference appropriately. A common interface does not eliminate differences in behavior between providers.

Knowing the pattern helps us organize the solution and communicate the decision to the team, but we still need to understand the characteristics of the components we are integrating.

## The GoF pattern families

The GoF catalog distinguishes three groups of patterns according to the design problems they address.

Creational patterns deal with object creation. *Abstract Factory*, for example, allows us to create families of related objects without requiring the client to know their concrete classes.

Structural patterns describe ways of composing classes and objects. Alongside *Adapter*, we find *Decorator*, which adds responsibilities to an object by composing it with other objects that conform to the same interface.

Behavioral patterns focus on the distribution of responsibilities and collaboration between objects. *Strategy* allows the algorithm used to perform an operation to be replaced, while *Observer* helps notify interested components of changes.

This classification provides a useful starting point for studying the classical patterns, although the design problems we encounter in enterprise applications extend into other areas.

In [the article on cloud architecture patterns](/en/blog/2026/02/13/cloud-architecture-patterns/), for example, I examined how certain patterns help manage failures in remote dependencies or absorb variations in workload. In these cases, design decisions also affect the operational behavior of the system.

## The evolution of programming languages

How we implement a pattern depends on the capabilities of the languages and libraries we use.

Consider an application that allows shipments to be sorted according to different criteria, such as collection date or the priority assigned by the logistics department.

In C#, we can pass a delegate representing the comparison criterion to a sorting operation. This allows us to change the behavior of the operation without defining a class hierarchy for each criterion.

The idea of separating the comparison algorithm from the sorting algorithm is consistent with the intent of *Strategy*. The language features allow us to express it through a relatively simple solution.

A class that encapsulates the strategy may be more appropriate when it needs to maintain state, use other services or provide several related operations.

It is useful to study patterns in terms of the decisions they represent, taking into account the capabilities of each technological environment. Reproducing the class structures of the original examples literally may lead us to introduce elements that are no longer necessary.

## The cost of introducing a pattern

Identifying a problem that could be addressed by a pattern does not mean we should adopt it immediately.

Returning to carrier integration, separating the application from an external provider's interface may be justified even if we initially use only one carrier. This separation can make testing easier and limit the scope of integration changes.

Developing a generic mechanism from the outset to discover and dynamically load adapters, allowing third parties to add new integrations without modifying the application, would be a different matter.

Without such a requirement, we are probably introducing a mechanism that will need to be maintained and tested without providing a benefit the organization can make use of.

It is worth considering the cost of introducing a particular structure and the difficulties we might encounter if we decided to introduce it later. Automated testing and refactoring can help us evolve the design as our understanding of the problem improves.

## Patterns in AI-assisted development

Coding agents can generate implementations of well-known patterns and use these concepts when modifying an application's design.

When preparing a specification, I find it more useful to describe the dependencies we want to avoid, the behavior we need to preserve and the extensions the system must support than to simply ask for several patterns to be applied.

We can also specify a particular pattern when we have evaluated the alternatives and consider it an appropriate representation of the solution.

Reviewing the generated code should allow us to check that the design addresses these needs. The ease with which we can produce code does not necessarily reduce the effort required to understand, test and maintain it.

## An engineering perspective

I believe that knowledge of design patterns remains important for professionals who develop and design software. Studying them helps us recognize recurring problems, understand alternatives and discuss design decisions using a shared vocabulary.

Much of their value depends on our ability to relate that knowledge to the characteristics of the system we are developing and the needs of the people who will maintain it.

## References

- Christopher Alexander et al. (1977). [A Pattern Language: Towns, Buildings, Construction](https://christopher-alexander-ces-archive.org/book/a-pattern-language/). Oxford University Press.
- Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Martin Fowler. [Yagni](https://martinfowler.com/bliki/Yagni.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
- Microsoft. [Delegates (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/).
