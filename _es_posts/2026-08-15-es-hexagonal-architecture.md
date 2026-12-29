---
layout: post
title: "Arquitectura hexagonal: proteger el núcleo de la aplicación"
date: 2026-08-15
slug: hexagonal-architecture
categories: [engineering, architecture]
tags: [hexagonal-architecture, ports-and-adapters, software-architecture, dependency-inversion]
author: "Alberto Ruiz"
excerpt: "Puertos, adaptadores y dirección de las dependencias como criterios para proteger las reglas de negocio y facilitar la evolución del software."
image: /assets/images/posts/hexagonal-architecture/header.webp
image_alt: "Núcleo hexagonal con seis adaptadores periféricos de diferentes tipos de conexión."
published: true
---

Tiempo de lectura: 5 min

Una decisión importante al diseñar una aplicación es determinar hasta qué punto su lógica debería depender de las tecnologías utilizadas para acceder a ella, almacenar información o comunicarse con otros sistemas.

En el [artículo sobre los principios SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) comentaba cómo podemos organizar las dependencias entre componentes para limitar el alcance de determinados cambios. La arquitectura hexagonal traslada parte de este razonamiento al diseño de los límites de una aplicación.

## El origen de la arquitectura hexagonal

En septiembre de 2005, Alistair Cockburn publicó su propuesta de arquitectura hexagonal, también conocida como *Ports and Adapters*.

Una de sus motivaciones era poder desarrollar y probar el comportamiento de una aplicación sin necesidad de disponer de su interfaz de usuario ni de los sistemas de almacenamiento que utilizaría en producción.

Cuando las reglas de negocio están repartidas entre controladores web, componentes visuales y procedimientos de base de datos, resulta difícil comprobar el funcionamiento de la aplicación sin utilizar estas tecnologías.

Cockburn proponía organizar el software distinguiendo la aplicación de los elementos externos con los que interactúa. El hexágono era una forma de representar gráficamente esa separación sin conceder una posición privilegiada a la interfaz de usuario o a la base de datos. El número de lados de la figura no determina el número de interfaces que debe ofrecer el sistema.

## Puertos y adaptadores

Pensemos en una aplicación que tramita solicitudes para acceder a un programa de formación. Las reglas del programa establecen qué personas pueden participar y qué información debe consultarse antes de determinar su elegibilidad.

La solicitud puede proceder de un portal web, de un sistema de gestión de personal o de un proceso automatizado. La aplicación necesita, además, consultar información sobre la persona en un catálogo corporativo.

Podemos definir las operaciones mediante las cuales se solicita una evaluación y aquellas que necesita la aplicación para obtener los datos requeridos.

En la terminología de la arquitectura hexagonal, los puertos representan estas formas de interacción, definidas atendiendo a su propósito. Los adaptadores se encargan de relacionarlas con las tecnologías concretas que utilizamos.

Un controlador HTTP y un proceso de importación pueden utilizar el mismo puerto de entrada para solicitar evaluaciones. Por otro lado, un adaptador de salida puede consultar el catálogo corporativo a través de una API y transformar los datos obtenidos al modelo que necesita la aplicación.

La distinción entre puertos primarios y secundarios se refiere a quién inicia la interacción. En los primeros, un elemento externo utiliza una capacidad de la aplicación; en los segundos, la aplicación requiere una capacidad de su entorno. Ambos pueden intercambiar información en las dos direcciones.

## La dirección de las dependencias

Supongamos que una de las reglas del programa exige que los participantes sean empleados activos y hayan completado una formación previa.

Podríamos representar la evaluación mediante el siguiente fragmento ilustrativo de C#:

```csharp
public record ParticipantProfile(
    bool IsActiveEmployee,
    bool HasCompletedPrerequisite);

public interface IParticipantDirectory
{
    Task<ParticipantProfile?> FindAsync(
        string participantId,
        CancellationToken cancellationToken);
}

public sealed class AssessEligibility
{
    private readonly IParticipantDirectory directory;

    public AssessEligibility(IParticipantDirectory directory)
    {
        this.directory = directory;
    }

    public async Task<bool> ExecuteAsync(
        string participantId,
        CancellationToken cancellationToken)
    {
        var profile = await directory.FindAsync(
            participantId, cancellationToken);

        return profile is
        {
            IsActiveEmployee: true,
            HasCompletedPrerequisite: true
        };
    }
}
```

