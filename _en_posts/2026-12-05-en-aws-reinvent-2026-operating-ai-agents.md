---
layout: post
title: "AWS re:Invent 2026: From Building Agents to Operating Them Reliably"
date: 2026-12-05
slug: aws-reinvent-2026-operating-ai-agents
categories: [architecture, ai, cloud]
tags: [aws-reinvent, ai-agents, ai-architecture, reliability-engineering]
author: "Alberto Ruiz"
excerpt: "An architectural perspective on re:Invent 2026: authority, recovery, evaluation, and task costs in agentic systems."
image: /assets/images/posts/aws-reinvent-2026-operating-ai-agents/header.webp
image_alt: "Agent orchestration platform connected to security, recovery, evaluation, monitoring, and cost modules."
published: true
---

Reading time: 5 min

In my [previous article](/en/blog/2026/12/03/not-every-process-needs-an-ai-agent/), I explored the circumstances in which introducing an AI agent into a business process might be justified.

Some of the announcements made this week at AWS re:Invent provide an opportunity to explore a related question: how to design and operate these systems once we have decided to incorporate them into a solution.

In his article [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), Matt Wood outlines some of AWS's initiatives in this area.

Many of the challenges he describes will be familiar to those working in software architecture and distributed systems: error handling, access control, observability, and the optimisation of performance and costs.

However, the ability of models to decide at runtime which actions to take introduces some considerations of its own.

## Agent authority

One of the proposals I find particularly interesting is AWS Greenlight, announced in preview. The service uses automated reasoning techniques to help translate business policies and procedures into deterministic rules, identify potential inconsistencies, and establish controls over agent actions.

Consider an agent involved in supplier invoice reconciliation. It can retrieve purchase orders, interpret documentation, and investigate discrepancies between the amounts invoiced and the goods received.

Depending on the organisation's policies, it might be authorised to resolve certain discrepancies, while others would require the involvement of a finance manager.

These restrictions must be enforced regardless of the conclusions reached by the model during its reasoning.

AWS has also announced new IAM features, still in preview, that allow individual agents to be identified using existing roles and access policies. This helps manage their permissions and establish which agent performed each operation.

As an organisation introduces agents into different processes, it may become practical to manage their identities and permissions centrally. The business rules governing when an accounting adjustment can be made, for example, must still be enforced within the financial systems, regardless of whether the operation is requested by an agent, a user, or another application.

## When execution fails

AWS Agent Registry, generally available since August 2026, now includes new centralised management features. Among them is the ability to quarantine an agent running on Amazon Bedrock AgentCore Runtime, terminating active sessions and preventing new ones from starting.

This feature, announced in general availability, enables intervention when abnormal behaviour is detected.

Stopping an agent may be relatively straightforward at the platform level. Establishing the state of the business processes in which it was involved can be considerably more difficult.

Suppose our invoice reconciliation agent has requested an accounting adjustment, but its execution is interrupted before it receives confirmation from the financial system.

Before resuming the process, we need to establish whether the adjustment has been recorded. Repeating the operation without checking could create a duplicate accounting entry.

Since re:Invent 2025, AWS has provided durable execution capabilities through Lambda durable functions. Using them in agentic workflows makes it possible to preserve execution progress and recover from certain interruptions.

When external systems are involved, recovery raises familiar distributed systems challenges. Depending on the process, the solution may require idempotent operations, reconciliation mechanisms and, where appropriate, compensating actions.

## Evaluating and observing behaviour

Amazon CloudWatch Omni, introduced in September this year, now includes features for running agent experiments and managing service level objectives (SLOs).

Experiments allow new versions of an agent to be evaluated against test datasets and acceptance criteria to be incorporated into the deployment process.

In these systems, changes to the model, its instructions, or the available tools can alter how an agent handles situations it previously dealt with successfully. Regression testing therefore becomes particularly important.

The introduction of service level objectives also invites us to consider how some established site reliability engineering (SRE) practices might be applied to agent operations.

Traditionally, we have used indicators such as availability, latency, and error rates to assess how well services are performing. In an agentic system, we also need to consider the quality of the tasks performed.

An invoice reconciliation agent may complete every execution without technical errors and still misinterpret certain discrepancies.

We also need to be careful when interpreting business process metrics. A reduction in the number of cases escalated to a finance manager, for instance, might reflect an improvement in the agent's performance, but it could equally result from the incorrect application of escalation criteria.

Selecting these indicators and determining how to evaluate the results will be important decisions in the design of the solution.

## The economics of agentic systems

Another aspect of re:Invent worth highlighting is the attention AWS is giving to the cost of the tasks performed by agents.

Amazon Bedrock AgentCore now offers a feature in preview that estimates execution costs by agent, session, and trace, including model usage and other resources consumed during execution.

Amazon Bedrock Gateway, still in gated preview, provides centralised access to different models and uses intelligent routing to select the most suitable model for each request.

A model with a lower price per token may require more iterations to complete a task, make more tool calls, or produce results that require greater human involvement.

From an architectural perspective, I find it more useful to understand how much it costs to complete a task successfully.

For invoice reconciliation, we could compare different agent configurations by calculating the total cost of execution, including failed attempts and the review work required, and dividing it by the number of correctly reconciled invoices.

By also considering the time taken to resolve each case, we would have more meaningful criteria for assessing the efficiency of different architectural alternatives.

## An engineering perspective

Looking at the announcements made at re:Invent, we find many concepts and practices that have been part of software engineering and distributed systems operations for years.

Shared services for authorisation, evaluation, observability, and cost management could considerably simplify agent operations, particularly in organisations where different teams develop AI applications.

Some of these technologies are still in preview. We will need to assess how they evolve and determine, in each case, which responsibilities can be delegated to these platforms and which should remain within the enterprise systems themselves.

I believe the experience accumulated in software architecture, security, and reliability engineering can be particularly valuable in addressing the challenges that arise when AI agents become part of business processes.

## References

- AWS. [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/).
- AWS. [AWS Greenlight (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/).
- AWS. [IAM support for agent and workload identity (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/).
- AWS. [AWS Agent Registry: general availability](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-agent-registry-generally-available/).
- AWS. [AWS Agent Registry fleet view for centralized agent governance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/).
- AWS. [Building fault-tolerant multi-agent AI workflows with AWS Lambda durable functions](https://aws.amazon.com/blogs/compute/building-fault-tolerant-multi-agent-ai-workflows-with-aws-lambda-durable-functions/).
- AWS. [Amazon CloudWatch Omni: agent experiments, agent cost, and SLOs](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/).
- AWS. [Amazon Bedrock AgentCore cost visibility and lower-cost evaluations](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/).
- AWS. [Amazon Bedrock Gateway and smart routing (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/).
