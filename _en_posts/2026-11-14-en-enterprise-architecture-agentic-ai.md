---
layout: post
title: "Enterprise Architecture in the Age of Agentic AI"
date: 2026-11-14
slug: enterprise-architecture-agentic-ai
categories: [architecture, ai]
tags: [enterprise-architecture, ai-agents, governance, capabilities, operating-model]
author: "Alberto Ruiz"
excerpt: "Agent adoption raises enterprise-wide decisions about capabilities, responsibilities, standards and governance that extend beyond individual solutions."
image: /assets/images/posts/enterprise-architecture-agentic-ai/header.webp
image_alt: "Scale model of independent buildings connected by a shared network of walkways."
published: true
---

Reading time: 3 min

An organisation may introduce AI agents across different areas without a shared vision of how they should fit into its activities. Each initiative may make sense individually while the overall result contains duplication, unclear responsibilities and incompatible controls.

Enterprise architecture provides a framework for addressing that problem. Its contribution is not to decide which model the entire organisation should use, but to connect business capabilities with the coordinated evolution of processes, information and technology.

## Thinking in business capabilities

A capability expresses something the organisation needs to be able to do. Managing orders, assessing risks and handling incidents are examples that do not depend on a particular tool.

AI can change how activities within those capabilities are performed. An agent may retrieve information, prepare a recommendation or execute authorised actions. It may also introduce new possibilities that justify reconsidering the entire process.

Analysis should begin by understanding which outcomes need improvement and which constraints must be preserved. This helps distinguish valuable initiatives from those that merely adopt an available technology.

It also helps identify shared capabilities. Two specialist agents in different areas may need access to the same data, identity mechanisms and integration services. Addressing those needs independently will not always be the best option.

## The operating model

Introducing agents raises questions about responsibility. If an agent prepares a credit decision, for example, who determines its criteria? Who reviews its behaviour when business conditions change? Who can authorise changes to its tools?

Identifying who develops the system is not enough. Responsibility for business decisions, data ownership, technology operations and risk acceptance must be distinguished.

Enterprise architecture can help define an operating model in which teams retain autonomy to develop solutions while following common criteria for selected decisions.

Excessive centralisation can slow adoption. Decentralisation without agreements can multiply risks and complicate integration. The question is which responsibilities require enterprise coordination and which can be handled locally.

## Principles and standards

Architectural principles help translate that vision into concrete decisions. In an agentic environment, the following may be particularly relevant:

- Keep authority over business operations in components subject to verifiable controls.
- Apply identity and authorisation according to the context of an action.
- Preserve traceability of relevant actions and decisions.
- Evaluate solutions before expanding their autonomy.
- Reuse existing services and contracts where appropriate.

These principles should have practical consequences. An exception to an identity policy, for instance, requires justification and recognisable accountability. It should not be implicit in a configuration or an agent's instructions.

Standards can facilitate interoperability and reduce team effort, but their selection must address real needs. Adopting MCP or A2A neither eliminates the need for enterprise contracts nor automatically makes components interchangeable.

## A platform serving the organisation

Some cross-cutting capabilities may be provided as shared services: governed access to models, identity management, tool catalogues, observability or evaluation mechanisms.

The platform should allow teams to concentrate on their business problems without repeatedly rebuilding the same controls.

However, not every organisation needs to develop a complete agentic platform. Combining existing capabilities with a limited set of extensions may suffice. The criterion should be the value of reuse compared with the cost of maintaining new infrastructure.

## Governance and portfolio evolution

The [generative AI profile of NIST's risk management framework](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) provides a reference for considering risks throughout the lifecycle of these systems.

At enterprise level, this perspective must connect with solution portfolio management. It is useful to know which systems use AI, what capabilities they provide, which data they process and what authority they possess.

This information helps review duplication, prioritise investment and identify relevant dependencies. It also makes it easier to decide when to modify, restrict or retire a solution that no longer meets its objectives.

Enterprise architecture should evolve in response to evidence from actual initiatives. Its principles and standards must be revisited when needs change or better alternatives emerge.

In my view, agentic AI's opportunity for this discipline does not lie in creating a parallel architecture for agents. It lies in integrating their capabilities into a coherent view of the enterprise, so technological innovation translates into sustainable outcomes and clear responsibilities.
