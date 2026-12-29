---
layout: post
title: "Event-Driven Architecture"
date: 2026-06-05
slug: event-driven-architecture
categories: [architecture, engineering]
tags: [event-driven-architecture, messaging, integration, distributed-systems, consistency]
author: "Alberto Ruiz"
excerpt: "The meaning of events, the limits of decoupling and the guarantees needed to integrate systems through asynchronous communication."
image: /assets/images/posts/event-driven-architecture/header.webp
image_alt: "A stone falls into water, creating ripples that reach several independent floating objects."
published: true
---

Reading time: 4 min

When integrating information systems, we can establish relationships between them that allow operations to be coordinated without requiring every system to know the details of the others' implementations.

One possibility is to use events to communicate facts arising from the organisation's activities.

Event-driven architecture can make it easier to incorporate new capabilities into a distributed system. Adopting it also introduces decisions that significantly affect the behaviour and operation of the solution.

## The meaning of an event

Consider a company operating a network of materials testing laboratories. When a laboratory finishes analysing a sample, several actions may be necessary: updating the customer's case record, incorporating results into a quality management system and preparing billing information.

We could have the laboratory application request these operations from the relevant systems. It would need to know which services participate in the process and decide what to do when one is unavailable.

Another possibility is to publish an event communicating that the analysis has finished. Interested systems can receive that information and perform operations corresponding to their own responsibilities.

It is important to distinguish between communicating a fact and requesting an action. An event indicating that an analysis has finished has a different meaning from a message requesting that an invoice be issued.

In the first case, the producer communicates something that has happened. In the second, it asks another component to carry out an operation. Both messages can be transported asynchronously, although they represent different relationships between participants.

## Contracts and system evolution

In our example, the laboratory system can internally represent facts relevant to its business rules through domain events.

Not all these events need to be made known outside the application. Integration with other systems requires identifying information useful to them and establishing contracts that can be maintained as the systems evolve.

We could publish an event including the sample identifier, the analysis identifier, the completion date and a reference to the results. The quality management system could retrieve additional information when necessary, provided it has appropriate permissions.

Content should be selected with regard to consumers' needs, data sensitivity and the dependencies being created. If we communicate only an identifier, consumers may need to query the producer again. If we include the entire case record, we increase the volume of distributed data and the responsibilities associated with protecting it.

The [CloudEvents](https://cloudevents.io/) specification provides a common way of describing event metadata. It facilitates interoperability between certain infrastructure components, although the meaning and evolution of business data still depend on application contracts.

## Delivery guarantees

A messaging system can allow the laboratory to publish an event even when the quality management system is temporarily unavailable.

To take advantage of this, we need to understand the infrastructure's guarantees. With durable storage and at-least-once delivery, for example, a consumer may receive multiple copies of the same event.

Suppose the billing system records a charge and stops before acknowledging that it has processed the message. The messaging system might deliver it again.

The consumer must recognise this situation and avoid recording the same charge twice. We can use a stable event identifier and record its processing in the same transaction that performs the local modification, where the technology permits this.

Another issue is publication by the producer. Recording completion of the analysis and sending a message are operations that can fail independently. The [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) pattern allows the pending message and business change to be stored in a single local transaction, with publication occurring afterwards.

These techniques address different problems. Persisting the change and message together does not eliminate duplicate deliveries or guarantee that every consumer completes its work.

## Event ordering

In some applications, the order in which events are processed can affect the outcome.

If a laboratory corrects an analysis after communicating its completion, the quality management system should be able to identify which version of the results is current. Out-of-order delivery should not restore an earlier version.

We can use analysis version information, establish processing rules for each sample and make use of platform ordering guarantees where appropriate.

Global ordering of all events will not always be necessary. Operations affecting different samples may be independent. Identifying where temporal dependencies exist allows us to limit ordering constraints and retain opportunities for concurrent processing.

## Operating distributed processes

One consequence of this arrangement is that different systems may become aware of a fact at different times. The laboratory may have finished an analysis while the customer's case record still shows that an update is pending.

In some processes, this situation will be acceptable for a defined interval. In others, we will need to provide an indication of the actual processing status or use coordination mechanisms that preserve the required guarantees.

We also need to know which events have been published, which have been processed and which errors require intervention. Metrics on delays and pending messages, together with correlation identifiers, can make this work considerably easier.

I think event-driven architecture is particularly interesting when several systems need to react relatively independently to business events. The decision to adopt it should consider both the opportunities for evolution it offers and the consistency, recovery and observability guarantees we need to incorporate into the solution.

## References

- Microsoft. [Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven).
- Cloud Native Computing Foundation. [CloudEvents](https://cloudevents.io/).
- Chris Richardson. [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html).
