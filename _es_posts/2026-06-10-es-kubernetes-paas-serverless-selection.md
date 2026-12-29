---
layout: post
title: "Kubernetes, PaaS y serverless: criterios de elección"
date: 2026-06-10
slug: kubernetes-paas-serverless-selection
categories: [architecture, cloud]
tags: [kubernetes, paas, serverless, cloud-architecture, platform-selection]
author: "Alberto Ruiz"
excerpt: "Cómo evaluar los modelos de ejecución cloud atendiendo a las necesidades de la aplicación, las responsabilidades operativas y el coste de mantener la plataforma."
image: /assets/images/posts/kubernetes-paas-serverless-selection/header.webp
image_alt: "Escalera, escalera mecánica y ascensor en el mismo vestíbulo de un edificio."
published: true
---

Tiempo de lectura: 4 min

En el [artículo sobre arquitecturas cloud-native](/es/blog/2026/04/21/cloud-native-beyond-containers/) comentaba cómo podemos diseñar aplicaciones que aprovechen las capacidades de la nube con independencia de que utilicen contenedores.

Una vez que hemos identificado las características que necesita una solución, debemos decidir sobre qué plataforma ejecutaremos sus componentes. Kubernetes, las plataformas gestionadas de aplicaciones y los servicios serverless ofrecen posibilidades diferentes para organizar esa ejecución.

Me parece útil examinar esta decisión atendiendo al control que necesitamos conservar y a las responsabilidades que estamos dispuestos a asumir.

## Diferentes niveles de abstracción

En su definición de cloud computing de 2011, el [National Institute of Standards and Technology](https://csrc.nist.gov/pubs/sp/800/145/final) distingue varios modelos de servicio, entre ellos Platform as a Service (PaaS). En este modelo, el consumidor despliega aplicaciones utilizando las capacidades de una plataforma proporcionada por un proveedor, sin gestionar directamente la infraestructura subyacente.

Kubernetes, por su parte, proporciona mecanismos para gestionar cargas de trabajo en contenedores. Podemos utilizarlo sobre infraestructura propia, contratar un servicio gestionado o consumir una plataforma de aplicaciones construida sobre Kubernetes.

Serverless describe una forma de utilizar servicios en la que buena parte de la gestión de la capacidad de ejecución se delega en el proveedor. Las funciones bajo demanda constituyen un ejemplo conocido, aunque también existen plataformas serverless capaces de ejecutar aplicaciones en contenedores.

Por ello, estas tres denominaciones no representan categorías mutuamente excluyentes. Una plataforma PaaS puede utilizar Kubernetes internamente y ofrecer determinadas propiedades asociadas a serverless.

Para realizar la comparación, consideraré tres alternativas habituales: utilizar directamente la interfaz de Kubernetes, desplegar una aplicación en un servicio PaaS gestionado y utilizar funciones gestionadas que se ejecutan en respuesta a solicitudes o eventos.

## Las características de la carga de trabajo

Pensemos en una compañía que ofrece servicios de gestión de flotas de vehículos. Su solución incluye un portal, una API que recibe continuamente solicitudes de los clientes y varios procesos que transforman los datos obtenidos de los dispositivos instalados en los vehículos.

El portal y la API pueden necesitar una capacidad relativamente estable durante gran parte del día. Una plataforma gestionada de aplicaciones puede proporcionar los mecanismos de despliegue, balanceo, supervisión y escalado que requiere este tipo de componentes, con una configuración relativamente sencilla.

Algunos procesos de tratamiento de datos pueden ejecutarse únicamente cuando se reciben nuevos mensajes. Si su duración, consumo de recursos y necesidades de conectividad se ajustan a las condiciones de un servicio de funciones, puede resultar interesante utilizarlo.

Será necesario comprobar cómo se comporta el servicio cuando llegan muchos mensajes simultáneamente. Aumentar la concurrencia de las funciones puede incrementar la carga sobre los sistemas de almacenamiento y otras dependencias.

Si los procesos requieren bibliotecas especializadas, acceso a recursos específicos o un control detallado sobre su planificación y distribución entre nodos, Kubernetes puede proporcionar mecanismos que no encontremos en una plataforma de aplicaciones más sencilla.

La decisión dependerá de las capacidades concretas de los servicios evaluados. No todas las plataformas imponen las mismas restricciones de ejecución.

## El control sobre la plataforma

La posibilidad de definir recursos, políticas de despliegue y condiciones de ejecución con un grado elevado de detalle es una de las razones que pueden justificar la utilización de Kubernetes.

La plataforma proporciona, entre otras capacidades, mecanismos declarativos para gestionar el estado deseado de las cargas de trabajo, recuperar instancias y distribuir el tráfico entre ellas. También permite extender su comportamiento mediante controladores y otros mecanismos.

Sin embargo, la organización deberá decidir cómo gestionar la red, las identidades de las aplicaciones, la actualización de componentes y la observabilidad del conjunto. Parte de estas responsabilidades puede delegarse mediante servicios gestionados, aunque el alcance de esa delegación depende del servicio contratado.

Si diferentes equipos tienen necesidades similares, una plataforma interna puede ofrecerles mecanismos comunes de despliegue y operación. En ese contexto, el esfuerzo necesario para mantener Kubernetes puede estar justificado por las capacidades que la organización reutiliza.

Cuando solo disponemos de unas pocas aplicaciones con requisitos convencionales, conviene valorar si esas capacidades adicionales compensan el trabajo que requiere configurar y mantener la plataforma.

## Elasticidad y coste

Los mecanismos de facturación pueden influir considerablemente en la elección.

Un servicio de funciones puede cobrar por solicitudes, tiempo de ejecución y recursos utilizados. Esta modalidad puede resultar atractiva cuando el volumen de actividad es reducido o presenta variaciones importantes, especialmente si permite dejar de mantener capacidad de ejecución durante los periodos de inactividad.

Si la carga es constante, una modalidad de facturación por capacidad aprovisionada puede ser más conveniente. Hay que comparar también las necesidades de capacidad mínima, los tiempos de arranque, las conexiones de red y el coste de los servicios complementarios.

En Kubernetes, el coste puede depender de los recursos reservados para las cargas, de los nodos necesarios y de los servicios gestionados que utilicemos. La posibilidad de compartir infraestructura entre aplicaciones puede mejorar su aprovechamiento, aunque exige establecer mecanismos de aislamiento y asignación de costes.

La comparación debería incorporar igualmente el tiempo que dedican los equipos a mantener cada alternativa. Una plataforma cuyo coste de infraestructura es menor puede requerir un esfuerzo operativo considerablemente superior.

## Una decisión que puede variar entre componentes

En la aplicación de gestión de flotas no es necesario elegir una única plataforma para todos sus elementos. Podemos utilizar un servicio gestionado para la API, funciones para determinados tratamientos asíncronos y Kubernetes para cargas que requieren un control más especializado.

Conviene valorar, no obstante, el coste de incorporar modelos diferentes de ejecución. Cada alternativa introduce mecanismos propios de despliegue, configuración, seguridad y diagnóstico que la organización deberá conocer.

Creo que el objetivo debería ser encontrar el nivel de abstracción que permita satisfacer los requisitos de la solución con una carga operativa proporcionada. La arquitectura de las aplicaciones y los contratos entre sus componentes pueden facilitar que esta decisión evolucione cuando aparezcan nuevas necesidades.

## Referencias

- NIST (2011). [SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final).
- Kubernetes. [Overview](https://kubernetes.io/docs/concepts/overview/).
- Mike Roberts. [Serverless Architectures](https://martinfowler.com/articles/serverless.html).
