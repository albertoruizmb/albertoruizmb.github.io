---
layout: post
title: "Zero Trust as an Architectural Principle"
date: 2026-07-27
slug: zero-trust-architecture-principle
categories: [architecture]
tags: [zero-trust, security, identity, access-control]
author: "Alberto Ruiz"
excerpt: "Identity, context and authorisation as foundations for protecting enterprise resources beyond the network perimeter."
image: /assets/images/posts/zero-trust-architecture-principle/header.webp
image_alt: "Building corridor with multiple glass doors, each with its own access reader."
published: true
---

Reading time: 3 min

Cloud applications, mobile devices and third-party services have considerably changed the conditions under which an organisation's information systems are accessed.

For a long time, important security controls have been established around the networks in which systems run. Network membership, however, provides limited information about the operations a person or application should be allowed to perform.

Zero Trust provides an interesting perspective for designing controls around the resources that need protection.

## Trust and access to a resource

In 2020, the National Institute of Standards and Technology (NIST) published [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final). Its approach establishes that a user's or device's location within a network, or membership of the organisation, should not grant implicit trust.

Consider a company allowing technicians to consult and modify industrial facility records. Some work in offices; others access them from devices used at customer facilities.

The decision about whether a technician may modify a record should consider identity, assigned responsibilities and the conditions under which access is requested.

Having a device connected to the corporate network does not demonstrate that the technician should be able to modify every record.

Information about device security posture, authentication and other contextual factors can help determine whether access conditions are satisfied.

## Identity and authorisation

Identifying a subject should be distinguished from authorising the operations it may perform.

The technician may have authenticated successfully and be authorised to consult facility records without being permitted to approve modifications requiring supervisor intervention.

The system providing that capability needs to enforce the rules for each operation. A common authentication mechanism does not remove this responsibility.

Credential scope and duration also matter. If a component uses an identity with access to numerous resources it does not need, a failure in that component may affect other parts of the system.

These issues become especially relevant when applications communicate with one another. A reporting service may need to read information from several records without being authorised to modify it.

Workload identity allows policies to be established for those interactions without relying exclusively on component network addresses.

## Deciding and enforcing policies

The NIST architecture model distinguishes capabilities involved in access decisions from those responsible for enforcing them.

An organisation can maintain common policies and use different mechanisms to enforce them. A gateway may check credentials and certain conditions for API access, while the application determines whether the requested operation is allowed under business rules.

Not every decision requires consulting a central component for each request. The architecture must establish authorisation duration, how policies are updated and what happens when access conditions change.

Reassessment can be associated with events, intervals or particular requests. Its frequency and mechanisms should suit resource sensitivity and service availability requirements.

We must also determine which operations are allowed when an identity or policy decision system is unavailable. Indiscriminately permitting access during an interruption can introduce significant risk.

## The role of the network

Zero Trust does not mean dispensing with network segmentation.

Limiting connections between components remains useful for reducing the potential spread of an incident. These measures can complement identity-based policies and resource-specific authorisation.

In 2023, NIST published [SP 800-207A](https://csrc.nist.gov/pubs/sp/800/207/A/final), which addresses the application of these principles in cloud-native and multicloud architectures, including service identity and policy enforcement mechanisms.

The choice of gateways, communication proxies or other components depends on the architecture. Introducing these technologies does not on its own demonstrate that policies are properly enforced.

## Evolving controls

I think a reasonable approach to adopting Zero Trust is to identify important resources and understand who needs access to them, for which operations and under what conditions.

We can then review identities, reduce unnecessary permissions and establish mechanisms for verifying and recording access decisions.

Existing systems may need to evolve incrementally, taking account of application capabilities and operational dependencies that cannot be changed immediately.

The value of this approach lies in treating authorisation and trust boundaries as architectural decisions that must be maintained throughout the system's lifetime.

## References

- NIST (2020). [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final).
- NIST (2023). [SP 800-207A: A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Cloud Environments](https://csrc.nist.gov/pubs/sp/800/207/A/final).
