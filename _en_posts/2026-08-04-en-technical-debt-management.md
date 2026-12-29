---
layout: post
title: "Managing Technical Debt"
date: 2026-08-04
slug: technical-debt-management
categories: [engineering, architecture]
tags: [technical-debt, maintainability, software-design]
author: "Alberto Ruiz"
excerpt: "How to assess the cost of technical decisions and prioritise their revision as software evolves."
image: /assets/images/posts/technical-debt-management/header.webp
image_alt: "Steel beam with accumulated older repairs beside a new structural reinforcement."
published: true
---

Reading time: 3 min

Decisions made during application development are constrained by the information and resources available at the time. Some allow us to satisfy an immediate need while making subsequent changes harder.

The technical debt metaphor provides a useful way to examine these circumstances and understand their economic consequences.

## The cost of a decision

Consider an insurer adding a new sales channel to its application. To meet an agreed date, the team adapts an existing pricing component by incorporating channel-specific conditions.

The solution may be entirely valid. However, if each channel's conditions become scattered across operations, introducing new commercial options may require changing and checking all of them.

Debt does not necessarily reside in a particular code structure. It relates to the additional effort that structure may cause when we need to evolve it.

Martin Fowler's [technical debt quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) distinguishes deliberate from inadvertent decisions and prudent from imprudent ones. This matters: a provisional decision may reflect sound reasoning, and maintenance difficulties may arise despite careful work with the knowledge available.

## Identifying consequences

Our team may observe that introducing a new tariff requires modifying six components and spending several days verifying conditions for existing channels.

This information is more useful than a generic assessment of code quality. It connects a technical difficulty with an activity the company needs to perform.

Other consequences may arise. An old library version may make security fixes harder to incorporate; manually configured infrastructure may increase the effort needed to recover an environment.

Observed consequences should be distinguished from those we estimate might occur. Not every issue identified by a static analysis tool presents the same risk or impact.

## Prioritising investment

Suppose simplifying tariff calculation requires approximately ten working days, and previous changes suggest that it could save two days for each new channel.

If several channels are expected in the coming months, the investment may be worthwhile. If the application is being retired and no new options are expected, that effort may be better spent elsewhere.

These figures are illustrative. Actual savings depend on the changes that occur and the design adopted. Change risk and opportunity cost must also be considered.

Economic estimation is less direct when consequences concern security, business continuity or data recovery. Action may then be justified without recurring labour savings.

## Incorporating debt management into development

Technical debt management need not be organised entirely as a separate project.

In the [article on refactoring](/en/blog/2026/06/23/refactoring-engineering-practice/), I examined preparing existing design before introducing functionality. This practice allows some debt to be addressed when its consequences become relevant.

Other actions require coordination between teams or affect components that ordinary development will not modify. It is worth recording these cases, describing the issue, consequences, scope of a possible intervention and conditions under which it should be prioritised.

Information needs reviewing as requirements change. Maintaining an indefinite list of technical problems without making decisions about them provides little value.

## Avoiding unnecessary new difficulties

Debt reduction does not justify introducing every structure promising easier future changes. A design with numerous abstractions may increase maintenance effort if it does not address identifiable needs.

I think one particularly useful practice is documenting decisions treated as provisional and the reasons behind them. If conditions change, we can assess whether retaining them remains appropriate.

Technical debt is part of many systems' evolution. Managing it requires understanding how engineering decisions affect the organisation's ability to meet its needs and directing effort towards improvements whose benefits justify the work.

## References

- Martin Fowler (2009). [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
