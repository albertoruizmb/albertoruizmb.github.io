---
layout: post
title: "Patrones estructurales: composición y desacoplamiento"
date: 2026-06-15
slug: structural-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, structural-patterns, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Adapter, Facade, Decorator y Composite como instrumentos para organizar componentes, gestionar dependencias y componer nuevas capacidades."
image: /assets/images/posts/structural-design-patterns/header.webp
image_alt: "Mueble modular de madera y metal con piezas desmontables y uniones visibles."
published: true
---

Tiempo de lectura: 5 min

La forma en que establecemos las relaciones entre los componentes de una aplicación condiciona en buena medida su capacidad de evolución. A veces podemos modificar una funcionalidad sustituyendo un componente; en otras ocasiones, una modificación aparentemente pequeña afecta a numerosas partes del sistema.

En el [artículo sobre los patrones de comportamiento](/es/blog/2026/05/08/behavioral-design-patterns/) analizaba diferentes formas de distribuir las responsabilidades asociadas a las operaciones de una aplicación. Los patrones estructurales del catálogo de GoF se centran en cómo podemos organizar y combinar clases y objetos para construir estructuras más complejas.

Aunque algunos de estos patrones dan lugar a implementaciones similares, es interesante comprender las diferencias entre los problemas que resuelven.

## Adapter: la compatibilidad entre interfaces

Supongamos que desarrollamos una aplicación de gestión documental que necesita extraer el contenido textual de documentos en diferentes formatos.

Disponemos de una biblioteca para procesar documentos antiguos que recibe un flujo de datos y devuelve un objeto con el resultado del análisis. La aplicación, sin embargo, utiliza un contrato de extracción de texto que recibe el contenido del documento como un conjunto de bytes y devuelve una cadena de caracteres.

Podemos desarrollar un componente intermedio que convierta la entrada al formato requerido por la biblioteca, invoque la operación correspondiente y transforme su resultado.

El patrón *Adapter* permite utilizar un componente existente a través de una interfaz diferente de la que proporciona originalmente. En este caso, la aplicación puede conservar un contrato adecuado a sus necesidades sin incorporar los tipos específicos de la biblioteca.

La adaptación puede ser más compleja que una transformación de tipos. Si la biblioteca distingue entre un documento vacío y un formato que no admite, conviene que el contrato de la aplicación permita conservar esa distinción cuando sea relevante para el negocio.

También habrá que considerar qué sucede cuando la biblioteca no puede proporcionar alguna de las capacidades que exige el contrato. Introducir un adaptador no convierte dos componentes en funcionalmente equivalentes.

## Facade: simplificar el acceso a un subsistema

La incorporación de un documento al archivo puede requerir varias operaciones: comprobar su formato, extraer determinados metadatos, almacenar el contenido y registrar la información necesaria para localizarlo.

Si diferentes componentes necesitan utilizar este subsistema, puede resultar conveniente ofrecerles una operación de alto nivel que coordine esas actividades.

El patrón *Facade* proporciona una interfaz más sencilla para acceder a las capacidades de un subsistema. Los consumidores pueden utilizarla sin conocer cómo están organizados los componentes que realizan el trabajo.

En el ejemplo, la fachada puede ofrecer una operación para incorporar un documento al archivo, ocultando las particularidades de las bibliotecas y los servicios que intervienen.

Esta solución reduce el conocimiento que necesitan tener los consumidores, aunque no elimina la complejidad de las operaciones internas. Si el almacenamiento del documento y el registro de sus metadatos pueden fallar de forma independiente, habrá que diseñar un mecanismo adecuado para gestionar esas situaciones.

Una fachada tampoco tiene por qué impedir el acceso directo a los componentes del subsistema. Puede proporcionar un punto de entrada conveniente para los casos habituales y dejar disponibles otras interfaces para necesidades más específicas, siempre que los límites arquitectónicos lo permitan.

## Decorator: incorporar responsabilidades mediante composición

Imaginemos que algunas operaciones de extracción de texto requieren registrar métricas de rendimiento.

Podemos crear un componente que implemente el mismo contrato que el extractor, reciba otro extractor como dependencia y mida el tiempo empleado al invocar sus operaciones.

El patrón *Decorator* permite añadir responsabilidades a un objeto mediante la composición con otros objetos que comparten su contrato. De esta forma, podemos combinar diferentes comportamientos sin modificar la implementación del componente original.

