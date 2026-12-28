---
layout: post
title: "The Role of the Solution Architect in the Age of Artificial Intelligence"
date: 2026-11-26
slug: solution-architect-role-ai-era
categories: [architecture, opinion]
tags: [solution-architecture, artificial-intelligence, engineering, professional-development]
author: "Alberto Ruiz"
excerpt: "AI extends the solution architect's capabilities, but the role's contribution still depends on understanding problems, making informed decisions and assuming technical responsibility."
image: /assets/images/posts/solution-architect-role-ai-era/header.webp
image_alt: "Scattered geometric blocks converging into a modular cube, guided by luminous lines."
published: true
---

Reading time: 4 min

Artificial intelligence is transforming a significant part of our work in technology. We can explore design alternatives, obtain architecture proposals, generate code and analyse documentation at a speed that was difficult to imagine only a few years ago.

In that context, it is worth asking what solution architects will contribute when many activities traditionally associated with their work can be performed with the help of these tools.

I think answering that question requires distinguishing the activities from the responsibility that justifies the role.

## Understanding the problem

A technology solution addresses a need within an organisation. That need is usually shaped by processes, existing systems, economic constraints and objectives that are not always entirely compatible.

A model can help organise information and detect contradictions. But the information it receives does not necessarily represent the organisation's complete reality.

Architects need conversations with people who understand the business and those who develop and operate its systems. They must identify unresolved questions, recognise assumptions and understand the consequences of decisions.

For example, a company might propose modernising an order management application to reduce costs. Before proposing an architecture based on distributed services or AI agents, it is useful to understand whether the problem lies in infrastructure, maintenance effort, functional limitations or process organisation.

The solution depends on that diagnosis. Producing a design quickly does not diminish the importance of establishing which problem deserves to be solved.

## Making informed decisions

In an [earlier article on the DSA](/en/blog/2026/01/03/what-is-a-dsa/), I argued for architectural documentation as an instrument for preserving the reasoning behind decisions.

AI can help prepare such documentation and compare alternatives. It also makes it easier to explore technologies the architect knows only to a limited extent and formulate hypotheses that can subsequently be tested.

Recommendations must nevertheless be assessed in relation to project conditions. Organisations differ in their operational capabilities, and applications do not all need the same guarantees.

Choosing a managed service, commercial product or custom development involves evaluating trade-offs between cost, control, security, evolution and technology dependency. The alternatives may be well described without there being a universally correct answer.

Much of the architect's contribution lies in making those decisions understandable and enabling people who bear their consequences to participate.

## Designing systems that incorporate AI

Artificial intelligence also changes the technical substance of architecture work. Systems incorporating models and agents introduce properties requiring particular attention.

Response variability, inference cost, information quality and authority to execute tools have design consequences.

Architects must understand when it is acceptable to delegate an activity to a model and when an operation requires deterministic implementation. They must consider how outcomes are evaluated, how system access is controlled and how to respond when an agent does not complete a task correctly.

The [generative AI profile of NIST's risk management framework](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) provides a useful reference for extending this perspective beyond model selection.

Not every architect needs to become a model-training specialist. Understanding these technologies' capabilities and limitations will nevertheless matter when designing their integration with the rest of the system.

## Staying connected to engineering

One of AI's most interesting opportunities is making it easier for architects to test hypotheses through prototypes, experiments and code analysis.

This can help reduce the distance between design and implementation. A bounded experiment can reveal limitations absent from diagrams and provide evidence for a decision.

There is also a risk of confusing the speed at which a demonstration is produced with the viability of a complete solution. A prototype may solve a favourable case while omitting security, recovery or maintainability requirements.

Architects need sufficient technical grounding to interpret such results, understand which questions remain open and collaborate with specialists who can resolve them.

The breadth of knowledge associated with the role should not come at the expense of contact with engineering fundamentals.

## Responsibility and collaboration

Solution architecture is a collaborative activity. Architects do not need to make every decision individually or become a gatekeeper approving every change.

Their responsibilities include helping establish common criteria, facilitating the resolution of significant trade-offs and maintaining a coherent view of the system as it evolves.

AI can participate in these activities as a tool for analysis and implementation support. It should not be used to conceal uncertainty or present conclusions requiring validation as established facts.

In the [article on architecture in the age of AI](/en/blog/2026/01/16/architecture-in-the-age-of-ai/), I argued that this technology does not remove the need to think about the system as a whole. That idea has an important professional consequence.

An architect's value should not be measured by the number of documents, diagrams or technologies they can produce or name. It should be reflected in the quality of decisions they help make, the risks they help explain and their ability to support sustainable solution evolution.

Artificial intelligence extends the tools available for this work. Making effective use of them requires maintaining technical knowledge, curiosity and the ability to question one's own proposals.

In my view, that will be one of the profession's most interesting challenges over the coming years.
