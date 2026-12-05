---
layout: post
title: "AWS re:Invent 2026: de construir agentes a operarlos de forma fiable"
date: 2026-12-05
slug: aws-reinvent-2026-operating-ai-agents
categories: [architecture, ai, cloud]
tags: [aws-reinvent, ai-agents, ai-architecture, reliability-engineering]
author: "Alberto Ruiz"
excerpt: "Una lectura arquitectónica de re:Invent 2026: autoridad, recuperación, evaluación y coste de las tareas en sistemas agénticos."
image: /assets/images/posts/aws-reinvent-2026-operating-ai-agents/header.webp
image_alt: "Plataforma de orquestación de agentes conectada a módulos de seguridad, recuperación, evaluación, monitorización y costes."
published: true
---

Tiempo de lectura: 5 min

En el [artículo anterior](/es/blog/2026/12/03/not-every-process-needs-an-ai-agent/) reflexionaba sobre las circunstancias en las que puede estar justificada la incorporación de un agente de inteligencia artificial a un proceso empresarial.

Algunas de las novedades presentadas esta semana en AWS re:Invent permiten profundizar en otra cuestión: cómo diseñar y operar estos sistemas una vez que hemos decidido incorporarlos a la solución.

En su artículo [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), Matt Wood recoge algunas de las iniciativas de AWS en este ámbito.

Buena parte de los problemas que aborda resultarán familiares a quienes trabajan en arquitectura de software y sistemas distribuidos: la gestión de errores, el control de acceso, la observabilidad o la optimización del rendimiento y los costes.

La capacidad de los modelos para decidir durante la ejecución qué acciones realizar introduce, sin embargo, algunas particularidades que merece la pena considerar.

## La autoridad de los agentes

Una de las propuestas que me parece más interesante es AWS Greenlight, presentado en preview. El servicio utiliza técnicas de razonamiento automatizado para ayudar a traducir políticas y procedimientos empresariales a reglas deterministas, identificar posibles inconsistencias y establecer mecanismos de control sobre las actuaciones de los agentes.

Pensemos en un agente que participa en la conciliación de facturas de proveedores. Puede consultar pedidos, interpretar documentación y analizar discrepancias entre los importes facturados y las mercancías recibidas.

Dependiendo de las políticas de la organización, podría estar autorizado a resolver determinadas discrepancias, mientras que otras requerirían la intervención de un responsable financiero.

Estas restricciones deben aplicarse con independencia de las conclusiones a las que llegue el modelo durante su razonamiento.

AWS ha presentado también nuevas funciones de IAM, todavía en preview, que permiten identificar individualmente a los agentes utilizando los mecanismos existentes de roles y políticas de acceso. Esto ayuda a gestionar sus permisos y determinar qué agente ha realizado cada operación.

A medida que una organización incorpora agentes a diferentes procesos, puede resultar conveniente gestionar de forma centralizada sus identidades y permisos. Las reglas que determinan, por ejemplo, en qué condiciones puede realizarse un ajuste contable deberán seguir aplicándose en los sistemas financieros, con independencia de que la operación la solicite un agente, un usuario u otra aplicación.

## Cuando una ejecución falla

AWS Agent Registry, disponible desde agosto de 2026, incorpora ahora nuevas funciones de gestión centralizada. Entre ellas se encuentra la posibilidad de poner en cuarentena un agente que se ejecuta en Amazon Bedrock AgentCore Runtime, interrumpiendo sus sesiones activas e impidiendo que se inicien otras nuevas.

Esta funcionalidad, anunciada en disponibilidad general, permite intervenir cuando se detecta un comportamiento anómalo.

La interrupción de un agente puede ser relativamente sencilla desde el punto de vista de la plataforma. Determinar en qué situación quedan los procesos en los que estaba interviniendo puede resultar bastante más complejo.

Supongamos que nuestro agente de conciliación de facturas ha solicitado el registro de un ajuste contable y su ejecución se interrumpe antes de recibir la confirmación del sistema financiero.

Para continuar el proceso necesitamos determinar si el ajuste se ha registrado. Repetir la operación sin comprobarlo podría duplicar el movimiento contable.

Desde re:Invent 2025, AWS dispone de mecanismos de ejecución duradera mediante Lambda durable functions. Su utilización en workflows agénticos permite conservar el progreso de la ejecución y recuperarla ante determinadas interrupciones.

Cuando existen operaciones sobre sistemas externos, la recuperación plantea problemas conocidos de los sistemas distribuidos. En función del proceso, será necesario diseñar operaciones idempotentes, mecanismos de reconciliación y, cuando proceda, acciones de compensación.

## Evaluar y observar el comportamiento

