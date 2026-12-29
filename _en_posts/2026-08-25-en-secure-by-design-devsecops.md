---
layout: post
title: "Secure by Design and DevSecOps"
date: 2026-08-25
slug: secure-by-design-devsecops
categories: [engineering, architecture]
tags: [devsecops, secure-by-design, software-supply-chain, security]
author: "Alberto Ruiz"
excerpt: "Incorporating security criteria into software design, construction, delivery and operational decisions."
image: /assets/images/posts/secure-by-design-devsecops/header.webp
image_alt: "Cross-section of a composite component showing protective layers built into its structure."
published: true
---

Reading time: 3 min

Application security depends on decisions made at different points in its lifecycle. Some affect component organisation; others concern the mechanisms used to build, deploy and maintain software.

A review at the end of development can identify important issues, although substantial changes may be necessary to resolve them.

I find it useful to consider DevSecOps as a way to incorporate security responsibilities into ordinary engineering work.

## Understanding what needs protection

Consider an application allowing companies to share technical documents with suppliers.

During design, we need to establish who can access each document, which information about downloads should be retained and how changes in permissions will be managed.

If the application stores documents in an external service and provides download links, the conditions under which those links grant access must be examined.

A link remaining valid for a long time may still be usable after a supplier's access has been withdrawn. Its treatment depends on business guarantees and the capabilities of the storage mechanism.

Threat modelling helps identify these questions before implementing components. We should examine assets requiring protection, trust boundaries and situations that could compromise them.

The aim is to obtain information supporting decisions and relevant checks, not necessarily produce a lengthy document for every application.

## Checks during development

Certain checks can be incorporated into continuous integration processes.

Static analysis can detect some insecure library uses or code patterns. Identifying vulnerable dependencies reveals components needing attention. Automated tests can check that an operation does not allow access to another organisation's documents.

These checks provide different information.

Static analysis finding no issues does not demonstrate that authorisation rules are implemented correctly. A dependency may also have a known vulnerability that cannot be exploited under the application's particular conditions.

We must define how these results are investigated and which criteria determine whether a change can be integrated.

In its [Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final), version 1.1 of which was published in 2022, NIST describes practices concerning organisational preparation, software protection, secure development and vulnerability response.

## The software supply chain

Application guarantees also depend on incorporated components and the mechanisms used to produce artifacts.

Suppose our application code has been reviewed but a build process uses a dependency different from the one examined or performs tasks with excessively privileged credentials.

The code review then provides insufficient information about the artifact ultimately deployed.

We should establish how dependencies are selected and updated, repositories protected, and which identities may participate in each construction and delivery stage.

A component inventory can help identify applications affected by a vulnerability. Provenance mechanisms retain verifiable information about how an artifact was produced.

The [SLSA specification](https://slsa.dev/spec/v1.0/) provides a reference for examining supply-chain security guarantees. Artifact provenance does not demonstrate that code is free of vulnerabilities: it allows certain properties of its origin and construction to be assessed.

## Security during operation

Once deployed, the application must retain the ability to detect and respond to incidents.

In our example, information about rejected access, permission changes and relevant downloads should be available, respecting privacy and log protection requirements.

It is also important to revoke credentials, apply updates and verify that new versions preserve access guarantees.

These capabilities should be considered during design. If we cannot determine the permissions used by an operation or which software version was deployed, incident investigation can be considerably harder.

## Shared responsibilities

DevSecOps does not require every developer to become a security specialist. Responsibilities must be established, appropriate tools provided and teams given access to people with the necessary expertise.

I think effort should concentrate on incorporating checks and controls that address identified risks and provide useful information during development and operation.

This allows security decisions to be reviewed as the application evolves, avoiding an assessment confined to an activity carried out when software is about to be delivered.

## References

- NIST (2022). [SP 800-218: Secure Software Development Framework v1.1](https://csrc.nist.gov/pubs/sp/800/218/final).
- OWASP. [Threat Modeling Project](https://owasp.org/www-project-threat-modeling/).
- SLSA. [Specification v1.0](https://slsa.dev/spec/v1.0/).
