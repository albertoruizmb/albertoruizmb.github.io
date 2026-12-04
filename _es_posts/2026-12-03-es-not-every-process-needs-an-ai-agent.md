---
layout: post
title: "No todo proceso necesita un agente de IA"
date: 2026-12-03
slug: not-every-process-needs-an-ai-agent
categories: [architecture, ai]
tags: [ai-agents, ai-architecture, software-architecture, workflows]
author: "Alberto Ruiz"
excerpt: "Criterios arquitectónicos para decidir cuándo delegar decisiones en agentes de IA y cuándo utilizar workflows o soluciones deterministas."
image: /assets/images/posts/not-every-process-needs-an-ai-agent/header.webp
image_alt: "Tres bloques con símbolos de un workflow, un agente de IA y mecanismos de automatización sobre un diagrama de procesos."
published: true
---

Tiempo de lectura: 8 min

Cuando se plantea automatizar un proceso empresarial con inteligencia artificial, es habitual que la conversación derive hacia el diseño de un agente: qué herramientas necesita, con qué sistemas debe integrarse o cómo se va a coordinar con otros agentes. Antes de entrar en esas cuestiones merece la pena preguntarse si realmente necesitamos un agente.

Pensemos en la gestión de reclamaciones de clientes. Un modelo de lenguaje puede interpretar el relato de un cliente, identificar el producto al que se refiere y extraer los datos necesarios para tramitar su reclamación. Hasta aquí tenemos un buen caso de uso de IA. Ahora bien, si las condiciones para autorizar una devolución están recogidas en las políticas comerciales de la empresa, ¿qué ganamos dejando que el modelo decida cómo aplicarlas?

Estaríamos introduciendo incertidumbre en una decisión para la que ya disponemos de reglas.

## ¿Dónde reside la lógica de decisión?

