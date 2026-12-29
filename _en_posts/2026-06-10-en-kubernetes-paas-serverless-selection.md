---
layout: post
title: "Kubernetes, PaaS and Serverless: Selection Criteria"
date: 2026-06-10
slug: kubernetes-paas-serverless-selection
categories: [architecture, cloud]
tags: [kubernetes, paas, serverless, cloud-architecture, platform-selection]
author: "Alberto Ruiz"
excerpt: "How to evaluate cloud execution models according to application requirements, operational responsibilities and the cost of maintaining the platform."
image: /assets/images/posts/kubernetes-paas-serverless-selection/header.webp
image_alt: "Stairs, an escalator and an elevator in the same building lobby."
published: true
---

Reading time: 4 min

In the [article on cloud-native architectures](/en/blog/2026/04/21/cloud-native-beyond-containers/), I discussed how we can design applications that take advantage of cloud capabilities regardless of whether they use containers.

Once we have identified the characteristics a solution requires, we must decide which platform will run its components. Kubernetes, managed application platforms and serverless services offer different ways to organise execution.

I find it useful to examine this decision in terms of the control we need to retain and the responsibilities we are prepared to assume.

## Different levels of abstraction

In its 2011 definition of cloud computing, the [National Institute of Standards and Technology](https://csrc.nist.gov/pubs/sp/800/145/final) distinguishes several service models, including Platform as a Service (PaaS). In this model, consumers deploy applications using the capabilities of a provider's platform without directly managing the underlying infrastructure.

Kubernetes provides mechanisms for managing containerised workloads. We can use it on our own infrastructure, obtain a managed service or consume an application platform built on Kubernetes.

Serverless describes an approach to using services in which much of the management of execution capacity is delegated to the provider. On-demand functions are a familiar example, although serverless platforms can also run containerised applications.

These three terms therefore do not represent mutually exclusive categories. A PaaS platform may use Kubernetes internally and provide certain properties associated with serverless.

For this comparison, I will consider three common alternatives: using the Kubernetes interface directly, deploying an application to a managed PaaS service, and using managed functions triggered by requests or events.

## Workload characteristics

Consider a company providing vehicle fleet management services. Its solution includes a portal, an API that continuously receives customer requests and several processes that transform data collected from devices installed in vehicles.

The portal and API may require relatively stable capacity for much of the day. A managed application platform can provide the deployment, load balancing, monitoring and scaling mechanisms these components require, with relatively straightforward configuration.

Some data processing operations may run only when new messages arrive. If their duration, resource consumption and connectivity requirements fit the conditions of a function service, it may be worth using one.

We need to establish how the service behaves when many messages arrive simultaneously. Increasing function concurrency can increase the load on storage systems and other dependencies.

If the processes require specialised libraries, access to particular resources or detailed control over scheduling and distribution between nodes, Kubernetes may provide mechanisms unavailable on a simpler application platform.

The decision depends on the specific capabilities of the services being evaluated. Not all platforms impose the same execution constraints.

## Control over the platform

The ability to define resources, deployment policies and execution conditions in considerable detail is one reason to adopt Kubernetes.

The platform provides declarative mechanisms for managing workloads' desired state, recovering instances and distributing traffic between them, among other capabilities. Its behaviour can also be extended through controllers and other mechanisms.

However, the organisation must decide how to manage networking, application identities, component updates and observability across the platform. Managed services can take on some of these responsibilities, although the scope depends on the service selected.

If different teams have similar needs, an internal platform can provide common deployment and operating mechanisms. In this context, maintaining Kubernetes may be justified by the capabilities the organisation can reuse.

When there are only a few applications with conventional requirements, it is worth considering whether those additional capabilities compensate for the work required to configure and maintain the platform.

## Elasticity and cost

Billing mechanisms can significantly influence the choice.

A function service may charge for requests, execution time and resources consumed. This approach can be attractive when activity is low or varies considerably, particularly if it allows execution capacity to be released during idle periods.

For a constant workload, billing based on provisioned capacity may be more convenient. We also need to compare minimum capacity requirements, startup times, network connections and the cost of supporting services.

In Kubernetes, costs may depend on the resources reserved for workloads, the nodes required and the managed services used. Sharing infrastructure across applications may improve utilisation, although it requires isolation and cost allocation mechanisms.

The comparison should also include the time teams spend maintaining each alternative. A platform with lower infrastructure costs may require considerably greater operational effort.

## A decision that can vary between components

In the fleet management application, there is no need to choose a single platform for every component. We can use a managed service for the API, functions for some asynchronous processing and Kubernetes for workloads requiring more specialised control.

However, it is worth considering the cost of introducing different execution models. Each alternative brings its own deployment, configuration, security and diagnostic mechanisms that the organisation will need to understand.

I think the objective should be to find a level of abstraction that satisfies the solution's requirements with a proportionate operational burden. Application architecture and contracts between components can make it easier to revisit this decision as new needs arise.

## References

- NIST (2011). [SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final).
- Kubernetes. [Overview](https://kubernetes.io/docs/concepts/overview/).
- Mike Roberts. [Serverless Architectures](https://martinfowler.com/articles/serverless.html).
