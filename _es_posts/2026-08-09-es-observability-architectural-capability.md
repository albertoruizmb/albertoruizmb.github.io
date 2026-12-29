---
layout: post
title: "Observabilidad como capacidad arquitectónica"
date: 2026-08-09
slug: observability-architectural-capability
categories: [architecture, cloud]
tags: [observability, opentelemetry, sre, distributed-systems]
author: "Alberto Ruiz"
excerpt: "Diseñar la información necesaria para comprender el comportamiento de los sistemas en producción."
image: /assets/images/posts/observability-architectural-capability/header.webp
image_alt: "Circuito transparente de agua con manómetros, termómetro y medidor de flujo distribuidos a lo largo de las tuberías."
published: true
---

Tiempo de lectura: 3 min

Cuando una aplicación distribuye sus operaciones entre diferentes servicios, comprender por qué se ha producido un determinado resultado puede exigir examinar información procedente de varios componentes.

La observabilidad debería contemplarse durante el diseño de la solución. Algunas de las preguntas que necesitaremos responder en producción dependen directamente de cómo hemos organizado el software y de la información que este conserva.

## Comprender el comportamiento de una operación

Consideremos una aplicación de gestión de expediciones que recibe solicitudes desde un portal, consulta disponibilidad en un almacén y envía trabajo a un sistema de planificación.

Un cliente comunica que sus solicitudes tardan demasiado en confirmarse. Las métricas de los servidores muestran que disponen de capacidad suficiente y no se han registrado errores HTTP relevantes.

Esta información no permite determinar si las solicitudes están esperando en una cola, si la planificación necesita más tiempo o si una dependencia externa está respondiendo lentamente.

Conviene identificar qué información necesitamos para reconstruir el comportamiento de una operación a través de sus diferentes etapas.

## Las señales del sistema

OpenTelemetry proporciona mecanismos comunes para instrumentar aplicaciones, recopilar y exportar [señales de telemetría](https://opentelemetry.io/docs/concepts/signals/), entre ellas métricas, trazas y registros.

Las métricas pueden ayudarnos a conocer la distribución de los tiempos de respuesta, el volumen de solicitudes y los trabajos pendientes. Las trazas representan relaciones entre operaciones y permiten examinar cuánto tiempo se ha dedicado a cada parte de una ejecución. Los registros pueden aportar detalles sobre acontecimientos concretos.

En nuestra aplicación, podríamos observar que el tiempo de confirmación de las expediciones aumenta mientras el servicio de recepción continúa respondiendo rápidamente. Una traza que abarque la publicación de un mensaje y su posterior tratamiento puede facilitar la identificación del retraso.

Será necesario propagar información de correlación entre los componentes, teniendo en cuenta las diferencias entre las operaciones síncronas y las asíncronas. Una ejecución puede continuar mucho después de que haya terminado la solicitud HTTP inicial.

La información técnica de una traza también puede relacionarse con un identificador de expedición cuando resulte apropiado. Conviene distinguir ambos conceptos: una operación de negocio puede abarcar varias ejecuciones y no todos los intentos pertenecen necesariamente a una única traza.

## Observar lo que importa al negocio

El capítulo sobre [monitorización de sistemas distribuidos](https://sre.google/sre-book/monitoring-distributed-systems/) del libro Site Reliability Engineering de Google describe cuatro señales especialmente relevantes para los servicios: latencia, tráfico, errores y saturación.

Estas señales proporcionan una referencia útil, aunque debemos interpretarlas de acuerdo con las características de cada aplicación.

En nuestro ejemplo, una respuesta HTTP correcta puede indicar que se ha aceptado una solicitud para su procesamiento, no que la expedición esté confirmada. La disponibilidad del servicio de recepción no representa necesariamente la disponibilidad del proceso completo.

Podríamos establecer como indicador el porcentaje de expediciones aceptadas que se confirman dentro de un plazo determinado. Este indicador necesitará información sobre las transiciones de estado y sobre las operaciones que todavía no han llegado a completarse.

La definición debería tener en cuenta qué solicitudes son elegibles y cómo se tratan los casos rechazados legítimamente por las reglas del negocio.

## Diseñar la recopilación de información

La instrumentación añade trabajo a los sistemas y genera datos cuyo almacenamiento y tratamiento tienen un coste.

Una métrica etiquetada con el identificador de cada expedición puede generar un número muy elevado de series temporales. En muchos casos será preferible utilizar dimensiones de cardinalidad acotada y reservar los identificadores individuales para registros o trazas protegidos.

También podemos utilizar técnicas de muestreo para limitar el volumen de trazas. Conviene comprender qué ejecuciones podrían quedar fuera y evitar extraer conclusiones estadísticas sin considerar esa selección.

La información recopilada puede contener datos personales, credenciales u otros valores que no deberían llegar a las plataformas de diagnóstico. Debemos establecer criterios de instrumentación, filtrado, acceso y retención.

OpenTelemetry facilita separar la generación de señales de los mecanismos que las analizan. No sustituye a los sistemas de almacenamiento, consulta y visualización que utilicemos para operar la aplicación.

## Utilizar la información para decidir

Creo que una arquitectura observable debería permitir comprobar sus principales objetivos de calidad y proporcionar información suficiente para investigar desviaciones.

No todas las aplicaciones necesitan una plataforma de diagnóstico compleja. Puede ser suficiente comenzar con las señales que permitan comprender los procesos más importantes y ampliar la instrumentación cuando identifiquemos cuestiones que no podemos resolver.

La observabilidad aporta valor cuando facilita tomar decisiones sobre la operación y la evolución del sistema. Su utilidad depende de las preguntas que podemos responder, no únicamente del volumen de telemetría que somos capaces de recopilar.

## Referencias

- OpenTelemetry. [Signals](https://opentelemetry.io/docs/concepts/signals/).
- Google (2016). [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/).
