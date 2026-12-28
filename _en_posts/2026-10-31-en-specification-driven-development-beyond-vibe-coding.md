---
layout: post
title: "Specification-Driven Development: Between Vibe Coding and Overengineering"
date: 2026-10-31
slug: specification-driven-development-beyond-vibe-coding
categories: [engineering, architecture, ai]
tags: [sdd, ai-sdlc, software-engineering, ai-agents]
author: "Alberto Ruiz"
excerpt: "Criteria for adapting specifications and AI-assisted development controls to the impact, reversibility and uncertainty of changes."
image: /assets/images/posts/specification-driven-development-beyond-vibe-coding/header.webp
image_alt: "Transparent technical drawing aligned with a machined part and a caliper."
published: true
---

Reading time: 6 min

In the articles on [Specification-Driven Development](/en/blog/2026/05/21/specification-driven-development-ai-agents/) and [Spec Kit](/en/blog/2026/06/01/spec-kit-practical-application-specification-driven-development/), I discussed the role of specifications in development assisted by artificial intelligence agents and how we can incorporate them into our engineering processes.

The ability to generate code and documentation with these tools raises another question: how far do we need to formalise specifications and the development process to obtain a solution that we can maintain and evolve?

## From vibe coding to specification-driven development

The term *vibe coding*, popularised by Andrej Karpathy in February 2025, describes a way of working with artificial intelligence models in which the user may dispense with reviewing and understanding the generated code.

This way of working can be useful for experimenting with an idea, exploring the possibilities of a technology or building a prototype that helps us better understand a problem.

When we need to incorporate that software into an enterprise system and maintain it over an extended period, we must understand the constraints it needs to satisfy, the decisions made during its implementation and the mechanisms available to verify its behaviour.

Specification-Driven Development (SDD) proposes using specifications as a reference to guide these activities. As Birgitta Böckeler notes in her [analysis of different SDD tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), approaches differ, among other things, in the role the specification plays as the software evolves.

## The value of specifications

Consider an enterprise application to which we need to add the ability to cancel an order.

We can ask a coding agent to implement this functionality by providing a relatively brief description of what we need.

However, several questions may affect its implementation.

Under what circumstances can an order be cancelled? What happens if the goods have already been dispatched? Do we need to release inventory reservations or refund a payment that has already been collected?

The agent can examine the existing code and obtain information relevant to some of these questions. Others will require decisions about how the business operates that are unlikely to be inferred from the code alone.

Having a specification that records these decisions allows us to establish a common reference for the people involved in development and the agents working alongside them.

It also makes it easier to define the tests we need to perform and assess whether the changes respect the system's functional and architectural constraints.

I believe much of the value of specifications lies in the questions they prompt us to resolve before accepting a particular implementation.

## The cost of specifying

In the [article on the SOLID principles](/en/blog/2026/04/30/solid-principles-managing-software-complexity/), I revisited Frederick P. Brooks's distinction between the essential complexity of software and accidental complexity associated with its representation and implementation.

I find it useful to apply this perspective to development processes as well.

Suppose we establish a working procedure in which every change requires a functional specification, a technical design document, an implementation plan and several validation records.

In certain projects, this information may be necessary to coordinate the work of several teams, manage risks or satisfy traceability requirements.

In other cases, some of these documents might contain information already present in the code, automated tests or other project artefacts.

Although we can use artificial intelligence to generate and update these documents, we still need to review their contents and maintain their consistency as the software evolves.

It is worth considering what information needs to be retained once a change has been integrated. An implementation plan may cease to be useful when the work is complete, whereas business rules and architectural decisions that continue to govern the system need an up-to-date reference. Where audit requirements apply, the corresponding evidence must also be retained.

There is also a risk of spending too much effort specifying aspects of the system that we do not yet understand sufficiently.

The [YAGNI](https://martinfowler.com/bliki/Yagni.html) principle, commonly associated with evolutionary software design, can help us assess some of these decisions.

It may be appropriate to defer certain design decisions until we better understand the needs of the system, provided that doing so does not compromise its security or make its subsequent evolution excessively difficult.

## Adapting the process to the problem

Not every change requires the same degree of specification.

To correct a presentation issue in a user interface, it may be sufficient to describe the expected behaviour, identify the relevant constraints and establish how we will verify that the issue has been resolved.

Introducing a new business capability may require more extensive modelling, identification of business rules and definition of contracts with other components.

A change affecting the authorisation mechanisms of an enterprise platform, meanwhile, may justify a more detailed analysis of security requirements, architectural alternatives and the potential consequences of an incorrect implementation.

When deciding how formal the process should be, I find it particularly useful to consider the potential impact of a change, the difficulty of reversing it and our uncertainty about its requirements and implementation.

Greater uncertainty does not necessarily mean that we should produce a more extensive specification. When we still lack knowledge about important aspects of the problem, it may be more productive to run a small experiment in a controlled environment to acquire that knowledge.

The findings from the experiment can subsequently be incorporated into the specification and serve as a reference for developing the final solution.

This allows us to evolve both the specifications and the software as our understanding of the problem improves.

## The continuity of engineering principles

When examining approaches to specification-driven development, we encounter many questions that we have been addressing in software engineering for years.

[Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/) provides criteria for understanding the business and representing its concepts and rules.

[Test-Driven Development](/en/blog/2026/08/31/test-driven-development-tests-as-design-tool/) allows us to express certain expected behaviours through tests and use their results to guide development.

Design principles and refactoring techniques help us organise software so that we can modify it as its needs evolve.

[Continuous integration and delivery](/en/blog/2026/09/30/continuous-integration-delivery-building-confidence/), in turn, provide mechanisms for incorporating changes, verifying their effects and managing the risks associated with releasing them to production.

These practices can play an important role in a specification-driven development process.

There seems little need to transfer all the information we work with during development into a new set of documents. We can use existing artefacts as references, supplementing them when we need to record information that is not adequately represented in them.

## A matter of judgement

The ability of coding agents to generate code and documentation gives us new ways to organise engineering work.

We will need to assess which activities are worth automating, what information we should retain and when the involvement of the professionals responsible for development is particularly important.

I believe one of the most interesting questions in Specification-Driven Development is how we can use these capabilities to improve our understanding of the problem and our control over the solution without introducing processes whose complexity is disproportionate.

The engineering knowledge and principles we have developed over recent decades continue to provide useful criteria for making these decisions.

Much of the challenge will be adapting them to a way of developing software in which certain implementation tasks can be performed more quickly, but in which we remain responsible for understanding, validating and maintaining the solutions we build.

## References

- Frederick P. Brooks (1987). [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532).
- Martin Fowler. [Yagni](https://martinfowler.com/bliki/Yagni.html).
- Martin Fowler. [Is Design Dead?](https://martinfowler.com/articles/designDead.html).
- Birgitta Böckeler (2025). [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html).
- GitHub. [Spec Kit](https://github.com/github/spec-kit).
- Andrej Karpathy (2025). [Original post on vibe coding](https://x.com/karpathy/status/1886192184808149383).
