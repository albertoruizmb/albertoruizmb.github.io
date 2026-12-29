---
layout: post
title: "Integración y entrega continuas: construir confianza en cada cambio"
date: 2026-09-30
slug: continuous-integration-delivery-building-confidence
categories: [engineering, architecture]
tags: [ci-cd, devops, software-delivery, software-engineering]
author: "Alberto Ruiz"
excerpt: "La integración y entrega continuas desde la perspectiva de la arquitectura, la trazabilidad y la gestión del riesgo de los cambios."
image: /assets/images/posts/continuous-integration-delivery-building-confidence/header.webp
image_alt: "Tren que recorre una red de vías y desvíos con una sucesión de señales verdes al amanecer."
published: true
---

Tiempo de lectura: 6 min

En el [artículo sobre Test-Driven Development](/es/blog/2026/08/31/test-driven-development-tests-as-design-tool/) reflexionaba acerca de cómo las pruebas automatizadas pueden orientar el diseño del software y facilitar su evolución.

Cuando diferentes profesionales trabajan simultáneamente sobre una aplicación, necesitamos considerar también cómo integrar sus cambios, comprobar el funcionamiento del conjunto y trasladar las nuevas versiones a los entornos de producción.

La integración y entrega continuas proporcionan algunas de las prácticas de ingeniería más interesantes para abordar estas cuestiones.

Aunque habitualmente las asociamos con la automatización de los procesos de desarrollo y despliegue, su adopción tiene también importantes implicaciones desde el punto de vista de la arquitectura del software.

## La integración como actividad cotidiana

Cuando varios desarrolladores trabajan durante periodos prolongados en ramas independientes, pueden tomar decisiones de diseño que resulten difíciles de conciliar posteriormente.

Aunque las herramientas de control de versiones nos ayudan a resolver los conflictos que aparecen al combinar sus modificaciones, no siempre permiten detectar las incompatibilidades que pueden producirse en el comportamiento de la aplicación.

La integración continua (*Continuous Integration*, CI) propone incorporar frecuentemente los cambios a una línea de desarrollo compartida y comprobar mediante procesos automatizados que el software resultante puede construirse y funciona conforme a las pruebas disponibles.

Una de las ventajas de trabajar con cambios pequeños es que, cuando aparece un problema, disponemos de un conjunto relativamente reducido de modificaciones que examinar.

También podemos identificar antes las dependencias entre los trabajos que realizan diferentes miembros del equipo.

Disponer de un sistema que ejecuta automáticamente las pruebas de cada rama constituye una práctica útil. Sin embargo, si estas ramas permanecen separadas durante semanas, seguiremos teniendo que afrontar buena parte de los problemas asociados a la integración tardía.

La organización del trabajo y la capacidad de incorporar cambios parciales sin comprometer el funcionamiento de la aplicación adquieren, por tanto, especial importancia.

## Del código al software desplegable

En 2010, Jez Humble y David Farley publicaron *Continuous Delivery*, una obra que desarrolla los fundamentos de un proceso de entrega orientado a mantener el software en condiciones de ser desplegado.

La entrega continua (*Continuous Delivery*) pretende que podamos llevar una versión validada del software a producción cuando la organización lo considere oportuno.

Conviene distinguirla del despliegue continuo (*Continuous Deployment*), donde los cambios que superan las comprobaciones establecidas se despliegan automáticamente en producción.

En ambos casos, podemos organizar las comprobaciones mediante un *deployment pipeline*.

Las primeras etapas suelen proporcionar información rápida sobre posibles errores de compilación o incumplimientos de las reglas que verifican las pruebas unitarias. Otras etapas pueden incorporar pruebas de integración, análisis de seguridad o comprobaciones de rendimiento.

La elección de estas pruebas y el momento en que se ejecutan dependerán de las características del sistema y del coste que tendría introducir determinados defectos en producción.

En una aplicación financiera, por ejemplo, puede estar justificado incorporar comprobaciones adicionales y autorizaciones específicas para determinados cambios.

La automatización de la entrega no impide mantener estos controles. Puede ayudarnos a establecer de manera consistente qué comprobaciones deben realizarse y conservar evidencias de sus resultados.

## La confianza en los artefactos

Un aspecto que considero especialmente relevante es la relación entre el código que hemos revisado, el software que hemos probado y la versión que finalmente desplegamos.

Si construimos de nuevo una aplicación para cada entorno utilizando dependencias cuyas versiones pueden cambiar, podemos terminar desplegando un artefacto diferente del que hemos validado previamente.

Cuando la tecnología utilizada lo permite, resulta conveniente generar un artefacto identificable y promoverlo a través de los diferentes entornos, manteniendo separada la configuración específica de cada uno de ellos.

Esto facilita determinar qué versión está ejecutándose y relacionarla con las modificaciones del código fuente y los resultados de las pruebas.

La fijación de las versiones de las dependencias, el control de los entornos de construcción y la conservación de los artefactos contribuyen también a mejorar la reproducibilidad del proceso.

