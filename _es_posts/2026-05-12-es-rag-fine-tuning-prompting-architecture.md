---
layout: post
title: "RAG, fine-tuning y prompting: criterios arquitectónicos"
date: 2026-05-12
slug: rag-fine-tuning-prompting-architecture
categories: [architecture, ai]
tags: [rag, fine-tuning, prompt-engineering, llm, ai-architecture]
author: "Alberto Ruiz"
excerpt: "Criterios para elegir y combinar instrucciones, recuperación de información y adaptación de modelos en aplicaciones empresariales de IA."
image: /assets/images/posts/rag-fine-tuning-prompting-architecture/header.webp
image_alt: "Lente óptica rodeada de una colección de muestras, un esquema de instrucciones y un instrumento de calibración."
published: true
---

Tiempo de lectura: 5 min

Al diseñar una aplicación basada en un modelo de lenguaje, es frecuente plantearse cómo conseguir que sus respuestas sean adecuadas a las necesidades de una determinada organización.

Podemos proporcionar instrucciones y ejemplos al modelo, incorporar información procedente de fuentes externas o adaptar el modelo mediante un proceso adicional de entrenamiento.

Estas técnicas, conocidas habitualmente como prompting, RAG y fine-tuning, permiten abordar problemas relacionados entre sí, aunque sus implicaciones arquitectónicas son diferentes.

En enero, en el [artículo sobre la arquitectura de un sistema RAG en producción](/es/blog/2026/01/07/rag-production-architecture/), comentaba algunas de las dificultades que plantea incorporar la recuperación de información a una aplicación de IA. Me parece interesante analizar ahora en qué circunstancias merece la pena utilizar esta técnica y cómo puede combinarse con otras alternativas.

## Las instrucciones y el contexto de la tarea

Pensemos en una compañía que quiere incorporar inteligencia artificial a su servicio de atención técnica.

Una de las funciones de la aplicación consiste en clasificar las incidencias recibidas y elaborar un resumen que facilite su tratamiento por el equipo de soporte.

Podemos proporcionar al modelo las categorías que utiliza la compañía, explicar cómo deben interpretarse y mostrarle algunos ejemplos de incidencias correctamente clasificadas. También podemos establecer los elementos que debe contener el resumen.

