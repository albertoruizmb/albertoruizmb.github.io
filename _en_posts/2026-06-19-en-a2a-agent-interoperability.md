---
layout: post
title: "A2A and Agent Interoperability"
date: 2026-06-19
slug: a2a-agent-interoperability
categories: [architecture, ai]
tags: [a2a, ai-agents, interoperability, distributed-systems, ai-architecture]
author: "Alberto Ruiz"
excerpt: "Task delegation between heterogeneous agents, its relationship with MCP, and the decisions needed to build reliable collaborative systems."
image: /assets/images/posts/a2a-agent-interoperability/header.webp
image_alt: "Specialised AI agents exchanging tasks, information and results through A2A."
published: true
---

Reading time: 4 min

In the [article on MCP](/en/blog/2026/05/27/mcp-ai-integration-architecture/), I examined how a common protocol can make it easier for different AI applications to use the capabilities of an organisation's information systems.

When an application needs to collaborate with other agents, additional problems arise. It may need to understand which tasks they can perform, exchange information while they work and retrieve the results of operations that take time.

Agent2Agent (A2A) addresses some of these problems. Google introduced the protocol in April 2025, and it became a Linux Foundation project in June of the same year. I will use its [version 1.0.1 specification](https://a2a-protocol.org/v1.0.1/specification/) as a reference.

## Delegating tasks

Consider a company preparing proposals for energy efficiency projects in industrial facilities. An agent helps determine the scope of each proposal and needs estimates from two specialist areas: energy engineering and external service procurement.

Each area could provide an agent developed using different technologies, with its own information sources, models and tools.

The agent responsible for preparing the proposal does not necessarily need to understand how these components are implemented. It does need to understand which work it can request from them, which information it should provide and how to interpret the results.

A2A establishes communication mechanisms for organising these interactions between applications compatible with the protocol.

One of its elements is the Agent Card, a document describing information about the agent, its capabilities, the interfaces through which it can be used and its declared security mechanisms. This information allows a client to understand some of the interaction conditions before sending a request.

Describing a capability does not demonstrate that the agent can perform it to the standard the organisation requires. Technical discovery should be distinguished from the evaluation and approval of components that may participate in a process.

## Task execution and state

A request to the engineering agent may require consulting documentation, analysing historical data and asking for additional information about the facility.

A2A allows messages to be exchanged and work to be represented through tasks with an identifier and a state. Depending on the agent's capabilities and interaction conditions, the client can receive updates during execution or subsequently retrieve a task's status.

The protocol also allows an agent to request further input before continuing. In our example, the engineering agent might need to know the operating hours of particular machinery to complete its analysis.

Information produced as a result of work can be represented through artifacts associated with a task. A consumption estimate and a report documenting the assumptions used could form part of those results.

These structures help manage interactions that extend beyond a single request and response. However, we still need to determine what information each participant retains, for how long, and what happens if communication is interrupted.

A task reaching a completed state does not guarantee that its result is correct from a business perspective. The application using that result must apply the appropriate acceptance criteria.

## The relationship between A2A and MCP

In the energy engineering application, the specialist agent can use MCP to consult an equipment catalogue and access tools that perform particular calculations.

The agent preparing the proposal can use A2A to request an analysis without directly knowing which tools are needed to perform it.

Both protocols can coexist within the same solution. MCP facilitates an AI application's interaction with resources and operations; A2A provides conventions for exchanging messages and managing tasks between agents.

This distinction does not mean that we should use A2A whenever two agents collaborate. If both are part of an application and evolve together, an internal contract may be sufficient. An agent can also be integrated through a conventional API when the protocol's properties provide no meaningful advantage.

Using a communication standard becomes particularly interesting when applications evolve independently or need to interoperate across different platforms and organisations.

## Trust between participants

An important question is determining what authority an agent has when it receives a request from another.

The agent preparing proposals might be authorised to request an estimate from its counterpart, but not to procure a supplier's services automatically.

Although the protocol includes authentication and authorisation mechanisms, the organisation must define policies determining what information may be exchanged and which actions may be performed in each context.

Received results must also be treated as information from another component, without allowing their content to modify the security policies of the agent using them.

The effects of communication failures must be considered. If a request is retransmitted after an interruption, we should not assume the agent will always recognise it as a duplicate. The specification allows message sending to be idempotent but does not generally require that guarantee.

When a task may have business effects, additional mechanisms are needed to control repetitions. A cancellation request should not be interpreted as automatically reversing operations that have already taken place.

## A distributed architecture perspective

Technical interoperability is a condition that can facilitate the construction of systems comprising specialist agents. Collaboration also requires agreements about the meaning of exchanged information, expected results and participants' responsibilities.

I think A2A is especially interesting when these components belong to different technological or organisational domains. It provides a common foundation for their interactions while retaining the freedom to design each agent's internal implementation.

The decision to distribute these responsibilities will still depend on the solution's needs and our ability to manage trust boundaries, task state and the reliability of the overall process.

## References

- A2A Project. [Agent2Agent Protocol Specification v1.0.1](https://a2a-protocol.org/v1.0.1/specification/).
- A2A Project. [A2A and MCP](https://a2a-protocol.org/v1.0.1/topics/a2a-and-mcp/).
- Linux Foundation (2025). [Launch of the Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents).
