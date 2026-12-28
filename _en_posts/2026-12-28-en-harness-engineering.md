---
layout: post
title: "Harness Engineering: Designing the Working Environment for Coding Agents"
date: 2026-12-28
slug: harness-engineering
categories: [engineering, architecture, ai]
tags: [harness-engineering, ai-agents, software-engineering, software-architecture]
author: "Alberto Ruiz"
excerpt: "How to design the environments in which coding agents work and use the evidence from their executions to improve software engineering."
image: /assets/images/posts/harness-engineering/header.webp
image_alt: "Processor in a precision engineering test rig, surrounded by two concentric copper circuits representing the feedback loops."
published: true
---

Reading time: 7 min

Consider a SaaS application that uses a database shared by several companies. We ask an AI agent to implement a feature that allows users to export their data to a CSV file. Since an export may take several minutes, the agent decides to run it as a background process.

The code passes the existing tests, and the agent verifies that it can request and download a file. However, the export runs outside the context of the HTTP request, where the application has previously established and validated which company the user can access. If the new process does not apply the corresponding restrictions, the file could contain data belonging to other customers.

As well as asking why the model has failed to find an appropriate solution, it is worth considering the conditions in which it was working. Did the agent have access to the information and tools it needed to identify the problem, reproduce it and verify that its implementation preserved tenant isolation?

I find this question particularly interesting from the perspective of *Harness Engineering*.

## The environment shapes what an agent can achieve

