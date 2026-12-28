---
layout: post
title: "Platform Engineering and Internal Developer Platforms"
date: 2026-10-04
slug: platform-engineering-internal-developer-platforms
categories: [architecture, engineering]
tags: [platform-engineering, developer-experience, internal-platforms, devops]
author: "Alberto Ruiz"
excerpt: "How to provide shared capabilities that reduce teams' operational burden without unnecessarily restricting autonomy."
image: /assets/images/posts/platform-engineering-internal-developer-platforms/header.webp
image_alt: "Shared workbench supporting five independent tooling stations."
published: true
---

Reading time: 3 min

Development team autonomy is one benefit sought when organising applications into components that can evolve independently.

However, every team may end up assuming responsibilities for preparing environments, configuring networks, managing application identities, building artifacts and deploying software.

When these needs are similar across teams, it is worth considering which capabilities the organisation could provide jointly.

## The platform as an internal product

In 2023, the Cloud Native Computing Foundation published a [white paper on internal platforms](https://tag-app-delivery.cncf.io/whitepapers/platforms/) examining their contribution to team productivity and reducing infrastructure-related effort.

Consider a company with several enterprise application development teams. Whenever they need to operate a service, they must request resources, configure continuous integration and establish diagnostic and security mechanisms.

Some steps could be performed through a platform providing shared self-service capabilities.

The team maintaining it needs to understand its users' needs. Publishing a set of tools and expecting developers to know how to combine them is insufficient.

If teams need temporary test environments, for example, the platform can offer an operation for creating them with appropriate configuration and removing them when no longer needed.

The objective is to reduce the work each team performs to obtain that capability while preserving organisational guarantees.

## Common development paths

An internal platform can provide recommended mechanisms for starting and maintaining particular application types.

It might provide reference configuration for an API, procedures to run tests and deploy it, and mechanisms for observing its behaviour.

These capabilities incorporate certain security and operational decisions without requiring every team to implement them from scratch.

Using a template should not be the only governance mechanism. Generated code may subsequently be modified and cease to satisfy the conditions that justified its initial configuration.

The platform should also provide ways of checking relevant properties as software evolves. Some can be assessed through the architectural fitness functions discussed in the [article on evolutionary architecture](/en/blog/2026/07/05/evolutionary-architecture-fitness-functions/).

Applications have different needs. Reasonable exception management is necessary, together with a way of assessing whether new capabilities should be added to the shared platform.

## Autonomy and its limits

Self-service mechanisms may allow teams to create environments without waiting for another area to perform the work manually.

This does not mean they should be able to configure any resource with any privilege level. Operations can be provided that respect organisational identity, security and budget policies.

Responsibility for production problems must also be established.

Platform teams may own shared capabilities while product teams retain responsibility for application behaviour. Cooperation is needed when an incident's origin is unclear.

Centralising capabilities introduces dependencies that must be managed. Platform upgrades should not unnecessarily force simultaneous changes to every application using them.

## Assessing platform value

Creating an internal platform has a cost. Components, documentation, support mechanisms and evolution processes must be maintained.

Its contribution can be assessed through the time teams need to obtain environments, integrate changes or resolve operational problems.

It is also useful to know how much platform capabilities are used and which work teams continue performing outside them.

The [CNCF Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/) provides a reference for examining the evolution of these practices, including the platform's relationship with users and the organisation.

A company with few teams and similar applications may only need shared configurations and managed services. Developing a portal or additional abstraction layer is not always necessary.

I think an internal platform makes sense when it provides capabilities users need and demonstrably reduces the effort required to use them. Its architecture should evolve from that knowledge, with the same attention to value and cost as any other product.

## References

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- CNCF (2023). [Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/).
