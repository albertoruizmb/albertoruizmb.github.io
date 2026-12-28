---
layout: post
title: "Integration Architecture in the Age of Agents"
date: 2026-11-02
slug: integration-architecture-agentic-ai
categories: [architecture, ai]
tags: [integration, api, events, mcp, a2a, ai-agents]
author: "Alberto Ruiz"
excerpt: "APIs, events, processes and agent protocols address different problems. Enterprise architecture must combine their capabilities without confusing their responsibilities."
image: /assets/images/posts/integration-architecture-agentic-ai/header.webp
image_alt: "Electronic modules with different connectors linked through a central metal interface."
published: true
---

Reading time: 3 min

AI agents that can use tools and collaborate with other agents introduce new ways for systems to interact. It would be tempting to interpret this evolution as a replacement for existing integration mechanisms.

I find it more useful to understand it as an expansion of integration possibilities. APIs, events and business processes continue to address problems that do not disappear simply because one participant is an agent.

## The semantics of interaction

A synchronous API may be appropriate when a consumer needs to retrieve the state of a resource or request an operation whose outcome it must know before continuing.

An event expresses something that has happened and allows different consumers to react independently. Delivery may require retries, deduplication and handling out-of-order messages.

A business process may need to coordinate operations over an extended period, maintain state, manage exceptions and apply compensation.

These differences remain relevant when agents are introduced. A task such as preparing a commercial proposal may combine queries, reasoning about information and business decisions. Not every activity needs to be performed by a model, and not every exchange requires an agent protocol.

## MCP and access to capabilities

Model Context Protocol (MCP) provides a standardised way of connecting AI applications with resources, tools and other context elements. The [November 2025 specification](https://modelcontextprotocol.io/specification/2025-11-25/architecture) describes an architecture in which clients connect to servers exposing those capabilities.

One possibility is to place an MCP server in front of an existing business API. The agent discovers a tool with a description suited to its task, while the API remains responsible for business rules and contracts.

The server must adapt the interaction and verify the applicable security context. A tool description neither replaces permissions in the underlying system nor guarantees correct use.

There is no need to turn every API into an MCP tool. Exposure should address specific use cases and maintain a level of granularity that the agent can understand.

## A2A and collaboration between agents

Agent2Agent (A2A) addresses another dimension of integration: communication between agents with potentially different capabilities and responsibilities. Its [1.0.1 specification](https://a2a-protocol.org/v1.0.1/specification/) supports agent descriptions, message exchange and task management.

Within an organisation, a customer service agent could delegate an investigation to a logistics specialist. The latter might use MCP or conventional APIs to query its systems.

A2A facilitates the exchange, but the enterprise still needs to define what completion means, which information may be transferred and what responsibility each participant assumes.

Protocol interoperability does not automatically imply semantic interoperability, trust or compliance with enterprise policies.

## A composition example

Consider a request to return an order. An agent interacts with the customer, interprets the situation and gathers the required data. Through a tool, it can consult order information using an existing API.

If the situation requires a logistics investigation, it can delegate it to a specialist agent. Once eligibility is established, the returns system applies authorised rules and records the operation.

An accepted-return event enables other systems to react, for example by updating an inventory forecast. If the return requires extended activities, a persistent process can coordinate the stages and retain their state.

AI helps interpret information and resolve ambiguity. Financial commitments and process transitions remain subject to independent controls.

## Cross-cutting governance

Integration architecture needs to preserve the requesting identity, check authorisations and define the credentials used by each component. It must also maintain correlation between interactions so that what happened can be reconstructed.

Introducing an agent may increase the number of calls, vary their order or repeat them. Operations with side effects must account for these possibilities. Contracts, idempotency mechanisms and retry policies become particularly important.

A capability catalogue can help avoid duplication, although it does not justify building a new platform when existing services are sufficient.

The choice between an API, event, process, MCP or A2A should not become a matter of technology preferences. Each mechanism has a different purpose and different consequences.

Enterprise integration is evolving towards an environment where deterministic and agentic participants coexist. Its quality will depend on our ability to combine their capabilities while preserving responsibilities, contracts and trust boundaries.
