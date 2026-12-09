---
layout: post
title: "Agilidad criptográfica: diseñar hoy para poder cambiar la criptografía mañana"
date: 2026-09-20
slug: cryptographic-agility-post-quantum
categories: [architecture]
tags: [crypto-agility, post-quantum-cryptography, security, architecture]
author: "Alberto Ruiz"
excerpt: "La capacidad de sustituir mecanismos criptográficos sin comprometer la seguridad ni la continuidad de las operaciones."
image: /assets/images/posts/cryptographic-agility-post-quantum/header.webp
image_alt: "Arquitectura de seguridad y gobierno que ilustra la transición progresiva de mecanismos criptográficos tradicionales hacia capacidades preparadas para la era poscuántica."
published: true
---

Tiempo de lectura: 3 min

La criptografía forma parte de numerosos elementos de la arquitectura empresarial: las comunicaciones entre sistemas, la protección de datos, la autenticación y las firmas que permiten verificar el origen y la integridad de la información.

La necesidad de sustituir los algoritmos utilizados puede aparecer durante la vida de una aplicación. Los avances en el análisis criptográfico, los cambios en los estándares y la evolución de las capacidades de computación son algunos de los factores que pueden motivarla.

La transición hacia la criptografía poscuántica pone de manifiesto la importancia de diseñar sistemas capaces de afrontar estos cambios.

## La naturaleza de la transición

En agosto de 2024, NIST publicó los estándares [FIPS 203, 204 y 205](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/). El primero define ML-KEM, un mecanismo de encapsulación de claves; los otros dos definen los esquemas de firma digital ML-DSA y SLH-DSA.

Estos algoritmos se han seleccionado para abordar, entre otras cuestiones, los riesgos que una computadora cuántica suficientemente potente podría plantear para determinados mecanismos de criptografía de clave pública utilizados en la actualidad.

La publicación de los estándares no implica que todas las aplicaciones puedan adoptarlos inmediatamente. Es necesario considerar el soporte de las bibliotecas, los protocolos, los dispositivos, los certificados y los sistemas con los que deben interoperar.

También hay que distinguir las necesidades de confidencialidad de las de autenticidad e integridad. Una comunicación que debe permanecer confidencial durante muchos años puede requerir una planificación diferente de la que corresponde a una credencial de corta duración.

## Conocer las dependencias criptográficas

Pensemos en una compañía industrial que conserva informes firmados digitalmente, utiliza certificados para identificar sus servicios y mantiene comunicaciones con dispositivos instalados en las fábricas.

Parte de los mecanismos criptográficos estarán implementados en bibliotecas de aplicación. Otros pueden estar incorporados a sistemas operativos, plataformas cloud, dispositivos o servicios externos.

Un inventario debería permitir conocer dónde se utiliza cada mecanismo, qué datos protege, qué componentes dependen de él y quién tiene capacidad para modificarlo.

Esta información no se obtiene necesariamente examinando el código fuente. Algunos servicios gestionados pueden utilizar mecanismos que la aplicación no configura directamente. También tendremos que conocer las condiciones de evolución que ofrecen sus proveedores.

Conviene distinguir las dependencias que podemos sustituir mediante una actualización ordinaria de aquellas cuya modificación requiere coordinar varios sistemas o renovar dispositivos.

## Diseñar para poder cambiar

La [publicación CSWP 39 de NIST, actualizada en junio de 2026](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final), analiza la agilidad criptográfica como capacidad de adaptación de los mecanismos criptográficos preservando la seguridad y la continuidad de las operaciones.

En nuestra aplicación, puede resultar útil separar las decisiones sobre los mecanismos permitidos de la lógica que gestiona los documentos.

No significa que debamos desarrollar nuestra propia biblioteca criptográfica. Es preferible utilizar implementaciones mantenidas y evaluadas, y aprovechar los mecanismos de configuración y evolución que proporcionan los protocolos y plataformas.

También será necesario que los formatos de almacenamiento permitan identificar las características requeridas para interpretar la información protegida. Los documentos que ya han sido firmados pueden necesitar seguir verificándose durante la transición.

La rotación de claves, la renovación de certificados y la retirada de mecanismos antiguos deben contemplarse como operaciones del sistema, con procedimientos de comprobación y recuperación.

## Gestionar la coexistencia

En una transición puede ser necesario admitir temporalmente diferentes mecanismos para conservar la interoperabilidad con sistemas que evolucionan a ritmos distintos.

Esta coexistencia no debería permitir elegir arbitrariamente un algoritmo débil. Las políticas deben determinar qué mecanismos están autorizados para cada operación y cuándo dejan de estarlo.

Al introducir un mecanismo nuevo, conviene evaluar las consecuencias sobre los formatos de datos, los tamaños de las claves y firmas, los tiempos de ejecución y las capacidades de los dispositivos.

Las pruebas deberían incluir también operaciones con información generada antes de la transición. Que podamos firmar y verificar un documento nuevo no demuestra que podamos seguir verificando todos los documentos existentes.

Una modificación criptográfica puede necesitar un plan de migración que coordine la evolución de las aplicaciones, los sistemas de identidad y los componentes de infraestructura.

## Una capacidad empresarial

Creo que merece la pena tratar la agilidad criptográfica como un atributo de la arquitectura, incluso cuando no existe una necesidad inmediata de sustituir todos los mecanismos que utilizamos.

Conocer las dependencias, establecer responsabilidades y disponer de procedimientos de evolución verificables puede reducir considerablemente la dificultad de las futuras transiciones.

La preparación para la criptografía poscuántica constituye una motivación importante para realizar este trabajo. Su valor, sin embargo, se extiende a otros cambios que puedan resultar necesarios durante la vida de nuestros sistemas.

## Referencias

- NIST (2024). [Post-Quantum Cryptography FIPS Approved](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/).
- NIST (2025, actualización de 2026). [CSWP 39upd1: Considerations for Achieving Crypto Agility](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final).
