---
layout: post
title: "Human-in-the-loop en sistemas de IA"
date: 2026-10-20
slug: human-in-the-loop-ai-systems
categories: [architecture, ai]
tags: [human-in-the-loop, ai-agents, oversight, ai-governance]
author: "Alberto Ruiz"
excerpt: "Diseñar la intervención humana atendiendo a las consecuencias de las decisiones, la incertidumbre y las necesidades del proceso."
image: /assets/images/posts/human-in-the-loop-ai-systems/header.webp
image_alt: "Una mano se dispone a accionar el interruptor de un mecanismo con un indicador luminoso."
published: true
---

Tiempo de lectura: 3 min

La posibilidad de incorporar decisiones automatizadas a un proceso empresarial plantea una cuestión que considero especialmente relevante: determinar en qué circunstancias debe intervenir una persona y qué información necesita para hacerlo.

En sistemas agénticos, esta intervención puede producirse antes de una operación, durante la ejecución de una tarea o al revisar los resultados obtenidos.

Su diseño debería formar parte de la arquitectura del proceso.

## La naturaleza de la decisión

Pensemos en una aplicación que ayuda a preparar propuestas de renovación de contratos de servicios.

El agente puede consultar información sobre el contrato existente, comparar las condiciones comerciales y preparar una propuesta para el cliente.

Estas operaciones tienen consecuencias diferentes. Consultar información autorizada puede ser una actividad habitual que no requiera aprobación adicional. Enviar al cliente una propuesta vinculante puede necesitar que una persona revise las condiciones que se ofrecen.

También puede ocurrir que el agente encuentre información contradictoria o no disponga de los datos necesarios para determinar una condición comercial.

En ese caso, convendría que solicitase ayuda antes de continuar.

La intervención humana puede responder, por tanto, a una política establecida sobre determinadas acciones o a circunstancias que aparecen durante la ejecución de una tarea.

## Presentar información suficiente

Supongamos que el agente prepara una propuesta y solicita al responsable comercial que la apruebe.

Una interfaz que únicamente muestre un botón de confirmación proporciona pocas garantías sobre la calidad de la decisión. La persona necesita conocer las condiciones de la propuesta, qué cambios introduce respecto al contrato anterior y qué información ha utilizado el agente.

También debería poder identificar las cuestiones que permanecen sin resolver.

Conviene presentar los datos relevantes de manera que puedan verificarse. En determinados casos será útil proporcionar enlaces a las fuentes o facilitar la comparación entre diferentes alternativas.

El objetivo no es que la persona reproduzca todo el trabajo realizado por el agente. Debemos facilitar que pueda valorar aquello que se encuentra dentro de su responsabilidad.

Si el número de aprobaciones resulta excesivo o la información es difícil de interpretar, las personas pueden terminar aceptando las propuestas sin revisarlas adecuadamente.

## Conservar el estado mientras esperamos

Una decisión humana puede requerir varias horas o días. No resulta necesario mantener durante ese tiempo una ejecución activa del modelo de lenguaje.

Podemos registrar el estado de la tarea, los resultados obtenidos y la decisión que se necesita, y recuperar el proceso cuando esa decisión esté disponible.

La aprobación debe asociarse a una operación concreta. Si el agente modifica posteriormente el importe o las condiciones de la propuesta, no debería reutilizar automáticamente la autorización anterior.

También será necesario comprobar que la persona que aprueba sigue disponiendo de las facultades correspondientes y que las condiciones del negocio no han cambiado mientras la tarea permanecía pendiente.

Estas cuestiones están relacionadas con el tratamiento del estado de ejecución y la autoridad que analizaba en el [artículo sobre identidad y permisos](/es/blog/2026/09/12/agentic-identity-permissions-authority/).

## Supervisar según el riesgo

En algunas tareas, la revisión de todos los resultados puede resultar poco proporcionada. La organización podría establecer controles automáticos y utilizar revisiones por muestreo para conocer cómo se comporta el agente.

En otras, las consecuencias de una actuación incorrecta pueden justificar una aprobación previa obligatoria.

La decisión dependerá de factores como la reversibilidad de la operación, su impacto sobre otras personas, la incertidumbre de la información utilizada y las garantías que proporcionan los controles técnicos.

La supervisión posterior no puede evitar una actuación que ya se ha realizado. Por tanto, no es una alternativa equivalente a la aprobación previa cuando existen efectos difíciles de revertir.

La [guía de OpenAI sobre construcción de agentes](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) analiza la intervención humana como uno de los mecanismos para gestionar operaciones de riesgo y situaciones en las que el agente necesita ayuda.

## Evaluar también la supervisión

Conviene comprobar qué sucede cuando una solicitud de aprobación no recibe respuesta, es rechazada o contiene cambios solicitados por la persona responsable.

También podemos observar cuántas propuestas requieren modificaciones y qué problemas consiguen detectar los revisores. Esta información permite revisar tanto la arquitectura del agente como la forma en que hemos diseñado su supervisión.

Una aprobación humana no exime al sistema de aplicar sus reglas de autorización ni garantiza que toda actuación sea correcta.

Creo que la supervisión resulta más útil cuando proporciona a las personas una capacidad real para decidir, modificar o detener las actuaciones que requieren su criterio. El diseño debería permitir que esa responsabilidad se ejerza con información suficiente y sin introducir un esfuerzo innecesario en las tareas que pueden automatizarse de forma fiable.

## Referencias

- OpenAI (2026). [A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/).
- NIST (2024). [AI Risk Management Framework: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
