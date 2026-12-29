---
layout: post
title: "Data Mesh and Data Fabric: Two Approaches to Enterprise Data Architecture"
date: 2026-06-28
slug: data-mesh-data-fabric
categories: [architecture]
tags: [data-mesh, data-fabric, data-architecture, data-governance, data-products]
author: "Alberto Ruiz"
excerpt: "The distribution of data responsibilities and the technological capabilities needed to integrate, govern and make data accessible."
image: /assets/images/posts/data-mesh-data-fabric/header.webp
image_alt: "Threads of three colours from separate spools interweave into a shared fabric on a loom."
published: true
---

Reading time: 4 min

As the number of information systems within an organisation grows, making effective use of the data they generate together becomes increasingly difficult.

A common problem is that those who understand the meaning of the data are not always those responsible for preparing it for consumption. Information may also be distributed across platforms whose access criteria, models and integration mechanisms have evolved independently.

Data Mesh and Data Fabric are two approaches to addressing some of these difficulties. I find it useful to examine them together because they emphasise different dimensions of data architecture.

## Responsibility for data

Consider an industrial company that needs to analyse the relationship between manufacturing processes, quality controls and maintenance work.

Each area uses its own applications. The teams understand the meaning of the information they generate and the circumstances under which it is produced, although they may not have all the mechanisms needed to make it available to other areas.

If the organisation assigns a single central team responsibility for preparing all this data, that team will need to understand the particularities of each business domain. It must also coordinate changes in source systems with consumers' needs.

In larger organisations, this way of working may make it difficult to incorporate new information sources and evolve existing ones.

In 2020, Zhamak Dehghani published an article on [Data Mesh principles](https://martinfowler.com/articles/data-mesh-principles.html), developing an approach based on four elements: distributing ownership across domains, treating data as products, providing a self-service platform and establishing federated governance supported by automatable mechanisms.

In our example, the maintenance area could take responsibility for providing a data product representing work performed on machinery.

This would involve more than permitting queries against a table. Consumers would need to understand the information's meaning, its access conditions, how frequently it is updated and the quality guarantees it provides.

The responsible team should also manage the evolution of that product's contract and communicate changes that may affect its users.

## A shared platform and governance

Distributing responsibility for data does not mean that each area must develop every mechanism needed to provide it.

A self-service platform can provide common storage, publication, cataloguing, security and observability capabilities. This allows teams to devote more of their effort to understanding business needs.

Certain common rules must also be agreed. If manufacturing and maintenance use different identifiers for the same machine, combining their data may require understanding and maintaining the mappings between them.

Federated governance allows domains to participate in these decisions while preserving shared criteria that the platform can enforce. Distributing responsibilities must be accompanied by coordination mechanisms.

## Integrating distributed information

Data Fabric addresses another set of problems. In [IBM's description of this architecture](https://www.ibm.com/think/topics/data-fabric), metadata, integration, data access and management automation are particularly important.

In our industrial company, information may reside in application databases, facility monitoring systems and analytics platforms.

A Data Fabric architecture can help locate these assets, understand their origins and establish mechanisms for accessing them in accordance with organisational policies.

Metadata plays an important role in this work. In addition to describing structures and meanings, it can include information about data origins, transformations and usage restrictions.

When this information is used to detect changes, enforce certain policies or automate parts of integration processes, it is commonly referred to as active metadata.

These capabilities do not necessarily require moving all data into a single repository. Depending on the characteristics of each case, we can use federated queries, replication, batch processing or event-based integration.

The choice will depend on latency, consistency, availability, security and cost requirements. A common access layer does not eliminate differences between systems providing the information.

## The relationship between the approaches

Data Mesh places particular emphasis on who takes responsibility for providing useful and reliable data. Data Fabric focuses largely on the capabilities needed to work with distributed information.

These perspectives can complement one another. An organisation adopting Data Mesh could use Data Fabric capabilities as part of its shared platform. Cataloguing, lineage and policy enforcement mechanisms can support teams responsible for data products.

It is also possible to develop a Data Fabric architecture while retaining more centralised responsibility for information management.

Selecting a technology platform should not implicitly determine the organisation's model of responsibilities.

In our industrial company, acquiring tools that make source integration easier will not on its own resolve differences in meaning between manufacturing and maintenance data. The responsible areas will need to agree on how to interpret that information.

## A decision that depends on the organisation

Data Mesh becomes particularly interesting when many domains can assume responsibility for their data products and coordination difficulties limit the evolution of a centralised platform.

In a small organisation, distributing those responsibilities among teams that lack the necessary capabilities may increase management effort without significantly improving access to information.

Similarly, we should identify which integration and governance problems would justify introducing the capabilities of a Data Fabric architecture. Not every organisation needs to automate metadata management in the same way or provide uniform access to all information sources.

I think a good starting point is to identify data consumption use cases that provide value, examine the difficulties preventing us from addressing them and establish who should resolve them. We can then decide how to distribute responsibilities and which technological capabilities are worth developing.

## References

- Zhamak Dehghani (2020). [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html).
- IBM. [What is a data fabric?](https://www.ibm.com/think/topics/data-fabric).
- [Designing data products](https://martinfowler.com/articles/designing-data-products.html).