El trabajo de Tom Brown y sus colaboradores sobre [los modelos de lenguaje como aprendices a partir de pocos ejemplos](https://arxiv.org/abs/2005.14165), publicado en 2020, constituye una referencia importante para comprender la posibilidad de adaptar determinadas tareas mediante instrucciones y ejemplos incluidos en el contexto de la inferencia.

Esta técnica no requiere modificar los parámetros del modelo. Podemos revisar las instrucciones a medida que conocemos mejor el problema y comparar sus efectos sobre un conjunto de incidencias representativas.

Su aplicación tiene algunos límites. A medida que incorporamos más reglas y ejemplos, aumentan el volumen de información que debemos enviar al modelo y el esfuerzo necesario para mantener las instrucciones. Una respuesta bien estructurada tampoco garantiza que la clasificación sea correcta.

Cuando la clasificación determina actuaciones posteriores, conviene validar el resultado antes de utilizarlo para ejecutar operaciones en los sistemas de la organización.

## Incorporar información externa

Otra de las funciones de nuestra aplicación puede consistir en ayudar a los técnicos a resolver problemas consultando la documentación de los equipos instalados.

En este caso, no basta con indicar al modelo cómo debería responder. Necesita disponer de información sobre el producto, su versión y las condiciones particulares de la instalación.

RAG (Retrieval-Augmented Generation) permite incorporar información recuperada de fuentes externas al contexto que utiliza el modelo para generar una respuesta.

Patrick Lewis y sus colaboradores describieron en 2020 una aproximación que combina el conocimiento almacenado en los parámetros del modelo con una fuente de información recuperable en su trabajo [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401).

Desde una perspectiva arquitectónica, una ventaja de utilizar recuperación de información es que podemos mantener la documentación y sus actualizaciones separadas del ciclo de entrenamiento del modelo. También podemos asociar las respuestas a las fuentes consultadas, aunque habrá que comprobar que esas fuentes respaldan realmente las afirmaciones realizadas.

La aplicación deberá determinar qué documentación puede consultar cada usuario. Los mecanismos de recuperación deberán respetar esas restricciones antes de entregar información al modelo. El hecho de pedirle mediante una instrucción que no revele ciertos datos no constituye un control de acceso suficiente.

En nuestro ejemplo será importante también conocer la versión de cada manual y evitar que el modelo utilice instrucciones correspondientes a un producto diferente.

Si los datos necesarios pueden obtenerse directamente mediante una consulta estructurada a un sistema de información, puede resultar más adecuado utilizar ese mecanismo que construir un índice documental para recuperarlos.

## Adaptar el modelo

Podemos encontrarnos con una situación distinta si el modelo dispone de toda la información necesaria para clasificar una incidencia, pero aplica de forma inconsistente las categorías de la organización.

Tras revisar las instrucciones, comprobar que el modelo comprende la tarea y disponer de un conjunto suficientemente representativo de ejemplos, podríamos valorar un proceso de fine-tuning.

Mediante esta técnica ajustamos parámetros del modelo o de componentes adaptadores durante un entrenamiento adicional. El objetivo puede ser mejorar determinados comportamientos, como la utilización de una terminología especializada o la producción de resultados ajustados a los criterios de una tarea.

Un ejemplo de adaptación con un número reducido de parámetros entrenables es LoRA, propuesta por Edward J. Hu y sus colaboradores en [un trabajo de 2021](https://arxiv.org/abs/2106.09685). Permite mantener fijos los pesos del modelo base y entrenar matrices adicionales de bajo rango.

El fine-tuning puede incorporar información al modelo, pero no proporciona por sí mismo un mecanismo fiable para consultar conocimiento actualizado ni para identificar el documento en el que se basa una respuesta.

También introduce necesidades adicionales de ingeniería. Habrá que preparar los datos de entrenamiento, evaluar el modelo con ejemplos que no hayan participado en su adaptación y gestionar su versión. Si posteriormente cambia el modelo base o se modifican las categorías de la compañía, será necesario comprobar si la adaptación sigue siendo adecuada.

La disponibilidad de mecanismos de adaptación depende del proveedor y del modelo seleccionado. Conviene valorar estas dependencias, así como las condiciones de utilización de los datos empleados durante el entrenamiento.

## Combinar las técnicas

Las tres aproximaciones pueden utilizarse conjuntamente.

Nuestra aplicación podría recuperar los manuales correspondientes a un equipo, proporcionar al modelo instrucciones sobre cómo elaborar una recomendación y utilizar un modelo adaptado cuando existan evidencias de que mejora el comportamiento requerido.

También podría resultar suficiente utilizar un modelo general con instrucciones adecuadas y acceder a las fuentes de información necesarias durante cada operación.

Para elegir entre estas alternativas, conviene comprender por qué se producen los errores que observamos. Una respuesta incorrecta puede deberse a que no se ha recuperado el documento apropiado, a que la instrucción resulta ambigua o a que el modelo no interpreta correctamente la información.

Adaptar el modelo no resolverá necesariamente un problema de recuperación documental. Incorporar más documentos tampoco mejorará por sí mismo una clasificación que ya dispone de todos los datos necesarios.

Por ello, me parece especialmente útil establecer un conjunto de casos de evaluación antes de introducir mecanismos adicionales. Podremos comparar la precisión de las respuestas, su respaldo en las fuentes, los tiempos de ejecución y el coste de las diferentes alternativas.

Las decisiones arquitectónicas podrán evolucionar a partir de los resultados de esa evaluación. De esta forma podremos concentrar el esfuerzo en los componentes que aportan una mejora demostrable al comportamiento de la aplicación.

## Referencias

- Tom B. Brown et al. (2020). [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165).
- Patrick Lewis et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401).
- Edward J. Hu et al. (2021). [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685).
