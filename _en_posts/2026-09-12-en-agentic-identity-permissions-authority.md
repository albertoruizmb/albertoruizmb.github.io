---
layout: post
title: "Identity, Permissions and Authority in Agentic Systems"
date: 2026-09-12
slug: agentic-identity-permissions-authority
categories: [architecture, ai]
tags: [ai-agents, identity, authorization, least-privilege]
author: "Alberto Ruiz"
excerpt: "How to delimit operations an agent may perform on behalf of a user or as a system component."
image: /assets/images/posts/agentic-identity-permissions-authority/header.webp
image_alt: "Several metal access tokens with different profiles, only one of which fits the device."
published: true
---

Reading time: 3 min

An agent that uses tools to perform operations on enterprise systems needs a degree of authority. Its instructions can guide its behaviour but should not be the only mechanism restricting its actions.

In the article on [Zero Trust](/en/blog/2026/07/27/zero-trust-architecture-principle/), I examined the importance of identifying subjects accessing resources and checking the conditions under which they may use them. Agentic systems raise additional questions.

## Who requests and who executes?

Consider an application helping purchasing managers prepare procurement requests.

The user can consult offers and propose a supplier. In some circumstances, the user may also authorise a purchase up to a specified amount.

The agent uses tools to access the supplier catalogue and purchasing system. The application may use its own identity or act using authorisation delegated by the user.

These approaches have different implications. A service identity may be suitable for consulting information available throughout the organisation or executing a scheduled operation. If an operation is performed on behalf of a person, the relationship between the user, acting component and granted authority needs to be retained.

A service credential with access to every record should not allow any user to consult information beyond their responsibilities.

## Delegation and authorisation scope

OAuth 2.0 provides mechanisms for obtaining and using credentials to access protected resources. [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693), published in 2020, defines a token exchange mechanism that can represent delegation and impersonation scenarios.

Its use depends on the capabilities of the identity provider and participating applications. Token exchange does not itself establish the business policies governing what an agent may do.

In our application, the ability to consult an offer does not necessarily imply the ability to accept its conditions. The organisation might allow the agent to prepare a request while reserving purchase approval for a person with appropriate authority.

Credentials should be limited to necessary resources and operations, considering their lifetime. We also need to establish which subject each request represents and how that information is reliably conveyed to services enforcing policies.

The server executing an operation should verify relevant conditions even if another component previously checked permissions.

## Authority does not reside in model context

While analysing an offer, an agent may receive documents prepared by the supplier. They may contain text attempting to induce the model to perform operations other than those requested by the user.

The architecture must distinguish data used to perform a task from instructions and policies determining which actions are permitted.

A prompt telling the model not to authorise purchases above a certain amount is insufficient. The tool requesting procurement must check the amount and the acting subject's authority.

It is also worth limiting capabilities made available to an agent in each context. Not every assistant needs access to every tool an application offers.

The [MCP security recommendations](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) include issues concerning permission scope and token use. They matter when a server adapts operations from other systems.

## Approvals and traceability

Suppose procurement requires human approval.

The agent can prepare a proposal and present information needed by the responsible person to decide. Approval should be linked to a particular proposal version, including relevant conditions.

If the supplier or amount subsequently changes, fresh authorisation may be necessary. Otherwise, a valid approval could be used for a different operation.

The application should retain evidence of the identity authorising an action, the operation performed and its outcome, without unnecessarily storing credentials or sensitive data.

It must also be able to revoke permissions and reassess access conditions when a task continues over time.

I think one of the most important decisions in agent architecture is determining the authority needed for its work and how to limit and verify it. This allows us to benefit from its analytical and coordination capabilities while maintaining security guarantees in the systems it uses.

## References

- IETF (2020). [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693).
- IETF (2025). [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700).
- MCP (2025-11-25). [Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices).
