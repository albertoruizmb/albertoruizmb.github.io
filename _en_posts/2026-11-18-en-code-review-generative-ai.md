---
layout: post
title: "Code Review in the Age of Generative AI"
date: 2026-11-18
slug: code-review-generative-ai
categories: [engineering, ai]
tags: [code-review, generative-ai, software-engineering, testing, quality]
author: "Alberto Ruiz"
excerpt: "The ability to generate changes quickly requires closer scrutiny of their intent, scope, behaviour and quality evidence."
image: /assets/images/posts/code-review-generative-ai/header.webp
image_alt: "An X-ray view of a metal mechanism reveals a crack in an internal component."
published: true
---

Reading time: 5 min

An artificial intelligence agent can implement a feature, refactor a component or fix a defect in a matter of minutes. Reviewing the resulting proposal may take considerably longer, especially if the change affects a system we only partly understand.

This capability alters the relationship between the effort required to write code and the effort required to understand it. I am interested in how this affects code review, where understanding the consequences of a change is as important as finding errors in its implementation.

## Reviewing the intent of a change

Consider an application that receives orders through an API. When a client receives no response to a request to create an order, it may resend the request without knowing whether the previous operation completed. Suppose that under these circumstances the application creates duplicate orders and we ask an agent to fix the defect.

The agent introduces a check that looks for an order associated with the request identifier before creating a new one. It also adds a test that submits the same request twice and verifies that only one order has been created.

The proposal seems reasonable until we consider what might happen if both requests were processed simultaneously. If the check and the write are separate operations and there is no other mechanism to enforce uniqueness, both requests could find that the order does not yet exist and proceed to create it.

The agent's test could pass repeatedly without detecting the problem. Identifying it requires an understanding of the property we intended to preserve: a single request must not create more than one order, even when processed concurrently.

In the [article on AI-SDLC](/en/blog/2026/10/26/ai-sdlc-software-development-lifecycle/), I discussed the importance of preserving the relationship between intent, implementation and evidence. Code review is one of the moments when that relationship becomes practically useful.

## Scope also deserves attention

Returning to the agent's proposal, it might have modified the order repository, introduced an abstraction for handling repeated requests and updated a dependency alongside its new check.

Before reviewing each file, I would find it useful to understand how each of those changes relates to the problem we want to solve. Perhaps the system already has a mechanism for ensuring the uniqueness of an operation, and the new abstraction duplicates a responsibility assigned to another component.

In an application using relational persistence, for example, we could consider a uniqueness constraint on the combination of the customer organisation and request identifiers, assuming these are required and correctly identify the operation. The [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS) describes this kind of constraint. We would also need to determine how the application should respond to a uniqueness conflict, taking into account the behaviour expected by the client.

This alternative may require a database migration. The scope of the change would be greater, but justified by the need to preserve the property we have identified. Indiscriminately reducing the number of modified files does not always improve a solution. What matters is that we can explain why each modification is necessary.

[Google's code review practices](https://google.github.io/eng-practices/review/reviewer/looking-for) already consider design, functionality, complexity and tests relevant aspects of a review. The ability to generate extensive changes with little effort makes preserving that broader perspective particularly useful.

## What do tests actually demonstrate?

Having identified the concurrency problem, we can return to the tests accompanying the change. Sequential execution of two requests remains a valid scenario, but we need another that exercises concurrent order creation.

We could prepare an integration test that uses the application's database engine, causes two requests with the same identifier to overlap, and checks both the number of orders recorded and the responses received.

The test should detect the original implementation's defect under the conditions it is intended to verify. Simply executing two requests in parallel does not guarantee that they overlap at the relevant point, so we also need to consider how to reproduce that situation.

If the agent had misunderstood the expected behaviour, it could have carried the same interpretation into both the code and the assertions. This is one reason why I consider it important to review tests against the requirements, rather than assuming they constitute independent validation because they accompany the implementation.

Successful execution of these tests through continuous integration provides reproducible evidence in a known environment. We can use that information to make a decision about the change, bearing in mind which scenarios have been tested and which remain outside the scope of validation.

## Reviewing security and maintainability

The example also illustrates another dimension of the review. What if the query introduced by the agent looked for an order by request identifier without considering which customer was authorised to access it? In an application serving different companies, a concurrency fix could introduce a data isolation problem if it does not respect the existing authorisation mechanisms.

It is easy to concentrate on the property that motivated the change and overlook others that the system already guarantees. Understanding how the modification fits into the architecture helps identify those relationships and avoid a local solution compromising the behaviour of other components.

Static analysis, dependency checks and security tests can help detect certain defects reproducibly. Where the results depend on the meaning of a business rule or an architectural decision, we still need to interpret them in the context of the application.

## AI as a review aid

A model can help us navigate that context: summarise the modification, locate where access control is enforced or suggest a concurrency scenario we had not considered. Its usefulness depends on the questions we ask and the information and tools available to it.

Asking another agent to review the proposal may offer an additional perspective. However, if both share a mistaken interpretation of the requirement or are unaware of a system constraint, the second might accept a flawed solution for the same reasons as the first.

I find it more interesting to assess the help it provides in terms of the checks it makes possible and the risks it helps identify than in terms of the volume of comments it generates.

## Responsibility remains

Not every change requires the depth of review in the previous example. Correcting documentation has very different consequences from modifying authorisation controls or performing a migration that could affect production data.

The [2025 DORA report](https://dora.dev/research/2025/dora-report/) highlights that the effects of AI depend to a considerable extent on the capabilities of the organisation adopting it. In a team capable of generating ever more proposed changes, it is worth examining the effort required to understand them, which checks can be automated and where time needs to be devoted to technical analysis.

In our example, the agent's work gave us an initial proposal quickly. Reviewing it led us to clarify the expected behaviour, identify a potential race condition, consider the scope of the solution and consider how to verify that the modification preserves other properties of the system.

I believe much of the value of code review in the age of AI lies there: turning the ease with which we can build alternatives into the ability to decide, with judgement and evidence, which ones we are prepared to incorporate.
