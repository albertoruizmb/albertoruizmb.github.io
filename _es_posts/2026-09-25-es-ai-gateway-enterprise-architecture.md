---
layout: post
title: "AI Gateway: una pieza de la arquitectura empresarial de IA"
date: 2026-09-25
slug: ai-gateway-enterprise-architecture
categories: [architecture, ai]
tags: [ai-gateway, llm, governance, ai-architecture]
author: "Alberto Ruiz"
excerpt: "La intermediación de las llamadas a modelos como mecanismo de gobierno, observabilidad y gestión de consumo."
image: /assets/images/posts/ai-gateway-enterprise-architecture/header.webp
image_alt: "Vestíbulo de una terminal contemporánea con varios corredores que confluyen en un acceso central."
published: true
---

Tiempo de lectura: 4 min

Cuando varios equipos de una organización incorporan modelos de lenguaje a sus aplicaciones, suelen aparecer necesidades comunes relacionadas con la gestión de credenciales, el acceso a los modelos, la observación de su utilización y el control del consumo.

Podemos resolver estas cuestiones de manera independiente en cada aplicación o proporcionar mecanismos compartidos que faciliten la aplicación de determinadas políticas.

El concepto de AI Gateway permite abordar parte de este trabajo mediante un componente situado entre las aplicaciones consumidoras y los servicios de IA.

## Una interfaz para diferentes consumidores

Consideremos una organización en la que distintas áreas desarrollan asistentes para consultar documentación, clasificar solicitudes y preparar informes.

Cada aplicación puede utilizar modelos diferentes según sus necesidades de calidad, latencia y coste. También puede haber restricciones sobre qué información puede enviarse a determinados proveedores.

Un gateway puede proporcionar interfaces de acceso a los modelos autorizados, aplicar políticas relacionadas con la identidad del consumidor y dirigir las solicitudes hacia los servicios correspondientes.

Existen desde hace tiempo propuestas de este tipo. En mayo de 2024, Microsoft presentó capacidades específicas para IA generativa en [Azure API Management](https://techcommunity.microsoft.com/blog/appsonazureblog/genai-gateway-accelerator/4154336/), incluyendo mecanismos para gestionar el tráfico dirigido a servicios de modelos.

La utilización de un gateway no implica que todas las aplicaciones deban emplear el mismo modelo ni que los proveedores sean intercambiables.

Una interfaz común puede facilitar la adaptación de formatos de solicitudes y respuestas. Sin embargo, las diferencias entre modelos en el tratamiento del contexto, las herramientas, la generación estructurada o el comportamiento de las respuestas siguen teniendo consecuencias para las aplicaciones.

Si necesitamos sustituir un modelo, deberíamos comprobar que la solución mantiene las propiedades que justificaron su elección inicial.

## Aplicar políticas de consumo

La utilización de modelos de lenguaje introduce algunas diferencias respecto a las APIs convencionales.

Dos solicitudes pueden requerir cantidades de procesamiento muy diferentes según el tamaño de su contexto, la longitud de la respuesta y las características del modelo utilizado.

Por ello, además del número de solicitudes, puede resultar útil establecer límites relacionados con el consumo de tokens, la concurrencia o los presupuestos asignados a cada aplicación.

Un gateway puede recopilar información que permita atribuir parte del consumo a los equipos que lo generan. También puede rechazar determinadas solicitudes cuando superan las condiciones establecidas.

Conviene comprender cómo se calculan y actualizan estos límites. El consumo real de una respuesta puede no conocerse hasta que termina la inferencia, y los límites distribuidos pueden presentar diferencias temporales.

Para controlar el coste de un agente que realiza varias inferencias, la aplicación necesitará también mecanismos que limiten la duración y el número de operaciones de la tarea completa.

## Seguridad y tratamiento de información

La intermediación de las llamadas permite aplicar determinadas políticas de acceso y protección de la información.

Por ejemplo, una organización podría impedir que una aplicación utilice un proveedor que no está autorizado para tratar cierto tipo de datos. Para hacerlo necesitará una forma confiable de determinar las características de la solicitud y aplicar las restricciones correspondientes.

La capacidad de inspeccionar los mensajes también introduce responsabilidades. Los prompts y las respuestas pueden contener datos personales, información comercial o resultados obtenidos de otros sistemas.

No debería registrarse indiscriminadamente su contenido. Conviene definir qué información se necesita para diagnosticar problemas y gestionar el consumo, y establecer criterios de acceso, filtrado y retención.

El gateway puede comprobar algunas condiciones de seguridad, pero la aplicación sigue siendo responsable de las autorizaciones de negocio y del tratamiento de los resultados generados por el modelo.

## La operación del gateway

Al situar un componente común en el camino de las solicitudes, introducimos una dependencia adicional.

Será necesario evaluar su capacidad, su disponibilidad y las consecuencias de una interrupción. Los mecanismos de recuperación deben respetar las restricciones de los consumidores, especialmente cuando una solicitud no puede enviarse a un modelo alternativo por motivos de seguridad o calidad.

Una respuesta que se obtiene de otro modelo después de un fallo no es necesariamente equivalente a la que habría generado el primero. Conviene evaluar las alternativas antes de incorporarlas a una política automática de recuperación.

## Una capacidad compartida

Creo que un AI Gateway puede aportar valor cuando varias aplicaciones comparten necesidades de acceso, gobierno y observación que justifican mantener una infraestructura común.

En aplicaciones de alcance reducido, una integración directa con el proveedor puede resultar suficiente. La decisión debería considerar tanto el esfuerzo que se evita en cada aplicación como las responsabilidades que asumimos al introducir el componente compartido.

El gateway proporciona un punto desde el que aplicar determinadas políticas sobre las interacciones con los modelos. Su utilidad depende de cómo se integra con los mecanismos de identidad, evaluación, seguridad y operación del resto de la arquitectura.

## Referencias

- Microsoft (2024). [GenAI Gateway Accelerator](https://techcommunity.microsoft.com/blog/appsonazureblog/genai-gateway-accelerator/4154336/).
- Microsoft (2024). [Building a Multi-tenant GenAI gateway using APIM](https://devblogs.microsoft.com/frontier-engineering/multitenant-genai-gateway-using-apim/).
