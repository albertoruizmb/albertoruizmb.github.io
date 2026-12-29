---
layout: post
title: "Arquitectura orientada a eventos"
date: 2026-06-05
slug: event-driven-architecture
categories: [architecture, engineering]
tags: [event-driven-architecture, messaging, integration, distributed-systems, consistency]
author: "Alberto Ruiz"
excerpt: "El significado de los eventos, los límites del desacoplamiento y las garantías necesarias para integrar sistemas mediante comunicación asíncrona."
image: /assets/images/posts/event-driven-architecture/header.webp
image_alt: "Una piedra cae en el agua y genera ondas que alcanzan varios objetos flotantes independientes."
published: true
---

Tiempo de lectura: 5 min

Al integrar varios sistemas de información, podemos establecer relaciones entre ellos que permitan ejecutar operaciones de forma coordinada sin que todos necesiten conocer los detalles de sus respectivas implementaciones.

Una de las posibilidades consiste en utilizar eventos para comunicar determinados hechos que se producen durante la actividad de la organización.

La arquitectura orientada a eventos puede facilitar la incorporación de nuevas capacidades a un sistema distribuido. Su adopción introduce también algunas decisiones que afectan de forma importante al comportamiento y a la operación de la solución.

## El significado de un evento

Consideremos una compañía que gestiona una red de laboratorios de análisis de materiales. Cuando un laboratorio termina el análisis de una muestra, pueden ser necesarias varias actuaciones: actualizar el expediente del cliente, incorporar los resultados a un sistema de calidad y preparar información para la facturación.

Podríamos hacer que la aplicación del laboratorio solicitase estas operaciones a los sistemas correspondientes. Tendría que conocer los servicios que intervienen en el proceso y decidir qué hacer cuando alguno no está disponible.

Otra posibilidad consiste en publicar un evento que comunique que el análisis ha finalizado. Los sistemas interesados pueden recibir esa información y realizar las operaciones que correspondan a sus propias responsabilidades.

Es importante distinguir entre comunicar un hecho y solicitar una acción. Un evento que indica que un análisis ha finalizado tiene un significado diferente de un mensaje que solicita emitir una factura.

En el primer caso, el productor comunica algo que ha ocurrido. En el segundo, solicita a otro componente que lleve a cabo una operación. Ambos mensajes pueden transportarse de forma asíncrona, aunque representan relaciones distintas entre sus participantes.

## Los contratos y la evolución del sistema

En nuestro ejemplo, el sistema de laboratorio puede representar internamente los hechos relevantes para sus reglas de negocio mediante eventos de dominio.

No todos esos eventos deben darse a conocer fuera de la aplicación. La integración con otros sistemas requiere identificar qué información resulta útil para ellos y establecer contratos que puedan mantenerse durante su evolución.

Podríamos publicar un evento que incluya el identificador de la muestra, el del análisis realizado, la fecha de finalización y una referencia a los resultados. El sistema de calidad podría obtener información adicional cuando la necesitase, siempre que disponga de los permisos adecuados.

El contenido debe seleccionarse teniendo en cuenta las necesidades de los consumidores, la sensibilidad de los datos y las dependencias que se crean. Si únicamente comunicamos un identificador, los consumidores pueden necesitar consultar de nuevo al productor. Si incluimos toda la información del expediente, aumentaremos el volumen de datos distribuidos y las responsabilidades asociadas a su protección.

La especificación [CloudEvents](https://cloudevents.io/) proporciona una forma común de describir los metadatos de un evento. Facilita la interoperabilidad de determinados componentes de infraestructura, aunque el significado y la evolución de los datos de negocio siguen dependiendo de los contratos de cada aplicación.

## Las garantías de entrega

Un sistema de mensajería puede permitir que el laboratorio publique un evento aunque el sistema de calidad no esté disponible en ese momento.

Para aprovechar esta posibilidad, necesitamos comprender qué garantías proporciona la infraestructura. En una configuración con almacenamiento duradero y entrega al menos una vez, por ejemplo, el consumidor puede recibir varias copias del mismo evento.

Supongamos que el sistema de facturación registra un concepto facturable y se interrumpe antes de confirmar que ha procesado el mensaje. El sistema de mensajería podría volver a entregarlo.

El consumidor debe poder reconocer esa situación y evitar registrar dos veces el mismo concepto. Podemos utilizar un identificador estable del evento y conservar su procesamiento en la misma transacción que realiza la modificación local, cuando la tecnología utilizada lo permita.

Otra cuestión es la publicación del evento desde el productor. Registrar la finalización del análisis y enviar un mensaje son dos operaciones que pueden fallar de manera independiente. El patrón [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) permite conservar el mensaje pendiente junto con el cambio de negocio en una única transacción local y publicarlo posteriormente.

Estas técnicas abordan problemas diferentes. La persistencia conjunta del cambio y del mensaje no elimina la posibilidad de entregas duplicadas ni garantiza por sí sola que todos los consumidores completen su trabajo.

## El orden de los acontecimientos

En determinadas aplicaciones, el orden en que se procesan los eventos puede afectar al resultado.

Si un laboratorio rectifica un análisis después de haber comunicado su finalización, el sistema de calidad debería poder identificar qué versión de los resultados está vigente. Una entrega fuera de orden no debería restaurar una versión anterior.

Podemos utilizar información sobre la versión del análisis, establecer reglas de procesamiento para cada muestra y aprovechar las garantías de ordenación de la plataforma cuando resulten adecuadas.

No siempre será necesario establecer un orden global para todos los eventos. Las operaciones que afectan a muestras diferentes pueden ser independientes. Identificar dónde existe una dependencia temporal permite limitar las restricciones de ordenación y conservar parte de las posibilidades de procesamiento concurrente.

## La operación de los procesos distribuidos

Una consecuencia de esta organización es que los diferentes sistemas pueden conocer un hecho en momentos distintos. El laboratorio puede haber finalizado un análisis mientras que el expediente del cliente todavía aparece pendiente de actualización.

En algunos procesos esta situación será aceptable durante un intervalo determinado. En otros, tendremos que proporcionar una indicación del estado real de la tramitación o utilizar mecanismos de coordinación que preserven las garantías requeridas.

También necesitaremos conocer qué eventos se han publicado, cuáles han sido procesados y qué errores requieren intervención. Las métricas sobre retrasos y mensajes pendientes, junto con identificadores de correlación, pueden facilitar considerablemente este trabajo.

Creo que la arquitectura orientada a eventos resulta especialmente interesante cuando varios sistemas necesitan reaccionar de forma relativamente independiente a los acontecimientos del negocio. La decisión de adoptarla debería considerar tanto las posibilidades de evolución que ofrece como las garantías de consistencia, recuperación y observabilidad que necesitaremos incorporar a la solución.

## Referencias

- Microsoft. [Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven).
- Cloud Native Computing Foundation. [CloudEvents](https://cloudevents.io/).
- Chris Richardson. [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html).