El término agente se utiliza para describir sistemas bastante diferentes. En su artículo [Building effective agents](https://www.anthropic.com/research/building-effective-agents), publicado en diciembre de 2024, Anthropic estableció una distinción arquitectónica útil: en un workflow, la coordinación del modelo y sus herramientas está definida por el software; en un agente, el modelo tiene capacidad para dirigir su propia ejecución.

La distinción no siempre es tan evidente. Un workflow puede contener bucles, ramas condicionales y actividades en paralelo, e incluso invocar agentes para resolver determinadas tareas. También puede tomar una ruta u otra en función del resultado de una clasificación realizada por un LLM. En ese caso, el software sigue controlando el proceso aunque el resultado de la clasificación sea probabilístico.

Para diseñar el sistema necesitamos saber quién decide qué acción se realiza a continuación y con arreglo a qué criterios.

Si sabemos cómo calcular la prioridad de una incidencia o aplicar un descuento, podemos expresar esa lógica en código o mediante un motor de reglas. Si conocemos las dependencias entre actividades y las condiciones para pasar de un estado a otro, podemos utilizar un motor de workflows. En ambos casos es posible incorporar modelos de IA para interpretar información sin modificar necesariamente la lógica que gobierna el proceso.

En planificación logística también es frecuente tomar decisiones durante la ejecución. Si los objetivos y las restricciones pueden formalizarse, un algoritmo de optimización puede ser más adecuado que un LLM para determinar un itinerario.

Podemos distinguir entre la incertidumbre semántica —la dificultad de interpretar la información disponible— y la necesidad de determinar durante la ejecución qué acciones realizar, más allá de las rutas previstas por el proceso.

| | Baja incertidumbre semántica | Alta incertidumbre semántica |
|---|---|---|
| Rutas de actuación previstas | Código, reglas y workflows. | Workflows con capacidades de IA. |
| Necesidad de explorar alternativas de actuación | Búsqueda, planificación u optimización. | Agentes de IA como posible alternativa. |

La matriz es orientativa. Las alternativas pueden coexistir, y un problema puede cambiar de cuadrante al descomponerlo en actividades. Su utilidad está en separar la dificultad de interpretar una situación de la dificultad de decidir cómo actuar ante ella.

## La mínima autonomía necesaria

Al incorporar un agente a una solución le delegamos parte de las decisiones que, en otras arquitecturas, quedarían a cargo del código, las reglas de negocio o el motor de workflows.

Delegar esas decisiones puede facilitar el tratamiento de situaciones imprevistas. También cambia nuestra manera de evaluar el sistema, estimar el coste de una ejecución y analizar lo sucedido cuando algo falla.

Como criterio de diseño, podríamos hablar de un **principio de mínima autonomía necesaria**: delegar en un agente únicamente aquellas decisiones para las que se pueda demostrar una ventaja frente a las alternativas menos autónomas.

El uso de un agente puede estar justificado desde el principio. El alcance de su autonomía dependerá de las responsabilidades para las que aporte valor.

Las alternativas deterministas también tienen riesgos: las reglas pueden estar mal definidas o su implementación contener errores. La evaluación deberá tener en cuenta los modos de fallo de cada solución.

## Un ejemplo: la gestión de incidencias de TI

Imaginemos una organización que quiere reducir el tiempo de diagnóstico y resolución de incidencias. Dispone ya de un sistema de ticketing, herramientas de monitorización, documentación técnica y procedimientos de intervención automatizados.

El registro de una incidencia, su estado, el cálculo de la prioridad según la criticidad del servicio y los acuerdos de nivel de servicio (SLA) son responsabilidades que pueden mantenerse en el sistema de gestión y en su lógica de negocio.

Un modelo de lenguaje puede interpretar la descripción del usuario, extraer los síntomas e identificar las aplicaciones afectadas. El workflow puede validar la estructura del resultado y solicitar información adicional cuando falten datos. Para localizar documentación o procedimientos relevantes, se puede recurrir a un buscador o a un sistema de generación aumentada por recuperación (RAG).

Cuando se identifica un problema conocido y se comprueban las condiciones para aplicar su procedimiento de resolución, la automatización convencional puede ejecutar las operaciones autorizadas.

La situación cambia cuando no conocemos la causa de la incidencia.

Supongamos que una aplicación empieza a responder de forma intermitente con errores HTTP 503. Una primera consulta a las métricas puede sugerir saturación, pero también podrían estar fallando las comprobaciones de disponibilidad de una dependencia. Si aparece un cambio reciente de configuración, habrá que contrastar esa hipótesis con los registros y con el estado de otros servicios. La siguiente consulta dependerá de lo que encontremos en la anterior.

Mantener un árbol de decisión que cubra todas esas combinaciones de síntomas puede resultar costoso. En casos como este cabe considerar un agente de diagnóstico que consulte distintas fuentes, formule hipótesis y busque evidencias para confirmarlas o descartarlas.

El agente podría disponer de acceso de solo lectura a las fuentes necesarias, limitado al ámbito de la incidencia. Su resultado sería un diagnóstico provisional, acompañado de las evidencias disponibles, una propuesta de actuación y las incertidumbres que no haya podido resolver.

El workflow conservaría el estado oficial de la incidencia y el control del proceso. Si el agente agota su presupuesto de consultas o no encuentra evidencias suficientes, se escalaría la incidencia al equipo de soporte. Si propone un cambio, las políticas de autorización determinarían si puede ejecutarse automáticamente o requiere la aprobación de una persona autorizada.

## ¿Cómo justificamos la decisión?

En una revisión de arquitectura, la propuesta de introducir un agente debería ir acompañada de una explicación de qué problema resuelve y qué alternativas se han considerado. Afirmar que el proceso es complejo o que requiere razonamiento aporta poca información para tomar esa decisión.

La siguiente tabla recoge algunas cuestiones para esa evaluación:

| Dimensión | Cuestiones de diseño |
|---|---|
| Formalización | Qué decisiones pueden expresarse mediante reglas, algoritmos o workflows. |
| Incertidumbre y variabilidad | Qué información requiere interpretación y qué acciones no pueden anticiparse razonablemente. |
| Verificabilidad | Qué evidencias permiten aceptar o rechazar un resultado. |
| Impacto y reversibilidad | Qué consecuencias tiene un error y cómo pueden contenerse o compensarse. |
| Gobierno y operación | Qué autoridad se delega y cómo se controla, observa y recupera la ejecución. |
| Economía | Qué mejora se espera obtener y cuál es su coste total. |

Algunas de estas dimensiones recogen restricciones de obligado cumplimiento. Por ejemplo, las políticas de autorización deben respetarse con independencia de las mejoras de productividad que se puedan conseguir.

En el ejemplo anterior, el agente podría resolver casos que el workflow no consigue resolver, pero ¿con qué frecuencia se producen?, ¿cuánto tiempo de diagnóstico ahorra?, ¿cuánto trabajo adicional requiere revisar sus conclusiones?

Una forma de justificar su incorporación sería comparar su comportamiento con el de un workflow enriquecido con búsqueda y clasificación, utilizando un conjunto representativo de incidencias históricas. Además de la calidad del diagnóstico, interesaría medir el tiempo de resolución, el coste por incidencia y la intervención humana requerida. También habría que incluir casos en los que la información disponible no permita alcanzar una conclusión.

La evaluación comparativa permite determinar si las ventajas observadas en una demostración técnica justifican su implantación.

## Los límites de la autonomía

En el caso del agente de diagnóstico, los permisos de modificación de producción deben restringirse en los servicios que ejecutan las operaciones, independientemente de las instrucciones del prompt. El mecanismo de ejecución también debe imponer los límites de tiempo y de llamadas a herramientas cuando su cumplimiento sea obligatorio.

Si una ejecución se interrumpe, hay que poder determinar qué operaciones se han realizado, cuáles siguen pendientes y cuáles pueden repetirse con seguridad. Cuando existen efectos externos, entran en juego cuestiones conocidas de los sistemas distribuidos, como la idempotencia y los mecanismos de compensación.

Para investigar un fallo necesitaremos el registro de las llamadas realizadas, sus resultados y las autorizaciones obtenidas. Una explicación posterior del modelo puede ayudar a interpretarlos, pero no acredita por sí misma lo sucedido.

Un ejemplo de cómo abordar parte de estos problemas se encuentra en [la arquitectura de Claude Managed Agents](https://www.anthropic.com/research/managed-agents), descrita por Anthropic en abril de 2026. La separación entre el componente que coordina al modelo y sus herramientas, el entorno de ejecución y el registro persistente de eventos facilita la recuperación independiente de componentes y permite mantener las credenciales fuera del entorno donde se ejecuta el código generado por el modelo.

Cuando intervienen varios agentes hay que considerar también su coordinación. Los patrones de orquestación recogidos en el [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) muestran distintas formas de abordar su coordinación. Separar responsabilidades entre agentes puede aportar ventajas, pero introduce nuevas interacciones y modos de fallo.

Cuando una actuación requiere autorización humana, la persona responsable necesita información suficiente para evaluar sus consecuencias y la posibilidad de rechazarla.

## Reflexión final

Los agentes de IA permiten abordar actividades cuya automatización mediante procedimientos convencionales era difícil o costosa. Para aprovechar esa capacidad en una arquitectura empresarial, merece la pena estudiar cada actividad del proceso y determinar qué decisiones podemos delegar, con qué límites y qué mejora esperamos obtener. En muchos casos, una combinación de mecanismos de automatización será suficiente.

## Referencias

- Anthropic. [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (2024-12-19).
- Anthropic. [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) (2026-04-08).
- Microsoft Azure Architecture Center. [AI Agent Orchestration Patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns).
