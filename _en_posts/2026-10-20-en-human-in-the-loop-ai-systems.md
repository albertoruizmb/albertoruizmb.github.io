---
layout: post
title: "Human-in-the-Loop in AI Systems"
date: 2026-10-20
slug: human-in-the-loop-ai-systems
categories: [architecture, ai]
tags: [human-in-the-loop, ai-agents, oversight, ai-governance]
author: "Alberto Ruiz"
excerpt: "Designing human intervention around decision consequences, uncertainty and process needs."
image: /assets/images/posts/human-in-the-loop-ai-systems/header.webp
image_alt: "A hand about to operate the switch of a mechanism with an illuminated indicator."
published: true
---

Reading time: 3 min

Introducing automated decisions into enterprise processes raises a question I consider particularly important: when a person should intervene and what information they need to do so.

In agentic systems, intervention may take place before an operation, during task execution or while reviewing outcomes.

Its design should be part of the process architecture.

## The nature of the decision

Consider an application helping prepare proposals for renewing service contracts.

The agent can consult existing contract information, compare commercial conditions and prepare a customer proposal.

These operations have different consequences. Consulting authorised information may be routine and require no additional approval. Sending a binding proposal to a customer may require someone to review the offered conditions.

The agent might also encounter conflicting information or lack the data needed to determine a commercial condition.

In that case, asking for assistance before continuing would be appropriate.

Human intervention may therefore follow an established policy about particular actions or circumstances encountered during task execution.

## Providing sufficient information

Suppose the agent prepares a proposal and asks the responsible commercial manager to approve it.

An interface displaying only a confirmation button offers little assurance about decision quality. The person needs to understand the proposal's conditions, changes from the previous contract and information used by the agent.

Unresolved questions should also be identifiable.

Relevant data should be presented in a way that allows verification. Links to sources or comparisons between alternatives may be useful.

The aim is not to make the person repeat all the agent's work. We should make it easier to assess matters within their responsibility.

If approvals are excessive or information is difficult to interpret, people may eventually accept proposals without adequately reviewing them.

## Retaining state while waiting

A human decision may take several hours or days. An active language model execution need not be maintained throughout that period.

We can record task state, obtained results and the required decision, resuming the process once that decision becomes available.

Approval must be associated with a particular operation. If the agent subsequently modifies the amount or proposal conditions, it should not automatically reuse the earlier authorisation.

We must also check that the approving person still has the relevant authority and that business conditions have not changed while the task was pending.

These issues relate to execution state and authority discussed in the [article on identity and permissions](/en/blog/2026/09/12/agentic-identity-permissions-authority/).

## Risk-based oversight

In some tasks, reviewing every outcome may be disproportionate. An organisation might establish automated controls and use sampled reviews to understand agent behaviour.

In others, the consequences of an incorrect action justify mandatory prior approval.

The decision depends on factors such as operation reversibility, impact on others, uncertainty in the information used and guarantees provided by technical controls.

Subsequent oversight cannot prevent an action already performed. It is therefore not equivalent to prior approval when effects are difficult to reverse.

[OpenAI's guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) discusses human intervention as a mechanism for managing risky operations and situations where the agent needs assistance.

## Evaluating oversight itself

We should check what happens when an approval request receives no response, is rejected or contains changes requested by the responsible person.

We can also observe how many proposals need modification and which issues reviewers detect. This information allows us to review both agent architecture and oversight design.

Human approval does not exempt the system from enforcing authorisation rules or guarantee that every action is correct.

I think oversight is most useful when people have a genuine ability to decide, modify or stop actions requiring their judgement. The design should allow that responsibility to be exercised with sufficient information and without imposing unnecessary effort on tasks that can reliably be automated.

## References

- OpenAI (2026). [A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/).
- NIST (2024). [AI Risk Management Framework: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
