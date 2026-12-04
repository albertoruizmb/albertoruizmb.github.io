---
layout: post
title: "Microsoft Ignite 2026: Towards a Governed Enterprise AI Architecture"
date: 2026-11-21
slug: microsoft-ignite-2026-enterprise-ai-architecture
categories: [architecture, ai]
tags: [microsoft-ignite, enterprise-ai, ai-governance, ai-agents]
author: "Alberto Ruiz"
excerpt: "An architectural perspective on Ignite 2026: shared context, identity, integration and evaluation, and the responsibilities retained by the organisation."
image: /assets/images/posts/microsoft-ignite-2026-enterprise-ai-architecture/header.webp
image_alt: "Conceptual illustration of an enterprise data and AI platform."
published: true
---

Reading time: 5 min

Microsoft Ignite is one of the events I follow with particular interest because of the insight it offers into the evolution of enterprise technology.

Among the announcements at the 2026 edition, I was particularly interested in those concerning enterprise context, agent governance and the integration of AI agents with enterprise information systems.

Back in March, following the [Microsoft AI Tour 2026](/en/blog/2026/03/05/copilots-to-agents-ai-architecture/), I reflected on the evolution from copilots towards AI systems increasingly integrated into business processes.

Eight months later, it is interesting to see how Microsoft is developing its platform to address some of the challenges arising from that evolution.

## Enterprise context

One of Microsoft's more interesting proposals is Microsoft IQ, a platform that brings together different capabilities to provide context for AI systems.

Work IQ draws on information generated through users' activities in Microsoft 365; Fabric IQ provides a semantic layer over enterprise data; Foundry IQ facilitates access to different sources of knowledge, and Web IQ incorporates information from the web.

Although some of these technologies were introduced at Ignite 2025, Microsoft is now expanding its offering to make enterprise knowledge more readily reusable across applications and agents.

The [summary of announcements from Ignite 2026](https://news.microsoft.com/events/ignite/2026/book-of-news/) provides further details about these technologies and their maturity. Although Microsoft IQ has been announced as generally available, some of its new capabilities, such as business plugins, are still part of the Frontier early access programme.

What I find particularly interesting about this approach is the possibility of reusing organisational knowledge across different AI applications.

Until now, many generative AI projects have implemented their own information retrieval mechanisms, selecting data sources and preparing the context the model needs to perform a task.

As the number of applications grows, it makes sense to consider which parts of that work could be shared.

This also highlights the importance of effective enterprise information management. An agent may find references to a commercial policy in documents, emails and conversations between employees. However, the information found in those sources may be contradictory or outdated.

The quality of its responses will depend, to a considerable extent, on how that knowledge is organised and maintained.

## Agent identity and governance

Microsoft Agent 365, generally available since May 2026, provides centralised agent inventory and governance capabilities. At Ignite, Microsoft announced new features related to risk management and integration with other platforms, some of which are still in preview.

Its relationship with Microsoft Entra is particularly relevant, as is the ability to assign agents their own identities.

Consider, for example, an agent that performs operations on a company's procurement system. Depending on its responsibilities, it may need to retrieve purchase orders, modify their details or approve certain transactions. It may also act on behalf of a user.

Managing these identities and their permissions is becoming as important as managing user and application identities is today.

There are, however, aspects that must still be addressed within the enterprise systems themselves. Giving an agent permission to approve a purchase order does not mean it should be able to approve orders of any value or under any circumstances. Business rules must continue to apply regardless of who performs the operation.

## Integration with enterprise systems

Another announcement I consider relevant is the general availability of [Azure AI Gateway](https://techcommunity.microsoft.com/blog/IntegrationsonAzureBlog/azure-ai-gateway-is-now-generally-available-ship-faster-stay-in-control/4572644) as a standalone service, having previously been available in preview as an Azure API Management tier.

The ability to manage access to AI models and MCP tools through a common gateway is particularly interesting for organisations where different agent development and execution platforms coexist.

For years, we have used similar mechanisms to manage access to enterprise services. New requirements are now emerging, such as controlling AI model consumption and managing the tools available to agents.

The adoption of MCP facilitates this integration by providing a common protocol for discovering and invoking tools. It can simplify agent development, although the operations agents perform on enterprise systems still present familiar integration architecture challenges.

For example, if an agent attempts to create a purchase order and communication is interrupted before it receives a response, we need to ensure that retrying the operation does not create a duplicate order. Using MCP does not remove the need to design idempotent operations or handle errors appropriately.

## Evaluation and continuous improvement

Microsoft also announced some interesting developments in Foundry, particularly in its agent evaluation and optimisation capabilities.

Agent Optimizer, first introduced at Microsoft Build 2026, can evaluate alternative agent configurations and propose improvements. At Ignite, Microsoft announced the general availability of Insights, along with new capabilities in preview that use information collected during system operation to prepare evaluations and propose improvements.

From a software engineering perspective, it is particularly useful to be able to incorporate issues identified in production into the test sets used to evaluate subsequent versions of an agent.

In these systems, changing instructions, the model or the available tools can lead to changes in behaviour that are difficult to anticipate. Regression testing and continuous evaluation therefore become particularly important throughout the software development lifecycle.

Automated optimisation offers promising possibilities, although acceptance criteria will be needed to determine whether a change genuinely improves the business process.

## An architectural perspective

Many of the technologies presented at Ignite have their roots in enterprise data management, security, integration and software engineering.

Perhaps the most interesting development is how these capabilities are becoming part of AI platforms and can be used by applications developed by different teams.

In organisations with heterogeneous architectures, shared context, identity, integration and evaluation services could facilitate AI adoption without necessarily requiring every project to use the same development platform.

We will need to assess the extent to which the available solutions make this possible. While protocols such as MCP facilitate tool interoperability, moving enterprise knowledge, access policies or evaluation mechanisms from one platform to another is more complex.

I believe the evolution of these platforms opens up a particularly interesting area of work for enterprise architecture, both because of the possibilities it offers and because of the decisions involved in integrating them with the systems and capabilities that already exist within organisations.

## References

- Microsoft. [Microsoft Ignite 2025 Book of News](https://news.microsoft.com/ignite-2025-book-of-news/).
- Microsoft. [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/).
- Microsoft. [Building the frontier ecosystem](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/).
- Microsoft. [Microsoft Agent 365: general availability](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/).
- Microsoft. [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753).
- Microsoft. [Agent identities in Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/agent-identities).
- Microsoft. [Azure AI Gateway: general availability](https://techcommunity.microsoft.com/blog/IntegrationsonAzureBlog/azure-ai-gateway-is-now-generally-available-ship-faster-stay-in-control/4572644).
- Microsoft. [Agent Optimizer](https://devblogs.microsoft.com/foundry/agent-optimizer-build2026/).
- Microsoft. [What's new in Foundry Agent Service at Ignite 2026](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/).
- Model Context Protocol. [Tools — Specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
