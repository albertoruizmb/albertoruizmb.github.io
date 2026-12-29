---
layout: post
title: "Los atributos de calidad como punto de partida de la arquitectura"
date: 2026-04-03
slug: quality-attributes-software-architecture
categories: [architecture]
tags: [software-architecture, quality-attributes, architecture-decisions, atam]
author: "Alberto Ruiz"
excerpt: "Cómo traducir las necesidades del negocio en escenarios de calidad medibles y decisiones arquitectónicas que puedan evaluarse."
image: /assets/images/posts/quality-attributes-software-architecture/header.webp
image_alt: "Maqueta de un edificio en un túnel de viento con instrumentos de medición y líneas de flujo visibles."
published: true
---

Tiempo de lectura: 5 min

Al definir la arquitectura de una solución, suele resultar más sencillo comenzar a hablar de sus componentes que de las condiciones que debe satisfacer el sistema. Podemos discutir si conviene utilizar una base de datos relacional, una plataforma de mensajería o una determinada arquitectura de aplicaciones sin haber identificado todavía qué necesidades justificarían esas decisiones.

Los requisitos funcionales nos permiten comprender qué debe hacer el sistema. Para determinar cómo organizarlo, necesitamos conocer también las condiciones en las que deberá realizar esas funciones, las garantías que debe proporcionar y las dificultades que podríamos encontrar durante su evolución.

Estas cuestiones están estrechamente relacionadas con los atributos de calidad de la arquitectura.

## De los objetivos del negocio a los requisitos de calidad

Pensemos en una plataforma que permite a distintas empresas reservar espacios de almacenamiento en una red de instalaciones logísticas.

Desde el punto de vista funcional, el sistema debe permitir consultar la capacidad disponible, realizar reservas y gestionar cancelaciones. Sin embargo, la arquitectura que resulte adecuada dependerá de circunstancias que no quedan recogidas en esa descripción.

Si las instalaciones se encuentran en diferentes países y las reservas se realizan durante todo el día, será necesario considerar las consecuencias de una interrupción del servicio. Si varias empresas pueden intentar reservar simultáneamente el último espacio disponible, necesitaremos preservar determinadas garantías de consistencia. Si las condiciones de contratación varían con frecuencia, convendrá facilitar la modificación de las reglas comerciales.

Es posible que una misma necesidad de negocio tenga implicaciones sobre varios atributos de calidad. La capacidad de atender una campaña comercial, por ejemplo, puede depender tanto del rendimiento bajo carga como de la disponibilidad de los servicios de los que depende la aplicación.

Expresiones como «la plataforma debe ser escalable» o «el sistema debe ser seguro» indican aspectos que debemos tener en cuenta, pero proporcionan poca información para evaluar una propuesta arquitectónica.

## Escenarios que podemos evaluar

El Software Engineering Institute (SEI) de Carnegie Mellon University ha desarrollado diferentes métodos para identificar y analizar los atributos de calidad que condicionan la arquitectura de un sistema.

Una de las aportaciones que me parecen especialmente útiles es la utilización de escenarios. Un escenario describe una situación concreta, las condiciones en las que se produce, la parte del sistema afectada y el comportamiento que esperamos observar.

En nuestra plataforma logística podríamos plantear el siguiente escenario de rendimiento, utilizando valores ilustrativos:

- Durante el horario de mayor actividad, los clientes generan 200 solicitudes de consulta por segundo durante 15 minutos.
- El servicio de consulta responde correctamente al menos al 99,9 % de las solicitudes y el percentil 95 de latencia de las respuestas correctas no supera los 300 milisegundos.

La medida de latencia expresa que al menos el 95 % de las respuestas correctas debe completarse dentro del tiempo establecido. Al considerar también la tasa de éxito evitamos que una aplicación que responde rápidamente con errores parezca satisfacer el requisito.

Para evaluar la disponibilidad podríamos considerar la pérdida de una instancia de aplicación durante ese mismo periodo y establecer el tiempo máximo durante el que se admite una degradación del servicio. Para la modificabilidad, podríamos analizar el esfuerzo necesario para introducir una nueva política comercial sin alterar las reglas de otras instalaciones.

