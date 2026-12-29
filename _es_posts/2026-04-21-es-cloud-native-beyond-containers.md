---
layout: post
title: "Cloud-native más allá de los contenedores"
date: 2026-04-21
slug: cloud-native-beyond-containers
categories: [architecture, cloud]
tags: [cloud-native, resilience, scalability, automation, cloud-architecture]
author: "Alberto Ruiz"
excerpt: "Los principios de diseño y operación que permiten aprovechar las capacidades de la nube, con independencia de la plataforma de ejecución."
image: /assets/images/posts/cloud-native-beyond-containers/header.webp
image_alt: "Invernaderos modulares en funcionamiento mientras una grúa añade un módulo nuevo."
published: true
---

Tiempo de lectura: 5 min

Cuando se plantea la modernización de una aplicación para aprovechar las capacidades de la nube, una de las primeras cuestiones que suele aparecer es si conviene utilizar contenedores.

La tecnología de ejecución es una decisión importante, pero creo que es más útil comenzar por analizar cómo queremos que se comporte la aplicación. Una solución puede estar desplegada sobre Kubernetes y conservar las limitaciones operativas que tenía cuando se ejecutaba sobre un servidor convencional.

También podemos aprovechar capacidades de la nube sin necesidad de gestionar directamente una plataforma de contenedores.

## Aprovechar las características del entorno

