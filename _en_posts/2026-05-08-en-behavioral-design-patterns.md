---
layout: post
title: "Behavioral Patterns: Managing Software Variability"
date: 2026-05-08
slug: behavioral-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, behavioral-patterns, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Strategy, State, Command and Observer as tools for organizing software behavior and managing its evolution."
image: /assets/images/posts/behavioral-design-patterns/header.webp
image_alt: "Gear and lever mechanism with interchangeable cams of different profiles."
published: true
---

Reading time: 5 min

In [the article on the foundations of design patterns](/en/blog/2026/04/15/design-patterns-software-engineering/), I discussed the importance of understanding the problems each pattern addresses and the consequences of introducing it into software.

Within the catalog by Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides, behavioral patterns are particularly useful for examining how we distribute responsibilities among the objects in an application.

Sometimes, much of the difficulty of introducing new functionality lies in how this behavior is organized. The rules that determine how an operation is performed, when it is permitted or which other components must participate may evolve for different reasons.

## Strategy: different ways of performing an operation

Consider an industrial maintenance application that needs to determine the interval between equipment inspections.

For some equipment, a fixed interval may be sufficient. In other cases, the interval may depend on operating hours, operating conditions or the results of previous inspections.

If the criteria differ sufficiently and evolve independently, it may be useful to encapsulate each algorithm behind a common contract.

We could use an interface such as the following (the code snippets in this article are illustrative and omit part of the model):

```csharp
public interface IInspectionPolicy
{
    TimeSpan GetInterval(Equipment equipment);
}
```

The component responsible for scheduling inspections can work with an implementation of this contract without incorporating the rules used to determine the interval. The policy must be selected somewhere in the application, for example, according to the equipment classification.

This separation reflects the intent of the *Strategy* pattern. It allows us to modify or replace an algorithm without changing the component that uses it.

In C#, we could also represent a simple policy using a delegate of type `Func<Equipment, TimeSpan>`. An interface is particularly useful when we need a recognizable domain contract or want to encapsulate behavior that requires other dependencies.

In either case, the policies must respect the guarantees required by the consumer, such as returning a positive interval. This relates to the Liskov substitution principle discussed in [the article on SOLID](/en/blog/2026/04/30/solid-principles-managing-software-complexity/).

## State: behavior throughout the lifecycle

The application also needs to manage maintenance jobs. A job may be scheduled, in progress, suspended or completed.

The permitted operations depend on its current status. A scheduled job may allow changes to its scheduling, while completing a job requires certain execution conditions to be met.

We can represent the state using an enumeration and check it in the methods that perform these operations. This can be a perfectly adequate solution when the lifecycle is simple.

As the number of states increases and state-specific behaviors are introduced, these checks may become scattered across numerous operations.

The *State* pattern encapsulates state-dependent behavior in objects representing the possible states. The maintenance job delegates the relevant operations to the object representing its current state.

Although *Strategy* and *State* may result in similar code structures, they address different needs. In the first case, the aim is to select an algorithm; in the second, it is to organize the behavior associated with an object's state and its evolution.

Using *State* does not in itself guarantee valid transitions. We need to determine which components can perform them and preserve the lifecycle rules. If transitions are the main difficulty, a state machine with a clear representation of the permitted transitions may be a more suitable alternative.

## Command: representing an operation

Suppose maintenance jobs can be rescheduled through a user interface, an API or as a result of a planning process.

In certain designs, it is useful to represent a rescheduling request as an object that retains the information needed to carry it out.

In the classical *Command* pattern, this object encapsulates the request and provides an execution operation. A simplified representation could be:

```csharp
public interface ICommand
{
    void Execute();
}

public sealed class RescheduleCommand : ICommand
{
    private readonly MaintenanceJob job;
    private readonly DateTimeOffset newDate;

    public RescheduleCommand(
        MaintenanceJob job, DateTimeOffset newDate)
    {
        this.job = job;
        this.newDate = newDate;
    }

    public void Execute() => job.Reschedule(newDate);
}
```

A component can receive the command and decide when to invoke it without knowing the details of the operation. The rules governing whether the job can be rescheduled remain in the model.

Enterprise applications also commonly separate the data of a request from its execution, using an object that contains the parameters and a component responsible for processing it. This variant facilitates certain forms of dispatch and draws on the same separation of responsibilities.

Representing an operation as a command does not automatically provide persistence, asynchronous execution, authorization or the ability to undo it. Each of these capabilities requires additional design decisions. For example, if a request must be executed after the application restarts, we need to retain sufficient data to reconstruct it rather than rely on a reference to an in-memory object.

## Observer: communicating changes

When a maintenance activity is completed, it may be necessary to update a monitoring view, recalculate certain metrics or initiate other activities.

The *Observer* pattern establishes a relationship between an object that communicates changes and objects interested in receiving those notifications, without requiring the former to know their concrete implementations.

C# provides mechanisms that facilitate this form of collaboration, such as events. A maintenance job could raise an event of type `EventHandler` on completion.

It is worth considering the consequences of this decision. With ordinary C# events, handlers are invoked synchronously. A slow handler may delay the publisher, and an unhandled exception may prevent other subscribers from being notified. We also need to manage subscriptions when components have different lifetimes.

In-process event communication does not provide the guarantees of a durable messaging system either. If a notification triggers a business operation that must not be lost in the event of a failure, we will need to address persistence and recovery concerns that lie beyond the scope of *Observer*.

## Organizing behavior

All four problems described here may arise in the same application. A policy determines when equipment should be inspected, the state of a maintenance job governs its operations, a command represents a request for change, and a notification informs other components of what has happened.

Each of these decisions can affect the others. For example, before carrying out a rescheduling request, the maintenance job must check that its state permits the operation. A change notification should be raised once the corresponding operation has taken place.

I find it particularly useful to examine these relationships when designing a system. They help identify where business rules should reside and which dependencies might make the system more difficult to evolve.

In some cases, methods, conditions or functions will suffice. In others, behavioral patterns will offer a structure better suited to the application's complexity. The choice will depend both on current requirements and on the difficulties we anticipate when introducing changes.

## References

- Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Microsoft. [Delegates (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/).
- Microsoft. [Events (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).
- Martin Fowler (2015). [Yagni](https://martinfowler.com/bliki/Yagni.html).
