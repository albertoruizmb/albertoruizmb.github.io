---
layout: post
title: "Quality Attributes as a Starting Point for Software Architecture"
date: 2026-04-03
slug: quality-attributes-software-architecture
categories: [architecture]
tags: [software-architecture, quality-attributes, architecture-decisions, atam]
author: "Alberto Ruiz"
excerpt: "How to translate business needs into measurable quality scenarios and architectural decisions that can be evaluated."
image: /assets/images/posts/quality-attributes-software-architecture/header.webp
image_alt: "Building model in a wind tunnel with measuring instruments and visible airflow lines."
published: true
---

Reading time: 5 min

When defining the architecture of a solution, it is often easier to start discussing its components than the conditions the system must satisfy. We might debate whether to use a relational database, a messaging platform or a particular application architecture before identifying the needs that would justify those decisions.

Functional requirements help us understand what the system must do. To determine how to organise it, we also need to understand the conditions under which it must perform those functions, the guarantees it should provide and the difficulties we might encounter as it evolves.

These questions are closely related to architectural quality attributes.

## From business objectives to quality requirements

Consider a platform that allows different companies to reserve storage space across a network of logistics facilities.

From a functional perspective, the system must allow customers to check available capacity, make reservations and manage cancellations. However, the appropriate architecture will depend on circumstances that this description does not capture.

If the facilities are located in different countries and reservations are made throughout the day, we need to consider the consequences of a service interruption. If several companies can attempt to reserve the last available space simultaneously, we need to preserve certain consistency guarantees. If contractual conditions change frequently, it is worth making commercial rules easier to modify.

A single business need may have implications for several quality attributes. The ability to support a promotional campaign, for instance, may depend on both performance under load and the availability of the services on which the application relies.

Statements such as "the platform must be scalable" or "the system must be secure" indicate aspects we should consider, but provide little information with which to evaluate an architectural proposal.

## Scenarios we can evaluate

The Software Engineering Institute (SEI) at Carnegie Mellon University has developed several methods for identifying and analysing the quality attributes that shape a system's architecture.

One contribution I find particularly useful is the use of scenarios. A scenario describes a specific situation, the conditions under which it occurs, the part of the system affected and the behaviour we expect to observe.

For our logistics platform, we could define the following performance scenario, using illustrative figures:

- During peak operating hours, customers generate 200 availability requests per second for 15 minutes.
- The query service responds successfully to at least 99.9% of requests, and the 95th percentile latency of successful responses does not exceed 300 milliseconds.

The latency measure expresses that at least 95% of successful responses should complete within the specified time. Considering the success rate as well prevents an application that quickly returns errors from appearing to satisfy the requirement.

To evaluate availability, we could consider the loss of an application instance during the same period and establish how long service degradation may be tolerated. For modifiability, we might examine the effort needed to introduce a new commercial policy without changing the rules of other facilities.

The actual figures should be agreed with those responsible for the service. There would be little point in setting a latency target of 300 milliseconds if users see no significant improvement over 500 and achieving the tighter target entails substantial costs.

## Decisions and trade-offs

Once we have identified the relevant scenarios, we can assess different architectural decisions.

If query traffic is high, we might maintain a representation of availability in a cache. This can reduce the load on the database and improve response times. However, it introduces the need to manage how information is refreshed.

The query operation might tolerate some delay relative to the actual state of the facilities, provided the system communicates this appropriately and the reservation operation checks availability again transactionally. In that case, the two operations would have different consistency requirements.

Another option would be to use several application instances behind a load balancer. In addition to handling a higher volume of requests, this arrangement can help maintain service in the event of certain failures. To achieve this, we need to avoid dependencies on local state that would make replacing an instance difficult, and examine failures in shared components.

Each decision has consequences for other aspects of the system. Replication may increase infrastructure costs; caching introduces additional diagnostic challenges; certain security controls may affect latency.

The analysis becomes more useful when we make these relationships visible and assess their significance in the context of the solution.

## Evaluating the architecture

In 2000, Rick Kazman, Mark Klein and Paul Clements published [ATAM: Method for Architecture Evaluation](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), introducing the Architecture Tradeoff Analysis Method.

ATAM provides a structured approach to analysing how architectural decisions affect quality attributes, identifying risks and examining trade-offs between potentially conflicting objectives.

The SEI also developed [Quality Attribute Workshops](https://sei.cmu.edu/library/quality-attribute-workshop-collection/), designed to identify and prioritise quality scenarios with the different project stakeholders, even before an architecture has been defined.

It will not always be necessary to conduct a formal evaluation using these methods. For a small application, a working session with business stakeholders and the technical team may be sufficient to identify the key scenarios, examine alternatives and agree on which questions require a proof of concept.

It is worth retaining the reasons behind decisions and the conditions under which they are valid. This allows us to revisit them when business needs change or when information that was unavailable during design becomes available.

## From design to operations

Quality scenarios can also serve as a reference for load testing, failure recovery exercises and the service objectives we use in operations.

In our logistics platform, tests will need to reproduce representative load conditions, including the response times of external dependencies. Results obtained in a development environment will not, on their own, demonstrate that the system will meet its objectives in production.

We also need mechanisms for observing how the application actually behaves. The architecture can incorporate the capabilities needed to obtain that information from the outset.

I think one of the most valuable contributions of quality attributes is precisely this continuity between business needs, design decisions and system behaviour in production. It allows us to assess the suitability of an architecture against the conditions it must satisfy and revisit our decisions when those conditions change.

## References

- Rick Kazman, Mark Klein and Paul Clements (2000). [ATAM: Method for Architecture Evaluation](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/). Software Engineering Institute.
- Software Engineering Institute. [Quality Attribute Workshop Collection](https://sei.cmu.edu/library/quality-attribute-workshop-collection/).
