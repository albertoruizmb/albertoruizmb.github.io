---
layout: post
title: "From IDP to ADP: the evolution of Platform Engineering in the age of AI agents"
date: 2026-12-08
slug: idp-to-adp-platform-engineering
categories: [architecture, engineering, ai]
tags: [platform-engineering, internal-developer-platforms, agentic-development-platforms, ai-agents]
author: "Alberto Ruiz"
excerpt: "How to evolve internal developer platforms to execute, coordinate and verify engineering work delegated to AI agents."
image: /assets/images/posts/idp-to-adp-platform-engineering/header.webp
image_alt: "Engineering platform shared by developers and AI agents, with common infrastructure, automation and security services."
published: true
---

Reading time: 4 min

In my article on [Platform Engineering and Internal Developer Platforms](/en/blog/2026/10/04/platform-engineering-internal-developer-platforms/), I looked at how shared capabilities can help engineering teams develop and operate their applications.

An AI agent entrusted with a development task can consult the application catalogue, prepare a working environment, modify code and run tests. Many of the capabilities it needs are already available on these platforms.

Among the proposals presented at PlatformCon 2026, the concept of an *Agentic Development Platform* (ADP) caught my attention because it considers how these platforms can be adapted to the work of agents.

## Agents as platform consumers

Internal Developer Platforms (IDPs) have long provided capabilities to both people and other systems. Continuous integration pipelines, for instance, can request infrastructure resources and publish artifacts without human intervention.

With an agent, we can also delegate decisions about which operations to perform based on the information it obtains during its work.

Consider a developer preparing an environment to test an application. They probably know which services they need, which data they can use and which dependencies to take into account. Some of that knowledge comes from experience and collaboration with other team members.

When we delegate the same work to an agent, we may discover that some of this knowledge is missing from the application catalogue and technical documentation. A provisioning operation should enable the agent to understand the available configurations, their constraints and the status of the requested resources without having to understand the implementation details.

Many of these needs can be addressed by improving the existing IDP, regardless of the agentic tools we use.

## ADP architecture

The [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms) session, held in June 2026, presented a reference architecture organised into three layers:

- **Tooling layer:** provides engineering capabilities by drawing on the services and tools of the existing IDP.
- **Path specification layer:** defines paths towards specific outcomes by combining automation with agentic activities.
- **Agent infrastructure layer:** provides the infrastructure required to execute and govern agents.

![Conceptual three-layer architecture: agent infrastructure, execution paths and IDP capabilities, with cross-cutting governance.](/assets/images/posts/idp-to-adp-platform-engineering/architecture.en.svg)

*Original conceptual representation based on the reference architecture presented at PlatformCon 2026.*

One advantage of this architecture is that it allows different agentic development tools to be introduced without integrating each of them separately with every engineering system in the organisation.

In July 2026, an [article published by CNCF](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/) presented OpenChoreo as an example of this evolution. Its architecture provides access to platform capabilities through different interfaces, including MCP (*Model Context Protocol*).

Although MCP makes these capabilities easier for agents to consume, we still need to decide how their work is organised and under what conditions we can accept their results.

## The evolution of golden paths

*Golden paths* are a common Platform Engineering practice. They provide recommended ways of carrying out engineering activities, incorporating the configurations and procedures established by the organisation.

Agents make it possible to extend these paths to activities that are difficult to automate using conventional procedures.

Imagine an organisation that needs to update a vulnerable dependency across several applications.

An automated procedure can identify the affected repositories, update the dependency version and run the relevant tests. For many applications, this may be sufficient.

Some applications, however, may use functionality that has changed in the new version of the library. Resolving these incompatibilities requires analysing the code and considering alternative implementations.

Such incompatibilities are a good use case for development agents. When the procedure detects that the code needs adapting, it can provide the agent with a temporary environment in which to analyse errors and prepare a solution. The proposed change would then undergo the usual continuous integration checks.

This gives us a hybrid path in which the agent's involvement depends on the outcome of the preceding automation.

The procedure should establish how much time and resources the agent can spend resolving an incompatibility. If it cannot do so within those limits, or needs to make a decision beyond its authority, the work would be referred to the team responsible for the application.

## Agent infrastructure and governance

In February 2026, OpenAI published an [article on Harness Engineering](https://openai.com/index/harness-engineering/) describing how a team had prepared the engineering environment of a new product to develop it using Codex.

Its practices included organising repository knowledge and automatically checking certain architectural constraints.

In an organisation with many teams, it is worth considering which aspects of this work can be addressed through shared capabilities. Preparing isolated environments, providing access to tools and managing temporary credentials are good candidates.

I would preserve the separation between making a change and accepting it. In the previous example, the agent needs permission to modify code and prepare a pull request, but it should not be able to alter branch protection policies or mandatory checks without the appropriate authorisation.

If several agents work on an application at the same time, their proposals may pass tests separately and prove incompatible when integrated. We can draw on existing mechanisms such as merge queues, which allow changes to be checked in combination before they are incorporated.

## Evolving existing platforms

ADPs are still an emerging architectural proposal, although many of their capabilities build on established engineering practices and technologies. Before introducing new components, I would examine the difficulties teams encounter when using agents on their current platform.

If preparing a development environment requires following a collection of scattered instructions, improving its automation is probably more useful than introducing a new orchestrator.

On the other hand, if different teams need to manage agent executions across numerous repositories, shared coordination, isolation and resource control mechanisms may be justified.

[DORA's research on AI-assisted software development](https://dora.dev/research/2025/dora-report/) highlights the importance of platform capabilities and the system of work into which AI is introduced. If agents produce proposed changes faster than teams can review and integrate them, we are unlikely to improve our delivery capacity.

In my view, it makes sense to evolve internal platforms as we identify engineering activities worth delegating to agents. ADP architecture offers a reference for doing so while building on the capabilities we already have.

## References

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- PlatformCon (2026). [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms).
- CNCF (2026). [Platform engineering for the agentic enterprise](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/).
- OpenChoreo. [Architecture](https://openchoreo.dev/docs/overview/architecture/).
- DORA (2025). [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/).
