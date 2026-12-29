---
layout: post
title: "API Design and Evolution"
date: 2026-05-16
slug: api-design-and-evolution
categories: [architecture, engineering]
tags: [api-design, api-governance, contracts, backwards-compatibility, software-architecture]
author: "Alberto Ruiz"
excerpt: "Contract compatibility, operation semantics and API lifecycle management as architectural decisions."
image: /assets/images/posts/api-design-and-evolution/header.webp
image_alt: "Two mechanical couplings with the same external format and different internal materials."
published: true
---

Reading time: 4 min

When designing an API, an important part of the work is understanding how the applications that depend on it will use it. The interface we provide shapes the design decisions of those consumers and, in many cases, their ability to evolve independently of the system providing the service.

I find this perspective particularly useful when different teams within an organisation are responsible for the systems involved in the same business process.

## The API contract

Consider a company distributing technical equipment that provides customers with an API to check product availability and request delivery.

We can define the operations, the data required to make requests and the structure of responses in a specification. However, consumers also need to understand certain behavioural properties to integrate the service correctly.

If a customer requests delivery and receives confirmation, for instance, does this mean the goods have been reserved or simply that the request has been recorded? What happens if the customer repeats the operation after losing the connection?

The answers can influence how the consumer maintains its own data, communicates request status to users and recovers from errors.

For HTTP APIs, [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) defines the semantics of methods and status codes. A 202 response indicates that a request has been accepted for processing but that processing is not yet complete. The consumer will need some way to obtain the eventual result if it matters to its process.

HTTP semantics provide a common foundation. Guarantees specific to the business operation must also be defined in the application contract.

## The consequences of change

Suppose the API returns the estimated delivery time for a product through a field representing the number of working days.

As the company introduces new logistics operators, it decides to provide the estimate in hours. Retaining the field name and numeric type would not prevent consumers from interpreting the result incorrectly.

This change might go unnoticed during a review limited to comparing the data structures of the two versions.

Compatibility also has a semantic dimension. [Google's API compatibility guidelines](https://google.aip.dev/180) distinguish different forms of compatibility and examine the consequences of changing types, formats or the behaviour consumers expect.

We could introduce an additional field representing the duration in hours while preserving the previous field's meaning for as long as applications need it. We would also need to establish whether all consumers tolerate additional properties they do not recognise.

Additive changes often make evolution easier, although compatibility depends on the guarantees we have established and how clients are implemented.

Another important issue is introducing new values into a set of states. If a consumer is designed to recognise only pending and confirmed states, introducing an under-review state may require changes to its logic even though the response format remains valid.

## Versioning when necessary

When modifications affect guarantees relied on by consumers, it may be necessary to maintain different API versions for a period of time.

We can identify them through URLs, HTTP headers or other negotiation mechanisms appropriate to the protocol. Choosing the mechanism is important, but it does not resolve version management on its own.

In our logistics application, two API versions could represent delivery requests differently while using the same underlying business services. Adapting contracts at application boundaries would allow previous interfaces to remain available temporarily without duplicating the entire implementation.

This strategy has limits. If the versions provide incompatible business guarantees, maintaining them may require different behaviour within the internal logic.

It is worth establishing when a new version is introduced, how long previous versions will be maintained and how consumers will learn about the transition.

[RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) defines an HTTP header for communicating that a resource is deprecated or will be deprecated at a particular date. [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) provides a mechanism for communicating a date after which a resource is expected to become unavailable.

These mechanisms can complement documentation and communication with the teams responsible for consuming applications. They do not replace the need to establish a retirement policy and verify its implementation.

## Verifying contract evolution

Automated testing can help identify incompatible modifications before deploying a new version.

We can compare API specifications, run tests on representative operations and check particular expectations formalised by consumers. The latter are often known as consumer-driven contract tests.

It will not always be possible to understand every way an API is used. When there are many consumers or they belong to external organisations, documentation, compatibility guarantees and communication of changes become especially important.

It is also useful to know which versions receive requests and which consumers still require particular operations, provided this information can be obtained in accordance with privacy and security requirements.

Retiring a version should be based on this information and agreements with its users, rather than solely on the time elapsed since the new version was published.

I think one of the most important aspects of API design is understanding the commitments we make when providing a capability to other systems. The better these commitments are defined, the more opportunities we have to evolve applications without unnecessarily transferring the cost of changes to the teams that depend on them.

## References

- IETF (2022). [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110).
- Google (2019). [AIP-180: Backwards compatibility](https://google.aip.dev/180).
- IETF (2025). [RFC 9745: The Deprecation HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc9745).
- IETF (2019). [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594).
