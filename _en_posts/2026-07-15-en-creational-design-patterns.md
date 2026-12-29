---
layout: post
title: "Creational Patterns: Managing Object Construction"
date: 2026-07-15
slug: creational-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, creational-patterns, dependency-injection, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Factory Method, Abstract Factory, Builder and Singleton: decisions about object construction, configuration and lifecycle."
image: /assets/images/posts/creational-design-patterns/header.webp
image_alt: "Different moulds and manufacturing jigs alongside the resulting pieces and an assembled lamp."
published: true
---

Reading time: 5 min

When designing an application, we usually devote considerable attention to the responsibilities of its components and the relationships between them. It is also worth considering how those components are created, what information they need during initialization and who manages their lifecycle.

In previous articles in this series, I examined [behavioral patterns](/en/blog/2026/05/08/behavioral-design-patterns/) and [structural patterns](/en/blog/2026/06/15/structural-design-patterns/). The creational patterns in the GoF catalog address another dimension of design: decisions about object construction and how to separate them from the code that uses those objects.

## Factory Method: delegating object creation

Consider an application that generates activity reports and allows them to be exported in different formats.

The export process may include common operations such as preparing the data, generating the content and recording the result. The implementation of the component that produces the file will depend on the selected format.

We can define a class that implements the common process and delegates the creation of the file generation component to its subclasses.

The following illustrative C# snippet expresses this idea, omitting the definitions of application-specific types:

```csharp
public abstract class ReportExport
{
    protected abstract IReportWriter CreateWriter();

    public byte[] Export(ReportData report)
    {
        IReportWriter writer = CreateWriter();
        return writer.Write(report);
    }
}
```

One subclass can implement `CreateWriter` to provide a PDF writer and another to provide a CSV writer.

This is the idea behind the *Factory Method* pattern in its classical formulation: define a creation operation and allow subclasses to determine the concrete type of object to be used.

Modern applications also use creation functions, factory objects and static methods that construct instances. Although they share the intention of encapsulating creation decisions, not all of these solutions correspond to the classical pattern based on class specialization.

If the export process only needs a file writer, it will probably be simpler to supply one through its constructor. Inheritance becomes interesting when the structure of the process itself needs to offer extension points to subclasses.

## Abstract Factory: families of related objects

In some systems, the decision about which object to create affects other components that must be used together.

Suppose reports can be generated for different presentation environments. Each environment needs a component that builds the report tables and another that renders charts, both compatible with the same presentation technology.

We can define a contract for creating both components and develop an implementation of that contract for each environment.

The *Abstract Factory* pattern encapsulates the creation of families of related objects. Consumers work with their abstractions, while the concrete factory determines which implementations it provides.

This can be useful when introducing a new technology involves changing several components together. However, adding a new product type to the factory contract may require changes to all its implementations.

We also need to define what it means for the components to be compatible. Grouping their creation operations in a factory gives us a place to make that decision, but does not in itself guarantee product compatibility.

If each component can be configured and evolve independently, a common factory could introduce an unnecessary relationship between them.

## Builder: organizing the construction process

A report definition may include numerous optional elements: sections, tables, filters, groupings and presentation options.

In certain situations, it is useful to build this definition progressively, particularly when its construction depends on decisions made at different stages of the process.

The *Builder* pattern separates the construction process of a complex object from its representation. In its classical formulation, the same construction sequence can produce different representations through specialized builders.

We could apply this idea by traversing the logical structure of a report and directing the construction operations to a component that produces an HTML representation or to another that produces a PDF representation.

It is also common to encounter implementations known as builders that allow a single type of object to be configured progressively before obtaining the final instance. Although they do not always reproduce the GoF pattern's structure, they can solve practical initialization problems.

C# provides mechanisms that simplify some of these cases, such as object initializers and properties with an `init` accessor. If all we need is to supply values for several properties, a specialized builder may not be necessary.

When the construction process requires checking relationships between its elements, it is useful to have a point at which those conditions can be verified before returning the object. A builder can facilitate this task, provided the design preserves the invariants of the constructed product.

## Singleton: uniqueness and lifecycle

Report generation may use a template catalog that we want to load once and share across different application operations.

The *Singleton* pattern aims to ensure that a class has a single instance within the scope in which its creation is controlled, and to provide an access point to it.

A common implementation uses a private constructor and a static member that provides the instance. This form of access can make component dependencies harder to identify and replace during testing. Sharing mutable state between concurrent operations also requires particular care.

In .NET, we can manage instance reuse through the dependency injection container:

```csharp
services.AddSingleton<ITemplateCatalog, TemplateCatalog>();
```

This configuration establishes a singleton lifetime for the registered service. Components that use the catalog can receive it through their constructors without resorting to static access.

There is an important distinction from the classical pattern. The container reuses the instance associated with the registration throughout its own lifetime, but does not prevent other instances of the same type from existing. Nor does it guarantee uniqueness across different processes or replicas of a distributed application.

Shared services must be suitable for concurrent access and respect the lifetimes of their dependencies. For example, a singleton service should not directly capture a service whose scope is limited to a request.

## Object creation and dependency injection

In his 2004 article on inversion of control containers, Martin Fowler highlighted the importance of separating component configuration from component use.

Today's dependency injection containers can handle much of the construction of infrastructure components and application services, including their dependencies and lifetimes.

Factories and builders remain useful when creation depends on information available at runtime or is governed by business domain rules. Constructing a report from user preferences is a different problem from initially configuring the service that generates it.

I find this distinction particularly useful. Centralizing service composition can make an application easier to maintain, while encapsulating certain construction operations within the domain can help preserve the rules that objects must satisfy.

In many cases, a constructor or a creation function will suffice. Whether a creational pattern is appropriate will depend on which decisions we need to isolate and how the different parts of the system need to evolve.

## References

- Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Martin Fowler (2004). [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html).
- Microsoft. [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection).
- Microsoft. [Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines).
