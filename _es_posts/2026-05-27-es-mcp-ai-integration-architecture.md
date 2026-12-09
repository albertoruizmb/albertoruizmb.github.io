---
layout: post
title: "MCP como mecanismo de integración de la IA"
date: 2026-05-27
slug: mcp-ai-integration-architecture
categories: [architecture, ai]
tags: [mcp, ai-integration, ai-agents, interoperability, security]
author: "Alberto Ruiz"
excerpt: "El papel de Model Context Protocol en la integración de aplicaciones de IA con los sistemas empresariales y las responsabilidades arquitectónicas que permanecen fuera del protocolo."
image: /assets/images/posts/mcp-ai-integration-architecture/header.webp
image_alt: "Ilustración de MCP como mecanismo de conexión entre aplicaciones de inteligencia artificial y sistemas empresariales."
published: true
---

Tiempo de lectura: 5 min

A medida que incorporamos modelos de lenguaje a las aplicaciones empresariales, aumenta el número de sistemas con los que estas necesitan interactuar. Un asistente puede requerir acceso a documentación, consultar información sobre un cliente o solicitar una operación a una aplicación de gestión.

Model Context Protocol (MCP) proporciona un mecanismo común para establecer parte de estas interacciones. Me parece interesante analizar qué problemas de integración aborda y cómo podemos aprovecharlo dentro de una arquitectura empresarial.

Tomaré como referencia la [especificación del 25 de noviembre de 2025](https://modelcontextprotocol.io/specification/2025-11-25/architecture), que permite examinar estas cuestiones sin depender de las particularidades de un proveedor de modelos.

## La arquitectura del protocolo

Consideremos una organización que desarrolla un asistente para ayudar a sus técnicos de mantenimiento. El asistente necesita consultar manuales, conocer el historial de intervenciones de un equipo y, en algunos casos, registrar una solicitud de reparación.

Una opción consiste en incorporar a la aplicación las integraciones con cada uno de los sistemas que proporcionan estas capacidades.

Si posteriormente desarrollamos otros asistentes que necesitan utilizar la misma información, podemos encontrarnos con la necesidad de reproducir parte del trabajo de integración.

MCP propone una arquitectura en la que una aplicación, denominada host, gestiona clientes que mantienen conexiones con servidores MCP. El host coordina el acceso a los modelos, la utilización del contexto y las políticas de interacción. Cada cliente gestiona su comunicación con un servidor y negocia con él las capacidades del protocolo.

En nuestro ejemplo, podríamos disponer de un servidor para consultar documentación técnica y otro para interactuar con la aplicación de mantenimiento. Diferentes aplicaciones de IA podrían utilizar estos servidores mediante clientes compatibles.

La especificación utiliza JSON-RPC y contempla mecanismos de transporte como stdio y Streamable HTTP. El primero permite establecer comunicación mediante los flujos estándar de un proceso; el segundo permite realizarla sobre HTTP.

La elección del transporte afecta al despliegue, al aislamiento de procesos y a la forma de establecer las conexiones, aunque las capacidades ofrecidas por el servidor pueden ser equivalentes.

## Las capacidades de integración

La especificación contempla tres tipos de capacidades de servidor que conviene distinguir.

Los recursos (*resources*) permiten identificar mediante URI información que el cliente puede recuperar. En nuestro ejemplo, un recurso podría representar un manual técnico correspondiente a una versión concreta de un equipo. La aplicación decide cómo utilizar esa información en el contexto de la tarea.

Las herramientas (*tools*) ofrecen operaciones que pueden descubrirse e invocarse a través del protocolo. Una herramienta podría consultar las intervenciones registradas para un equipo o solicitar la creación de una orden de reparación.

Su descripción y el esquema de sus argumentos ayudan a la aplicación de IA a determinar cómo utilizarla. No garantizan que el modelo elija una operación adecuada ni que los valores de sus argumentos sean correctos desde el punto de vista del negocio.

Por último, los servidores pueden proporcionar plantillas de instrucciones (*prompts*) que los usuarios seleccionan y personalizan para determinadas tareas.

Estas capacidades permiten separar parte de la lógica de integración del código de cada asistente. No todos los servidores necesitan ofrecerlas todas y los clientes deben tener en cuenta las capacidades que se hayan negociado durante el establecimiento de la comunicación.

## La relación con las APIs empresariales

Supongamos que la aplicación de mantenimiento dispone ya de una API HTTP para gestionar las órdenes de trabajo.

Podríamos implementar un servidor MCP que utilice esa API y exponga un conjunto reducido de herramientas adecuadas para las tareas del asistente.

Esta organización permite conservar las reglas de negocio y las garantías de la API existente. El servidor MCP se encarga de adaptar las operaciones a un mecanismo de interacción que las aplicaciones de IA pueden utilizar de manera común.

Conviene evitar que la adaptación consista simplemente en exponer todas las operaciones de la API. Una interfaz diseñada para una aplicación convencional puede incluir capacidades demasiado amplias para un asistente que solo necesita realizar algunas tareas.

También será necesario gestionar las diferencias entre los contratos. Una herramienta que solicita una reparación debería explicar si devuelve una orden confirmada o una solicitud pendiente de revisión.

El protocolo facilita el descubrimiento y la invocación de operaciones, pero la interpretación de sus resultados y la coordinación del proceso de negocio siguen siendo cuestiones de diseño.

## Identidad y seguridad

La incorporación de una interfaz MCP introduce un nuevo límite de confianza en la arquitectura.

En las conexiones HTTP, la especificación contempla un mecanismo de [autorización](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) basado en estándares de OAuth. Esto permite establecer cómo puede un cliente obtener y utilizar credenciales para acceder a un servidor protegido.

Sin embargo, la autorización de acceso al servidor no implica necesariamente autorización para realizar cualquier operación que este ofrezca. En nuestro ejemplo, un técnico puede estar autorizado a consultar el historial de un equipo sin estarlo para modificar su planificación de mantenimiento.

El servidor y los sistemas de negocio deben aplicar las restricciones correspondientes a cada operación, verificar los datos recibidos y proteger las credenciales utilizadas en las integraciones posteriores. Un token emitido para acceder al servidor MCP no debería reenviarse directamente a otro servicio para el que no fue emitido.

También hay que considerar la información que se devuelve a la aplicación de IA. Un manual o el texto de una incidencia pueden contener instrucciones que intenten influir indebidamente en el comportamiento del modelo. Los datos recuperados deben tratarse como información procedente de otra fuente, sin concederles autoridad para modificar las políticas del asistente.

Para determinadas acciones puede ser conveniente que el host requiera una confirmación del usuario. La comprobación de permisos en el sistema que ejecuta la operación seguirá siendo necesaria.

## Una perspectiva arquitectónica

Creo que una de las principales aportaciones de MCP es facilitar la reutilización de mecanismos de acceso a información y operaciones desde distintas aplicaciones de IA.

Su incorporación debe valorarse junto con las capacidades de integración que ya existen en la organización. En una aplicación que únicamente utiliza un servicio conocido y estable, una integración directa puede resultar suficiente. Cuando varios asistentes necesitan acceder a capacidades compartidas, una interfaz común puede reducir el esfuerzo de integración.

La decisión dependerá también de cómo gestionemos los contratos, la identidad, los límites de actuación y la operación de los servidores. Estas responsabilidades seguirán formando parte de la arquitectura de la solución.

## Referencias

- Model Context Protocol (2025-11-25). [Architecture](https://modelcontextprotocol.io/specification/2025-11-25/architecture).
- [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports).
- [Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources), [Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) y [Prompts](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts).
- [Authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) y [Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices).