Los valores concretos deberían acordarse con las personas responsables del servicio. No tendría sentido establecer un objetivo de latencia de 300 milisegundos si los usuarios no perciben una mejora relevante respecto a uno de 500 y alcanzarlo supone un coste considerable.

## Decisiones y compromisos

Una vez identificados los escenarios relevantes, podemos valorar diferentes decisiones arquitectónicas.

Si la carga de las consultas es elevada, podríamos mantener una representación de la disponibilidad en una caché. Esta solución puede reducir la carga sobre la base de datos y mejorar los tiempos de respuesta. Sin embargo, introduce la necesidad de gestionar la actualización de la información.

La consulta podría admitir cierto retraso respecto al estado real de las instalaciones, siempre que el sistema lo comunique adecuadamente y la operación de reserva vuelva a comprobar la disponibilidad de forma transaccional. En ese caso, los requisitos de consistencia de ambas operaciones serían diferentes.

Otra posibilidad sería utilizar varias instancias de aplicación detrás de un balanceador. Además de permitir un mayor volumen de solicitudes, esta organización puede ayudar a mantener el servicio ante determinados fallos. Para ello, habrá que evitar dependencias de estado local que dificulten la sustitución de una instancia y analizar los fallos de los componentes compartidos.

Cada una de estas decisiones tiene consecuencias sobre otros aspectos del sistema. La replicación puede incrementar el coste de infraestructura; la caché añade dificultades de diagnóstico; determinados controles de seguridad pueden afectar a la latencia.

El análisis resulta más útil cuando hacemos visibles estas relaciones y valoramos su importancia en el contexto de la solución.

## La evaluación de la arquitectura

En el año 2000, Rick Kazman, Mark Klein y Paul Clements publicaron el informe [ATAM: Method for Architecture Evaluation](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), en el que presentan el Architecture Tradeoff Analysis Method.

ATAM proporciona un procedimiento estructurado para analizar cómo las decisiones arquitectónicas afectan a los atributos de calidad, identificar riesgos y estudiar compromisos entre objetivos que pueden entrar en conflicto.

El SEI desarrolló también los [Quality Attribute Workshops](https://sei.cmu.edu/library/quality-attribute-workshop-collection/), orientados a identificar y priorizar los escenarios de calidad con los diferentes participantes de un proyecto, incluso antes de disponer de una arquitectura definida.

No siempre será necesario realizar una evaluación formal utilizando estos métodos. En una aplicación de alcance reducido, una sesión de trabajo con los responsables del negocio y el equipo técnico puede ser suficiente para identificar los principales escenarios, examinar alternativas y acordar qué cuestiones requieren una prueba de concepto.

Conviene conservar las razones que justifican las decisiones y las condiciones bajo las que resultan válidas. De esta forma podremos revisarlas cuando cambien las necesidades del negocio o dispongamos de información que no teníamos durante el diseño.

## Del diseño a la operación

Los escenarios de calidad pueden servir también como referencia para las pruebas de carga, los ejercicios de recuperación ante fallos y los objetivos de servicio que utilizamos durante la operación.

En el ejemplo de la plataforma logística, será necesario que las pruebas reproduzcan unas condiciones de carga representativas, incluyendo los tiempos de respuesta de las dependencias externas. Los resultados obtenidos en un entorno de desarrollo no demostrarán por sí solos que el sistema vaya a cumplir sus objetivos en producción.

También habrá que disponer de mecanismos de observación que permitan conocer cómo se comporta realmente la aplicación. La arquitectura puede incorporar desde el principio las capacidades necesarias para obtener esa información.

Creo que una de las aportaciones más importantes de los atributos de calidad es precisamente esta continuidad entre las necesidades del negocio, las decisiones de diseño y el comportamiento del sistema en producción. Nos permite evaluar la idoneidad de una arquitectura a partir de las condiciones que debe satisfacer y revisar nuestras decisiones cuando esas condiciones cambian.

## Referencias

- Rick Kazman, Mark Klein y Paul Clements (2000). [ATAM: Method for Architecture Evaluation](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/). Software Engineering Institute.
- Software Engineering Institute. [Quality Attribute Workshop Collection](https://sei.cmu.edu/library/quality-attribute-workshop-collection/).
