---
layout: post
title: "Patrones de comportamiento: gestionar la variabilidad del software"
date: 2026-05-08
slug: behavioral-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, behavioral-patterns, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Strategy, State, Command y Observer como instrumentos para organizar el comportamiento del software y gestionar su evolución."
image: /assets/images/posts/behavioral-design-patterns/header.webp
image_alt: "Mecanismo de engranajes y palancas con levas intercambiables de diferentes perfiles."
published: true
---

Tiempo de lectura: 5 min

En el [artículo sobre los fundamentos de los patrones de diseño](/es/blog/2026/04/15/design-patterns-software-engineering/) comentaba la importancia de comprender los problemas que aborda cada patrón y las consecuencias de incorporarlo al software.

Dentro del catálogo de Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides, los patrones de comportamiento (*behavioral patterns*) resultan especialmente interesantes para analizar cómo distribuimos las responsabilidades entre los objetos de una aplicación.

En ocasiones, una parte importante de la dificultad de incorporar nuevas funcionalidades reside en la organización de este comportamiento. Las reglas que determinan cómo realizar una operación, cuándo está permitida o qué otros componentes deben intervenir pueden evolucionar por motivos diferentes.

## Strategy: diferentes formas de realizar una operación

Consideremos una aplicación de mantenimiento industrial que debe determinar el intervalo entre las inspecciones de un equipo.

Para algunos equipos puede ser suficiente establecer una periodicidad fija. En otros casos, el intervalo puede depender de las horas de funcionamiento, de las condiciones de operación o de los resultados de inspecciones anteriores.

Si los criterios son suficientemente diferentes y evolucionan de forma independiente, puede resultar conveniente encapsular cada algoritmo detrás de un contrato común.

Podríamos utilizar una interfaz como la siguiente (los fragmentos de código del artículo son ilustrativos y omiten parte del modelo):

```csharp
public interface IInspectionPolicy
{
    TimeSpan GetInterval(Equipment equipment);
}
```

El componente que programa las inspecciones puede trabajar con una implementación de este contrato sin incorporar las reglas utilizadas para determinar el intervalo. La selección de la política deberá realizarse en algún lugar de la aplicación, por ejemplo, a partir de la clasificación del equipo.

Esta separación responde a la intención del patrón *Strategy*. Nos permite modificar o sustituir un algoritmo sin alterar el componente que lo utiliza.

En C# también podríamos representar una política sencilla mediante un delegado de tipo `Func<Equipment, TimeSpan>`. La interfaz resulta especialmente útil si necesitamos establecer un contrato de dominio identificable o encapsular comportamientos que requieren otras dependencias.

En cualquiera de los casos, es necesario que las políticas respeten las garantías que necesita el consumidor, como proporcionar un intervalo positivo. Esta cuestión está relacionada con el principio de sustitución de Liskov que comentaba en el [artículo sobre SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/).

## State: el comportamiento durante el ciclo de vida

La aplicación también necesita gestionar las órdenes de mantenimiento. Una orden puede estar planificada, en ejecución, suspendida o completada.

Las operaciones permitidas dependen de su situación. Una orden planificada puede admitir modificaciones en su programación, mientras que completar una orden requiere que se cumplan determinadas condiciones de ejecución.

Podemos representar el estado mediante una enumeración y comprobarlo en los métodos que realizan estas operaciones. Esta solución puede ser perfectamente adecuada cuando el ciclo de vida es sencillo.

A medida que aumenta el número de estados y se incorporan comportamientos particulares para cada uno, las comprobaciones pueden quedar repartidas entre numerosas operaciones.

El patrón *State* propone encapsular el comportamiento dependiente del estado en objetos que representan los diferentes estados posibles. La orden delega las operaciones correspondientes en el objeto que representa su estado actual.

Aunque *Strategy* y *State* pueden dar lugar a estructuras de código similares, responden a necesidades diferentes. En el primer caso, interesa poder seleccionar un algoritmo; en el segundo, organizar el comportamiento que corresponde al estado de un objeto y su evolución.

Utilizar *State* no garantiza por sí mismo la validez de las transiciones. Es necesario determinar qué componentes pueden realizarlas y preservar las reglas del ciclo de vida. Si las transiciones constituyen la principal dificultad, una máquina de estados con una representación clara de las transiciones permitidas puede ser una alternativa más adecuada.

