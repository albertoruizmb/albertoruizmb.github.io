---
layout: post
title: "Multicloud: estrategia o complejidad innecesaria"
date: 2026-07-09
slug: multicloud-strategy-complexity
categories: [architecture, cloud]
tags: [multicloud, portability, cloud-governance]
author: "Alberto Ruiz"
excerpt: "Criterios para valorar la utilización de diferentes proveedores cloud y el coste de gestionar sus dependencias."
image: /assets/images/posts/multicloud-strategy-complexity/header.webp
image_alt: "Vista aérea de varios puertos independientes conectados por rutas marítimas de distinta longitud."
published: true
---

Tiempo de lectura: 4 min

La utilización de servicios de diferentes proveedores cloud es una realidad en muchas organizaciones. En ocasiones responde a una decisión arquitectónica; en otras, a la evolución independiente de las aplicaciones, las adquisiciones empresariales o las condiciones de contratación de determinados servicios.

Conviene distinguir estas circunstancias antes de plantear una estrategia multicloud. Una organización que utiliza varios proveedores no necesita necesariamente que cada una de sus aplicaciones pueda ejecutarse en todos ellos.

## Qué queremos conseguir

Pensemos en una compañía industrial que utiliza una plataforma cloud para sus aplicaciones de gestión y otra para analizar los datos obtenidos de sus instalaciones. La segunda dispone de capacidades analíticas que se ajustan a las necesidades de sus equipos.

En este caso, la utilización de ambos proveedores puede tener sentido sin que las aplicaciones deban ser intercambiables entre plataformas. Será necesario establecer cómo se intercambia la información, quién administra los recursos y cómo se aplican las políticas comunes.

Una situación diferente se presenta cuando la compañía quiere disponer de una alternativa ante la indisponibilidad de un proveedor. En ese caso habrá que determinar qué operaciones deben continuar funcionando, qué datos necesitan y cuánto tiempo puede transcurrir hasta recuperar el servicio.

Distribuir componentes entre proveedores no demuestra por sí mismo que la solución pueda sobrevivir a la interrupción de uno de ellos. Si las aplicaciones dependen de un único servicio de identidad o de una base de datos que permanece en la plataforma afectada, es posible que no puedan utilizarse desde la otra.

La estrategia debe responder a escenarios de fallo y necesidades de negocio concretos.

## La portabilidad tiene diferentes dimensiones

En el [artículo sobre plataformas de ejecución](/es/blog/2026/06/10/kubernetes-paas-serverless-selection/) analizaba algunos criterios para elegir entre Kubernetes, PaaS y servicios serverless.

Los contenedores y los estándares abiertos pueden facilitar el traslado de determinados componentes de una aplicación. Sin embargo, la ejecución del código es solo una parte del problema.

Una aplicación puede depender de servicios de almacenamiento, mecanismos de mensajería, políticas de identidad y herramientas de diagnóstico con características específicas de un proveedor. Aunque podamos desplegar su código en otra plataforma, quizá necesitemos modificar estas integraciones para conservar su comportamiento.

También hay que considerar los datos. Trasladar una base de datos de varios terabytes, mantener la sincronización durante una migración y verificar las garantías de consistencia puede requerir mucho más esfuerzo que desplegar una nueva instancia de la aplicación.

Por ello, resulta útil distinguir qué elementos necesitamos poder trasladar, con qué rapidez y qué garantías esperamos mantener durante la transición.

## El coste de mantener una alternativa

Podemos reducir parte de la dependencia tecnológica mediante contratos propios, formatos de datos abiertos y mecanismos de despliegue reproducibles.

Sin embargo, diseñar todas las aplicaciones alrededor del conjunto de capacidades que comparten varios proveedores puede limitar las ventajas que obtenemos de cada uno de ellos. También puede obligarnos a desarrollar componentes que los servicios gestionados ya proporcionan.

Una alternativa de recuperación que nunca se ha probado ofrece pocas garantías. Mantenerla requiere actualizar configuraciones, reproducir determinados datos y comprobar periódicamente que las aplicaciones pueden ejecutarse en las condiciones previstas.

La decisión debe considerar estos costes junto con las consecuencias de depender de una plataforma. No siempre es necesario disponer de dos entornos activos. En algunos casos será suficiente conservar mecanismos para exportar los datos y reconstruir la aplicación dentro de un plazo aceptable.

## La operación de diferentes plataformas

La documentación de [Google Cloud sobre arquitecturas multicloud](https://docs.cloud.google.com/architecture/deployment-archetypes/multicloud) recoge, entre otros aspectos, los costes y la complejidad asociados a la conectividad y la operación de componentes distribuidos entre proveedores.

En nuestra compañía industrial, los equipos tendrán que gestionar identidades, permisos, redes, registros de actividad y presupuestos en ambas plataformas. La organización debería establecer qué criterios son comunes y cuáles deben adaptarse a las características de cada proveedor.

Una plataforma interna puede facilitar parte de esta coordinación. Pero ofrecer una interfaz uniforme para todas las capacidades cloud supone un trabajo considerable, especialmente cuando las diferencias entre los servicios afectan a sus garantías.

Conviene concentrar ese esfuerzo en las necesidades que comparten realmente los equipos, como la gestión de identidades o la asignación de costes.

## Una decisión revisable

Creo que una estrategia multicloud debería identificar los beneficios que justifican utilizar varios proveedores y los riesgos que queremos controlar.

La utilización de capacidades especializadas, la posibilidad de abandonar un proveedor y la continuidad ante una interrupción son objetivos distintos. Pueden requerir arquitecturas y niveles de inversión muy diferentes.

Podemos establecer criterios para seleccionar servicios, documentar las dependencias relevantes y comprobar periódicamente si las alternativas siguen siendo viables. Esta forma de trabajar nos permite aprovechar las capacidades de cada plataforma sin asumir una complejidad operativa cuya utilidad no hayamos demostrado.

## Referencias

- Google Cloud. [Multicloud deployment archetype](https://docs.cloud.google.com/architecture/deployment-archetypes/multicloud).
- NIST (2023). [SP 800-207A: A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Cloud Environments](https://csrc.nist.gov/pubs/sp/800/207/A/final).
