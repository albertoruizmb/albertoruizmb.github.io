---
layout: post
title: "Functional Programming and Object-Oriented Design"
date: 2026-04-26
slug: functional-programming-object-oriented-design
categories: [engineering]
tags: [functional-programming, object-oriented-design, csharp, software-design, immutability]
author: "Alberto Ruiz"
excerpt: "How to combine function composition, immutability and state encapsulation in enterprise application design."
image: /assets/images/posts/functional-programming-object-oriented-design/header.webp
image_alt: "Wooden pieces taking different shapes as they pass through molds, beside a mechanical device with adjustable state."
published: true
---

Reading time: 4 min

In enterprise application development with languages such as C#, object-oriented programming has long been one of the main references for organising software.

However, many operations performed by these applications can be expressed quite naturally using functional programming techniques.

I think it is worth exploring how these perspectives can be combined, taking into account the problem we are solving and the guarantees our code needs to preserve.

## Behaviour and state

Consider an application that processes travel expense reimbursement requests.

A request has an identity, belongs to a person and can be in different states throughout its lifecycle. The system must ensure that a request can only be approved while awaiting assessment and that subsequent operations respect the conditions of the process.

Object-oriented design allows us to represent these responsibilities through an entity that controls changes to its state. We can provide operations such as submitting, approving or rejecting a request and keep the rules governing each transition within the entity.

We also need to calculate the amount eligible for reimbursement for each expense. This operation may depend on the amount claimed, the limit set by the expense policy and the circumstances of the trip.

If the calculation does not need to modify the request or query an external system directly, we can represent it as a function that receives the necessary data and returns a result.

## Pure functions and immutability

A pure function produces the same result for the same inputs and does not modify the observable state of its environment. This property makes its behaviour easier to understand and test in isolation.

Consider this illustrative C# fragment:

```csharp
public record Expense(decimal Amount, decimal Limit);

public static class ReimbursementPolicy
{
    public static decimal EligibleAmount(Expense expense) =>
        Math.Min(expense.Amount, expense.Limit);
}
```

The example assumes valid, non-negative amounts and limits expressed in the same currency. A real application must establish where these conditions are checked.

The function receives all the information needed to calculate the eligible amount. It does not consult the current date, retrieve the policy from a database or modify the object it receives.

We can check, for instance, that an expense of 90 euros with a limit of 75 produces a result of 75 euros. There is no need to configure dependencies or prepare the state of other components.

The `Expense` type uses a positional C# `record`. Its decimal properties are initialised when the object is created and cannot subsequently be reassigned through ordinary assignment. If we need to represent a different limit, we can create another value using a `with` expression.

It is worth remembering that the immutability of such records is shallow. If a property holds a mutable collection, preventing reassignment of the reference does not prevent changes to the collection's elements.

Furthermore, being static or working with a `record` does not make a function pure. We must examine the behaviour of its implementation and the operations it uses.

## Composing operations

Functions also allow us to build more complex operations from simpler ones.

Suppose the expenses for a trip have already been validated and classified, and we need to calculate the total amount eligible for reimbursement. We can use LINQ to transform each expense into its eligible amount and add the results:

```csharp
decimal total = expenses
    .Select(ReimbursementPolicy.EligibleAmount)
    .Sum();
```

This expression assumes that `expenses` contains a sequence of `Expense` objects. Under these conditions, it directly describes the two operations we need to perform.

Composition is particularly useful when transformations are independent and their results can be combined without modifying shared state.

However, LINQ can use functions with side effects, and some of its operations are evaluated lazily. If the source sequence changes between enumerations, we may obtain different results. These characteristics should be considered before treating a sequence as a stable value.

There are also situations in which a conventional loop may be easier to understand, particularly when several exit conditions exist or error handling needs to be expressed clearly.

## Keeping state under control

An expense management application will have to read data, consult applicable policies, store requests and send notifications. These operations affect its environment or depend on the state of other systems.

We can organise the code so that these interactions are performed by components responsible for coordinating use cases. The logic that determines the eligible amount can remain separate from the technologies used to obtain data and store the result.

If the policy depends on the date on which the expense occurred, for example, we can pass the date and policy version as arguments to the calculation. This will allow us to reproduce the result when auditing a request.

In this design, an object-oriented entity could remain responsible for the request's lifecycle and ensure that approval takes place in the appropriate state. Calculations could be implemented through functions operating on immutable values.

The entity could also be represented through immutable values and functions that return a new state. This alternative may be appropriate for certain models, although we will need to decide how to represent valid transitions and manage persistence.

## A design question

Functional programming and object-oriented design offer mechanisms that can help us address different problems within the same application.

In C#, we can use classes to encapsulate responsibilities, records to represent values and delegates to compose behaviour. These capabilities can be combined without adopting a uniform structure for all our code.

I think it is especially useful to examine which operations need to maintain identity and control state changes, which can be expressed as transformations of values and which dependencies introduce effects on the environment.

Organising software in this way can help us understand business rules and limit the effort needed to verify them, without introducing abstractions the problem does not require.

## References

- Microsoft. [Refactor into pure functions](https://learn.microsoft.com/en-us/dotnet/standard/linq/refactor-pure-functions).
- Microsoft. [Records (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record).
