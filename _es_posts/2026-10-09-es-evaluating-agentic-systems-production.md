---
layout: post
title: "Cómo evaluar un sistema agéntico antes de llevarlo a producción"
date: 2026-10-09
slug: evaluating-agentic-systems-production
categories: [architecture, ai]
tags: [ai-agents, evaluations, reliability, testing, ai-governance]
author: "Alberto Ruiz"
excerpt: "Cómo comprobar los resultados, la fiabilidad y los límites de actuación de un agente en condiciones representativas."
image: /assets/images/posts/evaluating-agentic-systems-production/header.webp
image_alt: "Módulo óptico sometido a pruebas de precisión en un banco de laboratorio con sensores e instrumentos de medición."
published: true
---

Tiempo de lectura: 4 min

Evaluar una aplicación agéntica requiere examinar tanto los resultados que genera el modelo de lenguaje como las operaciones que realiza sobre los sistemas con los que interactúa.

Un asistente puede proporcionar una respuesta aparentemente correcta y haber realizado operaciones innecesarias, utilizado información que no debería conocer o dejado incompleto el proceso solicitado por el usuario.

Por ello, conviene definir qué significa que una tarea se haya realizado satisfactoriamente antes de elegir los mecanismos de evaluación.

## El resultado de la tarea

Consideremos un agente que ayuda a tramitar cambios en las reservas de una compañía de transporte.

El usuario solicita cambiar la fecha de un viaje. El agente debe consultar la reserva, comprobar las condiciones aplicables, presentar las alternativas disponibles y realizar el cambio cuando disponga de la autorización necesaria.

Para evaluar el resultado, tendremos que comprobar si la reserva ha quedado modificada de acuerdo con lo solicitado, si se han aplicado correctamente las condiciones económicas y si se ha conservado la información que necesitan los demás sistemas.

La respuesta del agente al usuario constituye una parte de esa evaluación. Sin embargo, no deberíamos utilizarla como única evidencia de que se ha completado la operación.

En 2024, Shunyu Yao y sus colaboradores presentaron [tau-bench](https://arxiv.org/abs/2406.12045), un benchmark que representa interacciones entre usuarios y agentes con acceso a herramientas y reglas de negocio. Su evaluación incluye la comparación del estado final de los datos con el resultado esperado.

Esta perspectiva resulta especialmente relevante cuando un agente tiene capacidad para modificar sistemas externos.

## Preparar escenarios representativos

Podemos definir un conjunto de casos que incluya solicitudes habituales, situaciones ambiguas, restricciones de negocio y posibles fallos de las herramientas.

En nuestro ejemplo, convendría contemplar una reserva que admite cambios, otra cuyo billete no puede modificarse y una solicitud para la que existen varias fechas posibles. También deberíamos comprobar qué sucede cuando el sistema de reservas no responde después de recibir una petición de modificación.

Cada caso debería especificar las condiciones iniciales, la información disponible, el resultado admisible y las acciones que no deben realizarse.

No todas las tareas tienen una única secuencia de ejecución correcta. Un agente puede consultar dos fuentes en un orden distinto y obtener un resultado igualmente válido. La evaluación debería centrarse en las propiedades relevantes del proceso, evitando imponer detalles de implementación que no sean necesarios.

Conviene mantener separados los casos utilizados para ajustar el comportamiento del agente de aquellos que empleamos para evaluar su capacidad de generalización.

## La variabilidad de los resultados

Una misma configuración puede producir resultados diferentes al realizar varias veces una tarea.

Por ello, superar una prueba en una única ejecución proporciona información limitada sobre su fiabilidad. Podemos repetir determinados casos y estudiar la distribución de los resultados, especialmente cuando un error tiene consecuencias importantes.

Tau-bench propone precisamente una medida, denominada pass^k, para evaluar la consistencia del comportamiento a lo largo de múltiples intentos.

La decisión sobre cuántas repeticiones realizar dependerá del coste de la evaluación, de los riesgos de la tarea y de las garantías que necesitamos estimar. Una serie limitada de resultados favorables no demuestra la ausencia de errores futuros.

## Qué otras propiedades debemos evaluar

Además de la corrección funcional, conviene examinar los límites de autoridad del agente, su capacidad para recuperarse de fallos y los recursos que utiliza.

En nuestro ejemplo, podemos comprobar que una reserva perteneciente a otra persona no se modifica sin autorización y que un resultado ambiguo de una herramienta no conduce a repetir una operación con efectos económicos.

También interesa conocer los tiempos de ejecución, el número de llamadas realizadas y el coste por tarea completada. Estos indicadores permiten comparar diferentes configuraciones, modelos y diseños.

En tareas con respuestas abiertas, la revisión humana o la evaluación mediante otro modelo pueden proporcionar información útil. Conviene calibrar esos mecanismos y comprobar sus discrepancias con criterios humanos. Los resultados verificables mediante reglas o consultas a sistemas de prueba deberían evaluarse directamente cuando sea posible.

## De la evaluación a la operación

El [perfil de IA generativa del marco de gestión de riesgos de NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence), publicado en 2024, proporciona una referencia para identificar y tratar riesgos durante el ciclo de vida de estos sistemas.

Una evaluación previa a producción debería permitir decidir qué tareas puede realizar el agente, bajo qué condiciones y qué mecanismos de supervisión necesita.

Tras el despliegue, será importante observar sus resultados y establecer procedimientos para gestionar las desviaciones. Los casos descubiertos en producción pueden incorporarse a futuras evaluaciones, protegiendo la información utilizada.

Creo que una de las principales aportaciones de este trabajo consiste en convertir las expectativas sobre el comportamiento del agente en criterios que puedan contrastarse con evidencias. La arquitectura puede evolucionar a partir de esos resultados, en lugar de depender únicamente de las impresiones que producen algunas demostraciones.

## Referencias

- Shunyu Yao et al. (2024). [Tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045).
- NIST (2024). [AI Risk Management Framework: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
