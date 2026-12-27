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

A medida que empezamos a delegar actividades de ingeniería en agentes de IA, me parece interesante plantearse cómo podemos aprovechar las capacidades de estas plataformas y hasta qué punto necesitamos evolucionarlas.

Pensemos en una organización que necesita actualizar una dependencia vulnerable en un conjunto de aplicaciones. Si los equipos utilizan mecanismos comunes de gestión de dependencias y de integración continua, probablemente podamos automatizar buena parte del trabajo necesario para realizar la actualización y comprobar el funcionamiento de las aplicaciones afectadas.

Sin embargo, algunas de ellas podrían estar utilizando funcionalidades que han cambiado en la nueva versión de la biblioteca. En estos casos, un desarrollador tendría que analizar las incompatibilidades y valorar cómo adaptar el código de la aplicación.

Es precisamente esta parte del trabajo la que ahora podríamos plantearnos delegar en un agente de IA.

## La incorporación de los agentes a los procedimientos de ingeniería

Para resolver una incompatibilidad, el agente necesitaría acceder al repositorio de la aplicación, preparar un entorno de desarrollo y ejecutar las comprobaciones necesarias para evaluar los cambios que vaya realizando.

Buena parte de estas operaciones podrían realizarse utilizando los servicios del IDP existente. Sin embargo, al diseñar dichos servicios probablemente hayamos asumido que el desarrollador dispone de ciertos conocimientos sobre la aplicación y su entorno de ejecución.

Un desarrollador puede saber, por ejemplo, qué servicios necesita para ejecutar las pruebas de integración, qué datos puede utilizar o qué configuraciones debe preservar. Parte de este conocimiento puede no estar recogido en la documentación técnica ni resultar accesible desde la plataforma.

La incorporación de agentes nos ofrece una oportunidad para identificar estas carencias y mejorar las capacidades que proporcionamos tanto a los agentes como a los propios desarrolladores.

