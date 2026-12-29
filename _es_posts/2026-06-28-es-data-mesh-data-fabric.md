---
layout: post
title: "Data Mesh y Data Fabric: dos aproximaciones a la arquitectura de datos empresarial"
date: 2026-06-28
slug: data-mesh-data-fabric
categories: [architecture]
tags: [data-mesh, data-fabric, data-architecture, data-governance, data-products]
author: "Alberto Ruiz"
excerpt: "La distribución de responsabilidades sobre los datos y las capacidades tecnológicas para integrarlos, gobernarlos y facilitar su consumo."
image: /assets/images/posts/data-mesh-data-fabric/header.webp
image_alt: "Hilos de tres colores procedentes de carretes independientes se entrelazan en un tejido común sobre un telar."
published: true
---

Tiempo de lectura: 5 min

A medida que aumenta el número de sistemas de información de una organización, resulta más difícil aprovechar conjuntamente los datos que generan.

Un problema habitual es que quienes conocen el significado de los datos no siempre son quienes se encargan de prepararlos para su consumo. También podemos encontrar información distribuida entre diferentes plataformas, con criterios de acceso, modelos y mecanismos de integración que han evolucionado independientemente.

Data Mesh y Data Fabric son dos propuestas que permiten abordar parte de estas dificultades. Me parece interesante examinarlas conjuntamente porque ponen el énfasis en dimensiones diferentes de la arquitectura de datos.

## La responsabilidad sobre los datos

Pensemos en una compañía industrial que necesita analizar la relación entre las características de sus procesos de fabricación, los controles de calidad y las intervenciones de mantenimiento.

Cada una de estas áreas utiliza sus propias aplicaciones. Los equipos conocen el significado de la información que generan y las circunstancias en las que se produce, aunque probablemente no dispongan de todos los mecanismos necesarios para ponerla a disposición de otras áreas.

Si la organización asigna a un único equipo central la responsabilidad de preparar todos estos datos, ese equipo necesitará comprender las particularidades de cada dominio de negocio. También deberá coordinar las modificaciones que se producen en los sistemas de origen con las necesidades de los consumidores.

En organizaciones de cierta dimensión, esta forma de trabajar puede dificultar la incorporación de nuevas fuentes de información y la evolución de las existentes.

En 2020, Zhamak Dehghani publicó un artículo sobre [los principios de Data Mesh](https://martinfowler.com/articles/data-mesh-principles.html) en el que desarrolla una propuesta basada en cuatro elementos: la distribución de la responsabilidad entre dominios, el tratamiento de los datos como productos, una plataforma de autoservicio y un gobierno federado apoyado en mecanismos automatizables.

En nuestro ejemplo, el área de mantenimiento podría asumir la responsabilidad de proporcionar un producto de datos que represente las intervenciones realizadas sobre la maquinaria.

No se trataría únicamente de permitir consultas sobre una tabla. Los consumidores necesitarían conocer el significado de la información, sus condiciones de acceso, la frecuencia con la que se actualiza y las garantías de calidad que ofrece.

El equipo responsable debería gestionar también la evolución del contrato de ese producto y comunicar los cambios que puedan afectar a sus usuarios.

## Una plataforma y un gobierno compartidos

Distribuir la responsabilidad sobre los datos no implica que cada área deba desarrollar todos los mecanismos necesarios para proporcionarlos.

La plataforma de autoservicio puede facilitar capacidades comunes de almacenamiento, publicación, catalogación, seguridad y observación. De esta forma, los equipos pueden concentrar una parte mayor de su esfuerzo en comprender las necesidades del negocio.

También será necesario acordar determinadas reglas comunes. Si fabricación y mantenimiento utilizan identificadores diferentes para representar una misma máquina, combinar sus datos puede requerir conocer y mantener las correspondencias entre ellos.

El gobierno federado permite que los dominios participen en estas decisiones, preservando criterios compartidos que pueden aplicarse mediante la plataforma. La distribución de responsabilidades debe ir acompañada de mecanismos de coordinación.

## Integrar información distribuida

Data Fabric aborda otro conjunto de problemas. En la descripción de esta arquitectura que proporciona [IBM](https://www.ibm.com/think/topics/data-fabric), tienen especial importancia los metadatos, la integración, el acceso a los datos y la automatización de su gestión.

En nuestra compañía industrial, la información puede encontrarse en bases de datos de aplicaciones, sistemas de supervisión de instalaciones y plataformas analíticas.

Una arquitectura Data Fabric puede ayudar a localizar estos activos, conocer su procedencia y establecer mecanismos para acceder a ellos respetando las políticas de la organización.

Los metadatos son importantes para realizar este trabajo. Además de describir estructuras y significados, pueden incluir información sobre el origen de los datos, las transformaciones que han experimentado o las restricciones que afectan a su utilización.

Cuando esta información se utiliza para detectar cambios, aplicar determinadas políticas o automatizar parte de los procesos de integración, hablamos habitualmente de metadatos activos.

Estas capacidades no requieren necesariamente trasladar todos los datos a un mismo repositorio. Según las características de cada caso, podremos utilizar mecanismos de consulta federada, replicación, procesamiento por lotes o integración basada en eventos.

La elección dependerá de las necesidades de latencia, consistencia, disponibilidad, seguridad y coste. Una capa de acceso común no elimina las diferencias entre los sistemas que proporcionan la información.

## La relación entre ambas aproximaciones

Data Mesh concede especial importancia a quién asume la responsabilidad de proporcionar datos útiles y fiables. Data Fabric se centra en buena medida en las capacidades que permiten trabajar con información distribuida.

Estas perspectivas pueden complementarse. Una organización que adopta Data Mesh podría utilizar capacidades de Data Fabric como parte de su plataforma compartida. Los mecanismos de catalogación, trazabilidad y aplicación de políticas pueden facilitar el trabajo de los equipos responsables de los productos de datos.

También es posible desarrollar una arquitectura Data Fabric manteniendo una responsabilidad más centralizada sobre la gestión de la información.

Conviene evitar que la selección de una plataforma tecnológica determine de manera implícita el modelo de responsabilidades de la organización.

En el caso de nuestra compañía industrial, adquirir herramientas que faciliten la integración de fuentes no resolverá por sí solo las diferencias de significado entre los datos de fabricación y mantenimiento. Será necesario que las áreas responsables acuerden cómo interpretar esa información.

## Una decisión que depende de la organización

El interés de Data Mesh aumenta cuando existen numerosos dominios capaces de asumir responsabilidades sobre sus productos de datos y cuando las dificultades de coordinación limitan la evolución de una plataforma centralizada.

En una organización pequeña, distribuir esas responsabilidades entre equipos que no disponen de las capacidades necesarias puede incrementar el esfuerzo de gestión sin mejorar significativamente el acceso a la información.

De manera similar, conviene identificar qué problemas de integración y gobierno justificarían incorporar las capacidades de una arquitectura Data Fabric. No todas las organizaciones necesitan automatizar de la misma forma la gestión de sus metadatos o proporcionar un acceso uniforme a todas sus fuentes.

Creo que una buena forma de comenzar consiste en identificar los casos de consumo de datos que aportan valor, examinar qué dificultades impiden atenderlos y establecer quién debe resolverlas. A partir de ese análisis podremos decidir cómo distribuir las responsabilidades y qué capacidades tecnológicas merece la pena desarrollar.

## Referencias

- Zhamak Dehghani (2020). [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html).
- IBM. [What is a data fabric?](https://www.ibm.com/think/topics/data-fabric).
- [Designing data products](https://martinfowler.com/articles/designing-data-products.html).
