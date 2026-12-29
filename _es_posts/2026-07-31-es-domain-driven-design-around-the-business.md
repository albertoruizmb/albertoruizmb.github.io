---
layout: post
title: "Domain-Driven Design: diseñar software alrededor del negocio"
date: 2026-07-31
slug: domain-driven-design-around-the-business
categories: [engineering, architecture]
tags: [ddd, domain-driven-design, software-design, software-architecture]
author: "Alberto Ruiz"
excerpt: "El conocimiento del negocio, los límites del modelo y los criterios arquitectónicos para adoptar Domain-Driven Design."
image: /assets/images/posts/domain-driven-design-around-the-business/header.webp
image_alt: "Maqueta de un estudio de arquitectura dividido en espacios de trabajo especializados conectados por caminos comunes."
published: true
---

Tiempo de lectura: 6 min

Una de las dificultades que encontramos al diseñar sistemas empresariales es trasladar al software el conocimiento que tienen las organizaciones sobre su propia actividad.

En el [artículo sobre los principios SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) reflexionaba acerca de cómo la organización del código y las dependencias entre sus componentes pueden facilitar la evolución de una aplicación.

Hay decisiones de diseño que requieren comprender cómo funciona el negocio, qué conceptos utiliza y qué relaciones existen entre sus diferentes áreas de actividad.

En 2003, Eric Evans publicó *Domain-Driven Design: Tackling Complexity in the Heart of Software*, una obra que considero especialmente relevante por la importancia que concede al conocimiento del dominio en el diseño del software.

## Comprender el dominio de negocio

Pensemos en una compañía de seguros que necesita desarrollar aplicaciones para gestionar la contratación de sus productos, administrar las pólizas y tramitar los siniestros.

Aunque podemos identificar algunos conceptos comunes a estas actividades, comprender las reglas que gobiernan cada una de ellas requiere la participación de profesionales con conocimientos especializados.

Por ejemplo, determinar si un siniestro está cubierto por una póliza puede depender de las condiciones contractuales, de la fecha en que se produjo y de las circunstancias en las que tuvo lugar.

Buena parte de este conocimiento se encuentra en la documentación de la organización, aunque también puede residir en la experiencia de las personas que intervienen habitualmente en estos procesos.

Domain-Driven Design (DDD) concede especial importancia a la colaboración entre los especialistas del negocio y los profesionales que diseñan e implementan el software.

El modelo del dominio se va desarrollando a medida que adquirimos un mayor conocimiento del problema. Durante este proceso pueden aparecer situaciones que no habíamos contemplado inicialmente o descubrirse diferencias de interpretación entre las personas que participan en el proyecto.

Resolver estas cuestiones forma parte del propio trabajo de diseño.

## El lenguaje y el modelo del dominio

Una de las propuestas más interesantes de Evans es la utilización de un lenguaje ubicuo (*ubiquitous language*) compartido por los especialistas del dominio y los desarrolladores.

Este lenguaje se construye alrededor del modelo y se utiliza tanto en las conversaciones sobre el negocio como en el diseño y la implementación del software.

En nuestro ejemplo, podemos encontrar diferencias importantes entre conceptos como tomador, asegurado y beneficiario. Una misma persona puede desempeñar varios de estos papeles, dependiendo de las características del contrato.

Si en el código utilizamos indistintamente el concepto de cliente para representar a cualquiera de estas personas, puede resultar difícil expresar algunas de las reglas que gobiernan el contrato de seguro.

Incorporar al modelo estas distinciones facilita la comunicación entre quienes definen las reglas de negocio y quienes las implementan.

Si los especialistas del negocio utilizan una misma expresión para referirse a conceptos diferentes, probablemente necesitemos revisar el modelo o delimitar mejor el contexto en el que utilizamos esa expresión.

## Los límites del modelo

En organizaciones de cierta dimensión es habitual que diferentes áreas de actividad tengan sus propios modelos de información.

En una compañía de seguros, el área comercial necesita conocer determinados datos de una persona para preparar una oferta. El área de administración de pólizas necesita gestionar las relaciones contractuales, mientras que el área de siniestros puede necesitar información sobre los daños sufridos y las personas afectadas.

Aunque exista un identificador común que permita relacionar esta información, las necesidades de cada área son diferentes.

Domain-Driven Design aborda este problema mediante el concepto de *bounded context*, un límite dentro del cual un determinado modelo y su lenguaje tienen un significado coherente.

Es importante distinguir los subdominios, que identificamos al analizar el negocio, de los contextos delimitados, que establecemos al organizar nuestros modelos de software. Aunque existe una relación entre ambos, no tienen por qué corresponderse de forma unívoca. Tampoco es necesario que los límites de los contextos coincidan con los de los departamentos de la organización.

Desde el punto de vista arquitectónico, resulta especialmente interesante estudiar las relaciones entre estos contextos.

