---
layout: post
title: "Estrategias de pruebas en sistemas distribuidos"
date: 2026-07-23
slug: distributed-systems-testing-strategies
categories: [engineering, architecture]
tags: [testing, distributed-systems, contract-testing, reliability]
author: "Alberto Ruiz"
excerpt: "Cómo distribuir el esfuerzo de validación entre componentes, contratos, integraciones y procesos de negocio."
image: /assets/images/posts/distributed-systems-testing-strategies/header.webp
image_alt: "Varios módulos de pruebas de laboratorio conectados a un equipo común de medición."
published: true
---

Tiempo de lectura: 4 min

Al distribuir una aplicación entre servicios que pueden evolucionar y desplegarse de forma independiente, algunas propiedades del sistema dejan de depender de una única implementación.

Un servicio puede superar todas sus pruebas unitarias y, sin embargo, utilizar incorrectamente la interfaz de otro. También podemos comprobar que dos servicios intercambian mensajes correctamente sin haber demostrado que el proceso de negocio se recupera cuando se pierde una respuesta.

La estrategia de pruebas debería tener en cuenta estas diferencias. Me parece útil organizarla atendiendo al tipo de incertidumbre que queremos reducir en cada caso.

## Comprobar las responsabilidades locales

Consideremos una plataforma que permite a diferentes centros de formación gestionar las inscripciones a sus cursos.

El servicio de inscripciones debe comprobar determinadas reglas de elegibilidad, mientras que otro servicio administra las plazas disponibles y un tercero gestiona los cobros.

Podemos verificar buena parte de las reglas de elegibilidad mediante pruebas que no requieren ejecutar los otros servicios. Si una regla establece que solo pueden inscribirse las personas que han completado una formación previa, será relativamente sencillo comprobar las combinaciones relevantes de entradas.

Estas pruebas suelen proporcionar información rápida y permiten localizar los errores con facilidad. Sin embargo, no demuestran que los datos que la aplicación recibe de otro sistema representen correctamente las condiciones utilizadas en las pruebas.

En ocasiones resulta interesante probar un servicio completo a través de su interfaz pública, sustituyendo algunas de sus dependencias externas. Así podemos comprobar la coordinación de sus componentes sin desplegar toda la solución.

Conviene distinguir qué elementos reales y qué sustitutos intervienen en cada prueba. Un doble de una base de datos puede proporcionar un resultado conocido, pero no reproduce necesariamente el aislamiento de las transacciones o las restricciones que aplicará el sistema real.

## Las integraciones y sus contratos

Cuando una aplicación utiliza una base de datos, un sistema de mensajería o una API externa, necesitamos verificar las características de la interacción que resultan relevantes.

En nuestro ejemplo, el servicio de plazas debe impedir que dos inscripciones concurrentes ocupen la última plaza disponible. Una prueba realizada exclusivamente con una colección en memoria probablemente no permita comprobar las garantías del mecanismo de persistencia utilizado en producción.

También debemos verificar que los consumidores y proveedores de una API comparten una interpretación de su contrato. En [el artículo sobre evolución de APIs](/es/blog/2026/05/16/api-design-and-evolution/) comentaba cómo un cambio en el significado de una respuesta puede producir incompatibilidades sin alterar su estructura.

Las pruebas de contrato orientadas al consumidor permiten formalizar algunas de las expectativas de quienes utilizan una interfaz y comprobar que el proveedor las satisface. Pueden reducir la necesidad de desplegar simultáneamente todos los servicios para detectar cambios incompatibles.

Su alcance dependerá de las expectativas representadas. Comprobar la existencia de un campo en una respuesta no garantiza que el proveedor calcule correctamente su valor. Para determinadas propiedades habrá que utilizar datos representativos y pruebas de comportamiento.

## Los procesos que atraviesan varios servicios

Supongamos que una inscripción requiere reservar una plaza, completar el cobro y registrar la confirmación.

Una prueba de extremo a extremo puede ayudarnos a comprobar que estos pasos se coordinan correctamente utilizando los componentes que hemos decidido incluir en el entorno de pruebas.

No sería razonable, sin embargo, reproducir de esta forma todas las combinaciones posibles de las reglas de elegibilidad. El coste de preparar los datos, desplegar las dependencias y diagnosticar los fallos sería considerable.

Es preferible seleccionar los procesos y escenarios cuya validación requiere realmente observar el comportamiento del conjunto.

Toby Clemson analiza estas cuestiones en su trabajo de 2014 sobre [estrategias de pruebas en microservicios](https://martinfowler.com/articles/microservice-testing/). La combinación de pruebas unitarias, de integración, de componentes, de contrato y de extremo a extremo permite obtener diferentes niveles de confianza.

## Comprobar los fallos y la recuperación

Las pruebas de una aplicación distribuida deberían considerar también situaciones en las que las operaciones no se completan según el camino previsto.

Si el sistema de cobros confirma un pago, pero el servicio de inscripciones no recibe su respuesta, tendremos que comprobar cómo se recupera el proceso. La repetición de una solicitud no debería provocar un segundo cobro.

Podemos simular la pérdida de una respuesta, detener un componente durante una operación o introducir retrasos controlados. La validez de estas pruebas dependerá de que las condiciones reproducidas correspondan a fallos que puedan producirse en la arquitectura.

En este ejemplo, convendría observar tanto el estado final de la inscripción como las operaciones registradas en el sistema de cobros. Una respuesta satisfactoria en la interfaz no demuestra por sí sola que se hayan conservado todas las garantías del proceso.

## Gestionar la confianza en cada cambio

Las pruebas rápidas deberían proporcionar información frecuente durante el desarrollo. Las que requieren entornos más complejos pueden realizarse en fases posteriores de la integración o antes de determinados despliegues.

La distribución del esfuerzo no tiene por qué seguir unas proporciones universales. Dependerá de la naturaleza de los servicios, sus contratos y las consecuencias de los fallos.

Creo que una estrategia adecuada permite explicar qué garantías hemos comprobado, bajo qué condiciones y qué cuestiones siguen pendientes. Esta información resulta más útil para tomar decisiones sobre el software que el número total de pruebas ejecutadas.

## Referencias

- Toby Clemson (2014). [Testing Strategies in a Microservice Architecture](https://martinfowler.com/articles/microservice-testing/).
- Toby Clemson (2014). [Contract Testing](https://martinfowler.com/articles/microservice-testing/testing-contract-introduction.html).
