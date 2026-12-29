---
layout: post
title: "Test-Driven Development: las pruebas como instrumento de diseño"
date: 2026-08-31
slug: test-driven-development-tests-as-design-tool
categories: [engineering, architecture]
tags: [tdd, software-testing, software-design, refactoring]
author: "Alberto Ruiz"
excerpt: "El papel de las pruebas en el diseño evolutivo del software, sus límites y su aplicación al desarrollo asistido por IA."
image: /assets/images/posts/test-driven-development-tests-as-design-tool/header.webp
image_alt: "Plantilla de perfil metálica junto a una pieza de madera sin terminar y otra pulida con la misma forma."
published: true
---

Tiempo de lectura: 6 min

En los artículos sobre [los principios SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) y [Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/) reflexionaba acerca de algunas de las decisiones que podemos tomar durante el diseño del software para facilitar su mantenimiento y evolución.

Otra cuestión que considero especialmente interesante es el papel que pueden desempeñar las pruebas durante el propio proceso de diseño.

En 2002, Kent Beck publicó *Test-Driven Development: By Example*, una obra que contribuyó a difundir una forma de desarrollar software en la que las pruebas automatizadas orientan la implementación de nuevas funcionalidades.

## Las pruebas durante el desarrollo

Cuando escribimos las pruebas de un componente después de haberlo implementado, disponemos ya de una interfaz y de una determinada organización del código.

Test-Driven Development (TDD) propone comenzar por expresar mediante una prueba el comportamiento que esperamos del software.

Pensemos en una aplicación de gestión de almacenes en la que necesitamos incorporar la posibilidad de reservar mercancía para atender los pedidos de los clientes.

Una de las reglas que debemos contemplar es que no se pueda reservar una cantidad superior a las existencias disponibles.

Antes de implementar esta funcionalidad, podemos plantearnos cómo utilizará el resto de la aplicación el componente encargado de gestionar las reservas y qué información necesitará obtener cuando una operación sea rechazada.

Podríamos expresar uno de estos comportamientos mediante una prueba en C# utilizando xUnit:

```csharp
[Fact]
public void CannotReserveMoreThanAvailableStock()
{
    var inventory = new InventoryItem(10);

    bool reserved = inventory.TryReserve(12);

    Assert.False(reserved);
    Assert.Equal(10, inventory.AvailableQuantity);
}
```

Al escribir esta prueba hemos tomado algunas decisiones sobre el diseño del componente. Hemos definido una operación que comunica si la reserva ha podido realizarse y hemos establecido que el rechazo de la operación no debe modificar las existencias disponibles.

Todavía no hemos decidido cómo almacenar la información ni cómo se coordinarán las reservas con otros sistemas de la organización.

## El ciclo de desarrollo

El proceso de TDD se suele representar mediante un ciclo conocido como *Red, Green, Refactor*.

Comenzamos escribiendo una prueba automatizada que falla porque el comportamiento esperado todavía no está implementado. A continuación, incorporamos el código necesario para satisfacer la prueba y, una vez superada, revisamos el diseño.

Es importante comprobar que la prueba falla por el motivo esperado. De lo contrario, podríamos estar incorporando una comprobación que no permite detectar la ausencia del comportamiento que pretendemos implementar.

En nuestro ejemplo, una implementación que rechazase todas las solicitudes de reserva superaría la primera prueba.

Necesitamos considerar también qué debe suceder cuando existen suficientes unidades:

```csharp
[Fact]
public void SuccessfulReservationReducesAvailableStock()
{
    var inventory = new InventoryItem(10);

    bool reserved = inventory.TryReserve(4);

    Assert.True(reserved);
    Assert.Equal(6, inventory.AvailableQuantity);
}
```

A medida que incorporamos nuevos casos, vamos precisando el comportamiento del componente y desarrollando su implementación.

Todavía tendremos que considerar otras situaciones, como las solicitudes de cantidades negativas, la reserva de todas las existencias disponibles o la liberación de una reserva.

La formulación de estas pruebas constituye una oportunidad para identificar cuestiones funcionales que quizá no habíamos contemplado durante el diseño inicial.

## La influencia de las pruebas en el diseño

Una de las aportaciones que destacaría de TDD es la perspectiva que adquirimos al utilizar un componente antes de implementarlo.

En el ejemplo anterior hemos podido expresar las reglas de reserva sin necesidad de conocer los detalles internos del componente.

Si introdujésemos en su implementación dependencias directas respecto a una base de datos o a un sistema externo de gestión de almacenes, comprobar estas reglas podría requerir disponer también de esos sistemas.