In 2024, John Yang and his colleagues published a paper on [SWE-agent](https://arxiv.org/abs/2405.15793), a system they used to investigate how the design of the interfaces through which agents work with code repositories affects their performance.

On SWE-bench Lite, a set of 300 software engineering tasks, the system resolved 18% of the cases using GPT-4 Turbo and an interface designed for agents, compared with 11% using the same model with a shell-only interface.

These results cannot tell us how well today's agents will perform, but they illustrate how much the design of their tools can influence their performance without changing the model.

Although the terminology is not used consistently, we can distinguish between the language model, the agent that draws on its capabilities to solve a task, and the *agent harness*: the mechanisms that manage execution, calls to the model and tools, and the information incorporated into the context throughout the interaction.

The term *Harness Engineering* is also used more broadly in software engineering. It encompasses the design of the environment in which the agent works, including the capabilities of the repository and the checks performed outside the agent's own runtime. I will use the term in this broader sense throughout the article.

In the article on [the evolution of development platforms towards ADPs](/en/blog/2026/12/08/idp-to-adp-platform-engineering/), I considered how some of these capabilities could be provided through a shared platform. Here, I am interested in how we can configure and complement them to support work on a particular application.

## Preparing the engineering environment

In our SaaS application, the agent can inspect how database queries are performed, but it may not find in the code the reasons behind the choice of a particular isolation mechanism. If those decisions are documented and discoverable from the repository, the agent can take them into account when designing the export. The constraint we want to preserve, characteristic of [tenant isolation in a SaaS application](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html), is that every operation on a customer's data is restricted to its authorised scope, whether it runs within an HTTP request or as a background process.

The agent then needs to be able to start the application, including the infrastructure required to run an export. Automating environment setup, with versioned dependencies and reproducible test data, makes this easier.

How we prepare that data will, however, shape what the agent can verify. If all the records belong to one company, the export could return every record in the database and still appear to be correct.

We need an environment in which we can observe the behaviour associated with the properties we want to preserve.

The agent should be able to create fictional companies and users, start export jobs and inspect their logs without accessing production data or credentials. Isolated environments, with limits on execution permissions and network access, can help contain the consequences of its actions. OpenAI describes mechanisms of this kind in its [article on the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/). Working on a separate Git branch does not, in itself, provide this isolation.

## Making behaviour verifiable

With these conditions in place, we can prepare a test scenario involving two companies whose records match the same search filters. A user from the first company requests an export, and the test waits for the process to finish, retrieves the file and verifies that it contains the expected records from that company and none from the second.

By exercising the entire process, we can detect a loss of security context that would not be apparent in a unit test of the function that generates the CSV file.

If the test fails, the agent needs information to investigate the cause. Traces correlating the export request with the background process that executes it and the data access operations could help the agent identify where the security scope has been lost.

In February 2026, Ryan Lopopolo described in an [article on Harness Engineering](https://openai.com/index/harness-engineering/) how the team at OpenAI developing an internal product with Codex had provided agents with application instances associated with their respective work environments, along with access to browser and observability tools. The team had also introduced checks to enforce certain architectural constraints.

In our application, we could complement the functional tests with a component dependency check that detects whether the export process uses a persistence library directly, rather than the data access abstraction defined by the architecture. This would allow us to identify certain design violations before even running the application. The dependency check does not demonstrate that the abstraction applies the access restrictions correctly, which is why we still need the behavioural tests.

## The limits of the feedback loop

Using the information obtained from these checks, the agent can revise its implementation and run further tests. This establishes a working loop in which each change can be checked against the observed behaviour.

In its [work on long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), Anthropic described how it had made it easier to maintain progress across sessions through persistent artefacts, incremental changes and application tests. It also observed that its agents could consider a feature complete without having adequately validated it.

If the agent is unable to resolve the export problem after several attempts, it may be trying to work around a limitation in the data access mechanism that calls for an architectural decision. It makes sense to set execution limits and retain the changes, the evidence collected and the outstanding problem so the team can decide how to proceed.

We should also consider that the agent may be able to modify both the code and the tests it runs. If it misinterprets the isolation requirements, it could express the same interpretation in both and obtain an apparently successful result.

In an application like ours, I would maintain a set of isolation tests whose criteria and execution remain under the control of the team responsible for the application. The agent could run these tests as it works and propose changes to them, but it should not be able to alter unilaterally the checks used to accept its implementation.

Continuous integration can run the approved checks against the version being considered for integration into the repository, using an environment and acceptance policies protected from the implementing agent. Passing these tests provides additional evidence, not proof that the application is secure. What is particularly interesting is that we can give the agent more autonomy in carrying out its work without also giving it the authority to accept the result.

## Evolving the environment

Suppose that, when reviewing the export feature, the team discovers that the agent has experienced difficulties carrying the security context into a background process. The same problem could arise a few months later when another agent is asked to generate reports periodically.

It may be worth providing a shared mechanism through which background processes can recover and validate the security scope of their operations, and extending the isolation tests to cover these scenarios. Some of the knowledge gained during the first review would then be retained in a reusable mechanism that developers could also benefit from.

Alongside the working loop in which the agent builds and tests a solution, a second loop emerges: the evidence gathered from executions and reviews can be used to improve the engineering environment itself.

Introducing a new constraint or tool in response to every problem could eventually make working on the application considerably more complex. It is worth considering how frequently errors recur, what their consequences are and how much effort the new mechanisms will take to maintain. In [another study published in March 2026](https://www.anthropic.com/research/harness-design-long-running-apps), Anthropic was able to simplify part of its harness design by using a more capable model, illustrating why these decisions should be reviewed periodically.

To determine whether an improvement is worthwhile, we can compare the performance of the same model version and configuration before and after introducing it, repeating runs on representative tasks with stable acceptance criteria. To interpret the results, it is also useful to retain the versions of the tools, environment and checks used. As well as considering the results themselves, we should examine the review effort, resource consumption and issues that make it into production.

In our application, perhaps the greatest benefit of using an agent to develop the export feature is that it has helped us identify a limitation of the architecture and improve the conditions in which subsequent features will be developed.

I believe this is one of the more interesting opportunities offered by Harness Engineering: using the introduction of agents to identify which aspects of an organisation's engineering knowledge and judgement can be translated into mechanisms that continue to contribute to the quality of its software.

## References

- John Yang et al. (2024). [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793).
- AWS. [SaaS Architecture Fundamentals: Tenant isolation](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html).
- Anthropic (2025). [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).
- Ryan Lopopolo, OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- Anthropic (2026). [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps).
- Michael Bolin, OpenAI (2026). [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/).
