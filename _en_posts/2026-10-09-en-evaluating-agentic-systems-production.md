---
layout: post
title: "Evaluating an Agentic System Before Production"
date: 2026-10-09
slug: evaluating-agentic-systems-production
categories: [architecture, ai]
tags: [ai-agents, evaluations, reliability, testing, ai-governance]
author: "Alberto Ruiz"
excerpt: "How to verify an agent's outcomes, reliability and operational boundaries under representative conditions."
image: /assets/images/posts/evaluating-agentic-systems-production/header.webp
image_alt: "Optical module undergoing precision tests on a laboratory bench with sensors and measuring instruments."
published: true
---

Reading time: 3 min

Evaluating an agentic application requires examining both language model outputs and operations performed on the systems with which it interacts.

An assistant can provide an apparently correct response while performing unnecessary operations, using information it should not know or leaving the user's requested process incomplete.

We should therefore define what successful task completion means before choosing evaluation mechanisms.

## The task outcome

Consider an agent helping process reservation changes for a transport company.

The user requests a change of travel date. The agent must consult the reservation, check applicable conditions, present available alternatives and make the change once it has the necessary authorisation.

Evaluation must establish whether the reservation was modified as requested, financial conditions were applied correctly and information required by other systems was retained.

The agent's response to the user is part of that evaluation. It should not be the only evidence that an operation was completed.

In 2024, Shunyu Yao and colleagues introduced [tau-bench](https://arxiv.org/abs/2406.12045), a benchmark representing interactions between users and agents with access to tools and business rules. Its evaluation compares final data state with the expected outcome.

This perspective matters particularly when an agent can modify external systems.

## Preparing representative scenarios

A set of cases can include ordinary requests, ambiguous situations, business restrictions and possible tool failures.

In our example, we should consider a reservation allowing changes, a ticket that cannot be modified and a request with several possible dates. We should also check what happens when the reservation system stops responding after receiving a modification request.

Each case should specify initial conditions, available information, acceptable outcomes and actions that must not be performed.

Not every task has a single correct execution sequence. An agent may consult two sources in a different order and obtain an equally valid result. Evaluation should focus on relevant process properties without imposing unnecessary implementation details.

Cases used to adjust agent behaviour should be kept separate from those assessing its ability to generalise.

## Variability of outcomes

The same configuration may produce different results across repeated task executions.

Passing a test once therefore provides limited information about reliability. Particular cases can be repeated to study outcome distributions, especially when errors have significant consequences.

Tau-bench proposes a measure called pass^k to evaluate behavioural consistency across multiple attempts.

The number of repetitions depends on evaluation cost, task risk and the guarantees we need to estimate. A limited series of favourable results does not demonstrate the absence of future errors.

## Other properties to evaluate

Besides functional correctness, we should examine agent authority boundaries, failure recovery and resource consumption.

In our example, we can check that another person's reservation is not modified without authorisation and that an ambiguous tool outcome does not lead to repeating an operation with financial effects.

Execution times, call counts and cost per completed task are also useful. These indicators enable comparisons between configurations, models and designs.

For open-ended responses, human review or evaluation using another model can provide useful information. These mechanisms should be calibrated and their disagreements with human criteria examined. Outcomes verifiable through rules or queries to test systems should be evaluated directly where possible.

## From evaluation to operations

The [NIST AI Risk Management Framework generative AI profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence), published in 2024, provides a reference for identifying and addressing risks throughout these systems' lifecycles.

Evaluation before production should help determine which tasks the agent can perform, under which conditions and what oversight it needs.

After deployment, outcomes must be observed and procedures established for handling deviations. Cases discovered in production can be incorporated into future evaluations while protecting the information used.

I think one of the main contributions of this work is turning expectations about agent behaviour into criteria that can be assessed against evidence. Architecture can evolve according to those results rather than depending solely on impressions created by demonstrations.

## References

- Shunyu Yao et al. (2024). [Tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045).
- NIST (2024). [AI Risk Management Framework: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
