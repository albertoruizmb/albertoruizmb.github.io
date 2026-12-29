---
layout: post
title: "Programación funcional y diseño orientado a objetos"
date: 2026-04-26
slug: functional-programming-object-oriented-design
categories: [engineering]
tags: [functional-programming, object-oriented-design, csharp, software-design, immutability]
author: "Alberto Ruiz"
excerpt: "Cómo combinar la composición de funciones, la inmutabilidad y la encapsulación del estado en el diseño de aplicaciones empresariales."
image: /assets/images/posts/functional-programming-object-oriented-design/header.webp
image_alt: "Piezas de madera que adoptan distintas formas al pasar por moldes, junto a un dispositivo mecánico de estado regulable."
published: true
---

Tiempo de lectura: 5 min

En el desarrollo de aplicaciones empresariales con lenguajes como C#, la programación orientada a objetos ha sido durante mucho tiempo una de las principales referencias para organizar el software.

Sin embargo, muchas de las operaciones que realizamos en estas aplicaciones pueden expresarse de una forma bastante natural mediante técnicas de programación funcional.

Me parece interesante analizar cómo podemos combinar ambas perspectivas, atendiendo al tipo de problema que estamos resolviendo y a las garantías que necesitamos preservar en nuestro código.

## El comportamiento y el estado

Pensemos en una aplicación que tramita solicitudes de reembolso de gastos de viaje.

Una solicitud tiene una identidad, pertenece a una persona y puede encontrarse en diferentes estados durante su tramitación. El sistema debe comprobar que una solicitud solo pueda aprobarse si se encuentra pendiente de evaluación y que las operaciones posteriores respeten las condiciones del proceso.

La orientación a objetos permite representar estas responsabilidades mediante una entidad que controla las modificaciones de su estado. Podemos proporcionar operaciones como presentar, aprobar o rechazar una solicitud y mantener dentro de la entidad las reglas que determinan cuándo es posible realizar cada transición.

También tendremos que calcular el importe que puede reembolsarse por cada concepto. Esta operación puede depender de la cantidad solicitada, del límite establecido en la política de gastos y de las circunstancias del viaje.

Si el cálculo no requiere modificar la solicitud ni consultar directamente un sistema externo, podemos representarlo mediante una función que reciba los datos necesarios y devuelva un resultado.

## Funciones puras e inmutabilidad

Una función pura produce el mismo resultado cuando recibe las mismas entradas y no modifica el estado observable de su entorno. Esta propiedad facilita comprender y probar su comportamiento de forma aislada.

Consideremos este fragmento ilustrativo de C#:

```csharp
public record Expense(decimal Amount, decimal Limit);

public static class ReimbursementPolicy
{
    public static decimal EligibleAmount(Expense expense) =>
        Math.Min(expense.Amount, expense.Limit);
}
```

El ejemplo presupone que los importes y límites son válidos, no negativos y están expresados en la misma moneda. Una aplicación real deberá establecer dónde comprueba estas condiciones.

La función recibe toda la información necesaria para calcular el importe reembolsable. No consulta la fecha actual, no obtiene la política de una base de datos y no modifica el objeto recibido.

Podemos comprobar, por ejemplo, que un gasto de 90 euros con un límite de 75 produce un resultado de 75 euros. No necesitamos configurar dependencias ni preparar el estado de otros componentes.

El tipo `Expense` utiliza un `record` posicional de C#. Sus propiedades de tipo decimal se inicializan al crear el objeto y no pueden reasignarse posteriormente mediante una asignación ordinaria. Si necesitamos representar un cambio en el límite, podemos crear otro valor con una expresión `with`.

Conviene recordar que la inmutabilidad de este tipo de registros es superficial. Si una propiedad contiene una colección mutable, impedir que se reasigne la referencia a esa colección no impide modificar sus elementos.

Por otro lado, que una función sea estática o que trabaje con un `record` no garantiza que sea pura. Es necesario examinar el comportamiento de su implementación y el de las operaciones que utiliza.

## Componer operaciones

Las funciones también permiten construir operaciones más complejas a partir de otras más sencillas.

Supongamos que los gastos de un viaje ya han sido validados y clasificados, y necesitamos calcular el importe total que puede reembolsarse. Podemos utilizar LINQ para transformar cada gasto en su importe reembolsable y sumar los resultados:

```csharp
decimal total = expenses
    .Select(ReimbursementPolicy.EligibleAmount)
    .Sum();
```

Esta expresión presupone que `expenses` contiene una secuencia de objetos `Expense`. En estas condiciones describe directamente las dos operaciones que necesitamos realizar.

La composición resulta especialmente útil cuando las transformaciones son independientes y sus resultados pueden combinarse sin modificar estado compartido.

No obstante, LINQ puede utilizar funciones con efectos secundarios y algunas de sus operaciones se evalúan de forma diferida. Si la secuencia de origen cambia entre dos enumeraciones, podríamos obtener resultados diferentes. Conviene tener en cuenta estas características antes de utilizar una secuencia como si fuera un valor estable.

También hay situaciones en las que un bucle convencional puede resultar más fácil de comprender, especialmente cuando existen varias condiciones de salida o necesitamos explicar con claridad el tratamiento de los errores.

## Mantener el estado bajo control

Una aplicación de gestión de gastos tendrá que leer datos, consultar políticas vigentes, almacenar solicitudes y enviar notificaciones. Estas operaciones tienen efectos sobre su entorno o dependen del estado de otros sistemas.

Podemos organizar el código para que estas interacciones se realicen desde componentes responsables de coordinar los casos de uso. La lógica que determina el importe reembolsable puede permanecer separada de las tecnologías utilizadas para obtener los datos y guardar el resultado.

Si la política depende de la fecha en que se produjo el gasto, por ejemplo, podemos pasar la fecha y la versión de la política como argumentos a la operación de cálculo. De esta forma podremos reproducir el resultado cuando necesitemos auditar una solicitud.

En este diseño, una entidad orientada a objetos podría seguir siendo responsable del ciclo de vida de la solicitud y de garantizar que una aprobación se realice en el estado adecuado. Los cálculos podrían implementarse mediante funciones que trabajen con valores inmutables.

La entidad también podría representarse mediante valores inmutables y funciones que devuelvan un nuevo estado. Esta alternativa puede resultar adecuada en determinados modelos, aunque habrá que decidir cómo representar las transiciones válidas y gestionar la persistencia.

## Una cuestión de diseño

La programación funcional y la orientación a objetos ofrecen mecanismos que pueden ayudarnos a abordar problemas diferentes dentro de una misma aplicación.

En C# podemos utilizar clases para encapsular responsabilidades, records para representar valores y delegados para componer comportamientos. Podemos emplear estas capacidades sin necesidad de adoptar una estructura uniforme para todo el código.

Creo que resulta especialmente útil examinar qué operaciones necesitan mantener identidad y controlar cambios de estado, cuáles pueden expresarse como transformaciones de valores y qué dependencias introducen efectos sobre el entorno.

Esta forma de organizar el software puede facilitarnos la comprensión de las reglas de negocio y limitar el esfuerzo necesario para comprobarlas, sin añadir abstracciones que el problema no requiere.

## Referencias

- Microsoft. [Refactor into pure functions](https://learn.microsoft.com/en-us/dotnet/standard/linq/refactor-pure-functions).
- Microsoft. [Records (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record).
