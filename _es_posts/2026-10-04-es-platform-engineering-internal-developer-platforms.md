---
layout: post
title: "Platform Engineering y plataformas internas de desarrollo"
date: 2026-10-04
slug: platform-engineering-internal-developer-platforms
categories: [architecture, engineering]
tags: [platform-engineering, developer-experience, internal-platforms, devops]
author: "Alberto Ruiz"
excerpt: "Cómo proporcionar capacidades compartidas que reduzcan la carga operativa de los equipos sin limitar innecesariamente su autonomía."
image: /assets/images/posts/platform-engineering-internal-developer-platforms/header.webp
image_alt: "Banco de trabajo compartido que alberga cinco estaciones de herramientas independientes."
published: true
---

Tiempo de lectura: 3 min

La autonomía de los equipos de desarrollo constituye una de las ventajas que buscamos al organizar las aplicaciones en componentes que pueden evolucionar de manera independiente.

Sin embargo, cada equipo puede acabar asumiendo responsabilidades relacionadas con la preparación de entornos, la configuración de redes, las identidades de sus aplicaciones, la construcción de artefactos y los mecanismos de despliegue.

Cuando estas necesidades son similares en diferentes equipos, merece la pena considerar qué capacidades puede proporcionar la organización de forma compartida.

## La plataforma como producto interno

En 2023, la Cloud Native Computing Foundation publicó un [documento sobre plataformas internas](https://tag-app-delivery.cncf.io/whitepapers/platforms/) que analiza su contribución a la productividad de los equipos y la reducción del esfuerzo dedicado a cuestiones de infraestructura.

Pensemos en una compañía con varios equipos que desarrollan aplicaciones empresariales. Cada vez que necesitan poner en funcionamiento un servicio, deben solicitar recursos, configurar su integración continua y establecer mecanismos de diagnóstico y seguridad.

Algunos de estos pasos podrían realizarse mediante una plataforma que proporcione capacidades comunes de autoservicio.

El equipo encargado de mantenerla debería comprender las necesidades de sus usuarios. No basta con publicar una serie de herramientas y esperar que los desarrolladores sepan cómo combinarlas.

Si los equipos necesitan disponer de entornos de prueba temporales, por ejemplo, la plataforma puede ofrecer una operación que permita crearlos con una configuración adecuada y retirarlos cuando ya no sean necesarios.

El objetivo es reducir el trabajo que cada equipo realiza para disponer de esa capacidad, manteniendo las garantías requeridas por la organización.

## Los caminos habituales de desarrollo

Una plataforma interna puede ofrecer mecanismos recomendados para comenzar y mantener determinados tipos de aplicación.

Podría proporcionar una configuración de referencia para una API, un procedimiento para ejecutar sus pruebas y desplegarla, y los mecanismos necesarios para observar su funcionamiento.

Estas capacidades permiten incorporar determinadas decisiones de seguridad y operación sin exigir que cada equipo las implemente desde el principio.

Conviene evitar que la utilización de una plantilla sea el único mecanismo de gobierno. El código generado puede modificarse posteriormente y dejar de satisfacer las condiciones que justificaron la configuración inicial.

La plataforma debería proporcionar también formas de comprobar las propiedades relevantes durante la evolución del software. Algunas pueden evaluarse mediante las funciones de aptitud arquitectónica que analizaba en el [artículo sobre arquitectura evolutiva](/es/blog/2026/07/05/evolutionary-architecture-fitness-functions/).

No todas las aplicaciones tienen las mismas necesidades. Debería existir un procedimiento razonable para gestionar excepciones y valorar si una capacidad nueva merece incorporarse a la plataforma común.

## La autonomía y sus límites

Un mecanismo de autoservicio puede permitir que un equipo cree un entorno sin esperar a que otra área realice manualmente el trabajo.

Esto no implica que deba poder configurar cualquier recurso con cualquier nivel de privilegios. Podemos proporcionar operaciones que respeten las políticas de identidad, seguridad y presupuesto de la organización.

También hay que establecer quién responde cuando una aplicación presenta problemas en producción.

El equipo de plataforma puede ser responsable de las capacidades compartidas, mientras que los equipos de producto conservan la responsabilidad sobre el comportamiento de sus aplicaciones. Será necesario acordar cómo colaboran cuando el origen de un incidente no resulta evidente.

La centralización de determinadas capacidades introduce dependencias que deben gestionarse. Una actualización de la plataforma no debería obligar innecesariamente a modificar de forma simultánea todas las aplicaciones que la utilizan.

## Evaluar el valor de la plataforma

La creación de una plataforma interna tiene un coste. Requiere mantener componentes, documentación, mecanismos de soporte y procesos de evolución.

Podemos evaluar su aportación observando cuánto tiempo necesitan los equipos para disponer de un entorno, integrar un cambio o resolver determinados problemas de operación.

También conviene conocer el grado de utilización de sus capacidades y qué trabajos siguen realizando los equipos fuera de ella.

El [modelo de madurez de Platform Engineering de CNCF](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/) proporciona una referencia para examinar la evolución de estas prácticas, incluyendo la relación de la plataforma con sus usuarios y la organización.

En una empresa con pocos equipos y aplicaciones similares, puede ser suficiente mantener algunas configuraciones compartidas y utilizar servicios gestionados. No siempre resulta necesario desarrollar un portal o una capa de abstracción adicional.

Creo que una plataforma interna tiene sentido cuando proporciona capacidades que sus usuarios necesitan y reduce de forma comprobable el esfuerzo necesario para utilizarlas. Su arquitectura debería evolucionar a partir de ese conocimiento, con la misma atención al valor y al coste que dedicamos a cualquier otro producto.

## Referencias

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- CNCF (2023). [Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/).
