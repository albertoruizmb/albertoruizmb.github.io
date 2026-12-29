---
layout: post
title: "Patrones creacionales: gestionar la construcción de objetos"
date: 2026-07-15
slug: creational-design-patterns
categories: [engineering, architecture]
tags: [design-patterns, creational-patterns, dependency-injection, software-design, software-engineering]
author: "Alberto Ruiz"
excerpt: "Factory Method, Abstract Factory, Builder y Singleton: decisiones sobre construcción, configuración y ciclo de vida de los objetos."
image: /assets/images/posts/creational-design-patterns/header.webp
image_alt: "Distintos moldes y útiles de fabricación junto a las piezas obtenidas y una lámpara ensamblada."
published: true
---

Tiempo de lectura: 6 min

Al diseñar una aplicación solemos dedicar bastante atención a las responsabilidades de sus componentes y a las relaciones que establecemos entre ellos. También merece la pena considerar cómo se crean estos componentes, qué información necesitan para inicializarse y quién se encarga de gestionar su ciclo de vida.

En los artículos anteriores de esta serie analizaba los [patrones de comportamiento](/es/blog/2026/05/08/behavioral-design-patterns/) y los [patrones estructurales](/es/blog/2026/06/15/structural-design-patterns/). Los patrones creacionales del catálogo de GoF abordan otra dimensión del diseño: las decisiones relativas a la construcción de objetos y su separación del código que los utiliza.

## Factory Method: delegar la creación de objetos

Consideremos una aplicación que genera informes de actividad y permite exportarlos en diferentes formatos.

El proceso de exportación puede incluir operaciones comunes, como preparar los datos, generar el contenido y registrar el resultado. La implementación del componente que produce el archivo dependerá del formato seleccionado.

Podemos definir una clase que implemente el proceso común y delegue en sus subclases la creación del componente encargado de generar el archivo.

El siguiente fragmento ilustrativo de C# representa esta idea, omitiendo las definiciones de los tipos propios de la aplicación:

```csharp
public abstract class ReportExport
{
    protected abstract IReportWriter CreateWriter();

    public byte[] Export(ReportData report)
    {
        IReportWriter writer = CreateWriter();
        return writer.Write(report);
    }
}
```

Una subclase puede implementar `CreateWriter` para proporcionar un generador de archivos PDF y otra para proporcionar un generador de archivos CSV.

Esta es la idea del patrón *Factory Method* en su formulación clásica: definir una operación de creación y permitir que las subclases determinen el tipo concreto del objeto que se utilizará.

En aplicaciones actuales también encontramos funciones de creación, objetos factoría y métodos estáticos que construyen instancias. Aunque comparten la intención de encapsular decisiones de creación, no todas estas soluciones corresponden al patrón clásico basado en la especialización de clases.

Si el proceso de exportación únicamente necesita recibir un generador de archivos, probablemente sea más sencillo proporcionárselo mediante su constructor. La herencia resulta interesante cuando la propia estructura del proceso necesita ofrecer puntos de extensión a sus subclases.

## Abstract Factory: familias de objetos relacionados

En algunos sistemas, la decisión sobre qué objeto crear afecta a otros componentes que deben utilizarse conjuntamente.

Supongamos que los informes pueden generarse para diferentes entornos de presentación. Cada entorno necesita un componente que construya las tablas del informe y otro que represente los gráficos, ambos compatibles con la misma tecnología de presentación.

Podemos definir un contrato que permita crear los dos componentes y desarrollar una implementación de ese contrato para cada entorno.

El patrón *Abstract Factory* permite encapsular la creación de familias de objetos relacionados. El consumidor trabaja con sus abstracciones, mientras que la factoría concreta determina qué implementaciones proporciona.

Esto puede resultar útil cuando incorporar una nueva tecnología implica cambiar conjuntamente varios componentes. Sin embargo, añadir un nuevo tipo de producto al contrato de la factoría puede obligarnos a modificar todas sus implementaciones.

También es necesario definir qué significa que los componentes sean compatibles. Agrupar sus operaciones de creación en una factoría nos proporciona un lugar donde establecer esa decisión, pero no garantiza por sí mismo la compatibilidad de los productos.

Si cada componente puede configurarse y evolucionar de manera independiente, una factoría común podría introducir una relación innecesaria entre ellos.

