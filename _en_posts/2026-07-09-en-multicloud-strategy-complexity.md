---
layout: post
title: "Multicloud: Strategy or Unnecessary Complexity"
date: 2026-07-09
slug: multicloud-strategy-complexity
categories: [architecture, cloud]
tags: [multicloud, portability, cloud-governance]
author: "Alberto Ruiz"
excerpt: "Criteria for assessing multiple cloud providers and the cost of managing their dependencies."
image: /assets/images/posts/multicloud-strategy-complexity/header.webp
image_alt: "Aerial view of independent ports connected by shipping routes of varying lengths."
published: true
---

Reading time: 3 min

Using services from different cloud providers is a reality in many organisations. Sometimes it follows an architectural decision; in other cases, it results from applications evolving independently, corporate acquisitions or the contractual conditions of particular services.

These circumstances should be distinguished before defining a multicloud strategy. An organisation using several providers does not necessarily need every application to run on all of them.

## What are we trying to achieve?

Consider an industrial company using one cloud platform for business applications and another to analyse data collected from its facilities. The second provides analytics capabilities suited to its teams' needs.

Using both providers can make sense without making the applications interchangeable across platforms. The company must establish how information is exchanged, who administers resources and how common policies are enforced.

A different situation arises when the company wants an alternative in the event of provider unavailability. It must determine which operations should continue, what data they require and how long recovery can take.

Distributing components across providers does not demonstrate that the solution can survive the failure of one. If applications depend on a single identity service or a database remaining on the affected platform, they may be unusable from the other.

The strategy should address specific failure scenarios and business needs.

## Different dimensions of portability

In the [article on runtime platforms](/en/blog/2026/06/10/kubernetes-paas-serverless-selection/), I examined criteria for choosing Kubernetes, PaaS and serverless services.

Containers and open standards can make particular application components easier to move. Running the code, however, is only part of the problem.

An application may depend on storage services, messaging mechanisms, identity policies and diagnostic tools with provider-specific characteristics. Even if its code can be deployed elsewhere, these integrations may need changing to preserve behaviour.

Data must also be considered. Moving a database of several terabytes, maintaining synchronisation during migration and verifying consistency guarantees can require far more effort than deploying a new application instance.

It is therefore useful to distinguish which elements need to be movable, how quickly, and which guarantees we expect to retain during the transition.

## The cost of maintaining an alternative

We can reduce some technological dependencies through application-owned contracts, open data formats and reproducible deployment mechanisms.

However, designing every application around the capabilities shared by several providers may limit the advantages gained from each. It may also require developing components already provided by managed services.

An untested recovery alternative offers little assurance. Maintaining it requires updating configurations, reproducing relevant data and periodically checking that applications can run under the expected conditions.

The decision should consider these costs alongside the consequences of depending on a platform. Two active environments will not always be necessary. In some cases, retaining mechanisms to export data and rebuild the application within an acceptable period will suffice.

## Operating different platforms

[Google Cloud's documentation on multicloud architectures](https://docs.cloud.google.com/architecture/deployment-archetypes/multicloud) discusses the costs and complexity associated with connectivity and operating components across providers.

In our industrial company, teams need to manage identities, permissions, networks, activity records and budgets across both platforms. The organisation should determine which criteria are common and which must be adapted to each provider's characteristics.

An internal platform may facilitate some of this coordination. Providing a uniform interface for every cloud capability, however, involves considerable work, particularly when differences between services affect their guarantees.

That effort is better concentrated on needs genuinely shared by teams, such as identity management or cost allocation.

## A decision that can be revisited

I think a multicloud strategy should identify the benefits that justify using multiple providers and the risks we want to control.

Using specialised capabilities, being able to leave a provider and maintaining continuity during an outage are distinct objectives. They can require very different architectures and levels of investment.

We can establish criteria for service selection, document relevant dependencies and periodically verify that alternatives remain viable. This approach allows us to benefit from each platform without assuming operational complexity whose usefulness has not been demonstrated.

## References

- Google Cloud. [Multicloud deployment archetype](https://docs.cloud.google.com/architecture/deployment-archetypes/multicloud).
- NIST (2023). [SP 800-207A: A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Cloud Environments](https://csrc.nist.gov/pubs/sp/800/207/A/final).
