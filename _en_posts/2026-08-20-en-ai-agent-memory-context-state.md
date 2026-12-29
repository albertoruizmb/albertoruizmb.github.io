---
layout: post
title: "Memory, Context and State in AI Agents"
date: 2026-08-20
slug: ai-agent-memory-context-state
categories: [architecture, ai]
tags: [ai-agents, memory, context, state, persistence]
author: "Alberto Ruiz"
excerpt: "Distinct responsibilities for managing information and recovering an agent's operations."
image: /assets/images/posts/ai-agent-memory-context-state/header.webp
image_alt: "Archive drawer, working sketches and a mechanical position marker on a wooden desk."
published: true
---

Reading time: 3 min

In an application based on a language model, maintaining a conversation across interactions may create the impression that the model retains the information it has received by itself.

Much of that continuity actually depends on mechanisms the application uses to select and provide information for each inference. When tools and long-running operations are introduced, their execution state must also be managed.

These responsibilities should be distinguished when designing an agentic system.

## Inference context

Consider an assistant helping manage building maintenance requests. The user describes a fault, and the assistant consults facility information, requests additional details and prepares a proposed intervention.

For each model call, the application may provide instructions, previous messages, tool results and documentation related to the request.

This information forms the context the model uses to generate its next response. Its composition can vary between calls and is constrained by model capabilities and information processing costs.

Including the complete history is not always appropriate. A long conversation may contain information that is no longer relevant or has subsequently been corrected.

Context selection should preserve the conditions necessary for performing the task. If a summary omits that the user rejected a particular intervention, the application might propose it again.

## Information worth retaining

Some interactions provide information useful on future occasions. A technician might indicate that a facility only permits certain operations during particular time windows.

We can retain this information and retrieve it when the assistant works with that facility again.

In their 2023 work on [MemGPT](https://arxiv.org/abs/2310.08560), Charles Packer and colleagues explore memory management mechanisms that allow information beyond a model's context window to be used.

Architecturally, we need to decide what information is retained, how it relates to business entities and when it may be used.

A user preference differs from an access restriction recorded in the maintenance system. If the sources disagree, the application must identify which has authority to establish the applicable condition.

Information expiry and correction must also be managed. Retaining an outdated condition for a long time may produce worse results than not retaining it.

Retrieval mechanisms must respect permissions and separation of information across users and organisations. A shared index should not enable an application to incorporate data its user is not authorised to access.

## Execution state

Suppose the assistant has prepared an intervention and requests approval from the facility manager.

The application must retain information about the request's state, the data used to prepare it and the pending decision. That state may need to be recovered after the agent's execution is interrupted.

This problem should not be addressed exclusively through conversation history.

We can maintain a structured representation of the task, transitions and operations performed. Some agent frameworks offer checkpoint-based state persistence, such as that described by the [LangGraph project](https://github.com/langchain-ai/langgraph/tree/main/libs/checkpoint).

These mechanisms can facilitate execution recovery. Recovering agent state, however, does not mean that previously performed operations can be repeated without consequences.

If the application requested creation of a work order but did not receive the response, its outcome must be checked before submitting the request again.

Operation identifiers and the information needed to reconcile changes in external systems should be retained.

## Distinguishing sources of truth

In our example, the maintenance system should remain the authority for registered work orders. Agent state represents task progress, while memory may contain information useful for preparing future interventions.

Although some of this data may be stored using the same technology, the responsibilities and retention requirements differ.

Inference context can be reconstructed from several sources, incorporating relevant information according to current task state and applicable restrictions.

I think this separation makes designing agents involved in enterprise processes considerably easier. It allows us to control which information shapes their behaviour, which decisions have been confirmed and how an execution can be recovered without relying on a model to reconstruct everything correctly.

## References

- Charles Packer et al. (2023). [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).
- LangGraph. [Checkpoint persistence](https://github.com/langchain-ai/langgraph/tree/main/libs/checkpoint).
