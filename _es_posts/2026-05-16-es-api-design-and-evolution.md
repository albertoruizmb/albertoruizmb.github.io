---
layout: post
title: "Diseño y evolución de APIs"
date: 2026-05-16
slug: api-design-and-evolution
categories: [architecture, engineering]
tags: [api-design, api-governance, contracts, backwards-compatibility, software-architecture]
author: "Alberto Ruiz"
excerpt: "La compatibilidad de los contratos, el comportamiento de las operaciones y la gestión del ciclo de vida de las APIs como decisiones de arquitectura."
image: /assets/images/posts/api-design-and-evolution/header.webp
image_alt: "Dos acoplamientos mecánicos con el mismo formato exterior y materiales interiores diferentes."
published: true
---

Tiempo de lectura: 5 min

Al diseñar una API, una parte importante del trabajo consiste en comprender cómo van a utilizarla las aplicaciones que dependen de ella. La interfaz que proporcionamos condicionará las decisiones de diseño de esos consumidores y, en muchos casos, su capacidad para evolucionar independientemente del sistema que ofrece el servicio.

Me parece especialmente interesante considerar las APIs desde esta perspectiva cuando diferentes equipos de una organización son responsables de los sistemas que intervienen en un mismo proceso de negocio.

## El contrato de la API

Pensemos en una compañía que distribuye equipamiento técnico y proporciona a sus clientes una API para consultar la disponibilidad de productos y solicitar una entrega.

Podemos definir las operaciones, los datos necesarios para realizar las solicitudes y la estructura de sus respuestas mediante una especificación. Sin embargo, para que los consumidores puedan integrar correctamente el servicio también necesitan conocer algunas propiedades de su comportamiento.

Si un cliente solicita una entrega y recibe una confirmación, por ejemplo, ¿significa que la mercancía está reservada o únicamente que se ha registrado su solicitud? ¿Qué sucede si vuelve a realizar la misma operación tras perder la conexión?

La respuesta a estas preguntas puede afectar a la forma en que el consumidor mantiene sus propios datos, comunica el estado de una solicitud al usuario y se recupera de los errores.

En el caso de las APIs HTTP, la [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) establece la semántica de los métodos y códigos de estado. Una respuesta 202 indica que una solicitud ha sido aceptada para su procesamiento, pero que este todavía no ha finalizado. El consumidor necesitará algún mecanismo para conocer posteriormente el resultado si ese dato es importante para su proceso.

La semántica de HTTP proporciona una base común. Las garantías propias de la operación de negocio deben definirse además en el contrato de la aplicación.

## Las consecuencias de un cambio

Supongamos que la API devuelve el plazo estimado de entrega de un producto mediante un campo que representa el número de días laborables.

A medida que la compañía incorpora nuevos operadores logísticos, decide proporcionar el plazo en horas. Mantener el nombre del campo y su tipo numérico no evitaría que los consumidores interpreten incorrectamente el resultado.

Este cambio podría pasar inadvertido durante una revisión que se limite a comparar las estructuras de datos de las dos versiones.

La compatibilidad tiene también una dimensión semántica. Las [directrices de Google sobre compatibilidad de APIs](https://google.aip.dev/180) distinguen diferentes formas de compatibilidad y analizan las consecuencias de modificar los tipos, los formatos o el comportamiento que esperan los consumidores.

Podríamos introducir un campo adicional que exprese la duración en horas y conservar el significado del campo anterior durante el periodo en que existan aplicaciones que lo necesiten. Habrá que determinar también si todos los consumidores admiten la incorporación de propiedades que no conocen.

Los cambios aditivos suelen facilitar la evolución, aunque su compatibilidad dependerá de las garantías que hayamos establecido y de cómo estén implementados los clientes.

Otra cuestión relevante es la introducción de nuevos valores en un conjunto de estados. Si un consumidor ha sido diseñado para reconocer únicamente los estados pendiente y confirmado, incorporar un estado en revisión puede exigir cambios en su lógica incluso aunque el formato de la respuesta siga siendo válido.

## Versionar cuando resulte necesario

Cuando las modificaciones afectan a garantías que utilizan los consumidores, puede ser necesario mantener diferentes versiones de la API durante un periodo de tiempo.

Podemos identificarlas mediante la URL, las cabeceras HTTP u otros mecanismos de negociación que sean adecuados para el protocolo utilizado. La elección del mecanismo es importante, pero no resuelve por sí misma la gestión de las versiones.

En nuestra aplicación logística, dos versiones de la API podrían representar de forma diferente las solicitudes de entrega y utilizar internamente los mismos servicios de negocio. La adaptación de los contratos en los límites de la aplicación permitiría conservar temporalmente las interfaces anteriores sin duplicar toda la implementación.

Esta estrategia tiene límites. Si las versiones ofrecen garantías de negocio incompatibles, mantenerlas puede requerir comportamientos diferentes en la lógica interna.

Conviene establecer cuándo se introduce una versión nueva, cuánto tiempo se mantendrá una anterior y cómo conocerán los consumidores las condiciones de la transición.

La [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) define una cabecera HTTP para comunicar que un recurso está desaconsejado o lo estará en una fecha determinada. Por su parte, la [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) contempla la comunicación de una fecha a partir de la cual previsiblemente dejará de estar disponible.

Estos mecanismos pueden complementar la documentación y la comunicación con los responsables de las aplicaciones consumidoras. No sustituyen la necesidad de establecer una política de retirada y comprobar su cumplimiento.

## Comprobar la evolución del contrato

La automatización de las pruebas puede ayudar a identificar modificaciones incompatibles antes de desplegar una nueva versión.

Podemos comparar las especificaciones de las APIs, ejecutar pruebas sobre operaciones representativas y comprobar determinadas expectativas que los consumidores hayan formalizado. Estas últimas suelen conocerse como pruebas de contrato orientadas al consumidor.

No siempre será posible conocer todas las formas en que se utiliza una API. Cuando el número de consumidores es elevado o pertenecen a organizaciones externas, la documentación, las garantías de compatibilidad y la comunicación de los cambios adquieren especial importancia.

También resulta útil disponer de información sobre qué versiones reciben solicitudes y qué consumidores necesitan todavía determinadas operaciones, siempre que sea posible obtenerla respetando los requisitos de privacidad y seguridad.

La retirada de una versión debería apoyarse en esta información y en los acuerdos establecidos con sus usuarios, no únicamente en el tiempo transcurrido desde que publicamos la nueva.

Creo que una de las cuestiones más importantes en el diseño de APIs es comprender qué compromisos asumimos al ofrecer una capacidad a otros sistemas. Cuanto mejor estén definidos esos compromisos, más posibilidades tendremos de evolucionar nuestras aplicaciones sin trasladar innecesariamente el coste de los cambios a los equipos que dependen de ellas.

## Referencias

- IETF (2022). [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110).
- Google (2019). [AIP-180: Backwards compatibility](https://google.aip.dev/180).
- IETF (2025). [RFC 9745: The Deprecation HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc9745).
- IETF (2019). [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594).