La [Cloud Native Computing Foundation](https://www.cncf.io/about/who-we-are/) (CNCF) relaciona las tecnologías cloud-native con la posibilidad de construir y operar aplicaciones escalables en entornos dinámicos. Entre las propiedades que persigue se encuentran la resiliencia, la capacidad de gestionar y observar los sistemas y el bajo acoplamiento entre sus componentes.

Me parece especialmente interesante considerar qué implicaciones tiene esta perspectiva para el diseño de una aplicación.

Pensemos en una empresa que ofrece a sus clientes un servicio de generación de informes sobre su consumo energético. Durante la mayor parte del mes, la actividad es relativamente baja. Al cerrar el periodo de facturación, miles de clientes pueden solicitar sus informes en un intervalo reducido de tiempo.

Si cada solicitud requiere procesar una cantidad considerable de datos y generar un documento, mantener todos los recursos necesarios para atender ese volumen durante el resto del mes probablemente resulte poco eficiente.

La nube permite disponer de capacidad adicional durante determinados periodos y liberarla cuando deja de ser necesaria. Para beneficiarnos de ello, sin embargo, es necesario que la arquitectura pueda utilizar los recursos adicionales sin comprometer el comportamiento del sistema.

## Diseñar para la elasticidad

En nuestra aplicación podríamos separar la recepción de las solicitudes del procesamiento de los informes.

El servicio que recibe una solicitud puede registrar la operación y utilizar una cola para comunicar el trabajo pendiente a uno o varios procesos encargados de generar los documentos. A medida que aumenta la carga, podemos incrementar el número de estos procesos de acuerdo con la demanda y la capacidad de las dependencias.

El registro de la solicitud y su comunicación al procesador deberán coordinarse para que un fallo entre ambas operaciones no deje solicitudes aceptadas sin trabajo pendiente. Podemos conservar el trabajo en la misma transacción que registra la solicitud y publicarlo posteriormente mediante un proceso recuperable.

Esta organización facilita el escalado del procesamiento sin necesidad de aumentar en la misma proporción los recursos dedicados a la interfaz de usuario.

Hay que considerar también qué sucede cuando se interrumpe uno de esos procesos. Si la única información sobre el trabajo pendiente se conserva en su memoria, podríamos perder la solicitud. Si almacenamos el estado necesario de forma duradera y utilizamos un mecanismo de entrega apropiado, podremos recuperar el trabajo cuando otro proceso esté disponible.

La recuperación puede provocar que una misma solicitud se procese más de una vez. Por ello, conviene identificar cada operación y evitar que su repetición genere efectos no deseados, como la facturación duplicada de un informe.

La metodología [The Twelve-Factor App](https://12factor.net/) recoge desde hace años algunos criterios relevantes para este tipo de aplicaciones, entre ellos la separación de la configuración del código y la utilización de procesos que pueden sustituirse sin perder los datos que necesitan persistir.

No todas las aplicaciones pueden prescindir de estado local, ni todos los componentes tienen las mismas necesidades de escalado. El valor de estos criterios reside en que nos ayudan a analizar las dependencias que dificultarían el comportamiento elástico de la solución.

## La operación como parte de la arquitectura

Otro aspecto importante de los entornos cloud es la posibilidad de aprovisionar y modificar recursos mediante interfaces programáticas.

Podemos describir la configuración de una aplicación y de buena parte de su infraestructura mediante archivos versionados, y establecer procesos automatizados para validar los cambios y desplegarlos de manera reproducible.

Para que esta capacidad resulte útil, hay que contemplar también cómo realizaremos las actualizaciones. Si una nueva versión de la aplicación modifica la estructura de los datos de forma incompatible con la anterior, disponer de un procedimiento rápido de despliegue no garantiza que podamos recuperar el servicio tras un problema.

La estrategia de evolución de los datos, la compatibilidad durante los despliegues y los mecanismos de recuperación forman parte del diseño.

La observabilidad adquiere igualmente relevancia. En el ejemplo de los informes, conocer la utilización de los procesadores puede ser útil, pero probablemente necesitemos también saber cuántas solicitudes permanecen pendientes, cuánto tiempo esperan los clientes y cuántos documentos se generan correctamente.

Estas señales permiten detectar problemas y ajustar la capacidad atendiendo al comportamiento de la aplicación, no únicamente a la utilización de los recursos.

## Elegir la plataforma de ejecución

Una arquitectura como la que hemos descrito podría implementarse mediante diferentes servicios cloud.

Podríamos ejecutar el servicio de recepción en una plataforma gestionada de aplicaciones y utilizar funciones o procesos gestionados para realizar el trabajo asíncrono. También podríamos desplegar ambos componentes sobre una plataforma de contenedores.

La elección dependerá de cuestiones como la duración de las operaciones, los requisitos de red, las necesidades de aislamiento, la previsibilidad de la carga y las capacidades del equipo responsable de operar el sistema.

Kubernetes proporciona mecanismos muy útiles para gestionar aplicaciones que necesitan un control considerable sobre sus despliegues y su ejecución. Adoptarlo puede tener sentido cuando varias aplicaciones comparten esas necesidades y la organización dispone de una plataforma que reduce el esfuerzo operativo de sus equipos.

En otros casos, un servicio gestionado puede proporcionar buena parte de las capacidades necesarias con un modelo operativo más sencillo. Incluso una aplicación modular desplegada como una unidad puede aprovechar el escalado horizontal, la automatización y la sustitución de instancias.

También hay que evaluar los costes de los servicios utilizados. Escalar un componente sin considerar los límites de la base de datos o de una API externa puede desplazar el problema a otra parte del sistema. La elasticidad no equivale a disponer de capacidad ilimitada.

## Una perspectiva de diseño

Creo que merece la pena evaluar una solución cloud-native atendiendo a cómo responde a las variaciones de carga, los fallos, las actualizaciones y las necesidades de operación que plantea el negocio.

Los contenedores y las plataformas de orquestación ofrecen mecanismos para abordar muchos de estos problemas. Su utilidad depende de las decisiones que hayamos tomado sobre el estado de la aplicación, sus dependencias, la distribución del trabajo y la automatización de su operación.

La plataforma de ejecución será una consecuencia de ese análisis y podrá evolucionar a medida que cambien las necesidades de la solución.

## Referencias

- Cloud Native Computing Foundation. [Cloud Native Definition](https://www.cncf.io/about/who-we-are/).
- Cloud Native Computing Foundation. [Cloud Native Technology](https://glossary.cncf.io/cloud-native-tech/).
- [The Twelve-Factor App](https://12factor.net/).
