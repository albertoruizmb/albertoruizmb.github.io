---
layout: post
title: "FinOps from the Architecture Design Stage"
date: 2026-09-08
slug: finops-architecture-design
categories: [architecture, cloud]
tags: [finops, cloud-cost, unit-economics, cloud-architecture]
author: "Alberto Ruiz"
excerpt: "Relating technology service costs to architectural decisions and the value they provide to the business."
image: /assets/images/posts/finops-architecture-design/header.webp
image_alt: "Precision balance comparing a set of brass weights with a computing component."
published: true
---

Reading time: 3 min

The cost of a cloud solution depends on decisions made long before it begins operating in production.

The volume of information stored, processing distribution, requests made by components and availability guarantees can all significantly influence resource consumption.

FinOps therefore has a close relationship with solution architecture.

## Understanding what drives cost

The [FinOps Foundation framework](https://www.finops.org/framework/) describes collaboration between business, technology and finance teams to manage the value of technology services.

Consider a company providing energy consumption reports for different facilities. Its application continuously receives measurements, retains data and generates customer reports.

We can estimate component costs from information volumes, expected operations and the billing mechanisms of the services used.

However, design decisions will largely determine these volumes.

Retaining all measurements at their original resolution for years and generating reports by querying them directly will have a different cost from storing aggregated data for particular uses.

Aggregation can reduce processing effort, although it may prevent analysis requiring detailed information. Retention policies should reflect consumer needs and applicable requirements.

## Relating cost to outcomes

An application's monthly bill provides important information, but its evolution may be difficult to interpret without understanding the activity performed.

Indicators such as cost per facility managed, report generated or volume processed can help. [Unit economics](https://www.finops.org/framework/capabilities/unit-economics/) relates technology consumption to units relevant to the business.

Suppose, using illustrative figures, that an application has an attributable monthly cost of 6,000 euros and successfully generates 20,000 reports. Average cost per report is 0.30 euros.

If the following month's cost rises to 7,200 euros and 30,000 reports are generated, average cost falls to 0.24 euros. The bill's increase may be reasonable if it reflects growth in valuable activity.

The calculation must consistently account for shared costs, failed work and other capabilities using the same resources. If some infrastructure serves other processes, allocation criteria are needed.

## Designing control mechanisms

Cost tracking can be facilitated from the outset by organising resources so that their owners and supported processes can be identified.

Information about application workload is also useful. Business metrics can complement billing data and help interpret variations.

Budgets and alerts are useful but do not always constitute effective consumption limits. Some services provide billing information with a delay.

If an application can automatically generate large numbers of operations, concurrency limits, quotas and mechanisms controlling accepted work may be necessary.

These decisions become particularly important in AI applications that may perform multiple inference or tool calls to complete a task.

## Architectural trade-offs

Reducing application cost does not necessarily mean selecting the cheapest resources.

A solution using less capacity but unable to handle the required request volume may create business costs greater than infrastructure savings.

Operational effort should also be considered. A managed service may have a higher bill while reducing the work teams devote to maintaining it.

In the article on [cloud execution platforms](/en/blog/2026/06/10/kubernetes-paas-serverless-selection/), I examined some of these differences.

I think economic decisions should be assessed alongside other architectural quality attributes. We need to understand which conditions the system must satisfy and the costs we are willing to assume to preserve them.

## An ongoing responsibility

Design estimates should be reviewed when real information about solution usage becomes available.

Collaboration between business stakeholders, technical teams and finance allows them to examine whether costs correspond to the needs that justified the architecture.

Incorporating this information into ordinary software evolution helps identify improvements without making savings an objective independent of the value the application provides.

## References

- FinOps Foundation. [FinOps Framework](https://www.finops.org/framework/).
- FinOps Foundation. [Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/).
