---
layout: post
title: "Arquitectura evolutiva y funciones de aptitud"
date: 2026-07-05
slug: evolutionary-architecture-fitness-functions
categories: [architecture, engineering]
tags: [evolutionary-architecture, fitness-functions, architecture-governance, quality-attributes, continuous-delivery]
author: "Alberto Ruiz"
excerpt: "Cómo incorporar mecanismos de evaluación continua para preservar las propiedades relevantes de una arquitectura mientras evoluciona el software."
image: /assets/images/posts/evolutionary-architecture-fitness-functions/header.webp
image_alt: "Maqueta de un edificio en ampliación modular con instrumentos de alineación que comprueban su estructura."
published: true
---

Tiempo de lectura: 5 min

Durante la vida de una aplicación, las decisiones que tomamos al definir su arquitectura están sujetas a cambios en las necesidades de negocio, en las tecnologías disponibles y en nuestro conocimiento del sistema.

En el [artículo sobre los atributos de calidad](/es/blog/2026/04/03/quality-attributes-software-architecture/) comentaba la importancia de identificar qué condiciones necesita satisfacer una solución y cómo podemos evaluar las decisiones arquitectónicas que contribuyen a ello.

Me parece especialmente interesante trasladar esta forma de trabajar a la evolución del software. Algunas de las propiedades que queremos preservar pueden comprobarse de manera periódica o cada vez que realizamos una modificación.

## La evolución de la arquitectura

En 2017, Neal Ford, Rebecca Parsons y Pat Kua publicaron Building Evolutionary Architectures, una obra que aborda cómo facilitar la evolución de los sistemas mediante cambios incrementales y mecanismos de evaluación.

En el [prólogo del libro](https://martinfowler.com/articles/evo-arch-forward.html), Martin Fowler destaca la importancia de realizar cambios de alcance reducido y establecer ciclos de realimentación que permitan aprender del comportamiento del sistema.

Los autores utilizan el concepto de *fitness function*, procedente de la computación evolutiva, para evaluar determinadas características de una arquitectura y orientar su evolución.

Pensemos en una compañía que gestiona expedientes de inspección de instalaciones. Su aplicación incorpora módulos responsables de planificar inspecciones, gestionar resultados y emitir informes.

Una de las decisiones arquitectónicas puede consistir en evitar que el código de planificación dependa de la implementación interna del módulo de informes. Esta separación facilitaría modificar la generación de documentos sin afectar innecesariamente a las reglas de planificación.

A medida que varios equipos introducen nuevas funcionalidades, es posible que aparezcan dependencias que contradigan la decisión inicial. Si la única comprobación se realiza durante una revisión de arquitectura cada varios meses, su detección puede producirse cuando ya existe un número considerable de componentes afectados.

## Las funciones de aptitud

Una función de aptitud arquitectónica permite evaluar hasta qué punto el sistema conserva una propiedad que consideramos importante.

En nuestro ejemplo podríamos establecer una regla que examine las dependencias entre los módulos de la aplicación y compruebe que el código de planificación no utiliza tipos internos del módulo de informes.

Esta comprobación podría realizarse durante la integración de cada cambio mediante una herramienta de análisis estático o una prueba de arquitectura.

Si detectamos una dependencia no permitida, dispondremos de información para revisar la modificación antes de integrarla. Podremos determinar si se trata de una desviación que debe corregirse o si existen razones suficientes para modificar la decisión arquitectónica.

El mismo planteamiento puede utilizarse para evaluar otros aspectos del sistema.

Supongamos que los responsables del servicio necesitan que la consulta de los expedientes mantenga un determinado rendimiento bajo carga. Podemos definir un escenario de prueba que reproduzca unas condiciones conocidas y comprobar periódicamente los resultados obtenidos.

La comparación solo será útil si conocemos las características del entorno, la carga y los datos empleados. Una variación del tiempo de respuesta no implica necesariamente que una modificación del código sea su causa.

No todas las funciones de aptitud proporcionan una respuesta binaria. Algunas pueden medir tendencias que ayuden a identificar un deterioro gradual antes de que el sistema incumpla una condición relevante.

## Incorporar las comprobaciones al desarrollo

Las herramientas de integración continua permiten realizar algunas de estas evaluaciones de forma habitual durante el desarrollo.

Las comprobaciones de dependencias, la validación de contratos o el análisis de determinadas configuraciones pueden ejecutarse antes de integrar un cambio. En otros casos, como las pruebas de rendimiento o de recuperación ante fallos, puede ser más apropiado utilizar entornos específicos y una frecuencia de ejecución diferente.

También hay características que solo podemos evaluar adecuadamente mediante información obtenida durante la operación del sistema.

En todos estos casos conviene establecer qué respuesta esperamos cuando se detecta una desviación. Una dependencia prohibida podría bloquear la integración del código. Una tendencia negativa en el rendimiento puede requerir una investigación antes de decidir si hay que modificar la arquitectura.

En su propuesta sobre [el desarrollo orientado por funciones de aptitud](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development), Thoughtworks analiza cómo incorporar objetivos arquitectónicos al proceso de desarrollo y obtener información sobre su cumplimiento antes de que los cambios lleguen a producción.

La automatización puede ayudar a que los equipos conozcan esos objetivos y dispongan de mecanismos para comprobarlos sin depender continuamente de una revisión manual.

## Los límites de la evaluación

Una función de aptitud representa una determinada forma de evaluar una propiedad del sistema. Conviene evitar identificar la propiedad con el indicador que hemos elegido para observarla.

La ausencia de dependencias directas entre dos módulos no garantiza que puedan evolucionar de manera independiente. Pueden compartir una estructura de datos cuya modificación obligue a cambiar ambos componentes.

Del mismo modo, alcanzar una determinada cobertura de pruebas no demuestra que las reglas más importantes de una aplicación estén correctamente verificadas.

Es necesario revisar si las comprobaciones siguen proporcionando información útil a medida que cambian las características del sistema.

También debemos valorar los compromisos entre distintos objetivos. Una modificación que reduzca el acoplamiento puede incrementar los tiempos de ejecución de algunas operaciones. La conveniencia de ese cambio dependerá de la importancia de ambos aspectos para el negocio.

No todas las decisiones requieren una función de aptitud específica. Introducir numerosas comprobaciones de escasa relevancia puede dificultar la evolución del software y reducir el valor de las señales que recibe el equipo.

## Una forma de gobierno arquitectónico

La posibilidad de verificar algunas decisiones arquitectónicas mediante mecanismos incorporados al desarrollo resulta especialmente interesante cuando varios equipos modifican una aplicación o cuando utilizamos asistentes de programación para generar parte de su código.

Estos asistentes pueden recibir instrucciones sobre la organización de las dependencias, pero es conveniente disponer de mecanismos independientes que permitan detectar determinadas desviaciones.

Las funciones de aptitud no sustituyen la comprensión del problema ni la revisión de las decisiones de diseño. Pueden ayudarnos a identificar cuándo debemos prestar atención a determinadas cuestiones y a evaluar las consecuencias de nuestras modificaciones.

Creo que esta es una de las aportaciones más interesantes de la arquitectura evolutiva: incorporar al trabajo de ingeniería mecanismos que permitan aprender de la evolución del sistema y revisar sus decisiones a partir de información obtenida durante su desarrollo y operación.

## Referencias

- Neal Ford, Rebecca Parsons y Pat Kua (2017). Building Evolutionary Architectures.
- Martin Fowler (2017). [Foreword to Building Evolutionary Architectures](https://martinfowler.com/articles/evo-arch-forward.html).
- Thoughtworks. [Fitness function-driven development](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development).
