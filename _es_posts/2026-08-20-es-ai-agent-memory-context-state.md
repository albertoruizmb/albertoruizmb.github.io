---
layout: post
title: "Memoria, contexto y estado en los agentes de IA"
date: 2026-08-20
slug: ai-agent-memory-context-state
categories: [architecture, ai]
tags: [ai-agents, memory, context, state, persistence]
author: "Alberto Ruiz"
excerpt: "Responsabilidades diferenciadas para gestionar la información y recuperar las operaciones de un agente."
image: /assets/images/posts/ai-agent-memory-context-state/header.webp
image_alt: "Cajón de archivo, bocetos de trabajo y marcador de posición mecánico sobre un escritorio de madera."
published: true
---

Tiempo de lectura: 4 min

En una aplicación basada en un modelo de lenguaje, la capacidad de mantener una conversación durante varias interacciones puede dar la impresión de que el modelo conserva por sí mismo la información que ha recibido.

En realidad, buena parte de esa continuidad depende de los mecanismos que la aplicación utiliza para seleccionar y proporcionar información durante cada inferencia. Cuando incorporamos herramientas y operaciones que pueden prolongarse en el tiempo, también necesitamos gestionar el estado de su ejecución.

Conviene distinguir estas responsabilidades al diseñar un sistema agéntico.

## El contexto de una inferencia

Pensemos en un asistente que ayuda a gestionar solicitudes de mantenimiento de edificios. El usuario describe una avería y el asistente consulta información sobre la instalación, solicita algunos datos adicionales y prepara una propuesta de intervención.

En cada llamada al modelo, la aplicación puede proporcionar instrucciones, mensajes anteriores, resultados de herramientas y documentación relacionada con la solicitud.

Esta información forma parte del contexto que utiliza el modelo para generar su siguiente respuesta. Su composición puede variar entre llamadas y está condicionada por las capacidades del modelo y por el coste de procesar la información.

No siempre conviene incorporar el historial completo. Una conversación extensa puede contener datos que ya no resultan relevantes o información que se ha corregido posteriormente.

La selección de contexto debería preservar las condiciones necesarias para realizar la tarea. Si un resumen omite que el usuario ha rechazado una determinada intervención, la aplicación podría generar una propuesta que vuelva a incluirla.

## La información que interesa conservar

Algunas interacciones proporcionan información que puede resultar útil en ocasiones posteriores. Un técnico puede indicar, por ejemplo, que una instalación solo permite realizar determinadas operaciones durante unas franjas horarias.

Podemos conservar esta información y recuperarla cuando el asistente vuelva a trabajar con esa instalación.

En su trabajo de 2023 sobre [MemGPT](https://arxiv.org/abs/2310.08560), Charles Packer y sus colaboradores exploran mecanismos de gestión de memoria que permiten utilizar información más allá de la ventana de contexto del modelo.

Desde una perspectiva arquitectónica, resulta importante decidir qué información se conserva, cómo se relaciona con las entidades del negocio y cuándo puede utilizarse.

Una preferencia indicada por el usuario tiene unas características diferentes de una restricción de acceso que figura en el sistema de mantenimiento. Si ambas fuentes discrepan, la aplicación debe identificar cuál tiene autoridad para establecer la condición aplicable.

También necesitamos gestionar la caducidad y corrección de la información. Conservar durante mucho tiempo una condición que ha dejado de estar vigente puede generar resultados peores que no conservarla.

Los mecanismos de recuperación deben respetar los permisos y la separación de información entre usuarios y organizaciones. Un índice compartido no debería permitir que una aplicación incorpore al contexto datos que su usuario no está autorizado a consultar.

## El estado de ejecución

Supongamos que el asistente ha preparado la intervención y solicita su aprobación al responsable de la instalación.

La aplicación deberá conservar información sobre el estado de la solicitud, los datos utilizados para prepararla y la decisión que está pendiente. Puede resultar necesario recuperar ese estado después de que se haya interrumpido la ejecución del agente.

Este problema no debería resolverse exclusivamente mediante el historial de la conversación.

Podemos mantener una representación estructurada de la tarea, sus transiciones y las operaciones realizadas. Algunos frameworks agénticos ofrecen mecanismos de persistencia del estado mediante checkpoints, como los descritos en el [proyecto LangGraph](https://github.com/langchain-ai/langgraph/tree/main/libs/checkpoint).

Estos mecanismos pueden facilitar la recuperación de una ejecución. Sin embargo, recuperar el estado del agente no implica que podamos repetir sin consecuencias todas las operaciones que realizó anteriormente.

Si la aplicación solicitó la creación de una orden de trabajo, pero no recibió la respuesta, será necesario comprobar el resultado de esa operación antes de volver a solicitarla.

Conviene utilizar identificadores de operación y conservar la información necesaria para conciliar los cambios realizados en los sistemas externos.

## Diferenciar las fuentes de verdad

En nuestro ejemplo, el sistema de mantenimiento debería seguir siendo la referencia para conocer las órdenes de trabajo registradas. El estado del agente representa el progreso de su tarea, mientras que su memoria puede contener información útil para preparar futuras intervenciones.

Aunque parte de estos datos se almacenen mediante una misma tecnología, sus responsabilidades y requisitos de conservación son diferentes.

Podemos reconstruir el contexto de una inferencia a partir de varias fuentes, incorporando la información pertinente según el estado actual de la tarea y las restricciones aplicables.

Creo que esta separación facilita considerablemente el diseño de los agentes que intervienen en procesos empresariales. Permite controlar qué información condiciona su comportamiento, qué decisiones se han confirmado y cómo recuperar una ejecución sin depender de que un modelo reconstruya correctamente todo lo ocurrido.

## Referencias

- Charles Packer et al. (2023). [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).
- LangGraph. [Checkpoint persistence](https://github.com/langchain-ai/langgraph/tree/main/libs/checkpoint).