Amazon CloudWatch Omni, presentado en septiembre de este año, incorpora ahora funciones para realizar experimentos sobre agentes y gestionar objetivos de nivel de servicio (SLO).

Los experimentos permiten evaluar una nueva versión de un agente utilizando conjuntos de casos de prueba e incorporar criterios de aceptación al proceso de despliegue.

En estos sistemas, una modificación del modelo, de las instrucciones o de las herramientas disponibles puede alterar el comportamiento del agente ante situaciones que anteriormente resolvía de forma satisfactoria. Las pruebas de regresión adquieren, por tanto, especial importancia.

La incorporación de objetivos de nivel de servicio nos lleva a considerar cómo podemos aplicar algunas prácticas de ingeniería de fiabilidad (SRE) a la operación de los agentes.

Tradicionalmente hemos utilizado indicadores como la disponibilidad, la latencia o la tasa de errores para evaluar el funcionamiento de los servicios. En un sistema agéntico necesitamos considerar además la calidad de las tareas realizadas.

Un agente de conciliación de facturas puede completar todas sus ejecuciones sin errores técnicos y, sin embargo, interpretar incorrectamente determinadas discrepancias.

También debemos ser cuidadosos al interpretar los indicadores del proceso de negocio. Por ejemplo, una reducción del número de casos escalados a un responsable financiero podría ser consecuencia de una mejora en el desempeño del agente, pero también de una aplicación incorrecta de los criterios de escalado.

La elección de estos indicadores y la forma de evaluar los resultados serán decisiones importantes en el diseño de la solución.

## La economía de los sistemas agénticos

Otro aspecto que destacaría de re:Invent es la atención que AWS está dedicando al coste de las tareas realizadas por los agentes.

Amazon Bedrock AgentCore permite ahora, mediante una nueva funcionalidad en preview, estimar los costes de ejecución por agente, sesión y traza, incluyendo el consumo de modelos y otros recursos utilizados durante la ejecución.

Por su parte, Amazon Bedrock Gateway, todavía en preview de acceso restringido, ofrece mecanismos para gestionar desde un punto común el acceso a diferentes modelos y seleccionar el más adecuado para cada petición mediante enrutamiento inteligente.

Un modelo con un precio por token inferior puede necesitar más iteraciones para resolver una tarea, realizar más llamadas a herramientas o generar resultados que requieran una mayor intervención humana.

Desde el punto de vista arquitectónico, me parece más útil conocer cuánto cuesta resolver satisfactoriamente una tarea.

En el caso de la conciliación de facturas, podríamos comparar diferentes configuraciones del agente calculando el coste total de las ejecuciones, incluidos los intentos fallidos y el trabajo de revisión necesario, y dividiéndolo entre el número de facturas correctamente conciliadas.

Si tenemos en cuenta también el tiempo de resolución, dispondremos de criterios más adecuados para valorar la eficiencia de las distintas alternativas arquitectónicas.

## Una perspectiva de ingeniería

Al examinar las novedades presentadas en re:Invent, encontramos muchos conceptos y prácticas que llevamos años utilizando en la ingeniería de software y en la operación de sistemas distribuidos.

Disponer de servicios comunes de autorización, evaluación, observabilidad y gestión de costes puede simplificar considerablemente la operación de los agentes, especialmente en organizaciones donde diferentes equipos desarrollan aplicaciones de inteligencia artificial.

Algunas de estas tecnologías todavía se encuentran en preview. Habrá que valorar su evolución y estudiar, en cada caso, qué responsabilidades podemos trasladar a estas plataformas y cuáles deben permanecer en los propios sistemas empresariales.

Creo que la experiencia acumulada en arquitectura de software, seguridad e ingeniería de fiabilidad puede ser especialmente valiosa para abordar los problemas particulares que plantea la incorporación de agentes de IA a los procesos de negocio.

## Referencias

- AWS. [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/).
- AWS. [AWS Greenlight (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/).
- AWS. [IAM support for agent and workload identity (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/).
- AWS. [AWS Agent Registry: disponibilidad general](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-agent-registry-generally-available/).
- AWS. [AWS Agent Registry fleet view for centralized agent governance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/).
- AWS. [Building fault-tolerant multi-agent AI workflows with AWS Lambda durable functions](https://aws.amazon.com/blogs/compute/building-fault-tolerant-multi-agent-ai-workflows-with-aws-lambda-durable-functions/).
- AWS. [Amazon CloudWatch Omni: agent experiments, agent cost, and SLOs](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/).
- AWS. [Amazon Bedrock AgentCore cost visibility and lower-cost evaluations](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/).
- AWS. [Amazon Bedrock Gateway and smart routing (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/).
