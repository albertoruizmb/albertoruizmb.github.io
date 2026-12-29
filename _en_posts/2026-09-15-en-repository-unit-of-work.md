---
layout: post
title: "Repository and Unit of Work: Persistence Boundaries"
date: 2026-09-15
slug: repository-unit-of-work
categories: [engineering, architecture]
tags: [repository, unit-of-work, persistence, entity-framework-core, software-architecture]
author: "Alberto Ruiz"
excerpt: "Repositories, units of work and Entity Framework Core: establishing persistence boundaries without duplicating responsibilities."
image: /assets/images/posts/repository-unit-of-work/header.webp
image_alt: "Archive tray with compartments for individual objects and a box grouping related documents."
published: true
---

Reading time: 5 min

In [the article on hexagonal architecture](/en/blog/2026/08/15/hexagonal-architecture/), I discussed the benefits of establishing boundaries between an application and the technologies used to store information or communicate with other systems.

In enterprise applications, a significant part of these decisions concerns persistence. We need to retrieve objects, modify their state and preserve changes in a way that respects business rules.

Repository and Unit of Work are two patterns described in *Patterns of Enterprise Application Architecture* that help organize these responsibilities. It is worth examining their contribution in light of the capabilities offered by modern persistence mechanisms.

## Repository: accessing domain objects

Consider an application that manages student enrollments in training activities. An enrollment may contain information about the student, the activity, participation conditions and changes made throughout its lifecycle.

The application needs to retrieve enrollments to perform operations such as confirming participation or requesting cancellation.

If the model is distributed across several tables in a relational database, we need to reconstruct the objects the application works with and subsequently translate their changes into the storage structures.

In Edward Hieatt and Rob Mee's description of Repository, the pattern mediates between the domain and data mapping mechanisms. It provides access to persisted objects in a way that conceptually resembles a collection of domain objects.

This allows operations using those objects to be expressed without necessarily incorporating the details of database access.

In the context of [Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/), it is particularly useful to relate repositories to aggregate roots. If enrollment constitutes an aggregate, we can retrieve its root and make changes through the model's operations without exposing independent write mechanisms for each of its internal elements.

Not every query needs to reconstruct aggregates. To display a list of activities with the number of enrolled students, it may be more appropriate to retrieve a projection of the required data directly.

## Unit of Work: coordinating changes

A business operation can affect several objects. Recording an enrollment might require adding a new entity and modifying the availability of places in an activity.

Rather than writing each change to the database immediately, we can track pending changes and apply them when the operation finishes.

Martin Fowler describes *Unit of Work* as a mechanism that identifies objects affected by a business transaction and coordinates their persistence, including the handling of concurrency issues.

In an application with custom repositories, we could use contracts such as the following (the C# snippet is illustrative):

```csharp
public interface IEnrollmentRepository
{
    Task<Enrollment?> FindAsync(
        Guid id, CancellationToken cancellationToken);

    void Add(Enrollment enrollment);
}

public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken cancellationToken);
}
```

The repository allows enrollments to be retrieved or added. The unit of work provides an operation to persist pending changes.

If we also have an activity repository and both use the same unit of work, the application service can coordinate the required changes and request their persistence when it finishes.

This arrangement requires the repositories to actually share the mechanism that tracks changes. The presence of an `IUnitOfWork` interface does not guarantee that the changes will be applied atomically.

## Entity Framework Core capabilities

Entity Framework Core already provides much of this functionality. A `DbSet<TEntity>` allows us to query entities and register operations on them. The context, `DbContext`, can track entities and detect the changes that must be written to the database.

Calling `SaveChangesAsync` persists those changes. With the usual configuration and a provider that supports transactions, the changes included in a single call are applied atomically.

The context is designed to manage a short-lived unit of work and must not be used concurrently by multiple threads. In a web application, tying its lifetime to a request can be a good option, although not every unit of work needs to coincide with an HTTP request.

Some operations require different transaction management. If several calls to `SaveChangesAsync` must participate in the same transaction, we need to establish that boundary through a suitable mechanism and consider the provider's retry strategy.

Atomicity should not be confused with the protection of every consistency rule, either. Two concurrent requests might both observe that one place remains available and attempt to reserve it simultaneously. We need to design concurrency controls and constraints that preserve the activity's capacity.

An EF Core unit of work does not, by itself, guarantee consistency between a database and an external service.

## The cost of generic repositories

It is common to encounter .NET applications that define a generic repository interface with operations for finding, adding, updating and deleting any entity.

If its implementation merely delegates each call to a `DbSet`, it is worth considering what additional problem this abstraction solves. Returning an `IQueryable<TEntity>`, for example, allows consumers to construct queries, but may also expose them to constraints associated with expression translation and deferred execution.

A repository oriented toward domain needs can offer a more precise contract. It can encapsulate decisions about retrieving an aggregate and prevent application code from needing to know its database representation.

Code reuse through generic types may be useful within persistence implementations. It does not necessarily mean that all aggregates should expose the same operations.

We can also decide to use EF Core directly from the application layer, particularly for simple data maintenance operations when we have accepted that technology dependency.

## Persistence and testing

A repository can make application logic easier to test by providing implementations that return known objects without accessing a database.

However, these tests do not verify that queries are translated correctly into SQL, that database constraints are respected or that transactions behave as expected.

EF Core's own documentation recommends considering tests with the same database management system we will use in production. When using test doubles, it is important to understand what behavior we are replacing and which aspects need to be verified through integration tests.

I find it particularly useful to distinguish abstractions that protect the model and facilitate testing from those that merely reproduce the persistence technology's interface.

The decision to introduce custom repositories or units of work should reflect the system's consistency, evolution and organizational needs, taking into account the capabilities already provided by the ORM.

## References

- Edward Hieatt and Rob Mee (2003). [Repository](https://martinfowler.com/eaaCatalog/repository.html). Patterns of Enterprise Application Architecture.
- Martin Fowler (2003). [Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html). Patterns of Enterprise Application Architecture.
- Microsoft. [Design the infrastructure persistence layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design).
- Microsoft. [DbContext Lifetime, Configuration, and Initialization](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/).
- Microsoft. [Using Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions).
- Microsoft. [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy).
