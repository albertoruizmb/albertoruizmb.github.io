---
layout: post
title: "Hexagonal Architecture: Protecting the Application Core"
date: 2026-08-15
slug: hexagonal-architecture
categories: [engineering, architecture]
tags: [hexagonal-architecture, ports-and-adapters, software-architecture, dependency-inversion]
author: "Alberto Ruiz"
excerpt: "Ports, adapters and dependency direction as criteria for protecting business rules and facilitating software evolution."
image: /assets/images/posts/hexagonal-architecture/header.webp
image_alt: "Hexagonal core with six peripheral adapters featuring different connection types."
published: true
---

Reading time: 5 min

An important decision when designing an application is how far its logic should depend on the technologies used to access it, store information or communicate with other systems.

In [the article on SOLID principles](/en/blog/2026/04/30/solid-principles-managing-software-complexity/), I discussed how we can organize dependencies between components to limit the scope of certain changes. Hexagonal architecture applies some of this reasoning to the design of application boundaries.

## The origins of hexagonal architecture

In September 2005, Alistair Cockburn published his proposal for hexagonal architecture, also known as *Ports and Adapters*.

One of his motivations was to make it possible to develop and test an application's behavior without needing its user interface or the storage systems it would use in production.

When business rules are scattered across web controllers, visual components and database procedures, it is difficult to verify the application's behavior without using those technologies.

Cockburn proposed organizing software by distinguishing the application from the external elements it interacts with. The hexagon was a graphical way of representing this separation without giving the user interface or the database a privileged position. The number of sides does not determine the number of interfaces the system must provide.

## Ports and adapters

Consider an application that processes requests to participate in a training program. The program rules determine who can participate and what information must be consulted before assessing eligibility.

A request may originate from a web portal, a personnel management system or an automated process. The application also needs to retrieve information about the person from a corporate directory.

We can define the operations through which an assessment is requested and those the application needs to obtain the required data.

In hexagonal architecture terminology, ports represent these forms of interaction, defined according to their purpose. Adapters connect them to the specific technologies we use.

An HTTP controller and an import process can use the same inbound port to request assessments. An outbound adapter, meanwhile, can query the corporate directory through an API and transform the returned data into the model the application requires.

The distinction between primary and secondary ports concerns who initiates the interaction. With primary ports, an external element uses an application capability; with secondary ports, the application requires a capability from its environment. Both can exchange information in either direction.

## The direction of dependencies

Suppose one of the program's rules requires participants to be active employees who have completed prerequisite training.

We could represent the assessment using the following illustrative C# snippet:

```csharp
public record ParticipantProfile(
    bool IsActiveEmployee,
    bool HasCompletedPrerequisite);

public interface IParticipantDirectory
{
    Task<ParticipantProfile?> FindAsync(
        string participantId,
        CancellationToken cancellationToken);
}

public sealed class AssessEligibility
{
    private readonly IParticipantDirectory directory;

    public AssessEligibility(IParticipantDirectory directory)
    {
        this.directory = directory;
    }

    public async Task<bool> ExecuteAsync(
        string participantId,
        CancellationToken cancellationToken)
    {
        var profile = await directory.FindAsync(
            participantId, cancellationToken);

        return profile is
        {
            IsActiveEmployee: true,
            HasCompletedPrerequisite: true
        };
    }
}
```

The assessment method constitutes an inbound application operation. The directory interface, in turn, represents a capability the application needs to perform it.

The implementation of the adapter that queries the corporate directory will depend on types defined by the application. The assessment code does not need to know about the HTTP library or the format of messages exchanged with the directory.

This organization applies the dependency inversion principle. Although the application requests an operation from the adapter at runtime, the source code dependency runs from the external implementation toward the internal contract.

The example simplifies the eligibility rules. Under the contract, a null result indicates that the person was not found. A communication failure must be handled differently, rather than interpreted as a negative assessment. This distinction is part of the behavior adapters must preserve.

The adapter can be selected when configuring the application, using dependency injection, without the assessment logic having to resolve it itself.

## Technology independence and testing

One advantage of this organization is that we can verify the program's rules using a directory implementation that provides known data during tests.

We can assess the behavior for different participant profiles, including the case where a person is not found, without connecting to the corporate directory.

These tests do not demonstrate that integration with the external system works correctly. We also need to verify data transformations, communication errors and the real adapter's compliance with the contract.

Technology independence has its limits, too. Replacing an external system with another may require changes to contracts if their capabilities or guarantees differ. A well-designed port isolates certain technology details, but does not eliminate differences that affect business behavior.

## Relationship with other architectural approaches

In 2008, Jeffrey Palermo described *Onion Architecture*, an organization of software around the domain model in which dependencies point toward the inner layers.

Robert C. Martin introduced *Clean Architecture* in 2012, integrating ideas from several earlier approaches and establishing an inward dependency rule. His description distinguishes, among other elements, entities, use cases and interface adapters.

All three approaches share an interest in protecting business rules from certain technology details. Hexagonal architecture pays particular attention to interactions across application boundaries, while the other two describe the organization of its internal layers in greater detail.

We can also combine these ideas with [Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/). DDD provides guidance for understanding the business and developing its models, while ports and adapters help establish relationships between an application and its environment. A complex domain model is not a prerequisite for hexagonal architecture.

## Application boundaries

In .NET, we can use separate projects to prevent application code from referencing infrastructure components. These boundaries can also be maintained through modules within a single project, reinforced by reviews or architecture tests.

A port does not need to take the form of a C# interface for every class. It can be expressed through public operations, functions or contracts that group related capabilities.

For a simple data maintenance application, introducing numerous abstractions and transformations can involve effort that is difficult to justify. In systems with significant business rules, different access channels or external dependencies subject to change, establishing some of these boundaries can make development and maintenance considerably easier.

I find it particularly useful to assess an architecture in terms of the dependencies it allows us to control and the tests we can perform independently. The distribution of code across folders and projects should follow from these decisions.

## References

- Alistair Cockburn (2005). [Hexagonal Architecture (Ports and Adapters)](https://alistair.cockburn.us/hexagonal-architecture/).
- Martin Fowler (2004). [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html).
- Jeffrey Palermo (2008). [The Onion Architecture: part 1](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/).
- Robert C. Martin (2012). [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
