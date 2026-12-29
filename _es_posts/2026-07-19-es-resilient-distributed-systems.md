---
layout: post
title: "Diseñar sistemas distribuidos resilientes"
date: 2026-07-19
slug: resilient-distributed-systems
categories: [architecture, engineering]
tags: [resilience, distributed-systems, reliability, idempotency]
author: "Alberto Ruiz"
excerpt: "Cómo gestionar los fallos parciales y preservar las garantías de negocio durante la recuperación de un sistema distribuido."
image: /assets/images/posts/resilient-distributed-systems/header.webp
image_alt: "Un puente modular con un tramo desmontado para su reparación mientras un puente paralelo sigue en servicio."
published: true
---

Tiempo de lectura: 4 min

Cuando una aplicación distribuye sus responsabilidades entre diferentes procesos, la comunicación entre ellos introduce situaciones que no existen de la misma forma en una llamada local. Un componente puede seguir funcionando mientras otro no responde, y una operación puede haber terminado correctamente sin que quien la solicitó haya recibido el resultado.

En el [artículo sobre patrones de arquitectura cloud](/es/blog/2026/02/13/cloud-architecture-patterns/) analizaba varios mecanismos para gestionar estas circunstancias. Me gustaría profundizar en cómo combinarlos atendiendo al comportamiento que necesita preservar la aplicación.

## Las consecuencias de un fallo parcial

Consideremos una plataforma que permite contratar servicios de transporte de mercancías. La confirmación de una expedición requiere consultar la disponibilidad de un operador y registrar la contratación.

Si la solicitud al operador no obtiene respuesta dentro del tiempo previsto, pueden haber ocurrido diferentes cosas. Es posible que no haya recibido la solicitud, que todavía esté procesándola o que haya confirmado el transporte sin que la respuesta llegue a nuestra aplicación.

El timeout permite que el cliente deje de esperar. No demuestra que la operación remota haya dejado de ejecutarse.

Esta distinción es importante porque determina qué podemos hacer a continuación. Si solicitamos una nueva contratación sin conocer el resultado de la anterior, podríamos acabar reservando dos transportes.

Una solución consiste en proporcionar un identificador de operación que el servicio remoto utilice para reconocer nuevas solicitudes correspondientes al mismo trabajo. En otros casos tendremos que consultar el estado de la operación antes de decidir cómo continuar.

La capacidad de recuperación depende tanto de los contratos de las aplicaciones como de los mecanismos de comunicación.

## Limitar la propagación de los fallos

Una dependencia que responde lentamente puede ocupar conexiones, memoria y capacidad de ejecución de los componentes que la utilizan.

Si los usuarios continúan enviando solicitudes y los componentes no disponen de límites adecuados, un problema inicialmente localizado puede afectar a operaciones que no dependen directamente del servicio que está fallando.

Conviene establecer presupuestos de tiempo para cada operación y distribuirlos entre sus dependencias. Si una petición dispone de un máximo de dos segundos para completarse, no tendría sentido que cada una de las cinco llamadas consecutivas que realiza pudiera esperar dos segundos.

Los límites de concurrencia y las colas de capacidad acotada pueden ayudar a evitar que un volumen de trabajo superior al que podemos procesar agote los recursos del sistema.

También podemos limitar las llamadas a una dependencia que presenta fallos repetidos y comprobar periódicamente si ha recuperado su funcionamiento. Esta es la idea que aborda el patrón Circuit Breaker.

La degradación controlada debe diseñarse teniendo en cuenta las necesidades del negocio. En nuestra plataforma podría ser aceptable permitir consultas sobre expediciones existentes mientras no podemos realizar nuevas contrataciones.

## Reintentar de manera controlada

Algunos fallos de comunicación son transitorios. Un nuevo intento puede permitir que la operación se complete sin intervención del usuario.

Sin embargo, cuando muchos componentes realizan reintentos simultáneamente, pueden incrementar la carga sobre un servicio que ya dispone de poca capacidad.

La [biblioteca de arquitectura de Amazon](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) describe cómo combinar límites de tiempo, esperas crecientes y variaciones aleatorias en esas esperas para reducir este problema.

También resulta importante decidir en qué punto del sistema se realizan los reintentos. Si cada una de las capas de una aplicación realiza tres intentos sobre la capa inferior, el número de solicitudes que llegan a la última dependencia puede multiplicarse.

Debemos establecer límites atendiendo a la naturaleza de cada error y al tiempo disponible. Una operación rechazada porque sus argumentos no son válidos no debería repetirse automáticamente.

## Recuperar el estado de negocio

En las operaciones que requieren cierto tiempo puede ser conveniente conservar el estado de su tramitación de forma duradera.

La expedición podría permanecer pendiente hasta que podamos determinar el resultado de la contratación. Un proceso de recuperación podría consultar al operador utilizando el identificador de la operación y actualizar el expediente cuando obtenga una respuesta concluyente.

Si la contratación no puede realizarse, habrá que decidir si es admisible utilizar otro operador o si el usuario debe intervenir.

Estos mecanismos permiten distinguir una operación definitivamente rechazada de otra cuyo resultado todavía desconocemos. La interfaz de usuario debería reflejar esa diferencia.

No todas las situaciones pueden resolverse automáticamente. Algunas necesitarán procedimientos de conciliación o intervención humana, especialmente cuando afectan a sistemas externos que no proporcionan mecanismos suficientes para consultar el estado de sus operaciones.

## Evaluar la capacidad de recuperación

Creo que resulta útil identificar cómo se comportará una solución cuando sus dependencias no estén disponibles, respondan lentamente o devuelvan resultados ambiguos.

Podemos reproducir algunas de estas condiciones en entornos controlados y comprobar si los recursos permanecen acotados, si se conservan los datos necesarios y si la aplicación puede recuperar las operaciones pendientes.

La resiliencia no implica que todos los servicios deban continuar ofreciendo todas sus funcionalidades ante cualquier fallo. Consiste en diseñar el comportamiento que resulte aceptable bajo determinadas condiciones y disponer de mecanismos para recuperar las capacidades afectadas.

## Referencias

- Amazon Builders' Library. [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Amazon Builders' Library. [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
