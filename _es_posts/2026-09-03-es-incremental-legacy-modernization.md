---
layout: post
title: "Modernización incremental de aplicaciones legacy"
date: 2026-09-03
slug: incremental-legacy-modernization
categories: [architecture, engineering]
tags: [legacy-modernization, strangler-fig, migration, software-architecture]
author: "Alberto Ruiz"
excerpt: "Cómo sustituir capacidades de un sistema existente preservando la continuidad del negocio y reduciendo el riesgo de migración."
image: /assets/images/posts/incremental-legacy-modernization/header.webp
image_alt: "Viaducto ferroviario antiguo de ladrillo reforzado por tramos con estructuras de acero mientras circula un tren."
published: true
---

Tiempo de lectura: 3 min

Modernizar una aplicación que lleva años en funcionamiento exige comprender algo más que las tecnologías sobre las que está construida. Es frecuente que incorpore reglas de negocio, integraciones y procedimientos operativos cuyo alcance no resulta evidente a partir de su código.

Sustituir todo el sistema en una única actuación puede ser apropiado en determinados casos, pero conviene valorar si podemos reducir el riesgo mediante una transición incremental.

## Comprender el sistema que queremos sustituir

Una empresa de distribución dispone de una aplicación que gestiona su catálogo, las condiciones comerciales, los pedidos y la facturación. Parte de su funcionamiento depende de procesos ejecutados durante la noche y de integraciones con aplicaciones externas.

El equipo puede identificar tecnologías cuya evolución resulta difícil. Sin embargo, antes de seleccionar una arquitectura alternativa necesita comprender qué capacidades ofrece el sistema y cómo las utilizan sus consumidores.

La facturación, por ejemplo, puede depender de condiciones comerciales que han sido incorporadas a lo largo de los años. Algunas excepciones quizá solo aparezcan en determinadas operaciones y no estén recogidas en la documentación.

Podemos utilizar pruebas de caracterización, analizar los datos y observar el comportamiento del sistema para conocer las propiedades que necesitamos conservar. Las diferencias que identifiquemos deben evaluarse con los responsables del negocio, puesto que no todo comportamiento existente tiene que reproducirse en la solución futura.

## Sustituir capacidades de forma progresiva

Martin Fowler describe mediante el patrón [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) una aproximación que permite introducir capacidades nuevas alrededor de una aplicación existente y sustituir progresivamente parte de su funcionamiento.

En nuestra empresa podríamos comenzar por ofrecer un nuevo servicio de consulta del catálogo, manteniendo inicialmente la aplicación existente como responsable de sus modificaciones.

Una capa de integración puede dirigir las consultas hacia el servicio nuevo y las operaciones de actualización hacia el sistema anterior. Esto permite modificar la arquitectura de una capacidad sin exigir que todos los consumidores cambien simultáneamente.

La elección del primer ámbito de trabajo merece atención. Una función con límites comprensibles, pocos efectos sobre otros procesos y resultados fáciles de comparar puede proporcionar información útil para preparar las siguientes etapas.

No es imprescindible que los componentes nuevos sean microservicios. La arquitectura objetivo debería responder a las necesidades de evolución y operación del negocio, independientemente de la estrategia utilizada para alcanzarla.

## La transición de los datos

La sustitución de componentes que consultan información suele ser más sencilla que transferir la responsabilidad de modificarla.

Si trasladamos la gestión del catálogo al nuevo sistema, habrá que determinar desde qué momento se considera que sus datos son la referencia autorizada.

Durante la transición podríamos reproducir los cambios realizados en el sistema anterior, comparar el contenido de ambos repositorios y establecer un punto a partir del cual las actualizaciones se realicen mediante el servicio nuevo.

Mantener dos aplicaciones autorizadas a modificar los mismos datos introduce dificultades de coordinación. Si resulta imprescindible durante un periodo, debemos establecer cómo se resuelven los conflictos y qué garantías pueden esperar los consumidores.

También será necesario comprobar el tratamiento de las operaciones que estaban pendientes cuando se produjo la transición.

La posibilidad de volver a utilizar una versión anterior depende de estas decisiones. Si el sistema nuevo ha incorporado cambios que el anterior no puede interpretar, restaurar una configuración de encaminamiento no será suficiente para recuperar el servicio.

## Evaluar cada etapa

Podemos definir criterios que permitan decidir si una capacidad está preparada para sustituir a la anterior.

En el caso del catálogo, podría ser útil comparar resultados de consultas representativas, verificar los tiempos de respuesta y comprobar cómo se reflejan las modificaciones de los productos. También necesitaremos información sobre los errores que se producen durante la sincronización.

Ejecutar consultas contra ambos sistemas puede proporcionar evidencias adicionales sin afectar al estado de negocio. En cambio, reproducir automáticamente operaciones de escritura podría generar efectos duplicados.

La migración debería contemplar procedimientos de recuperación, responsabilidades operativas y condiciones para retirar los componentes que dejan de ser necesarios.

## Evitar una transición permanente

La coexistencia de aplicaciones introduce costes propios: mantener integraciones temporales, administrar diferentes repositorios y explicar a los equipos dónde reside cada responsabilidad.

Conviene revisar periódicamente si las etapas completadas están acercando la solución a los objetivos previstos. Una arquitectura de transición que se mantiene indefinidamente puede convertirse en una nueva fuente de deuda técnica.

Creo que el interés de la modernización incremental reside en que permite aprender del comportamiento real de los sistemas mientras introducimos modificaciones de alcance controlado. La posibilidad de adaptar las decisiones a ese conocimiento puede resultar más valiosa que definir de antemano todos los detalles de la arquitectura final.

## Referencias

- Martin Fowler (2024). [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
