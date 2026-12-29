---
layout: post
title: "El monolito modular como alternativa a los microservicios"
date: 2026-04-09
slug: modular-monolith-alternative-microservices
categories: [architecture, engineering]
tags: [modular-monolith, microservices, software-design, software-architecture]
author: "Alberto Ruiz"
excerpt: "Cómo diseñar los límites, las dependencias y la propiedad de los datos de una aplicación modular sin distribuir innecesariamente su ejecución."
image: /assets/images/posts/modular-monolith-alternative-microservices/header.webp
image_alt: "Sección de un edificio con habitaciones independientes bajo una misma cubierta y un núcleo compartido de instalaciones."
published: true
---

Tiempo de lectura: 5 min

En el artículo [Monolito, microservicios y la falsa dicotomía](/es/blog/2026/01/02/monolith-vs-microservices/) reflexionaba sobre la importancia de distinguir entre la separación lógica de las responsabilidades de una aplicación y su distribución en unidades de despliegue independientes.

Me gustaría profundizar ahora en una de las alternativas que planteaba entonces: el monolito modular. Aunque el concepto resulta sencillo, diseñar una aplicación de estas características requiere tomar algunas decisiones que condicionarán considerablemente su evolución.

## La organización en módulos

Consideremos una aplicación para gestionar el alquiler de maquinaria industrial. Entre otras funciones, debe mantener un catálogo de equipos, gestionar los contratos de alquiler y planificar las intervenciones de mantenimiento.

Podríamos organizar la aplicación en capas técnicas, situando todos los controladores en un proyecto, las reglas de negocio en otro y las implementaciones de persistencia en un tercero.

Esta separación puede ser útil, pero no garantiza que las reglas relacionadas con los contratos puedan evolucionar independientemente de las que determinan cuándo un equipo debe pasar por una revisión de mantenimiento.

Otra posibilidad sería organizar la aplicación en módulos que agrupen responsabilidades relacionadas con diferentes capacidades del negocio. Cada módulo podría mantener su propia organización interna y proporcionar al resto de la aplicación un conjunto limitado de operaciones.

