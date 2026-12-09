---
layout: post
title: "De IDP a ADP: la evolución del Platform Engineering en la era de los agentes de IA"
date: 2026-12-08
slug: idp-to-adp-platform-engineering
categories: [architecture, engineering, ai]
tags: [platform-engineering, internal-developer-platforms, agentic-development-platforms, ai-agents]
author: "Alberto Ruiz"
excerpt: "Cómo evolucionar las plataformas internas de desarrollo para ejecutar, coordinar y verificar el trabajo de ingeniería delegado en agentes de IA."
image: /assets/images/posts/idp-to-adp-platform-engineering/header.webp
image_alt: "Plataforma de ingeniería compartida por desarrolladores y agentes de IA, con servicios comunes de infraestructura, automatización y seguridad."
published: true
---

Tiempo de lectura: 5 min

En el artículo sobre [Platform Engineering y plataformas internas de desarrollo](https://albertoruizmb.github.io/es/blog/2026/10/04/platform-engineering-internal-developer-platforms/) analizaba cómo proporcionar capacidades compartidas a los equipos de ingeniería para facilitar el desarrollo y la operación de sus aplicaciones.

Un agente de IA al que encomendamos una tarea de desarrollo puede consultar el catálogo de aplicaciones, preparar un entorno de trabajo, modificar código y ejecutar pruebas. Buena parte de las capacidades que necesita ya están disponibles en estas plataformas.

Entre las propuestas presentadas en PlatformCon 2026 me ha llamado la atención la denominada *Agentic Development Platform* (ADP), que plantea cómo adaptar estas plataformas al trabajo de los agentes.

## Los agentes como consumidores de la plataforma

Las plataformas internas de desarrollo (*Internal Developer Platforms*, IDP) proporcionan desde hace años capacidades tanto a personas como a otros sistemas. Los pipelines de integración continua, por ejemplo, pueden solicitar recursos de infraestructura y publicar artefactos sin intervención humana.

En un agente podemos delegar, además, la decisión sobre qué operaciones realizar en función de la información que obtiene durante su trabajo.

Pensemos en un desarrollador que necesita preparar un entorno para comprobar el funcionamiento de una aplicación. Probablemente conozca qué servicios necesita, qué datos puede utilizar y qué dependencias debe tener en cuenta. Parte de ese conocimiento reside en su experiencia y en la colaboración con otros miembros del equipo.

Al delegar ese trabajo en un agente podemos descubrir que parte de ese conocimiento no está recogido en el catálogo de aplicaciones ni en la documentación técnica. Una operación de aprovisionamiento debería permitirle conocer las configuraciones disponibles, sus restricciones y el estado de los recursos solicitados, sin necesidad de comprender los detalles de su implementación.

Muchas de estas necesidades pueden resolverse mejorando las capacidades del IDP existente, con independencia de las herramientas agénticas que utilicemos.

## La arquitectura de las ADP

En la sesión [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms), celebrada en junio de 2026, se presentó una arquitectura de referencia organizada en tres capas:

- **Tooling layer:** proporciona las capacidades de ingeniería, aprovechando los servicios y herramientas del IDP existente.
- **Path specification layer:** define los caminos que permiten alcanzar determinados resultados mediante la combinación de automatizaciones y actividades agénticas.
- **Agent infrastructure layer:** proporciona la infraestructura necesaria para ejecutar y gobernar los agentes.

![Arquitectura conceptual de tres capas: infraestructura agéntica, caminos de ejecución y capacidades del IDP, con gobierno transversal.](/assets/images/posts/idp-to-adp-platform-engineering/architecture.es.svg)

*Representación conceptual de elaboración propia a partir de la arquitectura de referencia presentada en PlatformCon 2026.*

Una ventaja de esta arquitectura es que permite incorporar diferentes herramientas de desarrollo agéntico sin tener que integrar cada una de ellas por separado con todos los sistemas de ingeniería de la organización.

En julio de 2026, un [artículo publicado por CNCF](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/) presentaba OpenChoreo como ejemplo de esta evolución. Su arquitectura permite acceder a capacidades de plataforma a través de diferentes interfaces, incluyendo MCP (*Model Context Protocol*).

Aunque la incorporación de MCP facilita el consumo de estas capacidades por parte de los agentes, todavía necesitamos resolver cómo se organiza el trabajo que realizan y en qué condiciones podemos aceptar sus resultados.

## La evolución de los golden paths

Los *golden paths* constituyen una de las prácticas habituales de Platform Engineering. Proporcionan caminos recomendados para realizar actividades de ingeniería, incorporando las configuraciones y procedimientos establecidos por la organización.

La utilización de agentes permite ampliar estos caminos para abordar actividades cuya automatización mediante procedimientos convencionales resulta difícil.

Imaginemos una organización que necesita actualizar una dependencia vulnerable en un conjunto de aplicaciones.

Un procedimiento automatizado puede identificar los repositorios afectados, actualizar la versión de la dependencia y ejecutar las pruebas correspondientes. En muchas aplicaciones, esto puede ser suficiente.

Sin embargo, algunas de ellas pueden utilizar funcionalidades que han cambiado en la nueva versión de la biblioteca. Resolver estas incompatibilidades requiere analizar el código y valorar diferentes alternativas de implementación.

Estas incompatibilidades constituyen un buen caso de uso para los agentes de desarrollo. Cuando el procedimiento detecte que es necesario adaptar el código, puede proporcionar al agente un entorno temporal en el que analizar los errores y preparar una solución. El cambio propuesto se sometería después a las comprobaciones habituales de integración continua.

Dispondríamos así de un camino híbrido en el que la intervención del agente dependería del resultado de las automatizaciones anteriores.

El procedimiento debería establecer cuánto tiempo y recursos puede dedicar el agente a resolver una incompatibilidad. Si no consigue hacerlo dentro de esos límites o necesita tomar una decisión que excede sus atribuciones, el trabajo se derivaría al equipo responsable de la aplicación.

## La infraestructura y el gobierno de los agentes

En febrero de 2026, OpenAI publicó un [artículo sobre Harness Engineering](https://openai.com/index/harness-engineering/) en el que describía cómo un equipo había preparado el entorno de ingeniería de un nuevo producto para desarrollarlo mediante Codex.

Entre las prácticas adoptadas figuraban la organización del conocimiento del repositorio y la comprobación automatizada de determinadas restricciones arquitectónicas.

En una organización con numerosos equipos, merece la pena considerar qué parte de ese trabajo puede resolverse mediante capacidades compartidas. La preparación de entornos aislados, el acceso a herramientas y la gestión de credenciales temporales son buenos candidatos.

Mantendría en la plataforma la separación entre la realización de un cambio y su aceptación. En el ejemplo anterior, el agente necesita permisos para modificar código y preparar una solicitud de integración, pero no debería poder alterar las políticas de protección de ramas ni las comprobaciones obligatorias sin la autorización correspondiente.

Si varios agentes trabajan simultáneamente sobre una aplicación, sus propuestas pueden superar las pruebas por separado y resultar incompatibles al integrarse. Podemos aprovechar mecanismos existentes, como las colas de integración, que permiten comprobar los cambios en combinación antes de incorporarlos.

## La evolución de las plataformas existentes

Las ADP representan todavía una propuesta arquitectónica emergente, aunque muchas de sus capacidades se apoyan en prácticas y tecnologías consolidadas. Antes de incorporar nuevos componentes, analizaría las dificultades que encuentran los equipos al utilizar agentes sobre su plataforma actual.

Si preparar un entorno de desarrollo requiere seguir un conjunto de instrucciones dispersas, probablemente resulte más útil mejorar su automatización que incorporar un nuevo orquestador.

En cambio, si diferentes equipos necesitan gestionar ejecuciones agénticas sobre numerosos repositorios, puede estar justificado proporcionar mecanismos comunes de coordinación, aislamiento y control de recursos.

La [investigación de DORA sobre desarrollo asistido por IA](https://dora.dev/research/2025/dora-report/) destaca la importancia de las capacidades de plataforma y del sistema de trabajo en el que se introduce la IA. Si los agentes producen propuestas de cambio a un ritmo superior al que los equipos pueden revisarlas e integrarlas, difícilmente mejoraremos nuestra capacidad de entrega.

En mi opinión, tiene sentido evolucionar las plataformas internas a medida que identificamos actividades de ingeniería que merece la pena delegar en agentes. La arquitectura de las ADP nos ofrece una referencia para hacerlo aprovechando las capacidades de las que ya disponemos.

## Referencias

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- PlatformCon (2026). [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms).
- CNCF (2026). [Platform engineering for the agentic enterprise](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/).
- OpenChoreo. [Architecture](https://openchoreo.dev/docs/overview/architecture/).
- DORA (2025). [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/).