También merece la pena considerar cómo facilitar el acceso a estas capacidades desde las distintas herramientas de desarrollo agéntico. En julio de 2026, un [artículo publicado por CNCF](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/) describía cómo OpenChoreo, denominado actualmente [OpenRiti](https://openriti.dev/blog/openchoreo-is-now-openriti/), permite a desarrolladores y agentes acceder a los mismos servicios de plataforma mediante diferentes interfaces, entre ellas MCP (*Model Context Protocol*).

Si conseguimos que los agentes puedan utilizar los servicios de la plataforma, podríamos ampliar el procedimiento de actualización de dependencias para que, al detectar una incompatibilidad, prepare un entorno de trabajo y encomiende su resolución a un agente.

Se trata de una evolución de los *golden paths* que habitualmente definimos en Platform Engineering. Podemos extender estos caminos para incluir actividades cuya automatización resulta difícil, manteniendo los procedimientos convencionales allí donde ya funcionan adecuadamente.

## Las condiciones en las que delegamos el trabajo

Al incorporar un agente a este procedimiento aparece una dificultad adicional. No conocemos de antemano cuánto tiempo necesitará para resolver una incompatibilidad, qué operaciones realizará o si será capaz de encontrar una solución satisfactoria.

Deberíamos establecer, por tanto, qué recursos puede utilizar, qué decisiones puede tomar y en qué circunstancias debe devolver el trabajo al equipo responsable de la aplicación.

También podemos contribuir a que el agente encuentre soluciones adecuadas preparando el entorno en el que va a trabajar. En febrero de 2026, OpenAI describía en un [artículo sobre Harness Engineering](https://openai.com/index/harness-engineering/) cómo había abordado el desarrollo de un nuevo producto mediante Codex. Entre las prácticas adoptadas por el equipo figuraban la organización del conocimiento del repositorio y la comprobación automatizada de determinadas restricciones arquitectónicas.

Si volvemos al ejemplo de la actualización de dependencias, algunas de estas necesidades son particulares de cada aplicación, mientras que otras, como la creación de entornos aislados o la gestión de credenciales temporales, podrían resolverse proporcionando nuevas capacidades desde la plataforma interna.

La plataforma también podría garantizar que las propuestas de los agentes se sometan a los procedimientos de aceptación establecidos por la organización. Para ello, el agente debería poder modificar el código y preparar una solicitud de integración sin disponer necesariamente de permisos para alterar las comprobaciones que debe superar o las políticas de protección del repositorio.

Cuando varios agentes trabajan simultáneamente sobre una misma aplicación, será necesario coordinar también la integración de sus cambios. Podemos aprovechar mecanismos existentes, como las [colas de integración](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue), que permiten comprobar el funcionamiento de diferentes cambios en combinación antes de incorporarlos.

## De IDP a ADP

Si examinamos las necesidades que han ido apareciendo en este ejemplo, podemos observar que algunas están relacionadas con las capacidades que consumen los agentes, otras con los procedimientos en los que participan y otras con las condiciones en las que realizan su trabajo.

Esta distinción es precisamente uno de los aspectos que me parecen interesantes de la propuesta de *Agentic Development Platform* (ADP) presentada en la sesión [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms) de PlatformCon 2026.

La arquitectura de referencia que se presentó está organizada en tres capas:

- **Tooling layer:** proporciona las capacidades de ingeniería aprovechando los servicios y herramientas del IDP existente.
- **Path specification layer:** permite definir caminos de ejecución convencionales, agénticos e híbridos.
- **Agent infrastructure layer:** proporciona la infraestructura necesaria para ejecutar y gobernar los agentes.

![Arquitectura conceptual de tres capas: infraestructura agéntica, caminos de ejecución y capacidades del IDP, con gobierno transversal.](/assets/images/posts/idp-to-adp-platform-engineering/architecture.es.svg)

*Representación conceptual de elaboración propia a partir de la arquitectura de referencia presentada en PlatformCon 2026.*

Esta arquitectura permite estudiar de forma conjunta las diferentes necesidades que plantea la incorporación de agentes a los procesos de ingeniería, aunque no todas las organizaciones necesitarán desarrollar las mismas capacidades.

Si los equipos encuentran dificultades para preparar los entornos en los que trabajan sus agentes, probablemente resulte más útil mejorar la automatización de esos entornos que incorporar un nuevo orquestador. En cambio, cuando necesitamos coordinar numerosas ejecuciones sobre diferentes repositorios, puede estar justificado proporcionar mecanismos comunes de ejecución y gobierno.

Para valorar la utilidad de estas capacidades conviene observar cómo contribuyen al funcionamiento del proceso de ingeniería en su conjunto. Si conseguimos que los agentes generen propuestas de cambio con mayor rapidez, pero los equipos no tienen capacidad para revisarlas e integrarlas, difícilmente mejoraremos nuestra capacidad de entrega.

Esta perspectiva coincide con una de las principales conclusiones de la [investigación de DORA sobre desarrollo asistido por IA](https://dora.dev/research/2025/dora-report/), que destaca la importancia del sistema de trabajo en el que se introduce la IA.

Creo que el interés de las ADP reside en proporcionarnos una referencia arquitectónica para evolucionar nuestras plataformas internas conforme vamos identificando qué actividades de ingeniería resulta conveniente delegar en agentes y qué capacidades necesitamos para hacerlo.

## Referencias

- CNCF (2023). [Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/).
- OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- PlatformCon (2026). [Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms).
- CNCF (2026). [Platform engineering for the agentic enterprise](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/).
- OpenRiti. [Architecture](https://openriti.dev/docs/overview/architecture/).
- OpenRiti (2026). [OpenChoreo is Now OpenRiti](https://openriti.dev/blog/openchoreo-is-now-openriti/).
- GitHub. [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).
- DORA (2025). [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/).
