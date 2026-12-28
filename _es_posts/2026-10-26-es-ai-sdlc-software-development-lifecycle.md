---
layout: post
title: "AI-SDLC: la incorporación de la IA al ciclo de desarrollo"
date: 2026-10-26
slug: ai-sdlc-software-development-lifecycle
categories: [engineering, ai]
tags: [ai-sdlc, software-engineering, ai, sdd, devops]
author: "Alberto Ruiz"
excerpt: "Incorporar IA al ciclo de desarrollo exige revisar el flujo de trabajo, los controles de calidad y las responsabilidades, no solo acelerar la escritura de código."
image: /assets/images/posts/ai-sdlc-software-development-lifecycle/header.webp
image_alt: "Línea de fabricación con etapas de mecanizado e inspección óptica de una pieza metálica."
published: true
---

Tiempo de lectura: 3 min

La generación de código es probablemente la manifestación más visible de la inteligencia artificial en la ingeniería de software. Sin embargo, centrar la transformación del desarrollo en esa actividad ofrece una visión parcial. Una parte importante del trabajo de un equipo consiste en entender necesidades, tomar decisiones, comprobar resultados y operar el software construido.

AI-SDLC es una denominación útil para explorar cómo se incorpora la inteligencia artificial a esas actividades. No designa un proceso universal ni obliga a sustituir las prácticas de ingeniería existentes. Su interés reside en analizar el ciclo completo y entender dónde la IA puede mejorar el trabajo sin deteriorar sus garantías.

## Del requisito a una decisión verificable

Durante el análisis, un modelo puede ayudar a identificar ambigüedades, explorar escenarios alternativos o proponer criterios de aceptación. No tiene, sin embargo, la autoridad para decidir qué necesita el negocio. Tampoco puede asegurar por sí solo que las restricciones relevantes hayan sido identificadas.

En el [artículo sobre Specification-Driven Development](/es/blog/2026/05/21/specification-driven-development-ai-agents/) abordaba la importancia de mantener la intención en artefactos persistentes. Ese principio cobra especial valor cuando la IA interviene en varias fases del desarrollo. Una especificación revisada permite relacionar las propuestas del agente con una necesidad reconocible y no solo con su interpretación de una conversación.

En el diseño, la IA puede explorar alternativas y ayudar a construir pruebas de concepto. La comparación debe apoyarse en restricciones reales, atributos de calidad y evidencias. Un diseño plausible no equivale a una arquitectura validada.

## Construcción y validación

El cambio más inmediato aparece en la implementación. Un agente puede modificar componentes, generar pruebas o preparar una migración. El equipo necesita delimitar su alcance, proporcionarle contexto y establecer qué cambios requieren revisión especial.

Imaginemos una modificación en un servicio de facturación que incorpora descuentos por volumen. El agente puede implementar las reglas y proponer casos de prueba. Pero una prueba generada a partir de la misma interpretación incorrecta que el código puede confirmar ese error en lugar de detectarlo.

Por eso es importante distinguir la generación de evidencias de su evaluación. Los criterios de aceptación deben proceder de la intención aprobada. Las pruebas de regresión, los análisis estáticos, las comprobaciones de seguridad y la revisión del cambio siguen siendo necesarios. Una validación independiente puede resultar especialmente útil cuando el agente ha modificado reglas de negocio o controles sensibles.

## Entrega y operación

En la integración continua, la IA puede ayudar a interpretar fallos y resumir cambios. También puede colaborar en la preparación de una entrega, pero el pipeline conserva su función de control. La capacidad del agente para recomendar una publicación no implica que deba tener permisos ilimitados para efectuarla.

Una separación clara entre los permisos de construcción y de despliegue ayuda a reducir el impacto de errores. Las políticas de protección de ramas, las comprobaciones reproducibles y los mecanismos de recuperación no deberían quedar sustituidos por la confianza en el modelo.

En operación, los modelos pueden correlacionar información de diagnóstico y proponer hipótesis sobre incidentes. Las recomendaciones deben contrastarse con métricas y registros reales. Una actuación sobre producción exige considerar el alcance de sus consecuencias y la posibilidad de revertirla.

El ciclo se completa cuando la información obtenida en producción vuelve al análisis y permite ajustar requisitos, pruebas y decisiones.

## Medir el flujo completo

El [informe DORA de 2025](https://dora.dev/research/2025/dora-report/) presenta la IA como un amplificador de las fortalezas y debilidades de una organización. Esta perspectiva resulta más interesante que limitar la medición a cuántas líneas de código se generan.

Un equipo puede producir cambios más rápidamente y acumular al mismo tiempo una cola de revisiones. También puede reducir el esfuerzo de implementación y aumentar el de mantenimiento si acepta soluciones poco coherentes con su arquitectura.

Conviene observar el tiempo desde una necesidad hasta su entrega, la estabilidad de los cambios, la frecuencia de retrabajo y la carga que soportan quienes revisan. Las métricas deben interpretarse conjuntamente y teniendo en cuenta el contexto.

## Una adopción proporcionada

No todos los equipos necesitan transformar simultáneamente todas sus actividades. Un primer paso razonable puede ser incorporar IA en tareas acotadas con resultados verificables y permisos limitados. A medida que exista evidencia de utilidad y fiabilidad, será posible ampliar su participación.

El [modelo de capacidades de IA de DORA](https://dora.dev/ai/capabilities-model/report/) ofrece una referencia para entender las condiciones organizativas que favorecen esa adopción.

En mi opinión, la aportación más relevante de AI-SDLC será facilitar una ingeniería más coherente si conseguimos mantener la relación entre intención, decisiones, implementación y evidencias. Acelerar una actividad aislada es relativamente sencillo. Mejorar el sistema de trabajo completo requiere bastante más criterio.
