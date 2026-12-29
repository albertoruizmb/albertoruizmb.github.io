---
layout: post
title: "Continuous Integration and Delivery: Building Confidence in Every Change"
date: 2026-09-30
slug: continuous-integration-delivery-building-confidence
categories: [engineering, architecture]
tags: [ci-cd, devops, software-delivery, software-engineering]
author: "Alberto Ruiz"
excerpt: "Continuous integration and delivery from the perspective of architecture, traceability and change risk management."
image: /assets/images/posts/continuous-integration-delivery-building-confidence/header.webp
image_alt: "Train travelling through a network of tracks and switches with a sequence of green signals at dawn."
published: true
---

Reading time: 6 min

In the [article on Test-Driven Development](/en/blog/2026/08/31/test-driven-development-tests-as-design-tool/), I discussed how automated tests can guide software design and facilitate its evolution.

When several people work on an application simultaneously, we also need to consider how to integrate their changes, verify the behaviour of the system as a whole and bring new versions into production.

Continuous integration and delivery provide some particularly interesting engineering practices for addressing these questions.

Although we often associate them with the automation of development and deployment processes, their adoption also has important implications for software architecture.

## Integration as an everyday activity

When developers work on separate branches for extended periods, they may make design decisions that are difficult to reconcile later.

Although version control tools help us resolve conflicts when combining their changes, they cannot always detect incompatibilities in the behaviour of the application.

Continuous Integration (CI) proposes incorporating changes frequently into a shared line of development and using automated processes to verify that the resulting software can be built and behaves as expected by the available tests.

One advantage of working with small changes is that, when a problem arises, we have a relatively small set of modifications to examine.

We can also identify dependencies between the work of different team members earlier.

Having a system that automatically runs the tests for each branch is a useful practice. However, if those branches remain separate for weeks, we will still face many of the problems associated with late integration.

The organisation of work and the ability to incorporate partial changes without compromising the operation of the application therefore become particularly important.

## From code to deployable software

In 2010, Jez Humble and David Farley published *Continuous Delivery*, a book that develops the foundations of a delivery process aimed at keeping software in a deployable state.

Continuous Delivery aims to enable us to bring a validated version of the software into production whenever the organisation considers it appropriate.

It is worth distinguishing this from Continuous Deployment, where changes that pass the established checks are automatically deployed to production.

In both cases, we can organise the checks through a *deployment pipeline*.

The initial stages usually provide rapid feedback on potential compilation errors or violations of the rules verified by unit tests. Other stages may incorporate integration tests, security analysis or performance checks.

The choice of tests and the point at which they are run will depend on the characteristics of the system and the cost of introducing particular defects into production.

In a financial application, for example, additional checks and specific authorisations may be justified for certain changes.

Automating delivery does not prevent us from maintaining these controls. It can help us consistently establish which checks must be performed and retain evidence of their results.

## Confidence in software artefacts

One aspect I consider particularly relevant is the relationship between the code we have reviewed, the software we have tested and the version we ultimately deploy.

If we rebuild an application for each environment using dependencies whose versions may change, we could end up deploying a different artefact from the one previously validated.

Where the technology allows it, it is useful to generate an identifiable artefact and promote it through the different environments, keeping environment-specific configuration separate.

This makes it easier to determine which version is running and relate it to changes in the source code and the results of tests.

Pinning dependency versions, controlling build environments and retaining artefacts also help improve the reproducibility of the process.

From a security perspective, it is useful to have information about the components used and the provenance of the artefacts, as well as mechanisms to verify their integrity before deployment.

These practices become particularly important when different teams develop and operate applications using shared software build and distribution services.

## Designing for delivery

Consider an invoicing platform that initially operates exclusively in euros and needs to support issuing invoices in other currencies.

The original data model stores amounts without identifying their currency. Other applications also consult this information and interpret the values as amounts expressed in euros.

We could address the change by modifying the data model, invoicing logic and all consuming applications simultaneously.

This approach would require coordinating their deployment and could make recovery difficult if problems arose during the release to production.

Another possibility would be to distribute the changes across several releases.

We could begin by extending the data model to include the currency while preserving compatibility with existing applications. We would then assign the appropriate value to historical records and adapt the consuming applications to interpret this information correctly.

Once we had verified that the affected systems could handle different currencies, we could enable the new functionality and, when no longer necessary, remove the previous compatibility mechanisms.

This way of evolving software follows a pattern known as [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html), also called *Expand and Contract*.

The ability to make these changes incrementally depends on the relationships between applications, their integration contracts and the characteristics of the persistence systems.

There is a connection here with some of the questions we explored in the articles on [SOLID](/en/blog/2026/04/30/solid-principles-managing-software-complexity/) and [Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/).

The way we establish boundaries and dependencies between software components can considerably influence our ability to deploy new versions.

## Managing the risk of changes

Even when we have good automated tests, problems may arise that only become apparent in production environments.

The characteristics of the data, the volume of operations or interactions with other systems may create situations that are difficult to reproduce during testing.

In certain systems, we can initially limit a deployment to a subset of users or traffic and progressively extend its use as we verify its behaviour.

To make these decisions, we need observability mechanisms that allow us to identify potential technical problems and, where appropriate, evaluate the behaviour of business processes.

We also need to consider how to restore the operation of the system if we detect an incident.

In our invoicing example, once invoices have been issued in other currencies, redeploying the original application could cause their amounts to be incorrectly interpreted as euros.

Restoring a previous version of the software does not necessarily restore the data to a compatible state.

In these circumstances, it may be more appropriate to temporarily disable certain operations or deploy a correction that preserves the information already generated.

The recovery strategy should be part of the design of changes, particularly when they affect persistent information or operations performed on external systems.

## Software delivery in the age of AI

The introduction of coding agents can considerably reduce the effort required to make certain changes to code.

However, an organisation's ability to deliver new functionality also depends on its capacity to review, integrate, validate and deploy those changes.

DORA research has associated practices such as working in small batches, frequent integration and delivery automation with better software delivery performance.

I find it particularly interesting to consider these questions when incorporating artificial intelligence tools into the software development lifecycle.

If we increase the volume of generated code without improving our ability to verify its behaviour, we may shift much of the effort towards review and integration activities.

I believe continuous integration and delivery will continue to play a fundamental role in this context. Much of their value lies in the ability to incorporate changes into software, verify their effects and manage the risks arising from their release to production.

## References

- Martin Fowler. [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html).
- Jez Humble and David Farley (2010). [Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation](https://martinfowler.com/books/continuousDelivery.html).
- Martin Fowler. [Deployment Pipeline](https://martinfowler.com/bliki/DeploymentPipeline.html).
- Danilo Sato. [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html).
- Pramod Sadalage and Martin Fowler. [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html).
- DORA. [Continuous Delivery](https://dora.dev/capabilities/continuous-delivery/).
- DORA. [Working in Small Batches](https://dora.dev/capabilities/working-in-small-batches/).
