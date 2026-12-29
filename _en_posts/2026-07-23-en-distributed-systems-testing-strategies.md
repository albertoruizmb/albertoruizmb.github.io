---
layout: post
title: "Testing Strategies for Distributed Systems"
date: 2026-07-23
slug: distributed-systems-testing-strategies
categories: [engineering, architecture]
tags: [testing, distributed-systems, contract-testing, reliability]
author: "Alberto Ruiz"
excerpt: "How to distribute validation effort across components, contracts, integrations and business processes."
image: /assets/images/posts/distributed-systems-testing-strategies/header.webp
image_alt: "Separate laboratory test modules connected to a shared measurement instrument."
published: true
---

Reading time: 3 min

When an application is distributed across services that can evolve and be deployed independently, some system properties no longer depend on a single implementation.

A service may pass all its unit tests while using another service's interface incorrectly. We can also verify that two services exchange messages correctly without demonstrating that the business process recovers when a response is lost.

The testing strategy should account for these differences. I find it useful to organise it around the type of uncertainty we want to reduce in each case.

## Verifying local responsibilities

Consider a platform allowing training centres to manage course enrolments.

The enrolment service must check eligibility rules, while another service manages available places and a third handles payments.

Much of the eligibility logic can be verified without running the other services. If a rule requires applicants to have completed prerequisite training, checking the relevant input combinations is relatively straightforward.

These tests generally provide rapid feedback and make errors easy to locate. However, they do not demonstrate that data received from another system correctly represents the conditions used in the tests.

Sometimes it is useful to test an entire service through its public interface, replacing some external dependencies. This verifies coordination between its components without deploying the whole solution.

We should distinguish the real components and substitutes participating in each test. A database test double may provide a known result but does not necessarily reproduce transaction isolation or constraints enforced by the real system.

## Integrations and contracts

When an application uses a database, messaging system or external API, we need to verify the interaction characteristics that matter.

In our example, the places service must prevent two concurrent enrolments from occupying the last available place. A test using only an in-memory collection is unlikely to verify the guarantees of the production persistence mechanism.

API consumers and providers must also share an interpretation of their contract. In the [article on API evolution](/en/blog/2026/05/16/api-design-and-evolution/), I discussed how changing the meaning of a response can introduce incompatibilities without changing its structure.

Consumer-driven contract tests formalise some expectations of interface users and check whether the provider satisfies them. They can reduce the need to deploy all services simultaneously to detect incompatible changes.

Their scope depends on the expectations represented. Checking that a response field exists does not demonstrate that the provider calculates its value correctly. Some properties require representative data and behavioural tests.

## Processes spanning multiple services

Suppose an enrolment requires reserving a place, completing payment and recording confirmation.

An end-to-end test can verify that these steps are coordinated correctly using the components included in the test environment.

However, reproducing every possible combination of eligibility rules this way would be unreasonable. Preparing data, deploying dependencies and diagnosing failures would be costly.

It is preferable to select processes and scenarios whose validation genuinely requires observing the behaviour of the whole system.

Toby Clemson discusses these questions in his 2014 work on [microservice testing strategies](https://martinfowler.com/articles/microservice-testing/). Combining unit, integration, component, contract and end-to-end tests provides different levels of assurance.

## Verifying failures and recovery

Distributed application testing should also consider situations where operations do not follow the expected path.

If the payment system confirms a payment but the enrolment service does not receive its response, we need to verify how the process recovers. Repeating a request should not cause a second charge.

We can simulate a lost response, stop a component during an operation or introduce controlled delays. The validity of these tests depends on whether the conditions represent failures possible in the architecture.

In this example, we should observe both the final enrolment state and the transactions recorded by the payment system. A successful response at the interface does not on its own demonstrate that every process guarantee has been preserved.

## Managing confidence in each change

Fast tests should provide frequent feedback during development. Those requiring more complex environments may run in later integration stages or before particular deployments.

The distribution of effort need not follow universal proportions. It depends on the nature of the services, their contracts and the consequences of failure.

I think a suitable strategy allows us to explain which guarantees have been checked, under what conditions and which questions remain open. This information is more useful for software decisions than the total number of tests executed.

## References

- Toby Clemson (2014). [Testing Strategies in a Microservice Architecture](https://martinfowler.com/articles/microservice-testing/).
- Toby Clemson (2014). [Contract Testing](https://martinfowler.com/articles/microservice-testing/testing-contract-introduction.html).
