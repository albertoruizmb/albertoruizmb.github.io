---
layout: post
title: "Cloud-Native Beyond Containers"
date: 2026-04-21
slug: cloud-native-beyond-containers
categories: [architecture, cloud]
tags: [cloud-native, resilience, scalability, automation, cloud-architecture]
author: "Alberto Ruiz"
excerpt: "Design and operating principles for making effective use of cloud capabilities, regardless of the runtime platform."
image: /assets/images/posts/cloud-native-beyond-containers/header.webp
image_alt: "Modular greenhouses in operation while a crane adds a new module."
published: true
---

Reading time: 4 min

When discussing the modernisation of an application to take advantage of cloud capabilities, one of the first questions that often arises is whether to use containers.

The runtime technology is an important decision, but I think it is more useful to begin by considering how we want the application to behave. A solution may run on Kubernetes and retain the operational limitations it had when running on a conventional server.

We can also take advantage of cloud capabilities without directly managing a container platform.

## Making use of the environment

The [Cloud Native Computing Foundation](https://www.cncf.io/about/who-we-are/) (CNCF) associates cloud-native technologies with the ability to build and operate scalable applications in dynamic environments. Among the properties it seeks are resilience, manageability, observability and loose coupling between system components.

I find it particularly interesting to consider the implications of this perspective for application design.

Imagine a company offering its customers a service that generates reports on their energy consumption. For most of the month, activity is relatively low. At the end of the billing period, thousands of customers may request reports within a short interval.

If each request involves processing a considerable volume of data and generating a document, maintaining enough resources to handle that peak throughout the rest of the month would probably be inefficient.

The cloud allows additional capacity to be made available during certain periods and released when no longer needed. To benefit from this, however, the architecture must be able to use those additional resources without compromising system behaviour.

## Designing for elasticity

In our application, we could separate the reception of requests from report processing.

The service that receives a request can record the operation and use a queue to communicate pending work to one or more processes responsible for generating documents. As demand increases, we can increase the number of these processes according to the workload and the capacity of their dependencies.

Recording the request and communicating it to the processor must be coordinated so that a failure between the two operations does not leave accepted requests without pending work. We can retain the work in the same transaction that records the request and publish it subsequently through a recoverable process.

This arrangement makes it easier to scale processing without increasing the resources dedicated to the user interface in the same proportion.

We also need to consider what happens when one of those processes stops unexpectedly. If the only record of pending work is held in its memory, the request could be lost. By storing the necessary state durably and using an appropriate delivery mechanism, we can recover the work when another process becomes available.

Recovery may cause a request to be processed more than once. We should therefore identify each operation and prevent repetitions from producing unwanted effects, such as charging for the same report twice.

The [Twelve-Factor App](https://12factor.net/) methodology has long described principles relevant to this kind of application, including separating configuration from code and using processes that can be replaced without losing data that needs to persist.

Not every application can dispense with local state, and not all components have the same scaling needs. These principles are valuable because they help us analyse dependencies that would make elastic behaviour more difficult.

## Operations as part of the architecture

Another important aspect of cloud environments is the ability to provision and modify resources through programmatic interfaces.

We can describe an application's configuration and much of its infrastructure in version-controlled files, establishing automated processes to validate changes and deploy them reproducibly.

For this capability to be useful, we also need to consider how updates will be carried out. If a new application version introduces data structure changes incompatible with the previous version, having a fast deployment procedure does not guarantee that we can restore the service after a problem.

Data evolution, compatibility during deployments and recovery mechanisms are part of the design.

Observability also becomes relevant. In our reporting example, processor utilisation may be useful, but we will probably also need to know how many requests are pending, how long customers wait and how many documents are generated successfully.

These signals help us detect problems and adjust capacity according to application behaviour, rather than resource utilisation alone.

## Choosing the runtime platform

An architecture such as the one we have described could be implemented using different cloud services.

We might run the request-handling service on a managed application platform and use functions or managed workers for asynchronous processing. Alternatively, we could deploy both components on a container platform.

The choice will depend on factors such as operation duration, network requirements, isolation needs, workload predictability and the capabilities of the team responsible for operating the system.

Kubernetes provides useful mechanisms for managing applications that require considerable control over their deployment and execution. Adopting it may make sense when several applications share these needs and the organisation has a platform that reduces the operational burden on its teams.

In other cases, a managed service can provide much of the required capability with a simpler operating model. Even a modular application deployed as a single unit can benefit from horizontal scaling, automation and instance replacement.

The costs of the services involved must also be assessed. Scaling a component without considering the limits of a database or external API may move the problem elsewhere in the system. Elasticity does not mean unlimited capacity.

## A design perspective

I think it is worth assessing a cloud-native solution according to how it responds to changes in demand, failures, updates and the operational needs of the business.

Containers and orchestration platforms provide mechanisms for addressing many of these problems. Their usefulness depends on decisions we have made about application state, dependencies, work distribution and operational automation.

The choice of runtime platform will follow from that analysis and can evolve as the needs of the solution change.

## References

- Cloud Native Computing Foundation. [Cloud Native Definition](https://www.cncf.io/about/who-we-are/).
- Cloud Native Computing Foundation. [Cloud Native Technology](https://glossary.cncf.io/cloud-native-tech/).
- [The Twelve-Factor App](https://12factor.net/).