## Builder: organizar el proceso de construcción

La definición de un informe puede incluir numerosos elementos opcionales: secciones, tablas, filtros, agrupaciones y opciones de presentación.

En determinadas situaciones resulta útil construir esta definición de manera progresiva, especialmente cuando su elaboración depende de decisiones que se toman en diferentes momentos del proceso.

El patrón *Builder* separa el proceso de construcción de un objeto complejo de su representación. En su formulación clásica, una misma secuencia de construcción puede producir diferentes representaciones mediante constructores especializados.

Podríamos utilizar esta idea para recorrer la estructura lógica de un informe y dirigir las operaciones de construcción a un componente que genere una representación HTML o a otro que produzca una representación PDF.

También es habitual encontrar implementaciones denominadas *builders* que permiten configurar progresivamente un único tipo de objeto antes de obtener la instancia final. Aunque no siempre reproducen la estructura del patrón de GoF, pueden resolver problemas prácticos de inicialización.

C# proporciona mecanismos que simplifican algunos de estos casos, como los inicializadores de objetos y las propiedades con acceso `init`. Si únicamente necesitamos proporcionar valores a varias propiedades, puede que no sea necesario desarrollar un constructor especializado.

Cuando el proceso de construcción requiere comprobar relaciones entre sus elementos, interesa disponer de un punto en el que verificar estas condiciones antes de entregar el objeto. Un builder puede facilitar esta tarea, siempre que el diseño preserve las invariantes del producto construido.

## Singleton: la unicidad y el ciclo de vida

La generación de informes puede utilizar un catálogo de plantillas que interesa cargar una sola vez y compartir entre diferentes operaciones de la aplicación.

El patrón *Singleton* plantea garantizar que una clase disponga de una única instancia dentro del ámbito en el que se controla su creación y ofrecer un punto de acceso a ella.

Una implementación habitual utiliza un constructor privado y un miembro estático que proporciona la instancia. Esta forma de acceso puede dificultar la identificación de las dependencias de los componentes y su sustitución durante las pruebas. Además, compartir estado mutable entre operaciones concurrentes requiere especial cuidado.

En .NET podemos gestionar la reutilización de una instancia mediante el contenedor de inyección de dependencias:

```csharp
services.AddSingleton<ITemplateCatalog, TemplateCatalog>();
```

Esta configuración establece un ciclo de vida singleton para el servicio registrado. El catálogo puede recibirse mediante el constructor de los componentes que lo utilizan, sin necesidad de que estos recurran a un acceso estático.

Hay una diferencia importante respecto al patrón clásico. El contenedor reutiliza la instancia correspondiente al registro durante su propio ciclo de vida, pero no impide que existan otras instancias del mismo tipo. Tampoco garantiza la unicidad entre distintos procesos o réplicas de una aplicación distribuida.

Los servicios compartidos deben ser adecuados para el acceso concurrente y respetar los ciclos de vida de sus dependencias. Por ejemplo, un servicio singleton no debería capturar directamente un servicio de ámbito limitado a una petición.

## La creación de objetos y la inyección de dependencias

En su artículo de 2004 sobre los contenedores de inversión de control, Martin Fowler destacaba la importancia de separar la configuración de los componentes de su utilización.

Los contenedores de dependencias actuales permiten resolver buena parte de la construcción de componentes de infraestructura y servicios de aplicación, incluyendo sus dependencias y su ciclo de vida.

Las factorías y los builders siguen siendo útiles cuando la creación depende de información disponible durante la ejecución o responde a reglas propias del dominio de negocio. La construcción de un informe a partir de las preferencias del usuario es un problema diferente de la configuración inicial del servicio que lo genera.

Me parece especialmente interesante mantener esta distinción. Centralizar la composición de los servicios puede facilitar el mantenimiento de la aplicación, mientras que encapsular determinadas operaciones de construcción en el dominio puede ayudar a preservar las reglas que deben cumplir los objetos.

En muchos casos, un constructor o una función de creación serán suficientes. La conveniencia de incorporar un patrón creacional dependerá de qué decisiones necesitamos aislar y de cómo deben evolucionar las distintas partes del sistema.

## Referencias

- Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides (1994). [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610). Addison-Wesley.
- Martin Fowler (2004). [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html).
- Microsoft. [Dependency injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection).
- Microsoft. [Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines).
