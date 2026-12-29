---
layout: post
title: "Refactoring as an Engineering Practice"
date: 2026-06-23
slug: refactoring-engineering-practice
categories: [engineering]
tags: [refactoring, software-engineering, software-design, testing, maintainability]
author: "Alberto Ruiz"
excerpt: "Incremental design evolution, behavioural guarantees and the role of refactoring in software maintenance."
image: /assets/images/posts/refactoring-engineering-practice/header.webp
image_alt: "Wooden cubic structure retaining its outer shape as its joints are simplified."
published: true
---

Reading time: 4 min

As we gain a better understanding of the problem we are solving, we often find more suitable ways to organise an application's code.

Some of these improvements do not require changes to the functionality the software provides. We can redistribute responsibilities, simplify expressions or reorganise relationships between components while preserving application behaviour.

I think it is important to distinguish this work from other modifications made as software evolves. Refactoring provides a way to address design changes while limiting the risks associated with making them.

## Preserving behaviour

In his book [Refactoring](https://martinfowler.com/books/refactoring.html), Martin Fowler describes transformations that improve the internal structure of software while preserving its observable behaviour.

This condition has practical implications. If we change a pricing algorithm and its result changes for particular inputs, we are introducing a behavioural change, even if the new implementation is simpler.

The distinction will not always be obvious. An operation's response time may be among the guarantees consumers expect. The order of certain actions, errors returned by an API or modifications to data may also matter.

It is worth understanding which properties need to be preserved before modifying the implementation.

## Preparing code for change

Consider an application that calculates repair charges for a technical assistance company.

The charge depends on the hours worked, the hourly rate and whether urgent service is required. An initial implementation might contain a method such as this:

```csharp
public static decimal CalculateCharge(
    decimal hours, decimal hourlyRate, bool urgent)
{
    decimal labor = hours * hourlyRate;

    if (urgent)
        labor += labor * 0.25m;

    return labor;
}
```

Suppose amounts and hours are valid and non-negative, and monetary rounding rules are applied later. The operation applies a 25% surcharge to the labour charge when urgent service is required.

If the company wants to introduce new service options, it may be useful to separate the labour calculation from the surcharge policy before modifying the rules.

We could begin with a relatively straightforward transformation:

```csharp
public static decimal CalculateCharge(
    decimal hours, decimal hourlyRate, bool urgent)
{
    decimal labor = hours * hourlyRate;
    return labor + UrgencySurcharge(labor, urgent);
}

private static decimal UrgencySurcharge(
    decimal labor, bool urgent) =>
    urgent ? labor * 0.25m : 0m;
```

The second version retains the arithmetic operation for urgent services and returns the same numerical amount in other cases. We have given a name to a decision that we will probably need to revisit later.

This separation does not mean that we should introduce a hierarchy of classes from the outset to represent every possible commercial policy. We can evaluate that alternative when we better understand the new service options.

## The role of tests

Before making the transformation, it is worth having tests that allow us to verify the operation's behaviour.

In our example, we could verify that two hours of service at 80 euros per hour cost 160 euros and that the urgent service charge is 200 euros.

It would also be reasonable to consider boundary values and the conditions under which the operation is used. Tests should represent the guarantees we expect to preserve rather than merely reproduce current implementation details.

In applications lacking appropriate tests, part of the preparatory work may involve establishing how relevant operations currently behave. Characterisation tests preserve that information while we modify the software's structure.

Not every observed behaviour deserves to be preserved indefinitely. We may discover defects during this work. They should be identified and decisions made about correcting them, distinguishing those corrections from transformations intended solely to improve the design.

## Changes of limited scope

In his discussion of [refactoring workflows](https://martinfowler.com/articles/workflowsOfRefactoring/), Fowler revisits the idea of distinguishing work that introduces functionality from work that reorganises software without altering its behaviour.

This distinction makes it easier to understand why each modification is made and which checks should accompany it.

When adding functionality, we can first prepare the part of the code that would make implementation difficult. Once that transformation has been made and verified, we introduce the behavioural change.

Sometimes a substantial design improvement will require many modifications. We can divide them into steps that keep the system operational and use mechanisms allowing existing components to be replaced gradually.

Being able to verify and integrate changes frequently reduces the difficulty of locating the cause of a regression. It also makes reviewing code easier, without having to understand an extensive reorganisation and several new business rules simultaneously.

## AI-assisted refactoring

Coding assistants can help with tasks such as extracting methods, reorganising dependencies and identifying similar code fragments.

They should be given information about the behaviour to preserve, the permitted scope of modifications and the checks required to evaluate the result.

If we request a refactoring and the assistant also changes validation conditions or error handling, it may have introduced changes requiring a different decision.

The ease with which modifications can be generated does not reduce the need to understand them. An apparently correct reorganisation can remove a necessary check or introduce a dependency that makes future maintenance more difficult.

I think it is worth incorporating refactoring into teams' everyday work, particularly when a business change reveals difficulties in the existing design.

Its value lies in allowing us to progressively adapt the organisation of software to the knowledge we acquire, while controlling behavioural changes and the risk assumed with each modification.

## References

- Martin Fowler. [Refactoring: Improving the Design of Existing Code](https://martinfowler.com/books/refactoring.html).
- Martin Fowler (2004). [Refactoring Boundary](https://martinfowler.com/bliki/RefactoringBoundary.html).
- Martin Fowler (2014). [Workflows of Refactoring](https://martinfowler.com/articles/workflowsOfRefactoring/).
