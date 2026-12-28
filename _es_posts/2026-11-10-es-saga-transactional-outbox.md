---
layout: post
title: "Saga y Transactional Outbox: consistencia en sistemas distribuidos"
date: 2026-11-10
slug: saga-transactional-outbox
categories: [engineering, architecture]
tags: [saga, transactional-outbox, distributed-systems, consistency, software-architecture]
author: "Alberto Ruiz"
excerpt: "Transacciones locales, compensaciones y publicación fiable de mensajes: garantías y límites de la consistencia entre servicios."
image: /assets/images/posts/saga-transactional-outbox/header.webp
image_alt: "Tres estaciones mecánicas conectadas por un circuito de transporte de fichas metálicas, con un depósito lateral."
published: true
---

Tiempo de lectura: 6 min

En el [artículo sobre Repository y Unit of Work](/es/blog/2026/09/15/repository-unit-of-work/) analizaba cómo podemos coordinar las modificaciones realizadas sobre los objetos del dominio y establecer los límites de una transacción.

Cuando distribuimos las responsabilidades de una aplicación entre servicios que gestionan sus propios datos, algunas operaciones de negocio dejan de poder resolverse mediante una única transacción local.

Saga y Transactional Outbox abordan dos de las dificultades que aparecen en estos sistemas: la coordinación de operaciones que afectan a varios servicios y la publicación fiable de mensajes asociados a los cambios realizados por cada uno de ellos.

## Los límites de una transacción local

Consideremos una empresa que ofrece servicios de instalación de equipamiento técnico. La contratación de una instalación requiere reservar el material necesario, asignar una franja de trabajo a un técnico y confirmar la solicitud.

Supongamos que estas responsabilidades corresponden a servicios independientes, cada uno con su propia base de datos. El servicio de inventario puede reservar el material correctamente y, sin embargo, el servicio de planificación puede no disponer de técnicos en las fechas solicitadas.

Una transacción local permite gestionar de forma atómica los cambios realizados dentro de su ámbito, pero no puede revertir las modificaciones que otro servicio ya ha confirmado.

Existen mecanismos de coordinación de transacciones distribuidas, como el protocolo de confirmación en dos fases (*two-phase commit*). Su utilización depende de las tecnologías participantes y de los requisitos de disponibilidad, duración y acoplamiento de las operaciones.

Cuando no es viable o conveniente utilizar estos mecanismos, podemos organizar el proceso mediante transacciones locales y diseñar cómo responder ante los posibles resultados de cada una.

## Saga: coordinar una operación de negocio

En 1987, Hector García-Molina y Kenneth Salem presentaron *Sagas*, una propuesta para descomponer transacciones de larga duración en otras más pequeñas que podían intercalarse con transacciones concurrentes. Si la operación no podía completarse, las modificaciones ya realizadas se trataban mediante transacciones compensatorias.

Este planteamiento se utiliza también en la arquitectura de microservicios para coordinar procesos que atraviesan los límites de varios servicios.

En nuestro ejemplo, el proceso de contratación podría comenzar registrando la solicitud como pendiente, reservar el material, asignar al técnico y, finalmente, confirmar la instalación.

Si no es posible asignar al técnico, podemos solicitar al servicio de inventario que libere la reserva y registrar el rechazo de la contratación. La liberación es una nueva operación de negocio, con sus propias reglas, que compensa el efecto de la reserva anterior.

Esta es una diferencia importante respecto al rollback de una transacción. No deberíamos restaurar el inventario a los valores que tenía antes de realizar la reserva, puesto que otras operaciones podrían haberlo modificado entretanto.

Tampoco todas las acciones admiten una compensación equivalente. Si ya se ha comunicado al cliente una fecha de instalación, cancelar la contratación no elimina el hecho de que se ha enviado esa comunicación. Será necesario valorar cómo informar al cliente y en qué momento conviene realizar determinadas acciones.

## Orquestación y coreografía

Podemos coordinar una Saga mediante un componente que conserve el estado del proceso, solicite las operaciones a los servicios participantes y determine cómo continuar según sus resultados.

Esta modalidad se conoce como orquestación. Facilita localizar las decisiones relativas a la secuencia del proceso, aunque introduce un componente adicional cuya disponibilidad y capacidad de recuperación debemos contemplar.

Otra posibilidad consiste en que los servicios publiquen eventos sobre las operaciones que han realizado y que otros servicios reaccionen ante ellos. En una coordinación mediante coreografía, el comportamiento global surge de estas interacciones sin un componente central que dirija cada paso.

