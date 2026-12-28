---
layout: post
title: "CQRS y Event Sourcing: diferentes formas de gestionar el estado"
date: 2026-10-15
slug: cqrs-event-sourcing
categories: [engineering, architecture]
tags: [cqrs, event-sourcing, software-architecture, persistence, consistency]
author: "Alberto Ruiz"
excerpt: "Modelos de lectura y escritura, persistencia de eventos y criterios arquitectónicos para gestionar el estado y su evolución."
image: /assets/images/posts/cqrs-event-sourcing/header.webp
image_alt: "Secuencia de piezas geométricas sobre una guía que conduce a una estructura cúbica transparente ensamblada."
published: true
---

Tiempo de lectura: 6 min

En el [artículo sobre Repository y Unit of Work](/es/blog/2026/09/15/repository-unit-of-work/) analizaba las decisiones relativas a la recuperación de los objetos del dominio y la persistencia de sus modificaciones.

En ocasiones, las necesidades de consulta de una aplicación son considerablemente diferentes de las que condicionan las operaciones de modificación. También podemos encontrar sistemas en los que resulta importante conocer cómo se ha llegado a un determinado estado, además de conocer el estado actual.

CQRS y Event Sourcing ofrecen formas de abordar estas cuestiones. Aunque es habitual encontrarlos asociados, interesa comprender por separado las decisiones arquitectónicas que representan.

## CQRS: distinguir las necesidades de lectura y escritura

Bertrand Meyer formuló el principio *Command Query Separation* (CQS) en su obra sobre construcción de software orientado a objetos. Su propuesta distingue las operaciones que modifican el estado observable de un objeto de aquellas que devuelven información sin modificarlo.

CQRS (*Command Query Responsibility Segregation*), asociado al trabajo de Greg Young y descrito por Martin Fowler en 2011, lleva esta separación al diseño de los modelos utilizados para modificar y consultar información.

Pensemos en una aplicación que gestiona incidencias técnicas de una organización. Para asignar una incidencia a un equipo o darla por resuelta, necesitamos comprobar las reglas asociadas a su ciclo de vida.

Por otro lado, un responsable de operaciones puede necesitar una vista que muestre las incidencias abiertas por equipo, su antigüedad y los compromisos de servicio que están próximos a incumplirse.

El modelo que utilizamos para controlar las modificaciones de una incidencia no tiene por qué ser el más adecuado para construir esta vista.

Podemos utilizar un modelo de escritura que represente las reglas y operaciones del negocio, y un modelo de lectura que proporcione la información requerida por los consumidores de las consultas.

Ambos modelos pueden utilizar una misma base de datos. Por ejemplo, las operaciones de escritura pueden trabajar con agregados y las consultas recuperar proyecciones directamente mediante SQL. CQRS no exige disponer de dos almacenes, utilizar mensajería ni procesar los comandos de forma asíncrona.

Tampoco implica que una operación de escritura no pueda informar al consumidor de su resultado. La separación arquitectónica de responsabilidades va más allá de la convención sobre los valores devueltos por los métodos que propone CQS.

## Event Sourcing: conservar la historia del estado

En una implementación convencional, cuando una incidencia cambia de estado podemos actualizar los datos que representan su situación actual.

Si queremos conocer los cambios anteriores, podemos añadir un registro de auditoría. En este diseño, los datos que representan el estado actual pueden seguir siendo la referencia utilizada por la aplicación para realizar nuevas operaciones.

Event Sourcing propone una forma diferente de representar la persistencia. Los cambios se conservan como una secuencia de eventos a partir de la cual puede reconstruirse el estado.

En nuestro ejemplo, una incidencia podría evolucionar de la siguiente manera:

```text
IncidentReported
IncidentAssigned
IncidentResolved
IncidentReopened
```

Cada evento incluiría los datos necesarios para representar lo ocurrido. Por ejemplo, `IncidentAssigned` identificaría al equipo al que se ha asignado la incidencia. Al aplicar los eventos en su orden correspondiente podemos obtener el estado actual y, cuando conservamos la historia necesaria, reconstruir estados anteriores.

El almacenamiento de los eventos constituye la fuente de verdad del estado. Podemos conservar también representaciones derivadas, como instantáneas que permitan reconstruir una incidencia sin tener que procesar toda su historia cada vez.

