---
layout: post
title: "Domain-Driven Design: Designing Software Around the Business"
date: 2026-07-31
slug: domain-driven-design-around-the-business
categories: [engineering, architecture]
tags: [ddd, domain-driven-design, software-design, software-architecture]
author: "Alberto Ruiz"
excerpt: "Business knowledge, model boundaries and architectural criteria for adopting Domain-Driven Design."
image: /assets/images/posts/domain-driven-design-around-the-business/header.webp
image_alt: "Scale model of an architecture studio divided into specialized workspaces connected by shared paths."
published: true
---

Reading time: 5 min

One of the difficulties we encounter when designing enterprise systems is translating an organisation's knowledge of its own business into software.

In the [article on the SOLID principles](/en/blog/2026/04/30/solid-principles-managing-software-complexity/), I discussed how the organisation of code and the dependencies between its components can facilitate an application's evolution.

Some design decisions require us to understand how the business operates, which concepts it uses and how its different areas of activity relate to one another.

In 2003, Eric Evans published *Domain-Driven Design: Tackling Complexity in the Heart of Software*, a book I consider particularly relevant because of the importance it places on domain knowledge in software design.

## Understanding the business domain

Consider an insurance company that needs to develop applications for selling its products, administering policies and processing claims.

Although we can identify some concepts common to these activities, understanding the rules that govern each of them requires the involvement of professionals with specialist knowledge.

For example, determining whether a claim is covered by a policy may depend on the contractual conditions, the date of the incident and the circumstances in which it occurred.

Much of this knowledge can be found in the organisation's documentation, but it may also reside in the experience of the people regularly involved in these processes.

Domain-Driven Design (DDD) places particular emphasis on collaboration between domain experts and the professionals who design and implement the software.

The domain model develops as we gain a better understanding of the problem. During this process, we may encounter situations we had not initially considered or discover differences in interpretation among the people involved in the project.

Resolving these issues is part of the design work itself.

## Language and the domain model

One of Evans's most interesting proposals is the use of a ubiquitous language shared by domain experts and developers.

This language is built around the model and used both in discussions about the business and in the design and implementation of the software.

In our example, there may be important differences between concepts such as policyholder, insured person and beneficiary. The same person may fulfil several of these roles, depending on the terms of the contract.

If we use the concept of customer interchangeably in our code to represent any of these people, it may become difficult to express some of the rules governing the insurance contract.

Incorporating these distinctions into the model facilitates communication between those who define the business rules and those who implement them.

If domain experts use the same expression to refer to different concepts, we may need to revise the model or better define the context in which that expression is used.

## The boundaries of the model

In larger organisations, different areas of activity often have their own information models.

In an insurance company, the sales area needs certain personal details to prepare a quotation. Policy administration needs to manage contractual relationships, while the claims area may need information about the damage sustained and the people affected.

Even if a common identifier allows us to relate this information, each area has different needs.

Domain-Driven Design addresses this problem through the concept of a *bounded context*, a boundary within which a particular model and its language have a coherent meaning.

It is important to distinguish subdomains, which we identify when analysing the business, from bounded contexts, which we establish when organising our software models. Although the two are related, they do not necessarily correspond one to one. Nor do context boundaries need to coincide with the organisation's departmental boundaries.

From an architectural perspective, studying the relationships between these contexts is particularly interesting.

A claims management system may need to consult the coverage and conditions of an insurance policy. It does not need to incorporate the entire model used by the policy administration system to do so.

We can establish integration contracts that provide the necessary information and, where appropriate, transform it so that it can be interpreted within the claims context.

Evans introduces the concept of a *context map* to represent the relationships between different contexts. Alongside dependencies between models, it is useful to understand how the responsible teams collaborate and how changes to integration contracts are managed.

These boundaries can guide the organisation of application modules or help identify potential independent services. Identifying them does not necessarily mean we should adopt a microservices architecture.

## From model to code

DDD also provides patterns for representing domain concepts and behaviour in software.

Entities represent elements whose identity matters over time. Value objects represent concepts that we distinguish by their characteristics, such as a monetary amount or a coverage period.

Aggregates establish consistency boundaries within the model. The aggregate root controls changes affecting the group and protects the invariants that must be maintained.

Consider a simplified rule in the claims management process: compensation can only be authorised once a claim has been accepted.

We could represent this operation in an entity within our model using a method such as the following:

```csharp
public void AuthorizeCompensation(decimal amount)
{
    if (Status != ClaimStatus.Accepted)
        throw new InvalidOperationException(
            "The claim must be accepted.");

    if (amount <= 0m)
        throw new ArgumentOutOfRangeException(nameof(amount));

    CompensationAmount = amount;
    Status = ClaimStatus.CompensationAuthorized;
}
```

If state changes are made through the model's operations and we prevent other components from modifying these properties directly, we can keep the rules governing the claim's lifecycle in one place.

This example represents only two constraints in a process that, in a real system, might require other checks and the involvement of different components.

When rules affect multiple aggregates or contexts, we need to design coordination mechanisms appropriate to the business's consistency requirements.

## When to adopt Domain-Driven Design

Not all enterprise applications have the same degree of complexity.

An application intended to maintain a simple catalogue of document types can probably be implemented using conventional data retrieval and maintenance operations.

Developing an insurance pricing system, by contrast, may require considerable domain knowledge and a significant capacity to incorporate new commercial rules.

One of the contributions of strategic DDD is identifying the *core domain* and distinguishing the capabilities that help differentiate the organisation from those that provide supporting or generic functions.

This perspective is useful when deciding where to invest engineering resources and which capabilities could be addressed through existing products or simpler solutions.

I also see no need to systematically associate DDD with other architectural approaches such as CQRS or Event Sourcing. Although they can complement one another, their adoption should reflect the specific needs of the system.

## An architectural perspective

The foundations of Domain-Driven Design are also relevant to AI-assisted development.

A well-defined domain model, accompanied by a shared language and sufficiently precise business rules, can serve as a reference when preparing specifications and evaluating code generated by a coding agent.

The quality of these specifications will depend, to a considerable extent, on the knowledge we have acquired about the business.

I believe one of DDD's most valuable contributions remains the importance it attaches to this ongoing work of understanding the domain.

In complex enterprise systems, collaboration between domain experts and engineering teams can influence both the quality of the solution and the technological decisions we make during its development.

## References

- Eric Evans (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley.
- Eric Evans (2014). *Domain-Driven Design Reference: Definitions and Pattern Summaries*.
- Vaughn Vernon (2013). *Implementing Domain-Driven Design*. Addison-Wesley.
- Martin Fowler. [Domain Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html).
- Martin Fowler. [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html).
- Microsoft. [Design a microservice domain model](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model).
- Microsoft. [Design validations in the domain model layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-model-layer-validations).
