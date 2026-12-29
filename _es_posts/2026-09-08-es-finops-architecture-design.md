---
layout: post
title: "FinOps desde el diseño de la arquitectura"
date: 2026-09-08
slug: finops-architecture-design
categories: [architecture, cloud]
tags: [finops, cloud-cost, unit-economics, cloud-architecture]
author: "Alberto Ruiz"
excerpt: "Relacionar el coste de los servicios tecnológicos con las decisiones arquitectónicas y el valor que proporcionan al negocio."
image: /assets/images/posts/finops-architecture-design/header.webp
image_alt: "Balanza de precisión que compara un conjunto de pesas de latón con un componente informático."
published: true
---

Tiempo de lectura: 4 min

El coste de una solución cloud depende de decisiones que tomamos mucho antes de que comience a utilizarse en producción.

La cantidad de información que almacenamos, la forma de distribuir el procesamiento, el número de solicitudes que realizan nuestros componentes y las garantías de disponibilidad que queremos proporcionar pueden influir considerablemente en el consumo de recursos.

Por ello, creo que FinOps tiene una relación estrecha con la arquitectura de las soluciones.

## Comprender qué genera el coste

El [marco de trabajo de la FinOps Foundation](https://www.finops.org/framework/) plantea una forma de colaboración entre las áreas responsables del negocio, la tecnología y las finanzas para gestionar el valor de los servicios tecnológicos.

Pensemos en una empresa que proporciona informes sobre el consumo energético de diferentes instalaciones. Su aplicación recibe mediciones de forma continua, conserva los datos y permite generar informes para los clientes.

Podemos estimar el coste de cada componente a partir de los volúmenes de información, las operaciones previstas y los mecanismos de facturación de los servicios utilizados.

No obstante, las decisiones que adoptemos al diseñar la solución determinarán en buena medida esos volúmenes.

Si conservamos durante años todas las mediciones con su resolución original y generamos los informes consultándolas directamente, el coste será diferente del que obtendríamos almacenando datos agregados para determinados usos.

La agregación puede reducir el esfuerzo de procesamiento, aunque quizá impida realizar análisis que necesiten la información detallada. La política de conservación debe responder a las necesidades de los consumidores y a los requisitos aplicables.

## Relacionar costes y resultados

La factura mensual de una aplicación proporciona información importante, pero puede resultar difícil interpretar su evolución si no conocemos la actividad que realiza.

Podemos establecer indicadores como el coste por instalación gestionada, por informe generado o por volumen de datos procesado. La disciplina de [unit economics](https://www.finops.org/framework/capabilities/unit-economics/) permite relacionar el consumo tecnológico con unidades relevantes para el negocio.

Supongamos, utilizando cifras ilustrativas, que una aplicación tiene un coste mensual atribuible de 6.000 euros y genera 20.000 informes correctamente. El coste medio por informe sería de 0,30 euros.

Si al mes siguiente el coste aumenta hasta 7.200 euros y se generan 30.000 informes, el coste medio disminuye hasta 0,24 euros. El incremento de la factura puede ser razonable si responde al crecimiento de una actividad que aporta valor.

El cálculo debe incorporar de forma coherente los costes compartidos, los trabajos fallidos y las demás capacidades que utilicen los mismos recursos. Si parte de la infraestructura sirve a otros procesos, será necesario establecer criterios de asignación.

## Diseñar mecanismos de control

Podemos facilitar el seguimiento de los costes desde el principio mediante una organización de recursos que permita identificar sus responsables y los procesos a los que dan soporte.

También conviene disponer de información sobre el volumen de trabajo realizado por las aplicaciones. Las métricas de negocio pueden complementar los datos de facturación y ayudar a interpretar sus variaciones.

Los presupuestos y las alertas son útiles, pero no siempre constituyen límites efectivos de consumo. En algunos servicios, la información de facturación llega con cierto retraso.

Si una aplicación puede generar un número elevado de operaciones automáticamente, puede ser necesario incorporar límites de concurrencia, cuotas y mecanismos para controlar el volumen de trabajo que acepta.

Estas decisiones adquieren especial importancia en aplicaciones de IA que pueden realizar múltiples inferencias o invocaciones de herramientas para completar una tarea.

## Los compromisos de la arquitectura

Reducir el coste de una aplicación no consiste necesariamente en seleccionar los recursos más baratos.

Una solución que utiliza menos capacidad, pero no puede atender el volumen de solicitudes requerido, puede ocasionar costes para el negocio superiores al ahorro de infraestructura.

También hay que considerar el esfuerzo necesario para operar las diferentes alternativas. Un servicio gestionado puede resultar más caro en términos de facturación y, sin embargo, reducir el trabajo que dedica el equipo a mantenerlo.

En el artículo sobre [plataformas de ejecución cloud](/es/blog/2026/06/10/kubernetes-paas-serverless-selection/) analizaba algunas de estas diferencias.

Creo que las decisiones económicas deberían valorarse junto con los demás atributos de calidad de la arquitectura. Necesitamos conocer qué condiciones debe satisfacer el sistema y qué costes estamos dispuestos a asumir para preservarlas.

## Una responsabilidad continuada

Las estimaciones realizadas durante el diseño deben revisarse cuando disponemos de información real sobre el uso de la solución.

La colaboración entre los responsables del negocio, los equipos técnicos y las áreas financieras permite examinar si los costes se corresponden con las necesidades que justificaron la arquitectura.

Incorporar esta información al proceso habitual de evolución del software ayuda a identificar oportunidades de mejora sin convertir el ahorro en un objetivo independiente del valor que proporciona la aplicación.

## Referencias

- FinOps Foundation. [FinOps Framework](https://www.finops.org/framework/).
- FinOps Foundation. [Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/).