Para que esta reconstrucción sea fiable, la aplicación de los eventos debe preservar su significado original. No debería depender de consultas a información externa que podría haber cambiado desde el momento en que se produjo cada evento.

## Los eventos y sus responsabilidades

En el [artículo sobre Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/) comentaba la importancia de establecer límites entre los diferentes modelos de una organización.

Un evento de dominio representa algo ocurrido que resulta relevante para el negocio. Podemos utilizarlo para coordinar comportamientos dentro de un contexto sin que su persistencia constituya necesariamente la fuente de verdad de los objetos.

Un evento de integración permite comunicar información a otros sistemas o contextos mediante un contrato que estos puedan interpretar. Sus datos y su ciclo de evolución pueden ser diferentes de los del evento utilizado internamente para reconstruir el estado.

Una aplicación puede publicar un evento de integración después de modificar una incidencia almacenada de forma convencional, sin utilizar Event Sourcing. También puede conservar eventos internos que no se publiquen fuera de su propio contexto.

Distinguir estas responsabilidades ayuda a evitar que las necesidades de integración condicionen innecesariamente la representación interna de los datos.

## Combinar CQRS y Event Sourcing

Cuando utilizamos ambos patrones, podemos reconstruir el estado necesario para procesar un comando y persistir los nuevos eventos que resulten de su ejecución.

Otros componentes pueden utilizar esos eventos para actualizar modelos de lectura especializados. En nuestro ejemplo, podríamos mantener una proyección con el número de incidencias pendientes por equipo y otra con los tiempos de resolución.

Si las proyecciones se actualizan de forma asíncrona, existirá un intervalo durante el cual una consulta puede no reflejar una modificación que ya se ha aceptado. Habrá que determinar qué operaciones admiten esa demora y cómo comunicarla a los usuarios.

La actualización de las proyecciones también requiere mecanismos de recuperación ante fallos. Si un evento se procesa más de una vez, debemos evitar que su efecto se contabilice repetidamente. El orden de procesamiento y el registro del progreso adquieren especial importancia.

Por otro lado, dos comandos pueden intentar modificar una misma incidencia a partir de una versión idéntica de su historia. Una forma habitual de detectar esta situación consiste en comprobar la versión esperada al incorporar nuevos eventos y rechazar la escritura si se han producido cambios concurrentes.

La separación entre los modelos de lectura y escritura no obliga a aceptar consistencia eventual. Esta aparece cuando sus mecanismos de actualización no proporcionan una visión inmediatamente consistente de los cambios.

## El coste de conservar y reconstruir eventos

A medida que evoluciona el software, pueden cambiar los datos que necesitamos representar en los eventos. Las aplicaciones deben seguir siendo capaces de interpretar los eventos producidos por versiones anteriores.

También es necesario diseñar la reconstrucción de las proyecciones, controlar sus tiempos de recuperación y evitar que el reprocesamiento de eventos provoque nuevamente efectos externos, como el envío de notificaciones.

La conservación de una historia detallada puede plantear dificultades relacionadas con la protección de datos personales, sus periodos de conservación y los requisitos de eliminación.

Estas cuestiones forman parte del diseño inicial de un sistema basado en Event Sourcing y no se resuelven únicamente mediante la elección de una tecnología de almacenamiento.

En una aplicación de gestión de incidencias, si únicamente necesitamos consultar su situación actual y conservar determinadas evidencias de las modificaciones realizadas, una representación convencional del estado acompañada de un registro de auditoría puede ser suficiente.

Me parece especialmente útil valorar CQRS y Event Sourcing como decisiones independientes. Podemos adoptar modelos de lectura especializados donde las consultas lo justifiquen y reservar la persistencia basada en eventos para aquellas partes del sistema en las que reconstruir la historia aporte un valor suficiente.

Ninguna de estas decisiones exige utilizar microservicios ni aplicar todos los patrones de DDD. Su conveniencia dependerá de las necesidades del negocio y de la capacidad de la organización para mantener y operar la solución resultante.

## Referencias

- Bertrand Meyer (1997). *Object-Oriented Software Construction*, segunda edición. Prentice Hall.
- Martin Fowler (2005). [Command Query Separation](https://martinfowler.com/bliki/CommandQuerySeparation.html).
- Martin Fowler (2011). [CQRS](https://martinfowler.com/bliki/CQRS.html).
- Martin Fowler (2005). [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html).
- Microsoft. [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs).
- Microsoft. [Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing).