Esta segunda modalidad puede resultar adecuada cuando las interacciones son relativamente sencillas. A medida que incorporamos condiciones, plazos y operaciones compensatorias, puede resultar más difícil comprender el estado del proceso a partir de comportamientos distribuidos entre varios servicios.

En ambos casos debemos poder determinar qué ha ocurrido y qué acciones quedan pendientes. Un fallo de comunicación, por ejemplo, no significa necesariamente que una operación haya fallado. Puede haber terminado correctamente sin que se haya recibido su respuesta.

## Transactional Outbox: evitar la doble escritura

Supongamos que el servicio de inventario necesita comunicar que ha reservado el material de una instalación.

Si primero confirma la reserva en su base de datos y después publica un mensaje, existe la posibilidad de que falle entre ambas operaciones. La reserva quedaría registrada, pero los demás participantes no recibirían la información necesaria para continuar.

Publicar el mensaje antes de confirmar la transacción tampoco resuelve el problema: el consumidor podría recibir una notificación sobre una reserva que finalmente no se ha realizado.

El patrón *Transactional Outbox*, descrito por Chris Richardson en el contexto de la arquitectura de microservicios, propone almacenar el mensaje que debe publicarse junto con la modificación de los datos de negocio, dentro de la misma transacción local.

Una implementación con una base de datos relacional podría registrar la reserva y añadir un mensaje a una tabla de salida (*outbox*) en la misma transacción. Otro proceso se encargaría posteriormente de publicar los mensajes pendientes en un sistema de mensajería.

Si la transacción no se confirma, tampoco queda registrado el mensaje. Si se confirma, la información necesaria para publicar el mensaje permanece disponible aunque se interrumpa la ejecución del servicio.

La garantía se refiere a la persistencia conjunta de los datos y del mensaje pendiente. La publicación efectiva depende de que el mecanismo encargado de realizarla pueda recuperarse y completar su trabajo.

## Entrega de mensajes y recuperación

El proceso de publicación puede enviar correctamente un mensaje y fallar antes de registrar que lo ha enviado. Al recuperarse, podría publicar nuevamente el mismo mensaje.

Transactional Outbox no garantiza por sí solo que el consumidor procese cada mensaje exactamente una vez.

En nuestro ejemplo, recibir dos veces una solicitud para reservar material no debería producir dos reservas. Podemos asociar un identificador estable a la operación y utilizarlo para reconocer solicitudes ya procesadas.

Cuando el consumidor modifica su propia base de datos, puede registrar el identificador procesado junto con el cambio de negocio en una misma transacción. Si la operación afecta a un sistema externo, necesitará mecanismos adicionales acordes con las garantías de ese sistema.

También habrá que considerar el orden de los mensajes, los reintentos, la detección de procesos bloqueados y la intervención necesaria cuando una compensación no pueda completarse automáticamente.

La Saga no proporciona el aislamiento de una transacción ACID global. Durante su ejecución, otros procesos pueden observar cambios intermedios. Las reservas de recursos y los estados pendientes deben formar parte del diseño del negocio para evitar operaciones incompatibles.

## El coste de distribuir la consistencia

Los patrones Saga y Transactional Outbox pueden utilizarse conjuntamente, aunque no dependen necesariamente uno del otro. Una aplicación que no utiliza Saga puede necesitar publicar eventos de integración de forma fiable después de modificar sus datos.

Como comentaba en el [artículo sobre CQRS y Event Sourcing](/es/blog/2026/10/15/cqrs-event-sourcing/), también es posible publicar eventos sin convertirlos en la fuente de verdad del estado de la aplicación.

Me parece especialmente importante valorar si las ventajas de distribuir determinados componentes justifican las dificultades adicionales de coordinación y operación. Si los requisitos del negocio permiten resolver una operación mediante una transacción local en una aplicación modular, esa solución puede ser preferible.

A lo largo de esta serie hemos examinado patrones que afectan a la organización de objetos, a los límites de una aplicación y a la consistencia entre sistemas. En todos estos ámbitos, comprender las garantías y las limitaciones de cada patrón resulta tan importante como conocer su implementación.

## Referencias

- Hector García-Molina y Kenneth Salem (1987). [Sagas](https://doi.org/10.1145/38713.38742). ACM SIGMOD.
- Chris Richardson. [Saga](https://microservices.io/patterns/data/saga.html). Microservices.io.
- Chris Richardson. [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html). Microservices.io.
- Microsoft. [Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction).
