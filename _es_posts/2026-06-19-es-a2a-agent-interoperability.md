---
layout: post
title: "A2A y la interoperabilidad entre agentes"
date: 2026-06-19
slug: a2a-agent-interoperability
categories: [architecture, ai]
tags: [a2a, ai-agents, interoperability, distributed-systems, ai-architecture]
author: "Alberto Ruiz"
excerpt: "La delegación de tareas entre agentes heterogéneos, su relación con MCP y las decisiones necesarias para construir sistemas de colaboración fiables."
image: /assets/images/posts/a2a-agent-interoperability/header.webp
image_alt: "Agentes de inteligencia artificial especializados que intercambian tareas, información y resultados mediante A2A."
published: true
---

Tiempo de lectura: 5 min

En el [artículo sobre MCP](/es/blog/2026/05/27/mcp-ai-integration-architecture/) analizaba cómo un protocolo común puede facilitar que diferentes aplicaciones de IA utilicen las capacidades de los sistemas de información de una organización.

Cuando una aplicación necesita colaborar con otros agentes, aparecen problemas adicionales. Puede ser necesario conocer qué tareas pueden realizar, intercambiar información durante su ejecución y recuperar los resultados de trabajos que requieren cierto tiempo.

Agent2Agent (A2A) aborda parte de estos problemas. El protocolo fue presentado por Google en abril de 2025 y pasó a ser un proyecto de la Linux Foundation en junio de ese mismo año. Tomaré como referencia su [especificación 1.0.1](https://a2a-protocol.org/v1.0.1/specification/).

## La delegación de tareas

Pensemos en una empresa que prepara propuestas para proyectos de eficiencia energética en instalaciones industriales. Un agente ayuda a determinar el alcance de cada propuesta y necesita obtener estimaciones de dos áreas especializadas: ingeniería energética y contratación de servicios externos.

Cada área podría proporcionar un agente desarrollado con tecnologías diferentes, que utilizase sus propias fuentes de información, modelos y herramientas.

El agente responsable de preparar la propuesta no necesita necesariamente conocer cómo están implementados estos componentes. Sí necesita comprender qué trabajos puede solicitarles, qué información debe proporcionar y cómo interpretar los resultados.

A2A establece mecanismos de comunicación que permiten organizar estas interacciones entre aplicaciones compatibles con el protocolo.

Una de sus piezas es la *Agent Card*, un documento que describe información sobre el agente, las capacidades que ofrece, las interfaces mediante las que puede utilizarse y los mecanismos de seguridad que declara. Esta información permite que un cliente conozca parte de las condiciones de interacción antes de enviarle una solicitud.

La descripción de una capacidad no demuestra que el agente pueda desempeñarla con la calidad que necesita la organización. Conviene distinguir el descubrimiento técnico de la evaluación y aprobación de los componentes que podrán intervenir en un proceso.

## La ejecución y el estado de una tarea

Una solicitud al agente de ingeniería puede requerir consultar documentación, analizar datos históricos y solicitar información adicional sobre la instalación.

A2A permite intercambiar mensajes y representar trabajos mediante tareas que disponen de un identificador y un estado. Según las capacidades del agente y las condiciones de la interacción, el cliente puede recibir actualizaciones durante la ejecución o consultar posteriormente el estado de una tarea.

El protocolo contempla también la posibilidad de que un agente solicite información adicional antes de continuar. En nuestro ejemplo, el agente de ingeniería podría necesitar conocer las horas de funcionamiento de determinada maquinaria para completar su análisis.

La información producida como resultado de un trabajo puede representarse mediante artefactos asociados a una tarea. Una estimación de consumo y un informe con las hipótesis utilizadas podrían formar parte de esos resultados.

Estas estructuras ayudan a gestionar interacciones que van más allá de una única solicitud y respuesta. Sin embargo, habrá que determinar qué información conserva cada participante, durante cuánto tiempo y qué sucede si se interrumpe la comunicación.

Que una tarea haya alcanzado un estado de finalización tampoco garantiza que su resultado sea correcto desde el punto de vista del negocio. La aplicación que utiliza ese resultado deberá aplicar los criterios de aceptación que correspondan.

## La relación entre A2A y MCP

En la aplicación de ingeniería energética, el agente especializado puede utilizar MCP para consultar un catálogo de equipos y acceder a las herramientas que permiten realizar determinados cálculos.

El agente responsable de preparar la propuesta puede utilizar A2A para solicitarle un análisis sin conocer directamente las herramientas que necesita para realizarlo.

Ambos protocolos pueden coexistir en una misma solución. MCP facilita la interacción de una aplicación de IA con recursos y operaciones; A2A proporciona convenciones para intercambiar mensajes y gestionar tareas entre agentes.

Esta distinción no implica que debamos utilizar A2A siempre que dos agentes colaboren. Si ambos forman parte de una aplicación y evolucionan conjuntamente, un contrato interno puede resultar suficiente. También es posible integrar un agente mediante una API convencional cuando las propiedades del protocolo no aporten una ventaja relevante.

La utilización de un estándar de comunicación adquiere especial interés cuando las aplicaciones evolucionan de forma independiente o necesitan interoperar entre diferentes plataformas y organizaciones.

## La confianza entre participantes

Una cuestión importante es determinar qué autoridad tiene un agente cuando recibe una solicitud de otro.

El agente encargado de preparar propuestas podría estar autorizado a solicitar una estimación a su interlocutor, pero no a contratar automáticamente los servicios de un proveedor.

Aunque el protocolo contemple mecanismos de autenticación y autorización, la organización debe definir las políticas que determinan qué información puede intercambiarse y qué acciones podrán ejecutarse en cada contexto.

Los resultados recibidos deben tratarse también como información procedente de otro componente, sin permitir que su contenido modifique las políticas de seguridad del agente que los utiliza.

Es necesario considerar los efectos de los fallos de comunicación. Si una solicitud se transmite nuevamente tras una interrupción, no debemos dar por supuesto que el agente la reconocerá siempre como un duplicado. La especificación admite que el envío de mensajes pueda ser idempotente, pero no exige esa garantía de forma general.

Cuando una tarea pueda producir efectos de negocio, habrá que establecer mecanismos adicionales para controlar su repetición. Una solicitud de cancelación tampoco debería interpretarse como una reversión automática de las operaciones ya realizadas.

## Una perspectiva de arquitectura distribuida

La interoperabilidad técnica es una condición que puede facilitar la construcción de sistemas compuestos por agentes especializados. La colaboración requiere además acuerdos sobre el significado de la información intercambiada, los resultados esperados y las responsabilidades de los participantes.

Creo que A2A resulta especialmente interesante cuando estos componentes pertenecen a ámbitos tecnológicos u organizativos diferentes. Nos proporciona una base común sobre la que establecer sus interacciones, manteniendo la libertad de diseñar la implementación interna de cada agente.

La decisión de distribuir esas responsabilidades seguirá dependiendo de las necesidades de la solución y de nuestra capacidad para gestionar los límites de confianza, el estado de los trabajos y la fiabilidad del proceso completo.

## Referencias

- A2A Project. [Agent2Agent Protocol Specification v1.0.1](https://a2a-protocol.org/v1.0.1/specification/).
- A2A Project. [A2A and MCP](https://a2a-protocol.org/v1.0.1/topics/a2a-and-mcp/).
- Linux Foundation (2025). [Launch of the Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents).
