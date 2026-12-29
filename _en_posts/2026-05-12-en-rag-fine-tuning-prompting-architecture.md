---
layout: post
title: "RAG, Fine-Tuning and Prompting: Architectural Criteria"
date: 2026-05-12
slug: rag-fine-tuning-prompting-architecture
categories: [architecture, ai]
tags: [rag, fine-tuning, prompt-engineering, llm, ai-architecture]
author: "Alberto Ruiz"
excerpt: "Criteria for choosing and combining instructions, information retrieval and model adaptation in enterprise AI applications."
image: /assets/images/posts/rag-fine-tuning-prompting-architecture/header.webp
image_alt: "Optical lens surrounded by a sample collection, an instruction diagram and a calibration instrument."
published: true
---

Reading time: 5 min

When designing an application based on a language model, a common question is how to make its responses appropriate for the needs of a particular organisation.

We can provide the model with instructions and examples, incorporate information from external sources or adapt the model through additional training.

These techniques, commonly known as prompting, RAG and fine-tuning, address related problems, although their architectural implications are different.

In January, in the [article on the architecture of a production RAG system](/en/blog/2026/01/07/rag-production-architecture/), I discussed some of the difficulties involved in incorporating information retrieval into an AI application. I think it is worth considering when this technique is useful and how it can be combined with other approaches.

## Instructions and task context

Consider a company that wants to incorporate artificial intelligence into its technical support service.

One of the application's functions is to classify incoming incidents and produce a summary that helps the support team deal with them.

We can provide the model with the categories used by the company, explain how to interpret them and show some examples of correctly classified incidents. We can also specify what the summary should contain.

The 2020 work by Tom Brown and his colleagues, [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165), is an important reference for understanding how certain tasks can be adapted through instructions and examples included in the inference context.

This technique does not require changing the model's parameters. We can revise the instructions as we learn more about the problem and compare their effects on a representative set of incidents.

There are some limitations. As we incorporate more rules and examples, both the amount of information sent to the model and the effort needed to maintain the instructions increase. A well-structured response does not guarantee that the classification is correct.

When the classification determines subsequent actions, the result should be validated before it is used to execute operations in the organisation's systems.

## Incorporating external information

Another function of our application may be to help technicians resolve problems by consulting documentation for installed equipment.

In this case, telling the model how it should respond is not sufficient. It needs information about the product, its version and the specific conditions of the installation.

RAG (Retrieval-Augmented Generation) incorporates information retrieved from external sources into the context used by the model to generate a response.

In their 2020 paper [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401), Patrick Lewis and his colleagues described an approach that combines knowledge stored in model parameters with a retrievable source of information.

From an architectural perspective, one advantage of information retrieval is that documentation and its updates can be maintained separately from the model's training lifecycle. We can also associate responses with the sources consulted, although we still need to verify that those sources actually support the claims made.

The application must determine which documentation each user is allowed to consult. Retrieval mechanisms must respect those restrictions before providing information to the model. Instructing it not to reveal certain data is not a sufficient access control.

In our example, it will also be important to identify the version of each manual and prevent the model from using instructions relating to a different product.

If the required data can be obtained directly through a structured query to an information system, that mechanism may be more appropriate than constructing a document index to retrieve it.

## Adapting the model

We may encounter a different situation if the model has all the information required to classify an incident but applies the organisation's categories inconsistently.

After reviewing the instructions, checking that the model understands the task and obtaining a sufficiently representative set of examples, we might consider fine-tuning.

This technique adjusts model parameters or adapter components through additional training. Its purpose may be to improve particular behaviours, such as the use of specialised terminology or the production of results that better match a task's criteria.

One example of adaptation using a smaller number of trainable parameters is LoRA, proposed by Edward J. Hu and his colleagues in [a 2021 paper](https://arxiv.org/abs/2106.09685). It allows the base model weights to remain fixed while additional low-rank matrices are trained.

Fine-tuning can incorporate information into a model, but it does not on its own provide a reliable mechanism for consulting up-to-date knowledge or identifying the document on which a response is based.

It also introduces additional engineering requirements. Training data must be prepared, the model evaluated using examples not included in its adaptation, and its version managed. If the base model subsequently changes or the company's categories are modified, we need to establish whether the adaptation remains suitable.

The availability of adaptation mechanisms depends on the provider and model selected. These dependencies should be assessed, as should the conditions governing the use of training data.

## Combining the techniques

The three approaches can be used together.

Our application might retrieve the manuals corresponding to a particular piece of equipment, provide the model with instructions on how to formulate a recommendation and use an adapted model when evidence demonstrates that it improves the required behaviour.

Alternatively, a general-purpose model with appropriate instructions and access to the necessary information sources during each operation may be sufficient.

When choosing between these alternatives, it is useful to understand why the errors we observe occur. An incorrect response may arise because the appropriate document was not retrieved, because the instruction is ambiguous or because the model does not interpret the information correctly.

Adapting the model will not necessarily resolve a document retrieval problem. Adding more documents will not on its own improve a classification task that already has all the necessary data.

For this reason, I find it particularly useful to establish a set of evaluation cases before introducing additional mechanisms. We can compare response accuracy, support from the retrieved sources, execution times and the costs of the different alternatives.

Architectural decisions can evolve according to the results of that evaluation. This allows us to concentrate our efforts on the components that demonstrably improve application behaviour.

## References

- Tom B. Brown et al. (2020). [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165).
- Patrick Lewis et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401).
- Edward J. Hu et al. (2021). [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685).
