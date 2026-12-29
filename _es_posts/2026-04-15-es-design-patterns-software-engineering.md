---
layout: post
title: "Los patrones de diseño y su papel en la ingeniería de software"
date: 2026-04-15
slug: design-patterns-software-engineering
categories: [engineering, architecture]
tags: [design-patterns, software-design, software-engineering, object-oriented-design]
author: "Alberto Ruiz"
excerpt: "El valor de los patrones de diseño, su evolución y los criterios para aplicarlos en la ingeniería de software contemporánea."
image: /assets/images/posts/design-patterns-software-engineering/header.webp
image_alt: "Distintas uniones de carpintería junto a un banco de madera terminado."
published: true
---

Tiempo de lectura: 6 min

Una parte considerable del trabajo de diseño de software consiste en resolver problemas que, aunque se presenten en aplicaciones diferentes, tienen características comunes.

Podemos necesitar integrar un componente cuya interfaz no coincide con la que utiliza nuestra aplicación, incorporar nuevas formas de realizar una operación o establecer cómo se comunican varios componentes sin que todos dependan directamente entre sí.

Los patrones de diseño permiten aprovechar el conocimiento adquirido al resolver problemas de este tipo. Me parece interesante revisar sus fundamentos y valorar qué papel desempeñan en la ingeniería de software actual, más de treinta años después de la publicación de una de las obras que más han contribuido a su difusión.

## El origen de los patrones de diseño