Desde el punto de vista de la seguridad, interesa disponer de información sobre los componentes utilizados y el origen de los artefactos, así como establecer mecanismos que permitan verificar su integridad antes del despliegue.

Estas prácticas adquieren especial importancia cuando diferentes equipos desarrollan y operan aplicaciones utilizando servicios comunes de construcción y distribución de software.

## Diseñar para facilitar la entrega

Pensemos en una plataforma de facturación que inicialmente trabaja únicamente en euros y necesita incorporar la posibilidad de emitir facturas en otras divisas.

El modelo de datos original almacena los importes sin identificar su divisa. Además, existen otras aplicaciones que consultan esta información e interpretan sus valores como importes expresados en euros.

Podríamos abordar el cambio modificando simultáneamente el modelo de datos, la lógica de facturación y todas las aplicaciones consumidoras.

Esta solución requeriría coordinar su despliegue y podría dificultar la recuperación si apareciesen problemas durante la puesta en producción.

Otra posibilidad sería distribuir las modificaciones en varias entregas.

Podríamos comenzar ampliando el modelo de datos para incorporar la divisa, preservando la compatibilidad con las aplicaciones existentes. Posteriormente, asignaríamos el valor correspondiente a los registros históricos y adaptaríamos las aplicaciones consumidoras para interpretar correctamente esta información.

Una vez comprobado que los sistemas afectados pueden gestionar las diferentes divisas, podríamos habilitar la nueva funcionalidad y, cuando ya no fuese necesario, retirar los mecanismos de compatibilidad anteriores.

Esta forma de evolucionar el software responde a un patrón conocido como [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html), también denominado *Expand and Contract*.

La posibilidad de realizar estos cambios de forma incremental depende de las relaciones existentes entre las aplicaciones, de los contratos de integración y de las características de los sistemas de persistencia.

Encontramos aquí una relación con algunas de las cuestiones que abordábamos en los artículos sobre [SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) y [Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/).

La forma en que establecemos los límites y las dependencias entre los componentes del software puede condicionar considerablemente nuestra capacidad para desplegar nuevas versiones.

## Gestionar el riesgo de los cambios

Incluso cuando disponemos de buenas pruebas automatizadas, pueden aparecer problemas que únicamente se manifiestan en los entornos de producción.

Las características de los datos, el volumen de operaciones o las interacciones con otros sistemas pueden provocar situaciones difíciles de reproducir durante las pruebas.

En determinados sistemas podemos limitar inicialmente el alcance de un despliegue a un subconjunto de usuarios o de tráfico y ampliar progresivamente su utilización conforme comprobamos su funcionamiento.

Para tomar estas decisiones necesitamos disponer de mecanismos de observabilidad que nos permitan identificar posibles problemas técnicos y, cuando proceda, evaluar el comportamiento de los procesos de negocio.

También debemos considerar cómo recuperar el funcionamiento del sistema si detectamos una incidencia.

En nuestro ejemplo de facturación, una vez emitidas facturas en otras divisas, desplegar de nuevo la aplicación original podría provocar que sus importes se interpretasen incorrectamente como euros.

Recuperar una versión anterior del software no implica necesariamente recuperar un estado compatible de los datos.

En estas circunstancias puede resultar más adecuado deshabilitar temporalmente determinadas operaciones o desplegar una corrección que preserve la información generada.

La estrategia de recuperación debería formar parte del diseño de los cambios, especialmente cuando estos afectan a información persistente o a operaciones realizadas sobre sistemas externos.

## La entrega de software en la era de la IA

La incorporación de agentes de programación puede reducir considerablemente el esfuerzo necesario para realizar determinadas modificaciones sobre el código.

Sin embargo, la capacidad de una organización para entregar nuevas funcionalidades depende también de su capacidad para revisar, integrar, validar y desplegar estos cambios.

Las investigaciones de DORA han relacionado prácticas como el trabajo en pequeños lotes, la integración frecuente y la automatización de la entrega con un mejor desempeño de los procesos de desarrollo de software.

Me parece especialmente interesante considerar estas cuestiones al incorporar herramientas de inteligencia artificial al ciclo de vida del software.

Si incrementamos el volumen de código generado sin mejorar nuestra capacidad para comprobar su comportamiento, podemos trasladar buena parte del esfuerzo hacia las actividades de revisión e integración.

Creo que la integración y entrega continuas seguirán desempeñando un papel fundamental en este contexto. Su valor reside en buena medida en la capacidad de incorporar cambios al software, comprobar sus efectos y gestionar los riesgos derivados de su puesta en producción.

## Referencias

- Martin Fowler. [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html).
- Jez Humble y David Farley (2010). [Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation](https://martinfowler.com/books/continuousDelivery.html).
- Martin Fowler. [Deployment Pipeline](https://martinfowler.com/bliki/DeploymentPipeline.html).
- Danilo Sato. [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html).
- Pramod Sadalage y Martin Fowler. [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html).
- DORA. [Continuous Delivery](https://dora.dev/capabilities/continuous-delivery/).
- DORA. [Working in Small Batches](https://dora.dev/capabilities/working-in-small-batches/).
