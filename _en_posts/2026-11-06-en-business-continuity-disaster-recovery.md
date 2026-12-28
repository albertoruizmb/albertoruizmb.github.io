---
layout: post
title: "Business Continuity and Disaster Recovery"
date: 2026-11-06
slug: business-continuity-disaster-recovery
categories: [architecture, cloud]
tags: [business-continuity, disaster-recovery, resilience, rto, rpo]
author: "Alberto Ruiz"
excerpt: "System recovery requires architectural decisions based on business impact, tolerable data loss and actual restoration capability."
image: /assets/images/posts/business-continuity-disaster-recovery/header.webp
image_alt: "Two banks of electrical switchgear, one unlit and one operating, beside a secure cabinet."
published: true
---

Reading time: 3 min

A system may be designed to withstand the failure of an instance yet remain unable to recover from data loss or a prolonged cloud-region outage. Everyday resilience and disaster recovery are related, but address different scenarios.

Business continuity raises a broader question: how to maintain an organisation's critical activities when some of its resources become unavailable. Technology recovery is part of that strategy and must reflect its priorities.

## Starting with impact

Before selecting replication technologies or building a second infrastructure, it is useful to understand which processes depend on the system and what their interruption would mean.

An industrial platform might tolerate certain reports being unavailable for hours, while shipment management requires much faster recovery. Requirements may even differ within the same application.

Business impact analysis helps establish priorities and dependencies. [NIST's contingency planning guide](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) provides a reference for connecting that analysis with recovery strategies and testing.

The objective is not to declare every system critical. Doing so would prevent meaningful distinctions about where the cost of more demanding recovery is justified.

## RTO and RPO

Two objectives commonly guide decisions:

- Recovery Time Objective (RTO): the target time for restoring a system or service after disruption.
- Recovery Point Objective (RPO): the point in time to which data must be recovered, commonly expressed as tolerable data loss measured in time.

If an application has a two-hour RTO and a fifteen-minute RPO, its strategy must support service restoration within that time and data recovery consistent with the second objective.

These are design objectives, not automatic guarantees. They must be assessed against actual restoration capabilities, data volumes and necessary dependencies.

It is also important to agree what recovering a service means. Starting a virtual machine does not imply that the application is operational or accessible to users.

## Backups and replication

Replication may reduce data loss and facilitate failover after infrastructure failures. However, it can also propagate erroneous operations or malicious modifications. It therefore does not replace independent backups or the ability to restore earlier versions.

A recovery architecture must consider backup retention, protection against unauthorised modification, access to encryption keys and mechanisms for restoring consistent information.

Strategies range from rebuilding infrastructure from code and restoring backups to maintaining environments ready to take over workloads elsewhere. Keeping both environments active may reduce some recovery times, but introduces cost and operational complexity.

The choice depends on the objectives and scenarios that genuinely need coverage.

## Recovering a system, not just its components

Consider an order platform consisting of an API, a database, messaging and external services. Restoring the database may leave pending messages referring to operations performed after the restored point.

If those messages are processed again without appropriate controls, orders could be duplicated or inconsistencies introduced. Idempotency, reconciliation and handling incomplete operations are therefore part of the strategy.

Identity, DNS, certificates, configuration, connectivity and third-party services must also be considered. A dependency shared by primary and recovery environments may limit their intended independence.

## Evidence of recovery

A documented plan is valuable, but does not demonstrate that recovery is possible. Procedures must be exercised under representative conditions, actual times measured and data integrity verified.

Recovery involves deciding when to activate an alternative environment, how to manage operations during disruption and how to return to a stable situation. Returning to the primary environment deserves as much attention as the initial failover.

Testing helps identify incorrect assumptions and update procedures, responsibilities and estimates. It should be repeated when significant changes affect the architecture or operating conditions.

Business continuity is not achieved simply by acquiring more infrastructure. It comes from connecting business objectives to technical decisions and demonstrating that the whole system can recover when necessary.