Una de las influencias de los patrones de software procede de la arquitectura de edificios y espacios urbanos. En 1977, Christopher Alexander y sus colaboradores publicaron [*A Pattern Language: Towns, Buildings, Construction*](https://christopher-alexander-ces-archive.org/book/a-pattern-language/), una obra que recogía soluciones a problemas recurrentes en el diseño de entornos habitables.

En 1994 apareció [*Design Patterns: Elements of Reusable Object-Oriented Software*](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610), de Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides, conocidos como la *Gang of Four* (GoF).

Sus autores recopilaron 23 patrones de diseño orientado a objetos, describiendo los problemas que abordaban, las circunstancias en las que podían resultar adecuados, la organización de los componentes y las consecuencias de adoptar cada solución.

Esta forma de presentar el conocimiento es especialmente útil en ingeniería de software. Dos aplicaciones pueden implementar un mismo patrón con estructuras de código diferentes, utilizando lenguajes distintos y resolviendo necesidades de negocio que poco tienen que ver entre sí.

Lo que comparten es una determinada decisión de diseño.

## Reutilizar el conocimiento de diseño

Pensemos en una empresa que desarrolla una aplicación para gestionar expediciones de mercancías y necesita contratar servicios con diferentes operadores de transporte.

Cada operador proporciona su propia interfaz de integración. Uno puede requerir una solicitud HTTP con determinados datos de la expedición, mientras que otro utiliza una biblioteca que ofrece operaciones y tipos de datos diferentes.

Si los componentes de la aplicación que gestionan las expediciones incorporan directamente las particularidades de cada operador, sustituir uno de ellos o modificar su integración puede afectar a varias partes del sistema.

Podemos definir un contrato que represente las operaciones de transporte que necesita la aplicación y desarrollar adaptadores que traduzcan esas operaciones al modelo de cada proveedor.

El patrón *Adapter* describe una forma de abordar este tipo de incompatibilidades. Nos permite conservar un contrato adecuado a las necesidades de nuestro sistema y aprovechar componentes existentes cuyas interfaces son diferentes.

Hay cuestiones, sin embargo, que tendremos que resolver al diseñar cada integración. Si un operador confirma inmediatamente la contratación y otro la tramita de forma asíncrona, el contrato de la aplicación deberá representar adecuadamente esta diferencia. Una interfaz común no elimina las diferencias de comportamiento entre los proveedores.

Conocer el patrón nos ayuda a organizar la solución y a comunicar la decisión al equipo, pero sigue siendo necesario comprender las características de los componentes que estamos integrando.

## Las familias de patrones de GoF

El catálogo de GoF distingue tres grupos de patrones según los problemas de diseño que abordan.

Los patrones creacionales se ocupan de la construcción de objetos. *Abstract Factory*, por ejemplo, permite crear familias de objetos relacionados sin que el consumidor tenga que conocer sus clases concretas.

Los patrones estructurales describen formas de componer clases y objetos. Además de *Adapter*, encontramos *Decorator*, que permite incorporar responsabilidades adicionales a un objeto mediante su composición con otros objetos que respetan la misma interfaz.

Los patrones de comportamiento se centran en la distribución de responsabilidades y la colaboración entre objetos. *Strategy* permite sustituir el algoritmo utilizado para realizar una operación, mientras que *Observer* facilita la notificación de cambios a los componentes interesados.

Esta clasificación proporciona una buena referencia para estudiar los patrones clásicos, aunque los problemas de diseño que encontramos en una aplicación empresarial abarcan otros ámbitos.

En [el artículo sobre patrones de arquitectura cloud](/es/blog/2026/02/13/cloud-architecture-patterns/) analizaba, por ejemplo, cómo determinados patrones permiten gestionar los fallos de las dependencias remotas o absorber variaciones en la carga de trabajo. En estos casos, las decisiones afectan también al comportamiento operativo del sistema.

## La evolución de los lenguajes de programación

La forma en que implementamos un patrón depende de las posibilidades que nos ofrecen los lenguajes y las bibliotecas utilizados.

Consideremos una aplicación que permite ordenar las expediciones según diferentes criterios, como la fecha de recogida o la prioridad asignada por el departamento de logística.

En C# podemos proporcionar a una operación de ordenación un delegado que represente el criterio de comparación. De esta forma, es posible cambiar el comportamiento de la operación sin definir una jerarquía de clases para cada criterio.

La idea de separar el algoritmo de comparación del algoritmo de ordenación es coherente con la intención de *Strategy*. Las características del lenguaje permiten representarla mediante una solución relativamente sencilla.

Una clase que encapsule la estrategia puede resultar más adecuada cuando esta necesita mantener estado, utilizar otros servicios o proporcionar varias operaciones relacionadas.

Es interesante estudiar los patrones a partir de las decisiones que representan, teniendo en cuenta las capacidades que ofrece cada entorno tecnológico. Reproducir literalmente las estructuras de clases de los ejemplos originales puede llevarnos a introducir elementos que ya no resultan necesarios.

## El coste de incorporar un patrón

Identificar un problema que podría resolverse mediante un patrón no significa que debamos adoptarlo inmediatamente.

Volviendo a la integración con los operadores de transporte, separar la aplicación de la interfaz de un proveedor externo puede estar justificado aunque inicialmente solo contratemos con uno. Esta separación puede facilitar las pruebas y limitar el alcance de los cambios en la integración.

Otra cuestión sería desarrollar desde el principio un mecanismo genérico de descubrimiento y carga dinámica de adaptadores para permitir que terceros incorporasen nuevas integraciones sin modificar la aplicación.

Si no existe esa necesidad, probablemente estemos añadiendo un mecanismo que tendrá que mantenerse y probarse sin que la organización obtenga una ventaja que pueda aprovechar.

Conviene valorar cuánto cuesta introducir una determinada estructura y qué dificultades encontraríamos si decidiésemos hacerlo posteriormente. Las pruebas automatizadas y la refactorización pueden facilitar la evolución del diseño a medida que conocemos mejor el problema.

## Los patrones en el desarrollo asistido por IA

Los agentes de programación pueden generar implementaciones de patrones conocidos y utilizar estos conceptos al modificar el diseño de una aplicación.

Al preparar una especificación, me parece más útil describir las dependencias que queremos evitar, el comportamiento que necesitamos preservar y las extensiones que debe admitir el sistema que solicitar simplemente la aplicación de varios patrones.

También podemos indicar un patrón concreto cuando hemos valorado las alternativas y consideramos que representa adecuadamente la solución.

La revisión del código generado debería permitirnos comprobar que el diseño responde a estas necesidades. La facilidad con la que podemos producir código no reduce necesariamente el esfuerzo que requerirá comprenderlo, probarlo y mantenerlo.

## Una perspectiva de ingeniería

Creo que conocer los patrones de diseño sigue siendo importante para los profesionales que desarrollan y diseñan software. Su estudio permite reconocer problemas recurrentes, comprender las alternativas y discutir decisiones de diseño utilizando un lenguaje compartido.

Buena parte de su utilidad depende de nuestra capacidad para relacionar ese conocimiento con las características del sistema que estamos desarrollando y con las necesidades de las personas que tendrán que mantenerlo.

## Referencias

- Christopher Alexander y otros (1977). [A Pattern Language: Towns, Buildings, Construction](https://christopher-alexander-ces-archive.org/book/a-pattern-language/). Oxford University Press.
- Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Martin Fowler. [Yagni](https://martinfowler.com/bliki/Yagni.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
- Microsoft. [Delegates (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/).
