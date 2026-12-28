---
layout: post
title: "La arquitectura de integración en la era de los agentes"
date: 2026-11-02
slug: integration-architecture-agentic-ai
categories: [architecture, ai]
tags: [integration, api, events, mcp, a2a, ai-agents]
author: "Alberto Ruiz"
excerpt: "APIs, eventos, procesos y protocolos agénticos resuelven problemas diferentes. Una arquitectura empresarial debe combinar sus capacidades sin confundir sus responsabilidades."
image: /assets/images/posts/integration-architecture-agentic-ai/header.webp
image_alt: "Módulos electrónicos con diferentes conectores unidos mediante una interfaz metálica central."
published: true
---

Tiempo de lectura: 3 min

La aparición de agentes de inteligencia artificial capaces de utilizar herramientas y colaborar con otros agentes introduce nuevas formas de interacción entre sistemas. Sería tentador interpretar esta evolución como una sustitución de los mecanismos de integración existentes.

Creo que resulta más útil entenderla como una ampliación de las posibilidades de integración. Las APIs, los eventos y los procesos de negocio siguen resolviendo problemas que no desaparecen porque uno de los participantes sea un agente.

## La semántica de la interacción

Una API síncrona puede ser adecuada cuando un consumidor necesita consultar el estado de un recurso o solicitar una operación cuyo resultado debe conocer antes de continuar.

Un evento expresa algo que ha ocurrido y permite que distintos consumidores reaccionen de forma desacoplada. La entrega puede requerir mecanismos de reintento, deduplicación y tratamiento de mensajes fuera de orden.

Un proceso de negocio, por su parte, puede necesitar coordinar operaciones durante un periodo prolongado, mantener estado, gestionar excepciones y aplicar compensaciones.

Estas diferencias siguen siendo relevantes al incorporar agentes. Una tarea como preparar una propuesta comercial puede combinar consultas, razonamiento sobre información y decisiones de negocio. No todas sus actividades deben ejecutarse mediante un modelo ni todos sus intercambios necesitan un protocolo agéntico.

## MCP y el acceso a capacidades

Model Context Protocol (MCP) proporciona una forma estandarizada de conectar aplicaciones de IA con recursos, herramientas y otros elementos de contexto. La [especificación de noviembre de 2025](https://modelcontextprotocol.io/specification/2025-11-25/architecture) describe una arquitectura en la que los clientes se conectan a servidores que exponen esas capacidades.

Una posibilidad consiste en situar un servidor MCP delante de una API de negocio existente. El agente descubre una herramienta con una descripción adecuada a su tarea, mientras la API continúa siendo responsable de las reglas de negocio y sus contratos.

El servidor necesita adaptar la interacción y comprobar el contexto de seguridad aplicable. La descripción de una herramienta no sustituye los permisos del sistema subyacente ni garantiza que su utilización sea correcta.

Tampoco es necesario convertir todas las APIs en herramientas MCP. La exposición debe responder a casos de uso concretos y mantener una granularidad comprensible para el agente.

## A2A y la colaboración entre agentes

Agent2Agent (A2A) aborda otra dimensión de la integración: la comunicación entre agentes que pueden tener capacidades y responsabilidades diferentes. Su [especificación 1.0.1](https://a2a-protocol.org/v1.0.1/specification/) permite describir agentes, intercambiar mensajes y gestionar tareas.

En una organización, un agente de atención al cliente podría delegar una investigación en otro especializado en logística. Este último puede utilizar MCP o APIs convencionales para consultar sus sistemas.

A2A facilita el intercambio, pero la empresa sigue necesitando definir qué significa que una tarea esté completada, qué información puede transferirse y qué responsabilidad asume cada participante.

La interoperabilidad del protocolo no implica automáticamente interoperabilidad semántica, confianza ni conformidad con las políticas empresariales.

## Un ejemplo de composición

Consideremos una solicitud de devolución de un pedido. Un agente conversa con el cliente, interpreta la situación y recopila los datos necesarios. A través de una herramienta puede consultar la información del pedido utilizando una API existente.

Si la situación requiere una investigación logística, puede delegarla en un agente especializado. Una vez determinada la elegibilidad, el sistema de devoluciones aplica las reglas autorizadas y registra la operación.

El evento de devolución aceptada permite que otros sistemas reaccionen, por ejemplo, actualizando una previsión de inventario. Si la devolución requiere actuaciones prolongadas, un proceso persistente puede coordinar las etapas y conservar su estado.

La IA ayuda a interpretar información y resolver situaciones ambiguas. Los compromisos económicos y las transiciones del proceso permanecen sujetos a controles independientes.

## Gobierno transversal

La arquitectura de integración necesita mantener la identidad del solicitante, comprobar autorizaciones y definir qué credenciales utiliza cada componente. También debe preservar la correlación entre las interacciones para poder reconstruir lo sucedido.

La introducción de un agente puede incrementar la cantidad de llamadas, variar su orden o repetirlas. Las operaciones con efectos secundarios deben contemplar esas posibilidades. Los contratos, los mecanismos de idempotencia y las políticas de reintento cobran especial importancia.

Un catálogo de capacidades puede ayudar a evitar duplicidades, aunque no justifica construir una nueva plataforma cuando los servicios existentes resultan suficientes.

La elección entre API, evento, proceso, MCP o A2A no debería convertirse en una cuestión de preferencias tecnológicas. Cada mecanismo tiene un propósito y unas consecuencias diferentes.

La integración empresarial evoluciona hacia un entorno en el que conviven participantes deterministas y agénticos. Su calidad dependerá de que sepamos combinar sus capacidades preservando las responsabilidades, los contratos y los límites de confianza.
