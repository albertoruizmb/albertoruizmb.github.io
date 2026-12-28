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

Tiempo de lectura: 6 min

Un agente de inteligencia artificial puede implementar una funcionalidad, refactorizar un componente o corregir un defecto en unos minutos. Revisar la propuesta que obtenemos puede llevar bastante más tiempo, especialmente si el cambio afecta a un sistema que conocemos solo parcialmente.

Esta capacidad altera la relación entre el esfuerzo necesario para escribir código y el necesario para entenderlo. Me interesa cómo afecta este cambio a la revisión de código, una actividad en la que comprender las consecuencias de una modificación es tan importante como encontrar errores en su implementación.

## Revisar la intención del cambio

Pensemos en una aplicación que recibe pedidos a través de una API. Cuando un cliente no recibe respuesta a una solicitud de creación de un pedido, puede enviarla de nuevo sin saber si la operación anterior llegó a completarse. Supongamos que en esas circunstancias la aplicación genera pedidos duplicados y encargamos a un agente que corrija el defecto.

El agente introduce una comprobación que consulta si existe un pedido asociado al identificador de la solicitud antes de crear uno nuevo. Añade también una prueba que envía dos veces la misma solicitud y comprueba que solo se ha creado un pedido.

La propuesta parece razonable hasta que consideramos qué sucedería si ambas peticiones se procesaran simultáneamente. Si la comprobación y la escritura son operaciones separadas y no existe otro mecanismo que garantice la unicidad, las dos peticiones podrían comprobar que el pedido todavía no existe y proceder a crearlo.

La prueba que ha preparado el agente puede superar repetidamente la validación sin detectar el problema. Para identificarlo hemos tenido que entender qué propiedad de la aplicación pretendíamos preservar: una misma solicitud no debe generar más de un pedido, incluso cuando se procesa de forma concurrente.

En el [artículo sobre AI-SDLC](/es/blog/2026/10/26/ai-sdlc-software-development-lifecycle/) hablaba de la importancia de mantener la relación entre la intención, la implementación y las evidencias. La revisión de código es uno de los momentos en los que esa relación adquiere una utilidad práctica.

## El alcance también merece atención

Volvamos a la propuesta del agente. Además de introducir la comprobación, podría haber modificado el repositorio de pedidos, creado una abstracción para gestionar solicitudes repetidas y actualizado alguna dependencia.

Antes de revisar cada fichero, me parecería útil entender qué relación guarda cada uno de esos cambios con el problema que queremos resolver. Quizá el sistema ya disponga de un mecanismo para garantizar la unicidad de una operación y la nueva abstracción esté duplicando una responsabilidad que tenía asignada otro componente.

