---
layout: post
title: "CQRS and Event Sourcing: Different Ways to Manage State"
date: 2026-10-15
slug: cqrs-event-sourcing
categories: [engineering, architecture]
tags: [cqrs, event-sourcing, software-architecture, persistence, consistency]
author: "Alberto Ruiz"
excerpt: "Read and write models, event persistence and architectural criteria for managing state and its evolution."
image: /assets/images/posts/cqrs-event-sourcing/header.webp
image_alt: "Sequence of geometric pieces along a guide leading to an assembled transparent cubic structure."
published: true
---

Reading time: 5 min

In [the article on Repository and Unit of Work](/en/blog/2026/09/15/repository-unit-of-work/), I examined decisions about retrieving domain objects and persisting their changes.

Sometimes an application's query requirements differ considerably from those governing its update operations. We may also encounter systems where understanding how a particular state was reached matters as much as knowing the current state.

CQRS and Event Sourcing offer ways to address these concerns. Although they are often associated with each other, it is useful to understand the architectural decisions they represent separately.

## CQRS: distinguishing read and write requirements

Bertrand Meyer formulated the principle of *Command Query Separation* (CQS) in his work on object-oriented software construction. His proposal distinguishes operations that modify an object's observable state from those that return information without modifying it.

CQRS (*Command Query Responsibility Segregation*), associated with Greg Young's work and described by Martin Fowler in 2011, extends this separation to the design of the models used to update and query information.

Consider an application that manages technical incidents within an organization. To assign an incident to a team or mark it as resolved, we need to check the rules associated with its lifecycle.

An operations manager, meanwhile, may need a view showing open incidents by team, their age and service commitments that are close to being breached.

The model we use to control changes to an incident is not necessarily the most appropriate one for building this view.

We can use a write model that represents business rules and operations, and a read model that provides the information required by query consumers.

Both models can use the same database. For example, write operations can work with aggregates while queries retrieve projections directly through SQL. CQRS does not require two data stores, messaging or asynchronous command processing.

Nor does it mean that a write operation cannot inform its consumer of the outcome. The architectural separation of responsibilities goes beyond the convention concerning method return values proposed by CQS.

## Event Sourcing: preserving the history of state

In a conventional implementation, when an incident changes status, we can update the data representing its current situation.

If we want to know about earlier changes, we can add an audit log. In this design, the data representing the current state can remain the reference the application uses to perform new operations.

Event Sourcing proposes a different way of representing persistence. Changes are preserved as a sequence of events from which the state can be reconstructed.

In our example, an incident might evolve as follows:

```text
IncidentReported
IncidentAssigned
IncidentResolved
IncidentReopened
```

Each event would include the data needed to represent what occurred. For example, `IncidentAssigned` would identify the team to which the incident was assigned. Applying the events in their corresponding order allows us to obtain the current state and, when the necessary history is retained, reconstruct earlier states.

The event store is the source of truth for the state. We can also retain derived representations, such as snapshots that allow an incident to be reconstructed without processing its entire history every time.

For reconstruction to be reliable, applying events must preserve their original meaning. It should not depend on querying external information that may have changed since each event occurred.

## Events and their responsibilities

In [the article on Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/), I discussed the importance of establishing boundaries between an organization's different models.

A domain event represents something that happened and is relevant to the business. We can use it to coordinate behavior within a context without its persistence necessarily becoming the source of truth for objects.

An integration event communicates information to other systems or contexts through a contract they can interpret. Its data and evolution lifecycle may differ from those of the event used internally to reconstruct state.

An application can publish an integration event after modifying a conventionally stored incident, without using Event Sourcing. It can also retain internal events that are not published outside its own context.

Distinguishing these responsibilities helps prevent integration requirements from unnecessarily shaping the internal representation of data.

## Combining CQRS and Event Sourcing

When using both patterns, we can reconstruct the state needed to process a command and persist the new events resulting from its execution.

Other components can use those events to update specialized read models. In our example, we could maintain one projection with the number of outstanding incidents per team and another with resolution times.

If projections are updated asynchronously, there will be an interval during which a query may not reflect a change that has already been accepted. We need to determine which operations can tolerate that delay and how to communicate it to users.

Updating projections also requires mechanisms for recovering from failures. If an event is processed more than once, we must prevent its effect from being counted repeatedly. Processing order and recording progress become particularly important.

Meanwhile, two commands may attempt to modify the same incident based on an identical version of its history. A common way to detect this situation is to check the expected version when appending new events and reject the write if concurrent changes have occurred.

Separating read and write models does not require accepting eventual consistency. Eventual consistency arises when their update mechanisms do not provide an immediately consistent view of changes.

## The cost of retaining and replaying events

As software evolves, the data we need to represent in events may change. Applications must remain capable of interpreting events produced by earlier versions.

We also need to design projection rebuilding, control recovery times and ensure that replaying events does not repeat external side effects such as sending notifications.

Retaining a detailed history may present challenges concerning personal data protection, retention periods and deletion requirements.

These considerations are part of the initial design of an event-sourced system and cannot be resolved solely by choosing a storage technology.

In an incident management application, if we only need to query the current situation and retain certain evidence of the changes made, a conventional representation of state accompanied by an audit log may be sufficient.

I find it particularly useful to assess CQRS and Event Sourcing as independent decisions. We can adopt specialized read models where query requirements justify them and reserve event-based persistence for parts of the system where historical reconstruction provides sufficient value.

None of these decisions requires microservices or adopting every DDD pattern. Their suitability depends on business needs and the organization's ability to maintain and operate the resulting solution.

## References

- Bertrand Meyer (1997). *Object-Oriented Software Construction*, second edition. Prentice Hall.
- Martin Fowler (2005). [Command Query Separation](https://martinfowler.com/bliki/CommandQuerySeparation.html).
- Martin Fowler (2011). [CQRS](https://martinfowler.com/bliki/CQRS.html).
- Martin Fowler (2005). [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html).
- Microsoft. [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs).
- Microsoft. [Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing).
