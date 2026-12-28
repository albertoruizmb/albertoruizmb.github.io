---
layout: post
title: "Saga and Transactional Outbox: Consistency in Distributed Systems"
date: 2026-11-10
slug: saga-transactional-outbox
categories: [engineering, architecture]
tags: [saga, transactional-outbox, distributed-systems, consistency, software-architecture]
author: "Alberto Ruiz"
excerpt: "Local transactions, compensation and reliable message publishing: guarantees and limits of consistency across services."
image: /assets/images/posts/saga-transactional-outbox/header.webp
image_alt: "Three mechanical stations connected by a metal-token transport circuit with a side receptacle."
published: true
---

Reading time: 5 min

In [the article on Repository and Unit of Work](/en/blog/2026/09/15/repository-unit-of-work/), I examined how we can coordinate changes to domain objects and establish the boundaries of a transaction.

When we distribute an application's responsibilities among services that manage their own data, some business operations can no longer be completed through a single local transaction.

Saga and Transactional Outbox address two of the difficulties that arise in these systems: coordinating operations across services and reliably publishing messages associated with changes made by each service.

## The limits of a local transaction

Consider a company that provides technical equipment installation services. Arranging an installation requires reserving the necessary materials, assigning a technician's time slot and confirming the request.

Suppose these responsibilities belong to independent services, each with its own database. The inventory service may reserve the materials successfully, while the scheduling service may have no technicians available on the requested dates.

A local transaction allows changes within its scope to be managed atomically, but it cannot reverse changes that another service has already committed.

Distributed transaction coordination mechanisms exist, such as the two-phase commit protocol. Their use depends on the participating technologies and on requirements concerning availability, operation duration and coupling.

When using these mechanisms is not feasible or desirable, we can organize the process through local transactions and design how to respond to the possible outcomes of each one.

## Saga: coordinating a business operation

In 1987, Hector García-Molina and Kenneth Salem presented *Sagas*, an approach for decomposing long-lived transactions into smaller transactions that could be interleaved with concurrent ones. If the operation could not be completed, changes already made were addressed through compensating transactions.

This approach is also used in microservice architectures to coordinate processes that cross service boundaries.

In our example, the installation process could begin by recording the request as pending, reserving materials, assigning a technician and finally confirming the installation.

If no technician can be assigned, we can ask the inventory service to release the reservation and record the rejection of the request. Releasing the reservation is a new business operation, with its own rules, that compensates for the effect of the earlier reservation.

This is an important difference from a transaction rollback. We should not restore inventory to the values it held before the reservation, since other operations may have modified it in the meantime.

Nor can every action be compensated for in an equivalent way. If the customer has already been informed of an installation date, cancelling the request does not erase the fact that the communication was sent. We need to consider how to inform the customer and when certain actions should take place.

## Orchestration and choreography

We can coordinate a saga through a component that retains the process state, requests operations from participating services and determines how to proceed according to their outcomes.

This approach is known as orchestration. It makes decisions about the process sequence easier to locate, although it introduces an additional component whose availability and recovery capabilities must be considered.

Alternatively, services can publish events about operations they have performed, with other services reacting to them. In choreography-based coordination, the overall behavior emerges from these interactions without a central component directing each step.

This second approach may be appropriate when interactions are relatively simple. As we introduce conditions, deadlines and compensating operations, it may become harder to understand the process state from behavior distributed across several services.

In either case, we need to determine what has happened and which actions remain pending. A communication failure, for example, does not necessarily mean that an operation has failed. It may have completed successfully without its response being received.

## Transactional Outbox: avoiding dual writes

Suppose the inventory service needs to communicate that it has reserved materials for an installation.

If it first commits the reservation to its database and then publishes a message, it may fail between those operations. The reservation would be recorded, but the other participants would not receive the information they need to continue.

Publishing the message before committing the transaction does not solve the problem either: the consumer might receive a notification about a reservation that ultimately does not take place.

The *Transactional Outbox* pattern, described by Chris Richardson in the context of microservice architecture, proposes storing the message to be published alongside the change to business data, within the same local transaction.

An implementation using a relational database could record the reservation and add a message to an outbox table in the same transaction. Another process would subsequently publish pending messages to a messaging system.

If the transaction does not commit, the message is not recorded either. If it commits, the information needed to publish the message remains available even if service execution is interrupted.

The guarantee concerns the joint persistence of the data and the pending message. Actual publication depends on the publishing mechanism being able to recover and complete its work.

## Message delivery and recovery

The publishing process may send a message successfully and fail before recording that it has sent it. Upon recovery, it could publish the same message again.

Transactional Outbox does not, by itself, guarantee that the consumer processes each message exactly once.

In our example, receiving a request to reserve materials twice should not result in two reservations. We can associate a stable identifier with the operation and use it to recognize requests that have already been processed.

When the consumer modifies its own database, it can record the processed identifier alongside the business change in the same transaction. If the operation affects an external system, additional mechanisms consistent with that system's guarantees will be needed.

We also need to consider message ordering, retries, detection of stalled processes and the intervention required when compensation cannot be completed automatically.

A saga does not provide the isolation of a global ACID transaction. During its execution, other processes may observe intermediate changes. Resource reservations and pending states must form part of the business design to prevent incompatible operations.

## The cost of distributed consistency

Saga and Transactional Outbox can be used together, although neither necessarily depends on the other. An application that does not use sagas may still need to publish integration events reliably after modifying its data.

As I discussed in [the article on CQRS and Event Sourcing](/en/blog/2026/10/15/cqrs-event-sourcing/), it is also possible to publish events without making them the source of truth for application state.

I find it particularly important to assess whether the benefits of distributing certain components justify the additional difficulties of coordination and operation. If business requirements allow an operation to be completed through a local transaction in a modular application, that solution may be preferable.

Throughout this series, we have examined patterns that affect object organization, application boundaries and consistency across systems. In all these areas, understanding each pattern's guarantees and limitations is just as important as knowing how to implement it.

## References

- Hector García-Molina and Kenneth Salem (1987). [Sagas](https://doi.org/10.1145/38713.38742). ACM SIGMOD.
- Chris Richardson. [Saga](https://microservices.io/patterns/data/saga.html). Microservices.io.
- Chris Richardson. [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html). Microservices.io.
- Microsoft. [Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction).
