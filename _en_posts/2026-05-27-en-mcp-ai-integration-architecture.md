---
layout: post
title: "MCP as an Integration Mechanism for AI"
date: 2026-05-27
slug: mcp-ai-integration-architecture
categories: [architecture, ai]
tags: [mcp, ai-integration, ai-agents, interoperability, security]
author: "Alberto Ruiz"
excerpt: "The role of Model Context Protocol in integrating AI applications with enterprise systems and the architectural responsibilities that remain outside the protocol."
image: /assets/images/posts/mcp-ai-integration-architecture/header.webp
image_alt: "Illustration of MCP as an integration mechanism connecting AI applications with enterprise systems."
published: true
---

Reading time: 4 min

As we incorporate language models into enterprise applications, the number of systems with which those applications need to interact increases. An assistant may need access to documentation, information about a customer or the ability to request an operation from a business application.

Model Context Protocol (MCP) provides a common mechanism for establishing some of these interactions. It is worth examining the integration problems it addresses and how we can use it within an enterprise architecture.

I will use the [specification dated 25 November 2025](https://modelcontextprotocol.io/specification/2025-11-25/architecture) as a reference, allowing us to examine these questions without depending on the specifics of a particular model provider.

## The protocol architecture

Consider an organisation developing an assistant to help its maintenance technicians. The assistant needs to consult manuals, retrieve an equipment item's maintenance history and, in some cases, register a repair request.

One option is to incorporate integrations with each system providing these capabilities directly into the application.

If we subsequently develop other assistants requiring the same information, we may need to reproduce part of that integration work.

MCP proposes an architecture in which an application, called a host, manages clients that maintain connections to MCP servers. The host coordinates access to models, the use of context and interaction policies. Each client manages communication with a server and negotiates protocol capabilities with it.

In our example, we could have one server for consulting technical documentation and another for interacting with the maintenance application. Different AI applications could use those servers through compatible clients.

The specification uses JSON-RPC and includes transport mechanisms such as stdio and Streamable HTTP. The former enables communication through a process's standard streams; the latter enables communication over HTTP.

The transport choice affects deployment, process isolation and how connections are established, although the capabilities offered by the server can be equivalent.

## Integration capabilities

The specification describes three types of server capabilities worth distinguishing.

Resources identify information through URIs that the client can retrieve. In our example, a resource could represent a technical manual for a particular version of an equipment item. The application determines how to use that information in the task context.

Tools provide operations that can be discovered and invoked through the protocol. A tool might retrieve maintenance records for a piece of equipment or request the creation of a repair order.

Its description and argument schema help the AI application determine how to use it. They do not guarantee that the model selects an appropriate operation or that its arguments are valid from a business perspective.

Finally, servers can provide prompt templates that users select and customise for particular tasks.

These capabilities allow some integration logic to be separated from the code of individual assistants. Not every server needs to offer all of them, and clients must consider the capabilities negotiated when communication is established.

## The relationship with enterprise APIs

Suppose the maintenance application already provides an HTTP API for managing work orders.

We could implement an MCP server that uses that API and exposes a limited set of tools appropriate for the assistant's tasks.

This arrangement allows the existing API's business rules and guarantees to be retained. The MCP server adapts operations to an interaction mechanism that AI applications can use in a common way.

We should avoid simply exposing every API operation through this adaptation. An interface designed for a conventional application may offer capabilities that are too broad for an assistant that only needs to perform a few tasks.

Differences between contracts must also be managed. A tool requesting a repair should explain whether it returns a confirmed order or a request awaiting review.

The protocol facilitates discovering and invoking operations, but interpreting their results and coordinating the business process remain design responsibilities.

## Identity and security

Introducing an MCP interface establishes a new trust boundary within the architecture.

For HTTP connections, the specification includes an [authorisation](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) mechanism based on OAuth standards. It establishes how a client can obtain and use credentials to access a protected server.

However, authorisation to access the server does not necessarily imply authorisation to perform every operation it offers. In our example, a technician may be authorised to consult equipment history without being permitted to change its maintenance schedule.

The server and business systems must enforce the restrictions associated with each operation, validate incoming data and protect credentials used in subsequent integrations. A token issued to access the MCP server should not simply be forwarded to another service for which it was not issued.

We must also consider the information returned to the AI application. A manual or incident description may contain instructions that attempt to influence the model improperly. Retrieved data should be treated as information from another source, without granting it authority to alter the assistant's policies.

For certain actions, it may be appropriate for the host to require user confirmation. Permission checks in the system executing the operation will still be necessary.

## An architectural perspective

I think one of MCP's main contributions is making mechanisms for accessing information and operations reusable across different AI applications.

Its adoption should be evaluated alongside the organisation's existing integration capabilities. In an application using only one known and stable service, direct integration may be sufficient. When several assistants need access to shared capabilities, a common interface can reduce integration effort.

The decision will also depend on how we manage contracts, identity, operational boundaries and server operation. These responsibilities remain part of the solution architecture.

## References

- Model Context Protocol (2025-11-25). [Architecture](https://modelcontextprotocol.io/specification/2025-11-25/architecture).
- [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports).
- [Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources), [Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) and [Prompts](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts).
- [Authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) and [Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices).
