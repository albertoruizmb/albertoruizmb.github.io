---
layout: post
title: "Continuidad de negocio y recuperación ante desastres"
date: 2026-11-06
slug: business-continuity-disaster-recovery
categories: [architecture, cloud]
tags: [business-continuity, disaster-recovery, resilience, rto, rpo]
author: "Alberto Ruiz"
excerpt: "La recuperación de un sistema requiere decisiones de arquitectura basadas en el impacto sobre el negocio, la pérdida de datos tolerable y la capacidad real de restauración."
image: /assets/images/posts/business-continuity-disaster-recovery/header.webp
image_alt: "Dos bancos de cuadros eléctricos, uno sin iluminación y otro operativo, junto a un armario de seguridad."
published: true
---

Tiempo de lectura: 3 min

Un sistema puede estar diseñado para soportar el fallo de una instancia y, sin embargo, resultar incapaz de recuperarse de una pérdida de datos o de una interrupción prolongada de una región cloud. La resiliencia cotidiana y la recuperación ante desastres están relacionadas, pero responden a escenarios diferentes.

La continuidad de negocio plantea una cuestión más amplia: cómo mantener las actividades críticas de una organización cuando una parte de sus recursos deja de estar disponible. La recuperación tecnológica forma parte de esa estrategia y debe responder a sus prioridades.

## Comenzar por el impacto

Antes de seleccionar tecnologías de replicación o construir una segunda infraestructura, conviene entender qué procesos dependen del sistema y cuáles serían las consecuencias de su interrupción.

Una plataforma industrial puede admitir que ciertos informes estén indisponibles durante varias horas, mientras que la gestión de expediciones requiere una recuperación mucho más rápida. Incluso dentro de la misma aplicación pueden existir necesidades distintas.

El análisis de impacto sobre el negocio permite establecer prioridades y dependencias. La [guía de planificación de contingencias de NIST](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) ofrece una referencia para relacionar ese análisis con las estrategias de recuperación y sus pruebas.

No se trata de declarar todos los sistemas críticos. Hacerlo impediría distinguir dónde merece la pena asumir el coste de una recuperación más exigente.

## RTO y RPO

Dos objetivos orientan habitualmente las decisiones:

- Recovery Time Objective (RTO): objetivo temporal para recuperar un sistema o servicio después de una interrupción.
- Recovery Point Objective (RPO): punto temporal al que deben recuperarse los datos, expresado habitualmente como una pérdida de información tolerable en el tiempo.

Si una aplicación tiene un RTO de dos horas y un RPO de quince minutos, la estrategia debe permitir restablecer su servicio dentro de ese tiempo y recuperar datos con una antigüedad compatible con el segundo objetivo.

Son objetivos de diseño, no garantías automáticas. Deben contrastarse con las capacidades reales de restauración, el volumen de información y las dependencias necesarias.

También es importante acordar qué significa recuperar un servicio. Que una máquina virtual arranque no implica que la aplicación esté operativa ni que los usuarios puedan acceder a ella.

## Copias de seguridad y replicación

La replicación puede reducir la pérdida de datos y facilitar una conmutación ante fallos de infraestructura. Sin embargo, también puede propagar operaciones erróneas o alteraciones maliciosas. Por eso no sustituye las copias de seguridad independientes ni la posibilidad de recuperar versiones anteriores.

Una arquitectura de recuperación debe considerar la conservación de copias, su protección frente a modificaciones no autorizadas, el acceso a claves de cifrado y los mecanismos para restaurar información consistente.

Las estrategias pueden ir desde reconstruir la infraestructura a partir de código y restaurar copias hasta mantener entornos preparados para asumir la carga en otra ubicación. Mantener ambos entornos activos puede reducir determinados tiempos de recuperación, pero introduce coste y complejidad operativa.

La selección depende de los objetivos y de los escenarios que realmente deben cubrirse.

## Recuperar un sistema, no solo sus componentes

Consideremos una plataforma de pedidos compuesta por una API, una base de datos, un sistema de mensajería y varios servicios externos. La recuperación de la base de datos puede dejar mensajes pendientes que hacen referencia a operaciones posteriores al punto restaurado.

Si esos mensajes vuelven a procesarse sin controles adecuados, podrían duplicarse pedidos o producirse inconsistencias. Los mecanismos de idempotencia, reconciliación y tratamiento de operaciones incompletas son, por tanto, parte de la estrategia.

También deben contemplarse identidad, DNS, certificados, configuración, conectividad y acceso a los servicios de terceros. Una dependencia compartida entre el entorno principal y el de recuperación puede limitar la independencia que se pretendía conseguir.

## La evidencia de recuperación

Un plan documentado aporta valor, pero no demuestra que la recuperación sea posible. Es necesario ensayar los procedimientos en condiciones representativas, medir los tiempos reales y verificar la integridad de los datos.

La recuperación incluye decidir cuándo activar el entorno alternativo, cómo gestionar las operaciones durante la interrupción y cómo volver a una situación estable. El retorno al entorno principal merece tanta atención como la conmutación inicial.

Las pruebas permiten identificar supuestos incorrectos y actualizar procedimientos, responsabilidades y estimaciones. Deben repetirse cuando cambios relevantes alteren la arquitectura o las condiciones de operación.

La continuidad de negocio no se consigue simplemente contratando más infraestructura. Se consigue relacionando objetivos empresariales con decisiones técnicas y demostrando que el conjunto puede recuperarse cuando sea necesario.
