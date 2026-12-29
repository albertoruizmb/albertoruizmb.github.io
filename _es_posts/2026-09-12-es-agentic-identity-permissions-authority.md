---
layout: post
title: "Identidad, permisos y autoridad en sistemas agénticos"
date: 2026-09-12
slug: agentic-identity-permissions-authority
categories: [architecture, ai]
tags: [ai-agents, identity, authorization, least-privilege]
author: "Alberto Ruiz"
excerpt: "Cómo delimitar las operaciones que un agente puede realizar en nombre de un usuario o como componente de un sistema."
image: /assets/images/posts/agentic-identity-permissions-authority/header.webp
image_alt: "Varias piezas metálicas de acceso con perfiles diferentes, de las que solo una encaja en el dispositivo."
published: true
---

Tiempo de lectura: 4 min

Un agente que puede utilizar herramientas para realizar operaciones sobre los sistemas empresariales necesita disponer de una determinada autoridad. Las instrucciones que recibe pueden orientar su comportamiento, pero no deberían constituir el único mecanismo que limite sus actuaciones.

En el artículo sobre [Zero Trust](/es/blog/2026/07/27/zero-trust-architecture-principle/) analizaba la importancia de identificar los sujetos que acceden a un recurso y comprobar las condiciones bajo las que pueden utilizarlo. Los sistemas agénticos introducen algunas cuestiones adicionales.

## Quién solicita y quién ejecuta

Consideremos una aplicación que ayuda a los responsables de compras a preparar solicitudes de contratación.

El usuario puede consultar ofertas y proponer la selección de un proveedor. En algunas circunstancias también puede autorizar una compra hasta un determinado importe.

El agente utiliza herramientas para acceder al catálogo de proveedores y al sistema de compras. Para realizar estas operaciones, la aplicación puede utilizar una identidad propia o actuar utilizando una autorización delegada por el usuario.

Estas alternativas tienen implicaciones diferentes. Una identidad de servicio puede resultar adecuada para consultar información pública dentro de la organización o ejecutar una operación programada. Si la operación debe realizarse en nombre de una persona, necesitamos conservar la relación entre el usuario, el componente que actúa y las facultades que se le han concedido.

Una credencial de servicio con acceso a todos los expedientes no debería permitir que cualquier usuario consulte información que está fuera de su ámbito de responsabilidad.

## La delegación y el alcance de la autorización

OAuth 2.0 proporciona mecanismos para obtener y utilizar credenciales de acceso a recursos protegidos. La [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693), publicada en 2020, define un mecanismo de intercambio de tokens que puede utilizarse para representar escenarios de delegación e impersonación.

Su utilización depende de las capacidades del proveedor de identidad y de las aplicaciones que intervienen. El intercambio de un token no establece por sí solo las políticas de negocio que determinan qué puede hacer un agente.

En nuestra aplicación, la posibilidad de consultar una oferta no implica necesariamente la de aceptar sus condiciones. La organización podría permitir que el agente prepare una solicitud y reservar la aprobación de la compra a una persona con determinadas atribuciones.

Conviene limitar las credenciales al recurso y las operaciones necesarias, teniendo en cuenta su vigencia. También habrá que comprobar qué sujeto representa cada solicitud y cómo se transmite esa información de manera confiable a los servicios que deben aplicar las políticas.

El servidor que ejecuta la operación debería verificar las condiciones relevantes, aunque otro componente haya comprobado previamente los permisos.

## La autoridad no reside en el contexto del modelo

Durante el análisis de una oferta, el agente puede recibir información de documentos preparados por el proveedor. Es posible que esos documentos contengan texto que intente inducir al modelo a realizar operaciones distintas de las solicitadas por el usuario.

La arquitectura debe distinguir los datos que la aplicación puede utilizar para realizar una tarea de las instrucciones y políticas que determinan qué acciones están permitidas.

No sería suficiente indicar al modelo mediante un prompt que no debe autorizar compras por encima de cierto importe. La herramienta que solicita la contratación debe comprobar el importe y las atribuciones del sujeto que realiza la operación.

También conviene limitar las capacidades que se ponen a disposición del agente en cada contexto. No todos los asistentes necesitan acceder a todas las herramientas que ofrece una aplicación.

Las [recomendaciones de seguridad de MCP](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) incluyen aspectos relacionados con el alcance de los permisos y el uso de tokens. Son cuestiones importantes cuando un servidor adapta operaciones de otros sistemas.

## Aprobaciones y trazabilidad

Supongamos que una contratación requiere autorización humana.

El agente puede preparar la propuesta y presentar al responsable la información necesaria para decidir. La aprobación debería vincularse a una versión concreta de la propuesta, incluyendo sus condiciones relevantes.

Si posteriormente cambia el proveedor o el importe, quizá sea necesario obtener una nueva autorización. De lo contrario, una aprobación válida podría acabar utilizándose para una operación diferente.

La aplicación debería conservar evidencia de la identidad que autorizó la actuación, la operación realizada y su resultado, sin almacenar innecesariamente credenciales ni datos sensibles.

También debe poder revocar permisos y reevaluar las condiciones de acceso cuando una tarea se prolonga en el tiempo.

Creo que una de las decisiones más importantes en la arquitectura de un agente consiste en determinar qué autoridad necesita para realizar su cometido y cómo podemos limitarla y comprobarla. De esta forma, podemos aprovechar sus capacidades de análisis y coordinación manteniendo las garantías de seguridad de los sistemas que utiliza.

## Referencias

- IETF (2020). [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693).
- IETF (2025). [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700).
- MCP (2025-11-25). [Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices).
