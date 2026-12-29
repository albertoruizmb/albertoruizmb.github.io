---
layout: post
title: "Test-Driven Development: Tests as a Design Tool"
date: 2026-08-31
slug: test-driven-development-tests-as-design-tool
categories: [engineering, architecture]
tags: [tdd, software-testing, software-design, refactoring]
author: "Alberto Ruiz"
excerpt: "The role of tests in evolutionary software design, their limitations and their application to AI-assisted development."
image: /assets/images/posts/test-driven-development-tests-as-design-tool/header.webp
image_alt: "Metal profile template beside an unfinished wooden piece and a polished piece of the same shape."
published: true
---

Reading time: 5 min

In the articles on [the SOLID principles](/en/blog/2026/04/30/solid-principles-managing-software-complexity/) and [Domain-Driven Design](/en/blog/2026/07/31/domain-driven-design-around-the-business/), I discussed some of the decisions we can make when designing software to facilitate its maintenance and evolution.

Another question I find particularly interesting is the role tests can play in the design process itself.

In 2002, Kent Beck published *Test-Driven Development: By Example*, a book that helped popularise an approach to software development in which automated tests guide the implementation of new functionality.

## Testing during development

When we write tests for a component after implementing it, we already have an interface and a particular organisation of the code.

Test-Driven Development (TDD) proposes starting by expressing the behaviour we expect from the software through a test.

Consider a warehouse management application in which we need to introduce the ability to reserve goods to fulfil customer orders.

One of the rules we need to account for is that the quantity reserved cannot exceed the available stock.

Before implementing this functionality, we can consider how the rest of the application will use the component responsible for managing reservations and what information it will need when an operation is rejected.

We could express one of these behaviours through a C# test using xUnit:

```csharp
[Fact]
public void CannotReserveMoreThanAvailableStock()
{
    var inventory = new InventoryItem(10);

    bool reserved = inventory.TryReserve(12);

    Assert.False(reserved);
    Assert.Equal(10, inventory.AvailableQuantity);
}
```

By writing this test, we have made some decisions about the component's design. We have defined an operation that indicates whether a reservation was successful and established that rejecting the operation must not change the available stock.

We have not yet decided how to store the information or how reservations will be coordinated with other systems in the organisation.

## The development cycle

The TDD process is often represented as a cycle known as *Red, Green, Refactor*.

We start by writing an automated test that fails because the expected behaviour has not yet been implemented. We then introduce the code necessary to satisfy the test and, once it passes, review the design.

It is important to check that the test fails for the expected reason. Otherwise, we might be introducing a check that cannot detect the absence of the behaviour we intend to implement.

In our example, an implementation that rejected every reservation request would pass the first test.

We also need to consider what should happen when sufficient units are available:

```csharp
[Fact]
public void SuccessfulReservationReducesAvailableStock()
{
    var inventory = new InventoryItem(10);

    bool reserved = inventory.TryReserve(4);

    Assert.True(reserved);
    Assert.Equal(6, inventory.AvailableQuantity);
}
```

As we introduce new cases, we refine the component's expected behaviour and develop its implementation.

We will still need to consider other situations, such as requests for negative quantities, reserving all available stock or releasing a reservation.

Formulating these tests provides an opportunity to identify functional questions that we may not have considered during the initial design.

## How tests influence design

One contribution of TDD I would highlight is the perspective we gain by using a component before implementing it.

In the previous example, we were able to express the reservation rules without knowing the component's internal details.

If we introduced direct dependencies on a database or an external warehouse management system into its implementation, checking these rules might also require those systems to be available.

Separating business rules from persistence mechanisms can make them easier to verify through fast, relatively simple tests.

There is an interesting connection here with some of the design principles discussed in the previous articles, particularly component cohesion, dependency inversion and the encapsulation of domain rules.

However, we should be careful when changing a design to make testing easier. Introducing interfaces or mechanisms for substituting dependencies in every component of an application may add complexity that is not always justified.

Ease of testing is one of the criteria we can use to assess software design, alongside other aspects of its operation and maintenance.

## Refactoring software

Refactoring plays an important role in the TDD process.

As we introduce new functionality, we may identify duplication, responsibilities that would benefit from reorganisation or abstractions that could facilitate the implementation of different behaviours.

Automated tests help us check that these changes do not alter behaviours we have already validated.

How we design our tests has a considerable influence on this ability.

If our tests depend on the internal structure of classes or on the order in which particular operations are performed when that order is not part of the component's contract, changing the implementation may also require changing the tests.

By checking the behaviour that a consumer should observe, we may have greater freedom to reorganise the code.

This does not mean we should never check interactions between components. In some cases, such as sending a notification or performing an operation on an external system, those interactions are part of the behaviour we need to verify.

## The limits of TDD

Tests for our reservation component can help us verify certain business rules, but they cannot by themselves ensure that the system handles every inventory operation correctly.

Suppose two requests simultaneously attempt to reserve the last available units.

Even if both operations have passed their unit tests, the outcome will also depend on how concurrent updates are managed and on the guarantees provided by the persistence mechanism.

To verify these aspects, we will need other tests that take into account the characteristics of the architecture and infrastructure being used.

It is also worth considering research into the effects of TDD on software quality and development productivity.

In a [study published in 2017](https://ieeexplore.ieee.org/abstract/document/7592412), Davide Fucci and colleagues found that, under the conditions studied, external quality and productivity were more closely associated with small, regular development cycles than with the order in which tests and production code were written.

These findings encourage us to consider the broader set of practices involved in the process rather than attributing their potential benefits exclusively to writing tests first.

## TDD in AI-assisted development

The introduction of coding agents into the software development lifecycle allows us to revisit some of these questions from another perspective.

We can provide an agent with the rules a component must satisfy and use automated tests to evaluate the different implementations it generates.

There is, however, an aspect that deserves particular attention. If the same agent interprets the requirements and generates both the implementation and the tests, both may reflect an incorrect interpretation of the expected behaviour.

Passing every test does not necessarily mean that the software solves the business problem correctly.

I find it particularly interesting to combine TDD practices with the definition and review of specifications and acceptance criteria, so that we have a sufficiently precise reference against which to evaluate the generated code.

I believe much of the value of TDD still lies in the discipline it introduces when defining software behaviour, checking it during development and reviewing the design as our understanding of the problem evolves.

## References

- Kent Beck (2002). [Test-Driven Development: By Example](https://www.informit.com/store/test-driven-development-by-example-9780321146533).
- Martin Fowler. [Test Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html).
- Microsoft. [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices).
- Davide Fucci et al. (2017). [A Dissection of the Test-Driven Development Process: Does It Really Matter to Test-First or to Test-Last?](https://ieeexplore.ieee.org/abstract/document/7592412).