## Command: representar una operación

Supongamos que las órdenes pueden reprogramarse desde una interfaz de usuario, mediante una API o como resultado de un proceso de planificación.

En determinados diseños resulta útil representar la solicitud de reprogramación mediante un objeto que conserve la información necesaria para realizarla.

En el patrón *Command* clásico, este objeto encapsula la petición y ofrece una operación de ejecución. Una posible representación simplificada sería:

```csharp
public interface ICommand
{
    void Execute();
}

public sealed class RescheduleCommand : ICommand
{
    private readonly MaintenanceJob job;
    private readonly DateTimeOffset newDate;

    public RescheduleCommand(
        MaintenanceJob job, DateTimeOffset newDate)
    {
        this.job = job;
        this.newDate = newDate;
    }

    public void Execute() => job.Reschedule(newDate);
}
```

Un componente puede recibir el comando y decidir cuándo invocarlo sin conocer los detalles de la operación. Las reglas que permiten reprogramar la orden permanecen en el modelo.

En aplicaciones empresariales también es habitual separar los datos de una solicitud de su ejecución, mediante un objeto que contiene los parámetros y un componente encargado de procesarlo. Esta variante facilita determinadas formas de despacho y se inspira en la misma separación de responsabilidades.

Representar una operación mediante un comando no proporciona automáticamente persistencia, ejecución asíncrona, autorización ni capacidad de deshacerla. Cada una de estas características requiere decisiones adicionales. Por ejemplo, si necesitamos ejecutar una petición después de reiniciar la aplicación, debemos conservar datos suficientes para reconstruirla, en lugar de depender de una referencia a un objeto en memoria.

## Observer: comunicar cambios

Cuando termina una intervención de mantenimiento, puede ser necesario actualizar una vista de seguimiento, recalcular determinados indicadores o iniciar otras actividades.

El patrón *Observer* permite establecer una relación entre un objeto que comunica cambios y los objetos interesados en recibir esas notificaciones, sin que el primero tenga que conocer sus implementaciones concretas.

C# proporciona mecanismos que facilitan esta forma de colaboración, como los eventos. Una orden podría publicar una notificación mediante un evento de tipo `EventHandler` al completar su ejecución.

Conviene tener en cuenta las consecuencias de esta decisión. Con los eventos ordinarios de C#, los manejadores se invocan de forma síncrona. Un manejador lento puede retrasar al emisor y una excepción no controlada puede interrumpir la notificación a otros suscriptores. También debemos gestionar las suscripciones cuando los componentes tienen ciclos de vida diferentes.

La comunicación mediante eventos dentro de un proceso tampoco ofrece las garantías de un sistema de mensajería duradera. Si una notificación desencadena una operación de negocio que no debe perderse ante un fallo, tendremos que resolver cuestiones de persistencia y recuperación que exceden el alcance de *Observer*.

## La organización del comportamiento

En una misma aplicación podemos encontrar los cuatro problemas descritos. Una política determina cuándo inspeccionar un equipo, el estado de una orden condiciona sus operaciones, un comando representa una solicitud de cambio y una notificación informa a otros componentes de lo ocurrido.

Cada una de estas decisiones puede afectar a las demás. Por ejemplo, antes de ejecutar una solicitud de reprogramación, la orden debe comprobar que su estado permite realizarla. La notificación de un cambio debería producirse cuando se haya efectuado la operación correspondiente.

Me parece especialmente útil examinar estas relaciones al diseñar un sistema. Permiten identificar dónde conviene situar las reglas de negocio y qué dependencias podrían dificultar su evolución.

En algunos casos bastará con utilizar métodos, condiciones o funciones. En otros, los patrones de comportamiento proporcionarán una organización más adecuada a la complejidad de la aplicación. La elección dependerá tanto de las necesidades actuales como de las dificultades que anticipemos para introducir cambios.

## Referencias

- Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Microsoft. [Delegates (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/).
- Microsoft. [Events (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).
- Martin Fowler (2015). [Yagni](https://martinfowler.com/bliki/Yagni.html).