El sistema de gestión de siniestros puede necesitar consultar las coberturas contratadas y las condiciones de una póliza. Para realizar esta operación no tiene por qué incorporar todo el modelo utilizado por el sistema de administración de pólizas.

Podemos establecer contratos de integración que proporcionen la información necesaria y realizar, cuando proceda, las transformaciones que permitan interpretarla en el contexto de siniestros.

Evans introduce el concepto de *context map* para representar las relaciones entre los distintos contextos. Además de las dependencias entre modelos, interesa conocer cómo colaboran los equipos responsables y cómo se gestionan los cambios en los contratos de integración.

Estos límites pueden servir como referencia para organizar los módulos de una aplicación o identificar posibles servicios independientes. Su identificación no implica necesariamente que debamos adoptar una arquitectura de microservicios.

## Del modelo al código

DDD también proporciona patrones para representar los conceptos y comportamientos del dominio en el software.

Las entidades representan elementos cuya identidad es relevante a lo largo del tiempo. Los objetos de valor representan conceptos que distinguimos por sus características, como un importe monetario o un periodo de cobertura.

Los agregados establecen límites de consistencia dentro del modelo. Su raíz controla las modificaciones que afectan al conjunto y protege las invariantes que deben mantenerse.

Consideremos una regla simplificada del proceso de gestión de siniestros: únicamente podemos autorizar una indemnización cuando el siniestro ha sido previamente aceptado.

Podríamos representar esta operación en una entidad de nuestro modelo mediante un método como el siguiente:

```csharp
public void AuthorizeCompensation(decimal amount)
{
    if (Status != ClaimStatus.Accepted)
        throw new InvalidOperationException(
            "The claim must be accepted.");

    if (amount <= 0m)
        throw new ArgumentOutOfRangeException(nameof(amount));

    CompensationAmount = amount;
    Status = ClaimStatus.CompensationAuthorized;
}
```

Si los cambios de estado se realizan a través de las operaciones del modelo y evitamos que otros componentes puedan modificar directamente estas propiedades, podemos mantener las reglas asociadas al ciclo de vida del siniestro en un mismo lugar.

El ejemplo representa únicamente dos restricciones de un proceso que, en un sistema real, podría requerir otras comprobaciones y la intervención de diferentes componentes.

Cuando las reglas afectan a varios agregados o contextos, será necesario diseñar mecanismos de coordinación adecuados a los requisitos de consistencia del negocio.

## Cuándo adoptar Domain-Driven Design

No todas las aplicaciones empresariales presentan el mismo grado de complejidad.

Una aplicación destinada a mantener un catálogo sencillo de tipos de documentos probablemente pueda resolverse mediante operaciones convencionales de consulta y mantenimiento de datos.

En cambio, el desarrollo de un sistema de tarificación de seguros puede requerir un conocimiento considerable del negocio y una capacidad importante para incorporar nuevas reglas comerciales.

Una de las aportaciones del diseño estratégico de DDD es la identificación del dominio central (*core domain*) y la distinción entre las capacidades que contribuyen a diferenciar a la organización y aquellas que desempeñan funciones de apoyo o cubren necesidades genéricas.

Esta perspectiva resulta útil para decidir dónde invertir los recursos de ingeniería y qué capacidades podrían resolverse mediante productos existentes o soluciones más sencillas.

Tampoco considero necesario asociar sistemáticamente DDD con otras propuestas arquitectónicas como CQRS o Event Sourcing. Aunque pueden resultar complementarias, su adopción debería responder a las necesidades concretas del sistema.

## Una perspectiva arquitectónica

Los fundamentos de Domain-Driven Design adquieren también interés en el desarrollo asistido por inteligencia artificial.

Un modelo del dominio bien definido, acompañado de un lenguaje compartido y de reglas de negocio suficientemente precisas, puede servir de referencia al preparar especificaciones y evaluar el código generado por un agente de programación.

La calidad de estas especificaciones dependerá, en buena medida, del conocimiento que hayamos adquirido sobre el negocio.

Creo que una de las aportaciones más valiosas de DDD sigue siendo la importancia que concede a ese trabajo previo y continuo de comprensión del dominio.

En sistemas empresariales complejos, la colaboración entre los especialistas del negocio y los equipos de ingeniería puede condicionar tanto la calidad de la solución como las decisiones tecnológicas que tomemos durante su desarrollo.

## Referencias

- Eric Evans (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley.
- Eric Evans (2014). *Domain-Driven Design Reference: Definitions and Pattern Summaries*.
- Vaughn Vernon (2013). *Implementing Domain-Driven Design*. Addison-Wesley.
- Martin Fowler. [Domain Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html).
- Martin Fowler. [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html).
- Microsoft. [Design a microservice domain model](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model).
- Microsoft. [Design validations in the domain model layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-model-layer-validations).