Encontramos una aplicación interesante de esta idea en las bibliotecas de .NET. La clase `GZipStream` recibe otro `Stream` y permite comprimir los datos que se escriben en él o descomprimir los que se leen, según el modo seleccionado. El flujo resultante continúa siendo un `Stream`, aunque no admite necesariamente todas las operaciones del flujo subyacente.

Este último aspecto merece atención. Compartir una abstracción no implica que todas las implementaciones tengan las mismas capacidades. Por ejemplo, un flujo de compresión GZip no admite operaciones de posicionamiento arbitrario.

En nuestras aplicaciones también debemos tener en cuenta el orden de los decoradores. Medir el tiempo de una operación que incorpora una caché puede proporcionarnos información diferente de la que obtendríamos midiendo exclusivamente el acceso al componente original.

Cuando combinamos varias responsabilidades, conviene determinar qué comportamiento esperamos del conjunto y comprobar que la composición lo preserva.

## Composite: representar estructuras jerárquicas

En un sistema de gestión documental podemos organizar el contenido en agrupaciones que contienen documentos individuales y otras agrupaciones.

Una de las operaciones que puede resultar útil es calcular el tamaño lógico de los documentos contenidos en una agrupación, incluyendo los de sus niveles inferiores.

El patrón *Composite* permite representar estructuras de este tipo mediante una abstracción común para los elementos individuales y los compuestos. El consumidor puede utilizar una misma operación independientemente de si trabaja con un documento o con una agrupación.

Podríamos representar esta idea mediante el siguiente fragmento ilustrativo de C#:

```csharp
public interface IArchiveItem
{
    long LogicalSize { get; }
}

public sealed record ArchiveDocument(long LogicalSize)
    : IArchiveItem;

public sealed record ArchiveGroup(
    IReadOnlyList<IArchiveItem> Children) : IArchiveItem
{
    public long LogicalSize =>
        Children.Sum(item => item.LogicalSize);
}
```

Cada agrupación calcula su tamaño a partir del tamaño de sus elementos. La operación puede aplicarse recursivamente sin que el consumidor tenga que distinguir entre ambos tipos de objeto.

El ejemplo presupone una estructura de árbol sin ciclos, tamaños válidos y un modelo que no cambia durante el cálculo. En un archivo que permite referenciar un mismo documento desde varias agrupaciones, habría que determinar si queremos contabilizar cada aparición o calcular el espacio ocupado por los documentos únicos.

Tampoco es necesario incorporar a la interfaz común operaciones para añadir o eliminar elementos si estas solo tienen sentido en las agrupaciones. Esta decisión está relacionada con la segregación de interfaces que comentaba en el [artículo sobre SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/).

## La composición y los límites del diseño

Adapter, Facade y Decorator pueden implementarse mediante objetos que delegan operaciones en otros componentes. Para distinguirlos resulta más útil examinar la intención del diseño que observar únicamente las relaciones entre sus clases.

Un adaptador resuelve una incompatibilidad entre interfaces. Una fachada facilita el acceso a un conjunto de capacidades. Un decorador permite incorporar responsabilidades conservando un contrato común.

La composición nos ofrece la posibilidad de establecer estas relaciones sin depender exclusivamente de la herencia. En C#, las interfaces, los objetos y las funciones permiten combinar comportamientos de diferentes formas. La herencia sigue siendo una opción válida cuando existe una relación de especialización que respeta el contrato del tipo base.

Cada componente intermedio supone, sin embargo, otro elemento que debemos comprender, probar y mantener. Una estructura con numerosas capas de adaptación y delegación puede dificultar el seguimiento de una operación, especialmente cuando introduce efectos que no resultan evidentes para el consumidor.

Al diseñar las relaciones entre los componentes de una aplicación, me parece especialmente útil identificar qué dependencias conviene aislar, qué capacidades necesitan realmente los consumidores y qué responsabilidades pueden combinarse sin perder claridad sobre el comportamiento resultante.

## Referencias

- Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Rob Pierry (2005). [Discover the Design Patterns You're Already Using in the .NET Framework](https://learn.microsoft.com/en-us/archive/msdn-magazine/2005/july/discovering-the-design-patterns-you-re-already-using-in-net). MSDN Magazine.
- Microsoft. [Design Patterns: Adapter and Façade](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/design-patterns-adapterfaade).
- Microsoft. [GZipStream Class (.NET 8)](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.gzipstream?view=net-8.0).
