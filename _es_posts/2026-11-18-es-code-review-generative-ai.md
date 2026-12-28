---
layout: post
title: "Revisión de código en la era de la IA generativa"
date: 2026-11-18
slug: code-review-generative-ai
categories: [engineering, ai]
tags: [code-review, generative-ai, software-engineering, testing, quality]
author: "Alberto Ruiz"
excerpt: "La capacidad de generar cambios rápidamente hace necesario revisar con mayor atención su intención, alcance, comportamiento y evidencias de calidad."
image: /assets/images/posts/code-review-generative-ai/header.webp
image_alt: "Una vista radiográfica de un mecanismo metálico revela una grieta en una pieza interior."
published: true
---

Tiempo de lectura: 4 min

La inteligencia artificial generativa permite producir modificaciones de software con un esfuerzo relativamente pequeño. Un desarrollador puede encargar a un agente la implementación de una funcionalidad, la refactorización de un componente o la corrección de un defecto y obtener en poco tiempo una propuesta de cambio.

Esta capacidad altera la relación entre el esfuerzo necesario para escribir código y el necesario para entenderlo. La revisión puede convertirse en una parte cada vez más relevante del trabajo de ingeniería.

## Revisar la intención del cambio

Una revisión eficaz empieza antes de examinar las líneas modificadas. El revisor necesita entender qué problema se quiere resolver, qué comportamiento se espera y qué restricciones debe respetar la solución.

En el [artículo sobre AI-SDLC](/es/blog/2026/10/26/ai-sdlc-software-development-lifecycle/) explicaba la importancia de mantener la relación entre intención, implementación y evidencias. La revisión constituye uno de los momentos en los que esa relación debe comprobarse.

Supongamos que un agente recibe el encargo de corregir un error al procesar una solicitud de pedido repetida. Puede añadir una comprobación que evite duplicar pedidos en una ejecución concreta. Pero si esa comprobación no es atómica respecto a la escritura, dos solicitudes concurrentes pueden seguir produciendo duplicados.

La modificación puede parecer correcta en una lectura superficial y superar las pruebas de ejecución secuencial. El revisor debe contrastar la solución con la propiedad que se pretende preservar, no solo con el síntoma descrito inicialmente.

## El alcance también merece atención

Los agentes pueden realizar cambios en varios componentes para resolver una tarea. Esta capacidad resulta útil cuando la modificación exige coordinación, aunque también facilita introducir cambios que no guardan una relación clara con el objetivo.

Una corrección funcional puede acabar acompañada de una nueva abstracción, una actualización de dependencias y una reorganización de pruebas. Cada una de esas decisiones puede tener consecuencias que exceden el alcance solicitado.

Conviene revisar primero el conjunto de archivos y distinguir qué modificaciones son necesarias. Una propuesta pequeña y coherente facilita comprender el impacto y localizar las causas de una regresión.

Las [prácticas de revisión de código publicadas por Google](https://google.github.io/eng-practices/review/reviewer/looking-for) proporcionan criterios que siguen siendo pertinentes: diseño, funcionalidad, complejidad, pruebas y documentación. La intervención de un agente no elimina ninguno de ellos.

## Qué demuestran realmente las pruebas

Una propuesta de cambio puede incluir pruebas generadas por el mismo agente que ha construido la implementación. Su presencia es positiva, pero no garantiza una validación independiente.

Si el agente interpreta incorrectamente una regla de negocio, puede expresar esa misma interpretación en las aserciones. También puede sustituir una prueba que detectaba un defecto por otra que simplemente confirma el nuevo comportamiento.

Por ello, el revisor necesita comprobar el significado de los casos de prueba y su relación con los requisitos. Las pruebas deben considerar límites, errores, concurrencia o permisos cuando esas propiedades sean relevantes.

Es importante distinguir entre que un cambio incluya pruebas y que estas se hayan ejecutado correctamente en condiciones representativas. El resultado de una comprobación realizada por el sistema de integración continua aporta una evidencia diferente de la afirmación del agente de que el código debería funcionar.

## Revisar seguridad y mantenibilidad

Los modelos pueden sugerir soluciones que funcionen en escenarios habituales y que introduzcan problemas menos evidentes. Una consulta que no aplica una restricción de acceso, una captura de excepciones demasiado amplia o un registro que incluye datos sensibles pueden pasar inadvertidos en una revisión centrada exclusivamente en la funcionalidad.

También merece atención el coste de mantenimiento. El agente puede resolver un problema local creando mecanismos que duplican capacidades existentes o contradicen decisiones arquitectónicas del proyecto.

La pregunta no debería limitarse a si el código funciona, sino incluir cómo encaja en el sistema y qué responsabilidades asume.

Los análisis estáticos, las comprobaciones de dependencias y las pruebas de seguridad ayudan a detectar determinados defectos de manera reproducible. Sus resultados complementan la revisión técnica, pero no permiten concluir que el cambio carezca de riesgos.

## IA como apoyo a la revisión

Un modelo puede ayudar a resumir una modificación, localizar posibles inconsistencias o identificar aspectos que merecen una comprobación adicional. Incluso puede proporcionar una segunda perspectiva cuando el agente implementador ha seguido una interpretación demasiado estrecha del problema.

Sin embargo, utilizar otro modelo no equivale automáticamente a realizar una revisión independiente. Ambos pueden compartir supuestos incorrectos o carecer de información relevante.

Las observaciones de una revisión automatizada deben contrastarse con el código, las especificaciones y las evidencias disponibles. Su utilidad depende de la calidad del análisis, no de la cantidad de comentarios que produzca.

El [informe DORA de 2025](https://dora.dev/research/2025/dora-report/) sitúa la IA en el contexto de las capacidades organizativas existentes. Acelerar la generación de cambios sin mejorar la capacidad de revisarlos puede trasladar la limitación a otra parte del flujo.

## La responsabilidad permanece

El origen del código no cambia las consecuencias de incorporarlo a un sistema. Quien acepta una modificación necesita comprender razonablemente su alcance y disponer de evidencias proporcionales a su riesgo.

No todas las revisiones requieren el mismo esfuerzo. Un cambio de documentación, una modificación de autorización y una migración de datos presentan consecuencias muy diferentes.

Creo que la evolución de la revisión de código debería orientarse precisamente hacia esa proporcionalidad: automatizar las comprobaciones reproducibles y dedicar el criterio técnico a las decisiones, los comportamientos y los riesgos que requieren comprensión.

La IA puede hacer más fácil construir software. Una buena práctica de ingeniería debe conseguir que también sea posible confiar en los cambios que aceptamos.
