---
layout: post
title: "Observability as an Architectural Capability"
date: 2026-08-09
slug: observability-architectural-capability
categories: [architecture, cloud]
tags: [observability, opentelemetry, sre, distributed-systems]
author: "Alberto Ruiz"
excerpt: "Designing the information needed to understand system behaviour in production."
image: /assets/images/posts/observability-architectural-capability/header.webp
image_alt: "Transparent water circuit with pressure gauges, thermometer and flow meter distributed along the pipes."
published: true
---

Reading time: 3 min

When an application distributes operations across services, understanding why a particular outcome occurred may require examining information from several components.

Observability should be considered during solution design. Some questions we will need to answer in production depend directly on how software is organised and the information it retains.

## Understanding an operation's behaviour

Consider a shipment management application receiving portal requests, checking warehouse availability and sending work to a planning system.

A customer reports that requests take too long to confirm. Server metrics show sufficient capacity and no significant HTTP errors have been recorded.

This information does not establish whether requests are waiting in a queue, planning is taking longer, or an external dependency is responding slowly.

We should identify the information needed to reconstruct an operation's behaviour across its stages.

## System signals

OpenTelemetry provides common mechanisms for instrumenting applications, collecting and exporting [telemetry signals](https://opentelemetry.io/docs/concepts/signals/), including metrics, traces and logs.

Metrics help us understand response-time distributions, request volumes and pending work. Traces represent relationships between operations and allow us to examine time spent in different parts of execution. Logs provide details about particular events.

In our application, shipment confirmation time might increase while the receiving service continues responding quickly. A trace spanning message publication and subsequent handling can help identify the delay.

Correlation information must be propagated across components, accounting for differences between synchronous and asynchronous operations. Execution may continue long after the initial HTTP request has ended.

Technical trace information can also be associated with a shipment identifier where appropriate. These are distinct concepts: a business operation may span several executions, and not every attempt necessarily belongs to a single trace.

## Observing what matters to the business

The [monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) chapter of Google's Site Reliability Engineering book describes four especially relevant service signals: latency, traffic, errors and saturation.

They provide a useful reference, although interpretation depends on application characteristics.

In our example, a successful HTTP response may mean a request was accepted for processing, not that the shipment was confirmed. Availability of the receiving service does not necessarily represent availability of the complete process.

We might define an indicator for the proportion of accepted shipments confirmed within a particular time. This requires information about state transitions and operations not yet completed.

The definition should account for eligible requests and how legitimate business-rule rejections are treated.

## Designing information collection

Instrumentation adds work to systems and generates data whose storage and processing have costs.

A metric labelled with every shipment identifier may create a very large number of time series. Bounded-cardinality dimensions are often preferable, with individual identifiers reserved for protected logs or traces.

Sampling can also limit trace volume. We need to understand which executions might be omitted and avoid statistical conclusions that ignore this selection.

Collected information may contain personal data, credentials or other values that should not reach diagnostic platforms. Instrumentation, filtering, access and retention criteria are needed.

OpenTelemetry helps separate signal generation from analysis mechanisms. It does not replace the storage, query and visualisation systems used to operate an application.

## Using information to make decisions

I think an observable architecture should allow its main quality objectives to be verified and provide enough information to investigate deviations.

Not every application needs a complex diagnostic platform. Starting with signals that reveal the most important processes may suffice, expanding instrumentation when questions arise that cannot be answered.

Observability provides value when it facilitates decisions about system operation and evolution. Its usefulness depends on the questions we can answer, not merely the volume of telemetry collected.

## References

- OpenTelemetry. [Signals](https://opentelemetry.io/docs/concepts/signals/).
- Google (2016). [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/).
