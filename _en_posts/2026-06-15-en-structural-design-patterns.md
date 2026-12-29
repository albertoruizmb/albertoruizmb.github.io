---
layout: post
title: "Structural Patterns: Composition and Decoupling"
date: 2026-06-15
slug: structural-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, structural-patterns, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Adapter, Facade, Decorator and Composite as tools for organizing components, managing dependencies and composing new capabilities."
image: /assets/images/posts/structural-design-patterns/header.webp
image_alt: "Modular wood and metal furniture with detachable pieces and visible joints."
published: true
---

Reading time: 5 min

The way we establish relationships between application components has a considerable influence on how the application can evolve. Sometimes a feature can be changed by replacing a component; in other cases, an apparently minor change affects numerous parts of the system.

In [the article on behavioral patterns](/en/blog/2026/05/08/behavioral-design-patterns/), I examined different ways of distributing the responsibilities associated with application operations. The structural patterns in the GoF catalog focus on how we can organize and combine classes and objects to build more complex structures.

Although some of these patterns lead to similar implementations, it is useful to understand the differences between the problems they solve.

## Adapter: compatibility between interfaces

Suppose we are developing a document management application that needs to extract text from documents in different formats.

We have a library for processing legacy documents that accepts a data stream and returns an object containing the analysis result. The application, however, uses a text extraction contract that accepts the document contents as a byte array and returns a string.

We can develop an intermediate component that converts the input into the format required by the library, invokes the appropriate operation and transforms its result.

The *Adapter* pattern allows an existing component to be used through an interface different from the one it originally provides. In this case, the application can retain a contract suited to its needs without incorporating library-specific types.

Adaptation can be more complex than converting types. If the library distinguishes between an empty document and an unsupported format, the application contract should preserve that distinction when it matters to the business.

We also need to consider what happens when the library cannot provide one of the capabilities required by the contract. Introducing an adapter does not make two components functionally equivalent.

## Facade: simplifying access to a subsystem

Adding a document to the archive may require several operations: checking its format, extracting certain metadata, storing its contents and recording the information needed to locate it.

If different components need to use this subsystem, it may be helpful to offer them a high-level operation that coordinates those activities.

The *Facade* pattern provides a simpler interface for accessing the capabilities of a subsystem. Consumers can use it without knowing how the components that perform the work are organized.

In this example, the facade can offer an operation for adding a document to the archive, hiding the details of the libraries and services involved.

This approach reduces what consumers need to know, although it does not eliminate the complexity of the internal operations. If storing the document and recording its metadata can fail independently, we need to design a suitable way to handle those situations.

A facade does not necessarily have to prevent direct access to the subsystem's components. It can provide a convenient entry point for common scenarios while leaving other interfaces available for more specific needs, provided the architectural boundaries allow it.

## Decorator: adding responsibilities through composition

Imagine that some text extraction operations require performance metrics to be recorded.

We can create a component that implements the same contract as the extractor, receives another extractor as a dependency and measures the time spent invoking its operations.

The *Decorator* pattern allows responsibilities to be added to an object by composing it with other objects that share its contract. This enables us to combine different behaviors without changing the implementation of the original component.

An interesting application of this idea can be found in the .NET libraries. The `GZipStream` class accepts another `Stream` and allows data written to it to be compressed or data read from it to be decompressed, depending on the selected mode. The resulting stream is still a `Stream`, although it does not necessarily support all the operations of the underlying stream.

This last point deserves attention. Sharing an abstraction does not imply that every implementation has the same capabilities. For example, a GZip compression stream does not support arbitrary seeking.

In our applications, we also need to consider the order of decorators. Measuring the duration of an operation that includes a cache may provide different information from measuring access to the original component alone.

When combining several responsibilities, it is worth determining the behavior we expect from the resulting composition and checking that it preserves that behavior.

## Composite: representing hierarchical structures

In a document management system, we can organize content into groups containing individual documents and other groups.

One useful operation may be to calculate the logical size of the documents contained in a group, including those at deeper levels.

The *Composite* pattern allows us to represent such structures through a common abstraction for individual and composite elements. Consumers can use the same operation whether they are working with a document or a group.

We could express this idea with the following illustrative C# snippet:

```csharp
public interface IArchiveItem
{
    long LogicalSize { get; }
}

public sealed record ArchiveDocument(long LogicalSize)
    : IArchiveItem;

public sealed record ArchiveGroup(
    IReadOnlyList<IArchiveItem> Children) : IArchiveItem
{
    public long LogicalSize =>
        Children.Sum(item => item.LogicalSize);
}
```

Each group calculates its size from the sizes of its elements. The operation can be applied recursively without the consumer having to distinguish between the two kinds of object.

The example assumes an acyclic tree structure, valid sizes and a model that does not change during the calculation. In an archive that allows the same document to be referenced from multiple groups, we would need to decide whether to count each occurrence or calculate the space occupied by unique documents.

Nor is it necessary to include operations for adding or removing elements in the common interface if they are only meaningful for groups. This decision relates to interface segregation, which I discussed in [the article on SOLID](/en/blog/2026/04/30/solid-principles-managing-software-complexity/).

## Composition and the limits of design

Adapter, Facade and Decorator can be implemented through objects that delegate operations to other components. To distinguish them, it is more useful to examine the intent of the design than to look only at the relationships between their classes.

An adapter resolves an incompatibility between interfaces. A facade makes a set of capabilities easier to access. A decorator adds responsibilities while preserving a common contract.

Composition allows us to establish these relationships without relying exclusively on inheritance. In C#, interfaces, objects and functions allow behavior to be combined in different ways. Inheritance remains a valid option when there is a specialization relationship that respects the base type's contract.

Each intermediate component, however, is another element we must understand, test and maintain. A structure with numerous layers of adaptation and delegation may make an operation difficult to trace, particularly when it introduces effects that are not apparent to the consumer.

When designing relationships between application components, I find it particularly useful to identify which dependencies should be isolated, which capabilities consumers actually need and which responsibilities can be combined without losing clarity about the resulting behavior.

## References

- Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Rob Pierry (2005). [Discover the Design Patterns You're Already Using in the .NET Framework](https://learn.microsoft.com/en-us/archive/msdn-magazine/2005/july/discovering-the-design-patterns-you-re-already-using-in-net). MSDN Magazine.
- Microsoft. [Design Patterns: Adapter and Façade](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/design-patterns-adapterfaade).
- Microsoft. [GZipStream Class (.NET 8)](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.gzipstream?view=net-8.0).
