---
layout: post
title: "Arquitectura limpia: principios, límites y compromisos"
date: 2026-05-03
slug: clean-architecture-principles-tradeoffs
categories: [architecture, engineering]
tags: [clean-architecture, software-architecture, dependency-inversion, software-design]
author: "Alberto Ruiz"
excerpt: "La dirección de las dependencias, la separación de políticas y detalles y el coste de preservar los límites de una aplicación."
image: /assets/images/posts/clean-architecture-principles-tradeoffs/header.webp
image_alt: "Núcleo cilíndrico rodeado de capas concéntricas de distintos materiales, con muestras de cada capa separadas."
published: true
---

Tiempo de lectura: 5 min

Al organizar el software de una aplicación empresarial, una de las decisiones que más pueden influir en su mantenimiento es cómo establecer las relaciones entre las reglas que determinan su comportamiento y los mecanismos tecnológicos que permiten ejecutarlas.

En el [artículo sobre los principios SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) comentaba cómo la inversión de dependencias puede ayudarnos a limitar el impacto de determinados cambios tecnológicos.

Me gustaría profundizar en esta cuestión a partir de Clean Architecture, una propuesta de organización del software que considero especialmente interesante cuando una aplicación debe evolucionar durante un periodo prolongado.

## La dirección de las dependencias

En 2012, Robert C. Martin publicó un [artículo sobre Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) en el que recogía ideas presentes en otras propuestas arquitectónicas, como la arquitectura hexagonal de Alistair Cockburn y Onion Architecture de Jeffrey Palermo.

Uno de los elementos fundamentales de su propuesta es la regla de dependencias: las dependencias del código fuente deben dirigirse hacia las políticas más internas de la aplicación.

En su conocida representación mediante círculos concéntricos, Martin distingue las entidades, los casos de uso, los adaptadores de interfaz y los mecanismos de infraestructura. Las divisiones permiten separar las decisiones que corresponden al negocio y a la aplicación de aquellas relacionadas con las tecnologías de su entorno.

No es necesario representar cada círculo mediante un proyecto de software diferente. Lo importante es establecer qué responsabilidades corresponden a cada parte y qué dependencias pueden introducirse entre ellas.

## Las reglas del negocio y los casos de uso

Pensemos en una aplicación que permite a una compañía de seguros tramitar solicitudes de modificación de las condiciones de una póliza.

El negocio establece qué modificaciones son admisibles, desde cuándo pueden aplicarse y en qué circunstancias requieren una revisión adicional.

Estas reglas pueden representarse mediante entidades y otros componentes del modelo de dominio. Algunas operaciones necesitarán además recuperar información, comprobar las autorizaciones pertinentes y coordinar cambios que afectan a distintos elementos de la aplicación.

El caso de uso encargado de tramitar una modificación puede asumir esa coordinación y solicitar al modelo de dominio que evalúe las condiciones de la póliza.

Esta distinción es importante. Una regla que determina si una póliza admite una modificación debería conservarse con independencia de que la operación se solicite desde un portal, una aplicación móvil o un proceso interno. La forma de identificar al solicitante o de presentar el resultado puede variar entre esos canales.

Por otro lado, hay políticas de autorización y requisitos de auditoría que afectan al comportamiento del caso de uso y que deberán preservarse con independencia del mecanismo utilizado para acceder a él.

## Los mecanismos de infraestructura

Supongamos que el caso de uso necesita recuperar la póliza, evaluar la modificación y almacenar el resultado.

Si el componente que coordina esa operación depende directamente de una biblioteca de persistencia, las decisiones que tomemos sobre esa tecnología pueden condicionar su implementación.

Podemos definir en la parte interna de la aplicación un contrato que represente las operaciones de persistencia que necesita el caso de uso. La implementación que accede a una base de datos relacional dependerá de ese contrato.

Durante la ejecución, el caso de uso solicitará operaciones al componente externo. Sin embargo, la dependencia en el código se establece en la dirección contraria, desde la implementación hacia el contrato definido por la aplicación.

Este mecanismo permite utilizar en las pruebas una implementación que proporcione pólizas conocidas sin tener que configurar una base de datos. Para comprobar el comportamiento de la implementación real seguirán siendo necesarias pruebas de integración.

También conviene examinar cómo se representa la información que atraviesa esos límites. Si un caso de uso recibe entidades de persistencia con comportamientos específicos de un framework, o devuelve tipos propios de una biblioteca web, parte de la dependencia tecnológica seguirá presente aunque hayamos introducido interfaces.

## Los límites de la independencia tecnológica

La separación de las políticas de los detalles tecnológicos no implica que todas las tecnologías puedan intercambiarse sin modificar la aplicación.

Supongamos que la aprobación de una modificación de póliza requiere actualizar varias condiciones de forma atómica y conservar un registro de la operación.

Una solución basada en una base de datos transaccional puede proporcionar garantías diferentes de las que ofrece una combinación de servicios externos que gestionan sus datos de manera independiente.

Una interfaz común no elimina esas diferencias. Los contratos de la aplicación deberán representar las garantías que necesita el negocio y la arquitectura tendrá que proporcionar mecanismos capaces de preservarlas.

También puede ser necesario conocer determinadas características del sistema de almacenamiento para diseñar consultas eficientes o gestionar las operaciones concurrentes.

La utilidad de las abstracciones depende de nuestra capacidad para identificar qué detalles podemos aislar sin ocultar propiedades que resultan importantes para el comportamiento del sistema.

## El coste de mantener las separaciones

En aplicaciones que tienen reglas de negocio complejas y diferentes formas de acceder a ellas, la separación propuesta por Clean Architecture puede facilitar considerablemente su evolución y las pruebas.

En una aplicación que se limita a mantener un catálogo sencillo, la situación puede ser diferente. Introducir para cada operación varios modelos de datos, interfaces de persistencia, clases de coordinación y mecanismos de transformación puede incrementar el esfuerzo de desarrollo sin aportar una mejora proporcional.

Merece la pena distinguir las abstracciones que protegen decisiones relevantes de aquellas que únicamente reproducen la organización de una determinada plantilla.

La arquitectura hexagonal, descrita por Cockburn en 2005, comparte la preocupación por aislar la aplicación de los mecanismos externos. Pone especial atención en sus puertos y adaptadores, mientras que la representación de Martin permite analizar también la organización de las políticas internas.

Ambas perspectivas pueden utilizarse conjuntamente. No es necesario añadir estructuras independientes para satisfacer cada una de ellas.

Creo que el valor de Clean Architecture está en los criterios que proporciona para organizar las responsabilidades y controlar la dirección de las dependencias. La estructura concreta debería responder a las necesidades de evolución del software, al conocimiento que tenemos del dominio y a las dificultades que queremos evitar, teniendo también en cuenta el esfuerzo necesario para mantenerla.

## Referencias

- Robert C. Martin (2012). [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
- Alistair Cockburn (2005). [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
- Microsoft. [Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).
