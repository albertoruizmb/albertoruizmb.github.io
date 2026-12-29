---
layout: post
title: "Designing Resilient Distributed Systems"
date: 2026-07-19
slug: resilient-distributed-systems
categories: [architecture, engineering]
tags: [resilience, distributed-systems, reliability, idempotency]
author: "Alberto Ruiz"
excerpt: "How to manage partial failures and preserve business guarantees while recovering a distributed system."
image: /assets/images/posts/resilient-distributed-systems/header.webp
image_alt: "Modular bridge with a span removed for repair while a parallel bridge remains in service."
published: true
---

Reading time: 3 min

When an application distributes its responsibilities across different processes, communication introduces situations that do not arise in quite the same way with local calls. One component may continue working while another does not respond, and an operation may have completed successfully without its caller receiving the result.

In the [article on cloud architecture patterns](/en/blog/2026/02/13/cloud-architecture-patterns/), I examined mechanisms for handling these circumstances. I would like to explore how to combine them according to the behaviour the application needs to preserve.

## The consequences of partial failure

Consider a platform for procuring freight transport services. Confirming a shipment requires checking an operator's availability and recording the booking.

If the request to the operator does not receive a response within the expected time, several things may have happened. The request might not have arrived, it might still be processing, or the operator might have confirmed the transport without the response reaching our application.

A timeout allows the client to stop waiting. It does not demonstrate that the remote operation has stopped executing.

This distinction determines what we can do next. Requesting another booking without knowing the outcome of the previous one could result in two transport reservations.

One solution is to provide an operation identifier that the remote service uses to recognise subsequent requests for the same work. In other cases, we need to query operation status before deciding how to proceed.

Recovery depends on application contracts as well as communication mechanisms.

## Limiting failure propagation

A slow dependency can occupy connections, memory and execution capacity in components using it.

If users continue submitting requests and the components lack appropriate limits, an initially localised problem may affect operations that do not directly depend on the failing service.

Time budgets should be established for each operation and distributed among its dependencies. If a request must finish within two seconds, allowing each of its five sequential calls to wait two seconds makes little sense.

Concurrency limits and bounded queues can prevent workloads beyond processing capacity from exhausting system resources.

We can also limit calls to a repeatedly failing dependency and periodically check whether it has recovered. This is the idea addressed by the Circuit Breaker pattern.

Controlled degradation must be designed around business needs. Our platform might allow queries about existing shipments while new bookings are unavailable.

## Controlled retries

Some communication failures are transient. Another attempt can allow the operation to complete without user intervention.

However, when many components retry simultaneously, they may increase the load on a service already short of capacity.

The [Amazon Builders' Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) describes combining time limits, increasing delays and random variation in those delays to reduce this problem.

It is also important to decide where retries take place. If every application layer makes three attempts against the layer below, the number of requests reaching the final dependency can multiply.

Limits should reflect the nature of each error and the available time. An operation rejected because its arguments are invalid should not automatically be repeated.

## Recovering business state

For operations that take time, it may be appropriate to retain their processing state durably.

A shipment could remain pending until the booking outcome can be determined. A recovery process could query the operator using the operation identifier and update the record once it obtains a conclusive answer.

If the booking cannot be completed, we must decide whether another operator can be used or whether the user must intervene.

These mechanisms distinguish a definitively rejected operation from one whose outcome is still unknown. The user interface should reflect that difference.

Not every situation can be resolved automatically. Some require reconciliation procedures or human intervention, especially when external systems provide insufficient means of querying operation status.

## Evaluating recovery

I think it is useful to establish how a solution will behave when dependencies are unavailable, respond slowly or return ambiguous results.

We can reproduce some of these conditions in controlled environments and check whether resource consumption remains bounded, necessary data is retained and pending operations can be recovered.

Resilience does not mean that every service must continue providing every capability under any failure. It involves designing acceptable behaviour under particular conditions and providing mechanisms to recover affected capabilities.

## References

- Amazon Builders' Library. [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Amazon Builders' Library. [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
