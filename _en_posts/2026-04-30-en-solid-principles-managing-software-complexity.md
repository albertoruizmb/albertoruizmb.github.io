---
layout: post
title: "SOLID Principles and Managing Software Complexity"
date: 2026-04-30
slug: solid-principles-managing-software-complexity
categories: [engineering, architecture]
tags: [solid, software-design, software-engineering, complexity]
author: "Alberto Ruiz"
excerpt: "An engineering perspective on SOLID, software evolution and the cost of abstractions."
image: /assets/images/posts/solid-principles-managing-software-complexity/header.webp
image_alt: "Wooden blocks representing the five SOLID principles of software design."
published: true
---

Reading time: 7 min

One of the most interesting questions in software design, in my view, is how to enable an application to evolve without making it increasingly difficult to maintain.

Throughout the life of a system, new business needs arise, technologies change, and requirements emerge that we could hardly have anticipated during its initial design.

How easily we can accommodate these changes depends, to a considerable extent, on the decisions we have made about organising the code and establishing relationships between its components.

The SOLID principles, widely known in object-oriented programming, offer some guidance for making these decisions. I think it is worth revisiting their foundations and considering how they apply to software development today.

## Software complexity

In his 1987 article [No Silver Bullet](https://doi.org/10.1109/MC.1987.1663532), Frederick P. Brooks distinguished between the essential difficulties of software development and accidental difficulties associated with its representation and implementation.

Consider an order management application that must accommodate different commercial policies, inventory constraints, delivery conditions and tax obligations.

Much of its complexity arises from the business rules themselves. We can organise them so that they are easier to understand and maintain, but they will remain necessary for as long as the business requires them.

The way we represent these rules and the dependencies we establish between application components can introduce further difficulties.

For example, if the rules for calculating commercial discounts are scattered across user interfaces, application services and database stored procedures, changing a commercial policy may require modifications in different parts of the system.

Organising the code appropriately can help us limit the scope of these modifications.

## Organising software

In 1972, David Parnas published a [paper on the criteria for decomposing systems into modules](https://doi.org/10.1145/361598.361623), proposing that software should be organised so that each module conceals certain design decisions from the rest of the system.

His proposal to identify decisions that are likely to change and encapsulate them within modules is particularly interesting.

Some of these ideas are reflected in the object-oriented design principles that Robert C. Martin brought together and that we now know as SOLID.

Returning to our order management example, creating an order may involve applying commercial rules, storing it in a database and sending a notification to the customer.

Although these activities are part of the same process, they may evolve independently. The sales department may change the criteria for applying discounts, while the technology team may decide to replace the notification mechanism.

This is one of the issues addressed by the Single Responsibility Principle (SRP). In his [2014 article](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), Martin relates the reasons for a module to change to the people or groups whose needs it serves.

This perspective helps explain why a component may contain several operations and still have a well-defined responsibility.

## Managing variability

Suppose our application needs to calculate order discounts according to different commercial policies based on the type of customer or sales channel.

We could represent these policies through a C# interface:

```csharp
public interface IDiscountPolicy
{
    // Returns the discount amount for the order.
    decimal CalculateDiscount(Order order);
}
```

The component responsible for calculating the final order total can then use different policies without knowing their implementation details.

If we subsequently need to introduce a new policy that respects this contract, we can do so without changing the logic that calculates the final total, although we will probably need to modify the configuration or policy selection mechanism.

This is an example of the Open/Closed Principle (OCP). We have designed a component to accommodate certain extensions without modifying its implementation.

For this solution to work correctly, all policies must respect the established contract.

If one implementation returns the discount amount and another returns the price after applying the discount, both will be compatible from the perspective of the C# type system, but their behaviour will differ from what the consumer expects.

The Liskov Substitution Principle (LSP), whose foundations are developed in [Barbara Liskov and Jeannette Wing's 1994 paper](https://doi.org/10.1145/197320.197383), helps us understand why these guarantees must be preserved when substituting one implementation for another.

## Dependencies between components

Another relevant aspect of our application's design is how we establish dependencies between components that implement business rules and those that provide infrastructure services.

Consider this simplified example:

```csharp
public interface IOrderWriter
{
    void Save(Order order);
}

public sealed class OrderService
{
    private readonly IOrderWriter orderWriter;

    public OrderService(IOrderWriter orderWriter)
    {
        this.orderWriter = orderWriter;
    }

    public void PlaceOrder(Order order)
    {
        order.Confirm();
        orderWriter.Save(order);
    }
}
```

The service uses a persistence contract that we can define in the application layer itself and implement in the infrastructure layer.

The code that coordinates the operation therefore does not need to depend directly on the libraries used to access the database.

This arrangement follows the Dependency Inversion Principle (DIP). It is interesting to note that although the service uses an infrastructure component at runtime, the infrastructure code depends on the abstraction defined by the application.

Furthermore, if the service only needs to store orders, there seems little reason for its interface to include query, search or deletion operations.

We can provide other contracts to components that need these operations, avoiding unnecessary dependencies in the order creation service.

This is the problem addressed by the Interface Segregation Principle (ISP).

## The cost of abstractions

In the previous examples, we have identified needs that may justify introducing certain abstractions.

However, if our application only needs to apply a 5% discount to orders worth 100 euros or more, we could represent this rule in a much simpler way:

```csharp
public static decimal CalculateDiscount(Order order)
{
    return order.Total >= 100m ? order.Total * 0.05m : 0m;
}
```

Introducing a class hierarchy and a policy selection mechanism from the outset may make the code harder to understand without providing an advantage we can make use of.

We should also be careful when separating component responsibilities. If we distribute closely related operations that usually change together across numerous classes, understanding a particular business rule may require examining a substantial portion of the application's code.

In this context, it is interesting to relate SOLID to [YAGNI](https://martinfowler.com/bliki/Yagni.html) (*You Aren't Gonna Need It*) and evolutionary design practices.

This does not mean we should wait until we have several implementations before introducing an interface. Separating business rules from persistence technology may be justified from the beginning of development, even if we do not expect to replace the database.

We need to assess the benefits of this separation and the difficulties we would encounter if we decided to introduce it later.

Good automated tests and refactoring techniques also allow us to evolve the design more safely as we gain a better understanding of the system's needs.

## SOLID in modern software development

Programming languages and software architectures have evolved considerably over recent decades.

In C#, for example, we can use delegates to represent different behaviours without having to define a class hierarchy.

From an architectural perspective, we encounter problems similar to those addressed by SOLID when designing application modules or establishing boundaries between different layers.

Hexagonal architecture, proposed by Alistair Cockburn, is a good example of how we can organise the relationships between an application and the external systems with which it interacts.

These questions are also worth considering in AI-assisted development.

We can ask a coding agent to apply SOLID principles to the code it generates. We will still need to assess whether the abstractions it introduces address the system's needs and genuinely make it easier to maintain.

The effort required to generate the code may be small compared with the effort needed to understand and maintain it throughout the application's lifetime.

## An engineering perspective

When designing an application, I find it particularly useful to analyse which parts of the system can evolve independently, which decisions should be encapsulated and which dependencies might make changes more difficult.

SOLID provides guidance for addressing some of these questions, although the specific decisions will depend on our understanding of the business domain, the technologies involved and the system's evolving needs.

I believe much of the value of these principles still lies in their ability to help us make design decisions that facilitate software maintenance without introducing more complexity than the problem we are trying to solve requires.

## References

- David L. Parnas (1972). [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623).
- Frederick P. Brooks (1987). [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532).
- Barbara Liskov and Jeannette M. Wing (1994). [A Behavioral Notion of Subtyping](https://doi.org/10.1145/197320.197383).
- Robert C. Martin (2000). [Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf).
- Robert C. Martin (2014). [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html).
- Alistair Cockburn (2005). [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
- Martin Fowler (2015). [Yagni](https://martinfowler.com/bliki/Yagni.html).
