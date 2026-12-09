---
layout: post
title: "Cryptographic Agility: Designing Today to Change Cryptography Tomorrow"
date: 2026-09-20
slug: cryptographic-agility-post-quantum
categories: [architecture]
tags: [crypto-agility, post-quantum-cryptography, security, architecture]
author: "Alberto Ruiz"
excerpt: "The ability to replace cryptographic mechanisms without compromising security or operational continuity."
image: /assets/images/posts/cryptographic-agility-post-quantum/header.webp
image_alt: "Security and governance architecture illustrating the gradual transition from traditional cryptographic mechanisms to capabilities prepared for the post-quantum era."
published: true
---

Reading time: 3 min

Cryptography is involved in many aspects of enterprise architecture: communications between systems, data protection, authentication and signatures allowing information origin and integrity to be verified.

The need to replace algorithms can arise during an application's lifetime. Advances in cryptanalysis, changes in standards and evolving computing capabilities are among the possible reasons.

The transition to post-quantum cryptography highlights the importance of designing systems capable of accommodating these changes.

## The nature of the transition

In August 2024, NIST published [FIPS 203, 204 and 205](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/). The first defines ML-KEM, a key encapsulation mechanism; the other two define the ML-DSA and SLH-DSA digital signature schemes.

These algorithms were selected to address, among other issues, risks that a sufficiently powerful quantum computer could pose to certain public-key cryptographic mechanisms used today.

Publishing standards does not mean every application can adopt them immediately. Support in libraries, protocols, devices, certificates and interoperating systems must be considered.

Confidentiality needs also differ from authenticity and integrity needs. Communication that must remain confidential for years may require different planning from a short-lived credential.

## Understanding cryptographic dependencies

Consider an industrial company retaining digitally signed reports, using certificates to identify services and communicating with devices installed in factories.

Some cryptographic mechanisms will be implemented in application libraries. Others may be incorporated into operating systems, cloud platforms, devices or external services.

An inventory should identify where each mechanism is used, which data it protects, which components depend on it and who can modify it.

This information is not necessarily obtainable from source code. Managed services may use mechanisms the application does not configure directly. We also need to understand how their providers support evolution.

Dependencies that can be replaced through ordinary updates should be distinguished from those requiring coordination across systems or device replacement.

## Designing for change

[NIST's CSWP 39, updated in June 2026](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final), examines cryptographic agility as the ability to adapt cryptographic mechanisms while preserving security and operational continuity.

In our application, separating decisions about permitted mechanisms from document management logic may be useful.

This does not mean developing our own cryptographic library. Maintained and evaluated implementations are preferable, alongside configuration and evolution mechanisms provided by protocols and platforms.

Storage formats must also identify characteristics needed to interpret protected information. Previously signed documents may need to remain verifiable during the transition.

Key rotation, certificate renewal and retirement of obsolete mechanisms should be considered system operations, with verification and recovery procedures.

## Managing coexistence

A transition may require temporarily supporting different mechanisms to maintain interoperability with systems evolving at different rates.

Coexistence should not permit arbitrary selection of weak algorithms. Policies must determine which mechanisms are authorised for each operation and when they cease to be authorised.

When introducing a new mechanism, it is worth evaluating consequences for data formats, key and signature sizes, execution times and device capabilities.

Tests should also cover operations involving information produced before the transition. Signing and verifying a new document does not demonstrate that all existing documents remain verifiable.

A cryptographic change may require a migration plan coordinating applications, identity systems and infrastructure components.

## An enterprise capability

I think cryptographic agility is worth treating as an architectural attribute, even when there is no immediate need to replace every mechanism we use.

Understanding dependencies, establishing responsibilities and maintaining verifiable evolution procedures can considerably reduce the difficulty of future transitions.

Preparing for post-quantum cryptography is an important motivation for this work. Its value, however, extends to other changes that may become necessary during our systems' lifetimes.

## References

- NIST (2024). [Post-Quantum Cryptography FIPS Approved](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/).
- NIST (2025, updated 2026). [CSWP 39upd1: Considerations for Achieving Crypto Agility](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final).