El método de evaluación constituye una operación de entrada de la aplicación. La interfaz del directorio representa, por su parte, una capacidad que necesita para realizarla.

La implementación del adaptador que consulta el catálogo corporativo dependerá de los tipos definidos por la aplicación. El código de evaluación no necesita conocer la biblioteca HTTP ni el formato de los mensajes intercambiados con el catálogo.

Esta organización aplica el principio de inversión de dependencias. Aunque durante la ejecución la aplicación solicita una operación al adaptador, la dependencia en el código fuente se establece desde la implementación externa hacia el contrato interno.

El ejemplo simplifica las reglas de elegibilidad. El contrato considera que un resultado nulo indica que no se ha encontrado a la persona. Un fallo de comunicación debe tratarse de forma diferente, sin interpretarlo como una evaluación negativa. Esta distinción forma parte del comportamiento que deben preservar los adaptadores.

La elección del adaptador puede realizarse al configurar la aplicación, utilizando inyección de dependencias, sin que la lógica de evaluación tenga que resolverlo por sí misma.

## Independencia tecnológica y pruebas

Una de las ventajas de esta organización es que podemos comprobar las reglas del programa utilizando una implementación del directorio que proporcione datos conocidos durante las pruebas.

Podemos evaluar el comportamiento ante distintos perfiles de participantes, incluyendo el caso en que no se encuentra a una persona, sin establecer una conexión con el catálogo corporativo.

Estas pruebas no demuestran que la integración con el sistema externo funcione correctamente. También será necesario verificar la transformación de los datos, los errores de comunicación y el cumplimiento del contrato por parte del adaptador real.

La independencia tecnológica tiene igualmente algunos límites. Sustituir un sistema externo por otro puede exigir cambios en los contratos si sus capacidades o garantías son diferentes. Un puerto bien diseñado permite aislar determinados detalles tecnológicos, pero no elimina las diferencias que afectan al comportamiento del negocio.

## Relación con otras propuestas arquitectónicas

En 2008, Jeffrey Palermo describió *Onion Architecture*, una organización del software alrededor del modelo de dominio en la que las dependencias se dirigen hacia las capas interiores.

Robert C. Martin presentó en 2012 *Clean Architecture*, integrando ideas de varias propuestas anteriores y estableciendo una regla de dependencias hacia el interior. Su descripción distingue, entre otros elementos, las entidades, los casos de uso y los adaptadores de interfaz.

Las tres propuestas comparten el interés por proteger las reglas de negocio frente a determinados detalles tecnológicos. La arquitectura hexagonal presta especial atención a las interacciones que atraviesan los límites de la aplicación, mientras que las otras dos desarrollan con mayor detalle la organización de sus capas internas.

También podemos combinar estas ideas con [Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/). DDD proporciona criterios para comprender el negocio y desarrollar sus modelos, mientras que los puertos y adaptadores nos ayudan a establecer las relaciones entre una aplicación y su entorno. No es necesario adoptar un modelo de dominio complejo para utilizar arquitectura hexagonal.

## Los límites de la aplicación

En .NET podemos utilizar proyectos separados para impedir que el código de aplicación haga referencia a los componentes de infraestructura. También es posible mantener estas separaciones mediante módulos dentro de un mismo proyecto, reforzándolas con revisiones o pruebas de arquitectura.

Un puerto no tiene por qué materializarse en una interfaz de C# para cada clase. Puede expresarse mediante operaciones públicas, funciones o contratos que agrupen capacidades relacionadas.

Para una aplicación sencilla de mantenimiento de datos, introducir numerosas abstracciones y transformaciones puede suponer un esfuerzo difícil de justificar. En sistemas con reglas de negocio relevantes, diferentes canales de acceso o dependencias externas sujetas a cambios, establecer algunos de estos límites puede facilitar considerablemente su desarrollo y mantenimiento.

Me parece especialmente útil valorar la arquitectura a partir de las dependencias que permite controlar y de las pruebas que podemos realizar de manera independiente. La distribución del código en carpetas y proyectos debería ser una consecuencia de estas decisiones.

## Referencias

- Alistair Cockburn (2005). [Hexagonal Architecture (Ports and Adapters)](https://alistair.cockburn.us/hexagonal-architecture/).
- Martin Fowler (2004). [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html).
- Jeffrey Palermo (2008). [The Onion Architecture: part 1](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/).
- Robert C. Martin (2012). [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
