---
layout: post
title: "Evolutionary Architecture and Fitness Functions"
date: 2026-07-05
slug: evolutionary-architecture-fitness-functions
categories: [architecture, engineering]
tags: [evolutionary-architecture, fitness-functions, architecture-governance, quality-attributes, continuous-delivery]
author: "Alberto Ruiz"
excerpt: "How to incorporate continuous evaluation mechanisms to preserve relevant architectural properties as software evolves."
image: /assets/images/posts/evolutionary-architecture-fitness-functions/header.webp
image_alt: "Scale model of a building undergoing modular expansion, with alignment tools checking its structure."
published: true
---

Reading time: 4 min

Throughout an application's lifetime, the decisions we make when defining its architecture are subject to changes in business needs, available technologies and our understanding of the system.

In the [article on quality attributes](/en/blog/2026/04/03/quality-attributes-software-architecture/), I discussed the importance of identifying the conditions a solution needs to satisfy and how we can evaluate architectural decisions contributing to them.

I find it particularly interesting to extend this way of working to software evolution. Some of the properties we want to preserve can be checked periodically or whenever a change is made.

## Architectural evolution

In 2017, Neal Ford, Rebecca Parsons and Pat Kua published Building Evolutionary Architectures, a book examining how systems can evolve through incremental changes and evaluation mechanisms.

In the [book's foreword](https://martinfowler.com/articles/evo-arch-forward.html), Martin Fowler emphasises the importance of small changes and feedback loops that allow us to learn from system behaviour.

The authors use the concept of a fitness function, originating in evolutionary computing, to evaluate architectural characteristics and guide their evolution.

Consider a company managing facility inspection records. Its application includes modules responsible for scheduling inspections, managing results and issuing reports.

One architectural decision might be to prevent scheduling code from depending on the internal implementation of the reporting module. This separation would make it easier to modify document generation without unnecessarily affecting scheduling rules.

As several teams introduce new functionality, dependencies may emerge that contradict the original decision. If the only check takes place during an architectural review every few months, the problem may be discovered after a considerable number of components have already been affected.

## Fitness functions

An architectural fitness function allows us to evaluate the extent to which the system retains a property we consider important.

In our example, we could establish a rule examining dependencies between application modules and checking that scheduling code does not use internal types from the reporting module.

This check could run during the integration of each change through a static analysis tool or an architectural test.

If an unauthorised dependency is detected, we will have information allowing us to review the modification before integrating it. We can determine whether it is a deviation that needs correcting or whether there are sufficient reasons to revise the architectural decision.

The same approach can evaluate other aspects of the system.

Suppose those responsible for the service need record queries to maintain a certain level of performance under load. We can define a test scenario reproducing known conditions and periodically examine the results.

The comparison will only be useful if we understand the environment, workload and data used. A change in response time does not necessarily mean that a code modification caused it.

Not every fitness function produces a binary answer. Some can measure trends that help identify gradual deterioration before the system breaches an important condition.

## Incorporating checks into development

Continuous integration tools allow some of these evaluations to be performed regularly during development.

Dependency checks, contract validation and analysis of particular configurations can run before a change is integrated. In other cases, such as performance or failure recovery tests, dedicated environments and a different execution frequency may be more appropriate.

There are also characteristics that can only be adequately evaluated using information obtained during system operation.

In each case, it is worth establishing the expected response when a deviation is detected. A prohibited dependency might block code integration. A negative performance trend may require investigation before deciding whether architectural changes are necessary.

In its approach to [fitness function-driven development](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development), Thoughtworks examines how architectural objectives can be incorporated into development and how information about conformance can be obtained before changes reach production.

Automation can help teams understand those objectives and provide mechanisms for checking them without continually depending on manual review.

## The limits of evaluation

A fitness function represents a particular way of evaluating a system property. We should avoid equating that property with the indicator we have chosen to observe it.

The absence of direct dependencies between two modules does not guarantee that they can evolve independently. They may share a data structure whose modification requires changes to both components.

Similarly, achieving a particular level of test coverage does not demonstrate that an application's most important rules are correctly verified.

We need to review whether the checks continue to provide useful information as the system's characteristics change.

Trade-offs between different objectives must also be considered. A modification that reduces coupling may increase execution times for certain operations. Whether the change is appropriate depends on the importance of both aspects to the business.

Not every decision requires a dedicated fitness function. Introducing numerous checks of little significance can make software evolution harder and reduce the value of the signals teams receive.

## A form of architectural governance

Verifying certain architectural decisions through mechanisms incorporated into development is particularly interesting when several teams modify an application or when coding assistants generate some of its code.

These assistants can receive instructions about dependency organisation, but it is worth having independent mechanisms for detecting certain deviations.

Fitness functions do not replace understanding the problem or reviewing design decisions. They can help identify when particular issues require attention and assess the consequences of our modifications.

I think this is one of the most interesting contributions of evolutionary architecture: incorporating mechanisms into engineering work that allow us to learn from system evolution and revisit decisions based on information obtained during development and operation.

## References

- Neal Ford, Rebecca Parsons and Pat Kua (2017). Building Evolutionary Architectures.
- Martin Fowler (2017). [Foreword to Building Evolutionary Architectures](https://martinfowler.com/articles/evo-arch-forward.html).
- Thoughtworks. [Fitness function-driven development](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development).
