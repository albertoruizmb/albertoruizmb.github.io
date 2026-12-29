---
layout: post
title: "Zero Trust como principio de arquitectura"
date: 2026-07-27
slug: zero-trust-architecture-principle
categories: [architecture]
tags: [zero-trust, security, identity, access-control]
author: "Alberto Ruiz"
excerpt: "Identidad, contexto y autorización como fundamentos para proteger recursos empresariales más allá del perímetro de red."
image: /assets/images/posts/zero-trust-architecture-principle/header.webp
image_alt: "Pasillo de un edificio con varias puertas acristaladas, cada una con su propio lector de acceso."
published: true
---

Tiempo de lectura: 4 min

La utilización de aplicaciones cloud, dispositivos móviles y servicios proporcionados por terceros ha modificado considerablemente las condiciones en las que accedemos a los sistemas de información de una organización.

Durante mucho tiempo, una parte importante de los controles de seguridad se ha establecido alrededor de las redes en las que se ejecutan estos sistemas. Sin embargo, la pertenencia a una red proporciona información limitada sobre las operaciones que debería poder realizar una persona o una aplicación.

Zero Trust ofrece una perspectiva interesante para diseñar estos controles a partir de los recursos que necesitamos proteger.

## La confianza y el acceso a un recurso

En 2020, el National Institute of Standards and Technology (NIST) publicó [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final). Su planteamiento establece que la ubicación de un usuario o dispositivo dentro de una red, o su pertenencia a la organización, no debe concederle confianza implícita.

Pensemos en una compañía que permite a sus técnicos consultar y modificar expedientes de instalaciones industriales. Algunos trabajan en sus oficinas; otros acceden a través de dispositivos que utilizan en las instalaciones de los clientes.

La decisión sobre si un técnico puede modificar un expediente debería tener en cuenta su identidad, las responsabilidades que tiene asignadas y las condiciones en las que solicita el acceso.

El hecho de que su dispositivo esté conectado a la red corporativa no demuestra que deba poder modificar cualquier expediente.

Podemos utilizar información sobre el estado de seguridad del dispositivo, la autenticación realizada y otros elementos del contexto para determinar si se satisfacen las condiciones de acceso.

## Identidad y autorización

Conviene distinguir la identificación del sujeto y la autorización de las operaciones que puede realizar.

El técnico puede haberse autenticado correctamente y estar autorizado a consultar los expedientes de una instalación, pero no a aprobar modificaciones que requieren la intervención de un supervisor.

El sistema que ofrece esa capacidad necesita aplicar las reglas correspondientes a cada operación. La existencia de un mecanismo de autenticación común no elimina esta responsabilidad.

También resulta importante limitar el alcance y la duración de las credenciales. Si un componente utiliza una identidad con acceso a numerosos recursos que no necesita, un fallo en ese componente puede afectar a otras partes del sistema.

Estas cuestiones adquieren especial relevancia cuando las propias aplicaciones se comunican entre sí. Un servicio que genera informes puede necesitar leer información de varios expedientes sin estar autorizado a modificarla.

La identidad de las cargas de trabajo permite establecer políticas sobre esas interacciones sin depender exclusivamente de las direcciones de red de los componentes.

## Decidir y aplicar las políticas

El modelo de arquitectura de NIST distingue las capacidades que intervienen en la decisión de acceso y aquellas encargadas de aplicar esa decisión.

La organización puede mantener políticas comunes y utilizar diferentes mecanismos para hacerlas cumplir. Un gateway puede comprobar las credenciales y determinadas condiciones de acceso a una API, mientras que la aplicación evalúa si la operación solicitada es admisible según las reglas del negocio.

No todas las decisiones requieren consultar un componente central en cada solicitud. La arquitectura debe establecer la duración de las autorizaciones, cómo se actualizan las políticas y qué sucede cuando cambian las condiciones de acceso.

La reevaluación puede estar asociada a eventos, intervalos o solicitudes concretas. Su frecuencia y los mecanismos utilizados deben adecuarse a la sensibilidad del recurso y a los requisitos de disponibilidad del servicio.

También habrá que determinar qué operaciones pueden realizarse cuando no está disponible un sistema de identidad o de decisión de políticas. Permitir indiscriminadamente el acceso durante una interrupción puede introducir un riesgo significativo.

## El papel de la red

Zero Trust no implica que debamos prescindir de la segmentación de red.

Limitar las conexiones entre componentes continúa siendo útil para reducir las posibilidades de propagación de un incidente. Estas medidas pueden complementarse con políticas basadas en identidades y con autorizaciones específicas sobre los recursos.

En 2023, NIST publicó [SP 800-207A](https://csrc.nist.gov/pubs/sp/800/207/A/final), que aborda precisamente la aplicación de estos principios en arquitecturas cloud-native y multicloud, incluyendo la identidad de servicios y los mecanismos de aplicación de políticas.

La elección entre utilizar un gateway, proxies de comunicación u otros componentes dependerá de la arquitectura. Incorporar estas tecnologías no demuestra por sí solo que las políticas se apliquen correctamente.

## Evolucionar los controles

Creo que una forma razonable de adoptar Zero Trust consiste en identificar los recursos de mayor importancia y comprender quién necesita acceder a ellos, para qué operaciones y en qué condiciones.

A partir de ahí podemos revisar las identidades utilizadas, reducir permisos innecesarios y establecer mecanismos para verificar y registrar las decisiones de acceso.

En sistemas existentes puede ser necesario realizar esta evolución de forma incremental, teniendo en cuenta las capacidades de las aplicaciones y las dependencias operativas que no podemos modificar inmediatamente.

El valor del planteamiento reside en que nos permite tratar la autorización y los límites de confianza como decisiones de arquitectura que deben mantenerse a lo largo de la vida del sistema.

## Referencias

- NIST (2020). [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final).
- NIST (2023). [SP 800-207A: A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Cloud Environments](https://csrc.nist.gov/pubs/sp/800/207/A/final).
