---
layout: post
title: "Seguridad desde el diseño y DevSecOps"
date: 2026-08-25
slug: secure-by-design-devsecops
categories: [engineering, architecture]
tags: [devsecops, secure-by-design, software-supply-chain, security]
author: "Alberto Ruiz"
excerpt: "Incorporar criterios de seguridad a las decisiones de diseño, construcción, entrega y operación del software."
image: /assets/images/posts/secure-by-design-devsecops/header.webp
image_alt: "Corte transversal de una pieza compuesta que muestra capas protectoras integradas en su estructura."
published: true
---

Tiempo de lectura: 4 min

La seguridad de una aplicación depende de decisiones que tomamos en diferentes momentos de su ciclo de vida. Algunas afectan a la organización de sus componentes; otras, a los mecanismos utilizados para construir el software, desplegarlo y mantenerlo.

Una revisión realizada al final del desarrollo puede identificar problemas importantes, aunque quizá sea necesario modificar considerablemente la solución para resolverlos.

Me parece útil considerar DevSecOps como una forma de incorporar las responsabilidades de seguridad al trabajo habitual de ingeniería.

## Comprender qué necesitamos proteger

Consideremos una aplicación que permite a empresas compartir documentos técnicos con sus proveedores.

Durante el diseño será necesario determinar quién puede acceder a cada documento, qué información necesita conservarse sobre las descargas y cómo deben gestionarse los cambios en los permisos.

Si la aplicación almacena los documentos en un servicio externo y proporciona enlaces para descargarlos, debemos estudiar las condiciones bajo las que esos enlaces permiten acceder a la información.

Un enlace que permanece válido durante mucho tiempo puede seguir siendo utilizable después de que se retire el acceso al proveedor. Su tratamiento dependerá de las garantías que necesite el negocio y de las capacidades del mecanismo de almacenamiento.

El modelado de amenazas puede ayudarnos a identificar estas cuestiones antes de implementar los componentes. Conviene analizar qué activos queremos proteger, cuáles son los límites de confianza y qué situaciones podrían comprometerlos.

El objetivo es obtener información que permita tomar decisiones y establecer comprobaciones relevantes, no producir necesariamente un documento extenso para cada aplicación.

## Las comprobaciones durante el desarrollo

Podemos incorporar determinadas verificaciones a los procesos de integración continua.

El análisis estático puede detectar algunos usos inseguros de bibliotecas o patrones de código. La identificación de dependencias vulnerables ayuda a conocer qué componentes requieren atención. Las pruebas automatizadas pueden comprobar que una operación no permite acceder a documentos pertenecientes a otra organización.

Estas comprobaciones proporcionan información diferente.

Que un análisis estático no encuentre problemas no demuestra que las reglas de autorización estén bien implementadas. También puede ocurrir que una dependencia presente una vulnerabilidad conocida cuya explotación no sea viable en las condiciones concretas de nuestra aplicación.

Será necesario definir cómo se investigan estos resultados y qué criterios determinan si un cambio puede integrarse.

En el [Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final), publicado en su versión 1.1 en 2022, NIST recoge prácticas relacionadas con la preparación de la organización, la protección del software, su desarrollo seguro y la respuesta a vulnerabilidades.

## La cadena de suministro del software

Las garantías de una aplicación dependen también de los componentes que incorpora y de los mecanismos mediante los que se generan sus artefactos.

Supongamos que el código de nuestra aplicación ha sido revisado, pero un proceso de construcción utiliza una dependencia diferente de la que se examinó o ejecuta tareas con credenciales excesivamente privilegiadas.

En ese caso, la revisión del código no proporciona información suficiente sobre el artefacto que finalmente se desplegará.

Conviene establecer cómo se seleccionan y actualizan las dependencias, cómo se protegen los repositorios y qué identidades pueden intervenir en cada etapa de la construcción y entrega.

Un inventario de componentes puede facilitar la identificación de aplicaciones afectadas por una vulnerabilidad. Los mecanismos de procedencia permiten conservar información verificable sobre cómo se generó un artefacto.

La especificación [SLSA](https://slsa.dev/spec/v1.0/) constituye una referencia para examinar las garantías de seguridad de la cadena de suministro. La procedencia de un artefacto no demuestra por sí sola que el código esté libre de vulnerabilidades: permite evaluar determinadas propiedades de su origen y construcción.

## La seguridad durante la operación

Una vez desplegada la aplicación, será necesario conservar la capacidad de detectar incidentes y responder a ellos.

En nuestro ejemplo, conviene disponer de información sobre accesos rechazados, cambios de permisos y descargas relevantes, respetando las necesidades de privacidad y protección de los registros.

También será importante poder revocar credenciales, aplicar actualizaciones y comprobar que las nuevas versiones mantienen las garantías de acceso.

Estas capacidades deben contemplarse durante el diseño. Si no podemos determinar qué permisos utilizó una operación o qué versión del software se encontraba desplegada, investigar un incidente puede resultar considerablemente más difícil.

## Responsabilidades compartidas

DevSecOps no implica que todos los desarrolladores tengan que convertirse en especialistas en seguridad. Es necesario establecer responsabilidades, proporcionar herramientas adecuadas y facilitar que los equipos puedan consultar a las personas con el conocimiento necesario.

Creo que el esfuerzo debería concentrarse en incorporar comprobaciones y controles que respondan a riesgos identificados y proporcionen información útil durante el desarrollo y la operación.

De esta forma, podemos revisar las decisiones de seguridad a medida que evoluciona la aplicación, evitando que su evaluación quede relegada a una actividad que solo se realiza cuando el software está a punto de entregarse.

## Referencias

- NIST (2022). [SP 800-218: Secure Software Development Framework v1.1](https://csrc.nist.gov/pubs/sp/800/218/final).
- OWASP. [Threat Modeling Project](https://owasp.org/www-project-threat-modeling/).
- SLSA. [Specification v1.0](https://slsa.dev/spec/v1.0/).
