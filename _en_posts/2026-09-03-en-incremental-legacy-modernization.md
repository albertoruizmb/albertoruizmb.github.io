---
layout: post
title: "Incremental Modernisation of Legacy Applications"
date: 2026-09-03
slug: incremental-legacy-modernization
categories: [architecture, engineering]
tags: [legacy-modernization, strangler-fig, migration, software-architecture]
author: "Alberto Ruiz"
excerpt: "How to replace capabilities of an existing system while preserving business continuity and reducing migration risk."
image: /assets/images/posts/incremental-legacy-modernization/header.webp
image_alt: "Old brick railway viaduct reinforced section by section with steel structures while a train passes."
published: true
---

Reading time: 3 min

Modernising an application that has operated for years requires understanding more than its underlying technologies. It often contains business rules, integrations and operating procedures whose scope is not obvious from the code.

Replacing the entire system at once may be appropriate in some cases, but it is worth considering whether an incremental transition can reduce risk.

## Understanding the system to replace

A distribution company has an application managing its catalogue, commercial conditions, orders and billing. Some behaviour depends on overnight processes and integrations with external applications.

The team can identify technologies that are difficult to evolve. Before selecting an alternative architecture, however, it needs to understand the capabilities offered and how consumers use them.

Billing may depend on commercial conditions incorporated over many years. Some exceptions may only arise in particular operations and be absent from documentation.

Characterisation tests, data analysis and observation of system behaviour can reveal the properties we need to preserve. Differences should be assessed with business stakeholders, since not every existing behaviour needs to be reproduced in the future solution.

## Replacing capabilities progressively

Martin Fowler's [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) pattern describes introducing new capabilities around an existing application and progressively replacing part of its functionality.

Our company might begin by offering a new catalogue query service, initially retaining the existing application as the authority for modifications.

An integration layer can route queries to the new service and updates to the old system. This allows a capability's architecture to change without requiring every consumer to change simultaneously.

Selecting the initial scope deserves attention. A function with understandable boundaries, few effects on other processes and easily comparable results can provide useful information for subsequent stages.

New components need not be microservices. The target architecture should reflect business evolution and operational needs, regardless of the strategy used to reach it.

## Data transition

Replacing components that read information is usually easier than transferring responsibility for modifying it.

If catalogue management moves to the new system, we must determine when its data becomes authoritative.

During the transition, changes made in the old system could be replicated, the contents of both repositories compared, and a point established after which updates are performed through the new service.

Allowing two applications to modify the same data introduces coordination difficulties. If this is unavoidable for a period, conflict resolution and the guarantees consumers can expect must be defined.

We also need to check the treatment of operations pending when the transition took place.

Returning to an earlier version depends on these decisions. If the new system has introduced changes the old one cannot interpret, restoring routing configuration will not suffice to recover service.

## Evaluating each stage

Criteria can be defined for deciding whether a capability is ready to replace its predecessor.

For the catalogue, comparing representative query results, verifying response times and checking how product modifications are reflected may be useful. Information about synchronisation errors will also be needed.

Running queries against both systems can provide additional evidence without affecting business state. Automatically replaying write operations, in contrast, could produce duplicate effects.

Migration should include recovery procedures, operational responsibilities and conditions for retiring components that are no longer needed.

## Avoiding a permanent transition

Application coexistence has its own costs: maintaining temporary integrations, administering different repositories and explaining where responsibilities reside.

We should periodically review whether completed stages are bringing the solution closer to its objectives. A transitional architecture maintained indefinitely may become a new source of technical debt.

I think incremental modernisation is valuable because it allows us to learn from actual system behaviour while introducing changes of controlled scope. Adapting decisions to that knowledge may be more valuable than defining every detail of the final architecture in advance.

## References

- Martin Fowler (2024). [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
