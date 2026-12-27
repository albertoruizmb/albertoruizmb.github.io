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

Reading time: 5 min

In my article on [Platform Engineering and Internal Developer Platforms](/en/blog/2026/10/04/platform-engineering-internal-developer-platforms/), I looked at how shared capabilities can help engineering teams develop and operate their applications.

As we begin to delegate engineering activities to AI agents, I think it is worth considering how we can build on the capabilities of these platforms and how far we need to evolve them.

Consider an organisation that needs to update a vulnerable dependency across several applications. If its teams use common dependency management and continuous integration mechanisms, we can probably automate much of the work involved in applying the update and checking that the affected applications still work.

Some of those applications, however, may rely on functionality that has changed in the new version of the library. In these cases, a developer would need to investigate the incompatibilities and consider how to adapt the application code.

This is the part of the work that we might now consider delegating to an AI agent.

## Incorporating agents into engineering workflows

To resolve an incompatibility, the agent would need to access the application's repository, prepare a development environment and run the checks needed to assess its changes as it works.

Many of these operations could be performed using services provided by the existing IDP. When designing those services, however, we may have assumed that developers already possessed certain knowledge about the application and its runtime environment.

A developer might know, for instance, which services are needed to run integration tests, what data can be used or which configuration settings must be preserved. Some of that knowledge may be absent from the technical documentation or inaccessible through the platform.

Introducing agents gives us an opportunity to identify these gaps and improve the capabilities we provide to developers as well as agents.

It is also worth considering how to make these capabilities accessible from different agentic development tools. In July 2026, an [article published by CNCF](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/) described how OpenChoreo, now called [OpenRiti](https://openriti.dev/blog/openchoreo-is-now-openriti/), enables developers and agents to access the same platform services through different interfaces, including MCP (*Model Context Protocol*).

Once agents can use the platform's services, we could extend the dependency update procedure so that, when it detects an incompatibility, it prepares a working environment and delegates the task of resolving it to an agent.

This is an evolution of the *golden paths* we commonly define in Platform Engineering. We can extend these paths to cover activities that are difficult to automate, retaining conventional procedures where they already work well.

## The conditions under which we delegate work

Introducing an agent into this procedure presents an additional difficulty. We do not know in advance how long it will take to resolve an incompatibility, what operations it will perform or whether it will find a satisfactory solution.

We should therefore establish which resources it can use, which decisions it can make and under what circumstances it must hand the work back to the team responsible for the application.

We can also help the agent find suitable solutions by preparing the environment in which it will work. In February 2026, OpenAI described in an [article on Harness Engineering](https://openai.com/index/harness-engineering/) how it had approached the development of a new product using Codex. The team organised repository knowledge and automated checks for certain architectural constraints, among other practices.

Returning to the dependency update example, some of these requirements are specific to each application, while others, such as creating isolated environments or managing temporary credentials, could be addressed through additional capabilities provided by the internal platform.

The platform could also ensure that changes proposed by agents are subject to the organisation's established acceptance procedures. An agent should be able to modify code and prepare a pull request without necessarily having permission to alter the checks its changes must pass or the repository's protection policies.

When several agents work on the same application simultaneously, we also need to coordinate the integration of their changes. Existing mechanisms such as [merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) can help us check how changes work together before incorporating them.

## From IDP to ADP

Looking at the requirements that have emerged from this example, we can see that some relate to the capabilities agents consume, others to the workflows in which they participate, and others to the conditions under which they perform their work.

This distinction is one of the aspects I find interesting in the proposed *Agentic Development Platform* (ADP) presented in the [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms) session at PlatformCon 2026.

The reference architecture presented at the session is organised into three layers:

- **Tooling layer:** provides engineering capabilities by drawing on the services and tools of the existing IDP.
- **Path specification layer:** defines conventional, agentic and hybrid execution paths.
- **Agent infrastructure layer:** provides the infrastructure required to execute and govern agents.

![Conceptual three-layer architecture: agent infrastructure, execution paths and IDP capabilities, with cross-cutting governance.](/assets/images/posts/idp-to-adp-platform-engineering/architecture.en.svg)

*Original conceptual representation based on the reference architecture presented at PlatformCon 2026.*

This architecture allows us to consider the different requirements of incorporating agents into engineering workflows together, although not every organisation will need to develop the same capabilities.

If teams struggle to prepare the environments in which their agents work, improving the automation of those environments is probably more useful than introducing a new orchestrator. Where we need to coordinate numerous agent executions across different repositories, however, shared execution and governance mechanisms may be justified.

To assess the usefulness of these capabilities, we should consider how they contribute to the engineering process as a whole. If agents can produce proposed changes more quickly but teams cannot review and integrate them, we are unlikely to improve our delivery capacity.

This perspective is consistent with one of the main conclusions of [DORA's research on AI-assisted software development](https://dora.dev/research/2025/dora-report/), which highlights the importance of the system of work into which AI is introduced.

In my view, the value of ADPs lies in providing an architectural reference for evolving our internal platforms as we identify which engineering activities are worth delegating to agents and what capabilities we need to do so.

## References

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- PlatformCon (2026). [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms).
- CNCF (2026). [Platform engineering for the agentic enterprise](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/).
- OpenRiti. [Architecture](https://openriti.dev/docs/overview/architecture/).
- OpenRiti (2026). [OpenChoreo is Now OpenRiti](https://openriti.dev/blog/openchoreo-is-now-openriti/).
- GitHub. [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).
- DORA (2025). [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/).