Separar las reglas de negocio de los mecanismos de persistencia puede facilitar su comprobación mediante pruebas rápidas y relativamente sencillas.

Encontramos aquí una relación interesante con algunos de los principios de diseño que hemos tratado en los artículos anteriores, especialmente la cohesión de los componentes, la inversión de dependencias y la encapsulación de las reglas del dominio.

Sin embargo, debemos ser cuidadosos al modificar el diseño para facilitar las pruebas. Introducir interfaces o mecanismos de sustitución de dependencias en todos los componentes de una aplicación puede añadir una complejidad que no siempre está justificada.

La facilidad para comprobar el comportamiento del software es uno de los criterios que podemos utilizar al valorar su diseño, junto con otros aspectos relacionados con su funcionamiento y mantenimiento.

## Refactorizar el software

La refactorización ocupa un lugar importante dentro del proceso de TDD.

A medida que incorporamos nuevas funcionalidades, podemos identificar duplicidades, responsabilidades que conviene reorganizar o abstracciones que faciliten la implementación de diferentes comportamientos.

Disponer de pruebas automatizadas nos ayuda a comprobar que estas modificaciones no alteran los comportamientos que ya habíamos validado.

La forma en que diseñamos las pruebas tiene una influencia considerable sobre esta capacidad.

Si nuestras pruebas dependen de la estructura interna de las clases o del orden en que se ejecutan determinadas operaciones que no forman parte del contrato del componente, una modificación de su implementación puede obligarnos a cambiar también las pruebas.

En cambio, si comprobamos el comportamiento que debe observar un consumidor, podemos disponer de mayor libertad para reorganizar el código.

Esto no significa que nunca debamos comprobar las interacciones entre componentes. En algunos casos, como el envío de una notificación o la realización de una operación sobre un sistema externo, esas interacciones forman parte del comportamiento que necesitamos verificar.

## Los límites de TDD

Las pruebas de nuestro componente de reservas pueden ayudarnos a comprobar determinadas reglas de negocio, pero no permiten asegurar por sí solas que el sistema gestione correctamente todas las operaciones sobre el inventario.

Supongamos que dos solicitudes intentan reservar simultáneamente las últimas unidades disponibles.

Aunque ambas operaciones hayan superado las pruebas unitarias, el resultado dependerá también de cómo se gestionen las actualizaciones concurrentes y de las garantías que proporcione el mecanismo de persistencia.

Para comprobar estos aspectos necesitaremos otras pruebas que tengan en cuenta las características de la arquitectura y de la infraestructura utilizada.

También resulta interesante considerar los estudios realizados sobre los efectos de TDD en la calidad y la productividad del desarrollo.

En un [trabajo publicado en 2017](https://ieeexplore.ieee.org/abstract/document/7592412), Davide Fucci y otros investigadores encontraron que, en las condiciones estudiadas, la calidad externa y la productividad estaban más relacionadas con la realización de ciclos de desarrollo pequeños y regulares que con el orden en que se escribían las pruebas y el código de producción.

Estos resultados nos invitan a valorar el conjunto de prácticas que intervienen en el proceso, evitando atribuir sus posibles beneficios exclusivamente al hecho de escribir primero las pruebas.

## TDD en el desarrollo asistido por IA

La incorporación de agentes de programación al ciclo de vida del software permite recuperar algunas de estas cuestiones desde otra perspectiva.

Podemos proporcionar a un agente las reglas que debe satisfacer un componente y utilizar pruebas automatizadas para evaluar las distintas implementaciones que genere.

Hay, sin embargo, un aspecto que merece especial atención. Si el mismo agente interpreta los requisitos y genera tanto la implementación como las pruebas, es posible que ambas reflejen una interpretación incorrecta del comportamiento esperado.

Que todas las pruebas se superen no significa necesariamente que el software resuelva correctamente el problema de negocio.

Me parece especialmente interesante combinar las prácticas de TDD con la definición y revisión de especificaciones y criterios de aceptación, de forma que dispongamos de una referencia suficientemente precisa para evaluar el código generado.

Creo que buena parte del valor de TDD sigue estando en la disciplina que introduce al definir el comportamiento del software, comprobarlo durante su desarrollo y revisar el diseño a medida que evoluciona nuestro conocimiento del problema.

## Referencias

- Kent Beck (2002). [Test-Driven Development: By Example](https://www.informit.com/store/test-driven-development-by-example-9780321146533).
- Martin Fowler. [Test Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html).
- Microsoft. [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices).
- Davide Fucci et al. (2017). [A Dissection of the Test-Driven Development Process: Does It Really Matter to Test-First or to Test-Last?](https://ieeexplore.ieee.org/abstract/document/7592412).
