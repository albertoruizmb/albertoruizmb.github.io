---
layout: post
title: "Not Every Process Needs an AI Agent"
date: 2026-12-03
slug: not-every-process-needs-an-ai-agent
categories: [architecture, ai]
tags: [ai-agents, ai-architecture, software-architecture, workflows]
author: "Alberto Ruiz"
excerpt: "Architectural criteria for deciding when to delegate decisions to AI agents and when to use workflows or deterministic solutions."
image: /assets/images/posts/not-every-process-needs-an-ai-agent/header.webp
image_alt: "Three blocks depicting a workflow, an AI agent and automation mechanisms on a process diagram."
published: true
---

Reading time: 8 min

When considering how to automate a business process with artificial intelligence, the conversation often turns to the design of an agent: what tools it needs, which systems it must integrate with and how it will coordinate with other agents. Before getting into those questions, it is worth asking whether we actually need an agent.

Consider the handling of customer complaints. A language model can interpret a customer's account of what happened, identify the product in question and extract the information needed to process the complaint. So far, we have a good use case for AI. But if the conditions for authorising a refund are already set out in the company's commercial policies, what do we gain by letting the model decide how to apply them?

We would be introducing uncertainty into a decision for which we already have rules.

## Where does the decision logic reside?

The term agent is used to describe quite different systems. In [Building effective agents](https://www.anthropic.com/research/building-effective-agents), published in December 2024, Anthropic drew a useful architectural distinction: in a workflow, the software defines how the model and its tools are coordinated; in an agent, the model can direct its own execution.

The distinction is not always obvious. A workflow can contain loops, conditional branches and parallel activities, and can even invoke agents to perform particular tasks. It can also follow different paths depending on the outcome of an LLM-based classification. In that case, the software retains control of the process even though the classification result is probabilistic.

To design the system, we need to establish who decides which action comes next and according to what criteria.

If we know how to calculate the priority of an incident or apply a discount, we can express that logic in code or through a rules engine. If we know the dependencies between activities and the conditions for moving from one state to another, we can use a workflow engine. In both cases, AI models can be introduced to interpret information without necessarily changing the logic that governs the process.

Decisions at runtime are also common in logistics planning. If the objectives and constraints can be formalised, an optimisation algorithm may be more appropriate than an LLM for determining a route.

We can distinguish between semantic uncertainty — the difficulty of interpreting the available information — and the need to determine at runtime which actions to take beyond the paths anticipated by the process.

| | Low semantic uncertainty | High semantic uncertainty |
|---|---|---|
| Predefined courses of action | Code, rules and workflows. | Workflows incorporating AI capabilities. |
| Need to explore alternative courses of action | Search, planning or optimisation. | AI agents as a possible option. |

The matrix is intended as a guide. These approaches can coexist, and a problem may move between quadrants when broken down into individual activities. The value of the distinction is that it separates the difficulty of interpreting a situation from the difficulty of deciding how to respond to it.

## The minimum necessary autonomy

When we introduce an agent into a solution, we delegate some of the decisions that would otherwise be handled by the code, business rules or workflow engine.

Delegating those decisions can make it easier to deal with unforeseen situations. It also changes how we evaluate the system, estimate the cost of a run and investigate what happened when something goes wrong.

As a design criterion, we could refer to a **principle of minimum necessary autonomy**: delegate to an agent only those decisions for which an advantage over less autonomous alternatives can be demonstrated.

Using an agent may be justified from the outset. The extent of its autonomy will depend on the responsibilities for which it adds value.

Deterministic alternatives carry risks of their own: the rules may be poorly defined or their implementation may contain defects. The evaluation needs to account for the failure modes of each solution.

## An example: IT incident management

Imagine an organisation looking to reduce the time it takes to diagnose and resolve incidents. It already has a ticketing system, monitoring tools, technical documentation and automated operational procedures.

Incident registration, status tracking and priority calculation based on service criticality and service-level agreements (SLAs) are responsibilities that can remain within the management system and its business logic.

A language model can interpret the user's description, extract symptoms and identify affected applications. The workflow can validate the structure of the result and request additional information when data is missing. A search engine or a retrieval-augmented generation (RAG) system can help locate relevant documentation or procedures.

Once a known issue has been identified and the conditions for applying its resolution procedure have been checked, conventional automation can carry out the authorised operations.

The situation changes when the cause of the incident is unknown.

Suppose an application starts returning intermittent HTTP 503 errors. An initial look at the metrics may suggest resource saturation, although availability checks for a dependency could also be failing. If a recent configuration change comes to light, we will need to test that hypothesis against the logs and the state of other services. Each subsequent query will depend on what the previous one reveals.

Maintaining a decision tree that covers all these combinations of symptoms can be costly. In cases like this, it is worth considering a diagnostic agent that can consult different sources, formulate hypotheses and look for evidence to confirm or rule them out.

The agent could have read-only access to the necessary sources, restricted to the scope of the incident. Its output would be a provisional diagnosis, accompanied by the available evidence, a proposed course of action and any remaining uncertainties.

The workflow would retain the authoritative incident state and control of the process. If the agent exhausts its query budget or fails to find sufficient evidence, the incident would be escalated to the support team. If it proposes a change, authorisation policies would determine whether the change could be carried out automatically or would require approval from an authorised person.

## How do we justify the decision?

During an architecture review, a proposal to introduce an agent should explain what problem it addresses and which alternatives have been considered. Saying that a process is complex or requires reasoning provides little information on which to base that decision.

The following table summarises some of the questions that can inform the assessment:

| Dimension | Design considerations |
|---|---|
| Formalisation | Which decisions can be expressed through rules, algorithms or workflows. |
| Uncertainty and variability | What information requires interpretation and which actions cannot reasonably be anticipated. |
| Verifiability | What evidence would allow a result to be accepted or rejected. |
| Impact and reversibility | What the consequences of an error would be and how they could be contained or compensated for. |
| Governance and operations | What authority is delegated and how execution is controlled, monitored and recovered. |
| Economics | What improvement is expected and what the total cost will be. |

Some of these dimensions involve mandatory constraints. Authorisation policies, for example, must be respected regardless of any potential productivity gains.

In the earlier example, the agent might resolve incidents that the workflow cannot. How often do those incidents occur? How much diagnostic time would the agent save? How much additional work would be needed to review its conclusions?

One way to justify introducing the agent would be to compare its behaviour with that of a workflow incorporating search and classification, using a representative set of historical incidents. Alongside diagnostic quality, it would be useful to measure resolution time, cost per incident and the human intervention required. The assessment should also include cases where the available information is insufficient to reach a conclusion.

A comparative evaluation helps determine whether the benefits observed in a technical demonstration justify putting the solution into operation.

## The limits of autonomy

For the diagnostic agent, permissions to modify production systems should be restricted at the services that carry out the operations, regardless of the instructions in the prompt. The execution mechanism must also enforce limits on time and tool calls when compliance with those limits is mandatory.

If a run is interrupted, we need to establish which operations have been completed, which are still pending and which can safely be repeated. When there are external side effects, familiar distributed systems concerns come into play, including idempotency and compensating operations.

Investigating a failure requires a record of the calls made, their results and the authorisations obtained. A subsequent explanation from the model may help us interpret those records, but it does not establish what happened on its own.

An example of how some of these concerns can be addressed is [the architecture of Claude Managed Agents](https://www.anthropic.com/research/managed-agents), described by Anthropic in April 2026. Separating the component that coordinates the model and its tools, the execution environment and the persistent event log facilitates independent component recovery and allows credentials to be kept outside the environment in which model-generated code runs.

When several agents are involved, their coordination also needs to be considered. The orchestration patterns described in the [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) illustrate different ways of approaching this problem. Separating responsibilities between agents can have advantages, but introduces new interactions and failure modes.

When an action requires human authorisation, the person responsible needs sufficient information to assess its consequences and the ability to reject it.

## Final thoughts

AI agents make it possible to address activities that were difficult or costly to automate through conventional procedures. To make use of that capability in an enterprise architecture, it is worth examining the individual activities within a process and determining which decisions we can delegate, under what constraints and with what expected improvement. In many cases, a combination of automation mechanisms will be sufficient.

## References

- Anthropic. [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (2024-12-19).
- Anthropic. [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) (2026-04-08).
- Microsoft Azure Architecture Center. [AI Agent Orchestration Patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns).