En su artículo de 1972 sobre [los criterios de descomposición de los sistemas en módulos](https://doi.org/10.1145/361598.361623), David Parnas analiza la importancia de las decisiones que utilizamos para establecer estas divisiones. Su propuesta de ocultar determinadas decisiones de diseño dentro de los módulos sigue resultando muy relevante.

En un monolito modular, las fronteras se establecen dentro de una aplicación que, en términos generales, se despliega como una unidad. La separación no depende de la existencia de una red entre los componentes, sino de cómo hemos diseñado sus responsabilidades y controlado sus dependencias.

## Los contratos entre módulos

En nuestra aplicación, el módulo de alquileres puede necesitar conocer si un equipo es apto para ser utilizado durante un determinado periodo. Parte de esa información procede del módulo de mantenimiento.

Podríamos proporcionar una operación que permita consultar la aptitud de un equipo para ese intervalo, evitando que el módulo de alquileres tenga que interpretar directamente los registros de mantenimiento.

En .NET, por ejemplo, podríamos definir un pequeño proyecto de contratos para mantenimiento y otro para su implementación. El módulo de alquileres dependería de los contratos, mientras que el proyecto encargado de componer la aplicación conocería las implementaciones necesarias.

El contrato podría recibir el identificador de un equipo y las fechas previstas del alquiler y devolver un resultado que indique si existe alguna restricción de mantenimiento. Las reglas utilizadas para determinar ese resultado permanecerían dentro del módulo responsable.

Naturalmente, consultar la aptitud de un equipo no equivale a reservarlo. Si dos operaciones concurrentes intentan alquilar el mismo equipo, necesitamos mecanismos adicionales para proteger la capacidad de asignación y coordinar las posibles modificaciones del plan de mantenimiento.

La separación entre módulos debería ayudarnos a identificar dónde se encuentran esas responsabilidades y qué garantías deben ofrecer sus contratos.

## La propiedad de los datos

Una cuestión especialmente importante es cómo organizar la persistencia.

Los módulos pueden compartir una misma instancia de base de datos sin que todos ellos tengan que conocer o modificar todas sus tablas. En una base de datos relacional, podríamos establecer esquemas separados y limitar las operaciones de cada módulo sobre los datos de los demás.

El módulo de mantenimiento debería ser responsable de las modificaciones de sus intervenciones y de las reglas que determinan la aptitud técnica de un equipo. El módulo de alquileres sería responsable de las condiciones de contratación y de las asignaciones de maquinaria.

Si ambos utilizan directamente las tablas del otro, tendremos una dependencia que no aparece necesariamente en los contratos del código. Una modificación de la estructura de datos podría requerir cambios en diferentes módulos, incluso aunque hayamos separado sus proyectos.

Compartir una base de datos tiene también ventajas. Podemos realizar operaciones transaccionales que abarquen varias responsabilidades cuando exista una necesidad de consistencia que las justifique. Conviene, sin embargo, documentar esos casos y coordinar las modificaciones a través de los contratos de los módulos, evitando que el acceso directo a tablas ajenas se convierta en el mecanismo habitual de integración.

Para las consultas que combinan información de diferentes áreas, puede ser razonable construir una representación específica para lectura. El coste de mantenerla actualizada deberá valorarse frente a las alternativas, especialmente cuando los datos deban reflejar cambios recientes.

## Preservar los límites

La estructura de proyectos y los modificadores de visibilidad de un lenguaje como C# permiten limitar el acceso a determinadas partes de una aplicación. También podemos incluir pruebas que comprueben que no se introducen referencias entre proyectos contrarias a las reglas de dependencia que hemos establecido.

Sin embargo, estas técnicas no garantizan por sí solas la modularidad. Una interfaz pública que expone todos los detalles de persistencia de un módulo puede generar tanto acoplamiento como el acceso directo a su implementación.

Merece la pena revisar periódicamente qué información comparten los módulos, qué modificaciones requieren cambios en varias áreas y si las responsabilidades que les hemos asignado siguen teniendo sentido conforme conocemos mejor el negocio.

## Cuándo distribuir la aplicación

Martin Fowler planteó en 2015, en [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html), la conveniencia de considerar una arquitectura inicialmente monolítica cuando todavía no conocemos suficientemente bien los límites que deberían establecerse entre los servicios. Advierte también de las dificultades de separar posteriormente una aplicación con demasiadas dependencias internas.

Un monolito modular no tiene por qué representar una etapa intermedia hacia los microservicios. Puede seguir siendo una arquitectura adecuada durante toda la vida de la aplicación.

En determinados casos aparecerán necesidades que justifiquen extraer un módulo. Por ejemplo, si el procesamiento de los planes de mantenimiento consume una cantidad de recursos muy superior a la del resto de la aplicación, podría interesarnos escalarlo de manera independiente. También puede resultar necesario establecer ciclos de despliegue diferentes o aislar determinados fallos.

La extracción requiere revisar cuestiones que anteriormente podíamos resolver dentro de un mismo proceso: comunicación remota, latencia, errores de red, compatibilidad de contratos y consistencia de datos. Una transacción local que abarca dos módulos no puede trasladarse sin más a dos servicios que administran sus datos de manera independiente.

Por ello, la calidad de las fronteras internas facilita la evolución de la arquitectura, pero no elimina el trabajo necesario para distribuirla.

Creo que una de las ventajas del monolito modular es que permite dedicar una parte importante del esfuerzo de diseño a comprender las responsabilidades de la aplicación y sus relaciones, manteniendo un modelo de operación relativamente sencillo. La decisión de distribuir esas responsabilidades podrá tomarse cuando dispongamos de información suficiente sobre los beneficios que esperamos obtener y los costes que estamos dispuestos a asumir.

## Referencias

- David L. Parnas (1972). [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623).
- Martin Fowler (2015). [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html).
- Microsoft. [Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).