En una aplicación con persistencia relacional, por ejemplo, podríamos valorar una restricción de unicidad sobre la combinación del identificador de la empresa cliente y el de la solicitud, suponiendo que estos sean obligatorios y representen correctamente la identidad de la operación. La [documentación de PostgreSQL 17](https://www.postgresql.org/docs/17/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS) describe este tipo de restricciones. Habría que resolver también cómo responde la aplicación ante un conflicto de unicidad, de acuerdo con el comportamiento esperado por el cliente que realiza la petición.

La alternativa puede implicar una migración de base de datos. El alcance del cambio sería mayor, pero estaría justificado por la necesidad de preservar la propiedad que hemos identificado. Reducir indiscriminadamente el número de ficheros modificados no siempre mejora una solución. Lo importante es que podamos explicar por qué ha sido necesario modificar cada uno de ellos.

Las [prácticas de revisión de código de Google](https://google.github.io/eng-practices/review/reviewer/looking-for) ya contemplan el diseño, la funcionalidad, la complejidad y las pruebas como aspectos relevantes de una revisión. La posibilidad de generar cambios extensos con poco esfuerzo hace especialmente útil conservar esa perspectiva sobre el conjunto.

## Qué demuestran realmente las pruebas

Una vez que hemos identificado el problema de concurrencia, podemos volver a examinar las pruebas que acompañan a la modificación. En este caso, la ejecución secuencial de dos peticiones sigue siendo un escenario válido, pero necesitamos otro que ejercite la creación concurrente.

Podríamos preparar una prueba de integración que utilice el motor de base de datos de la aplicación, provoque el solapamiento de dos solicitudes con el mismo identificador y compruebe tanto el número de pedidos registrados como las respuestas obtenidas.

La prueba debería detectar el defecto de la implementación original en las condiciones que pretende verificar. Ejecutar simplemente dos solicitudes en paralelo no garantiza que lleguen a coincidir en el momento relevante, por lo que también tendremos que considerar cómo reproducimos esa situación.

Si el agente hubiera interpretado de manera incorrecta el comportamiento esperado, podría haber trasladado la misma interpretación al código y a las aserciones. Esa es una de las razones por las que considero importante revisar las pruebas con relación a los requisitos, sin dar por supuesto que constituyen una validación independiente porque se presentan junto a la implementación.

La ejecución satisfactoria de estas pruebas desde integración continua aporta evidencias reproducibles en un entorno conocido. Podemos utilizar esa información para tomar una decisión sobre el cambio, teniendo presente qué escenarios se han comprobado y cuáles quedan fuera de la validación.

## Revisar seguridad y mantenibilidad

El ejemplo permite observar otra dimensión de la revisión. ¿Qué ocurriría si la consulta introducida por el agente buscara un pedido por el identificador de la solicitud sin considerar qué cliente tiene derecho a acceder a él? En una aplicación que atiende a distintas empresas, una corrección de concurrencia podría introducir un problema de aislamiento de datos si no respeta los mecanismos de autorización existentes.

Es fácil concentrarse en la propiedad que ha motivado el cambio y dejar de considerar otras que el sistema ya garantizaba. Comprender cómo se inserta la modificación en la arquitectura ayuda a identificar esas relaciones y a evitar que una solución local comprometa el comportamiento de otros componentes.

Los análisis estáticos, de dependencias y las pruebas de seguridad pueden ayudarnos a detectar determinados defectos de manera reproducible. Allí donde los resultados dependen del significado de una regla de negocio o de una decisión arquitectónica, sigue siendo necesario interpretarlos en el contexto de la aplicación.

## IA como apoyo a la revisión

Un modelo puede ayudarnos a recorrer ese contexto: resumir la modificación, localizar dónde se aplica el control de acceso o sugerir un escenario de concurrencia que no habíamos considerado. Su utilidad depende de las preguntas que le planteemos y de la información y las herramientas que tenga disponibles.

Pedir a otro agente que revise la propuesta puede aportar una perspectiva adicional. Sin embargo, si ambos comparten una interpretación errónea del requisito o desconocen una restricción del sistema, el segundo podría aceptar una solución equivocada por las mismas razones que el primero.

Me parece más interesante evaluar la ayuda que proporciona a partir de las comprobaciones que permite realizar y de los riesgos que ayuda a identificar que a partir de la cantidad de comentarios que genera.

## La responsabilidad permanece

No todos los cambios requieren una revisión con la profundidad del ejemplo anterior. Una corrección de documentación tiene consecuencias muy distintas de una modificación de los controles de autorización o de una migración que pueda afectar a datos de producción.

El [informe DORA de 2025](https://dora.dev/research/2025/dora-report/) señala que los efectos de la IA dependen en buena medida de las capacidades de la organización en la que se incorpora. En un equipo capaz de generar cada vez más propuestas de cambio, merece la pena examinar también cuánto esfuerzo exige comprenderlas, qué comprobaciones pueden automatizarse y dónde resulta necesario dedicar tiempo al análisis técnico.

En nuestro ejemplo, el trabajo del agente nos ha permitido disponer rápidamente de una primera propuesta. La revisión nos ha llevado a precisar el comportamiento que esperábamos, identificar una posible condición de carrera, considerar el alcance de la solución y plantear cómo comprobar que la modificación preserva otras propiedades del sistema.

Creo que buena parte del valor de la revisión de código en la era de la IA reside ahí: en convertir la facilidad con la que podemos construir alternativas en la capacidad de decidir, con criterio y evidencias, cuáles estamos dispuestos a incorporar.
