---
layout: post
title: "Los principios SOLID y la gestión de la complejidad del software"
date: 2026-04-30
slug: solid-principles-managing-software-complexity
categories: [engineering, architecture]
tags: [solid, software-design, software-engineering, complexity]
author: "Alberto Ruiz"
excerpt: "Una perspectiva de ingeniería sobre SOLID, la evolución del software y el coste de las abstracciones."
image: /assets/images/posts/solid-principles-managing-software-complexity/header.webp
image_alt: "Bloques de madera que representan los cinco principios SOLID del diseño de software."
published: true
---

Tiempo de lectura: 7 min

Una de las cuestiones que considero más interesantes del diseño de software es cómo conseguir que una aplicación pueda evolucionar sin que su mantenimiento resulte cada vez más complejo.

A lo largo de la vida de un sistema surgen nuevas necesidades de negocio, cambian las tecnologías utilizadas y aparecen requisitos que difícilmente podríamos haber anticipado durante su diseño inicial.

La facilidad con la que podemos incorporar estos cambios depende, en buena medida, de las decisiones que hemos tomado al organizar el código y establecer las relaciones entre sus componentes.

Los principios SOLID, ampliamente conocidos en el ámbito de la programación orientada a objetos, proporcionan algunos criterios para tomar estas decisiones. Creo que merece la pena revisar sus fundamentos y valorar cómo podemos aplicarlos en el desarrollo de software actual.

## La complejidad del software

En su artículo [No Silver Bullet](https://doi.org/10.1109/MC.1987.1663532), publicado en 1987, Frederick P. Brooks distinguía entre las dificultades esenciales del desarrollo de software y aquellas de carácter accidental, asociadas a su representación e implementación.

Pensemos en una aplicación de gestión de pedidos que debe contemplar diferentes políticas comerciales, restricciones de inventario, condiciones de entrega y obligaciones fiscales.

Buena parte de su complejidad procede de las propias reglas de negocio. Podemos organizarlas de forma que resulten más fáciles de comprender y mantener, aunque seguirán siendo necesarias mientras la actividad de la empresa así lo requiera.

La forma en que representamos estas reglas y las dependencias que establecemos entre los componentes de la aplicación pueden añadir otras dificultades.

Por ejemplo, si las reglas de cálculo de los descuentos comerciales están repartidas entre las interfaces de usuario, los servicios de aplicación y los procedimientos almacenados de una base de datos, modificar una política comercial puede requerir cambios en diferentes partes del sistema.

Una adecuada organización del código puede ayudarnos a limitar el alcance de estas modificaciones.

## La organización del software

En 1972, David Parnas publicó un [artículo sobre los criterios de descomposición de los sistemas en módulos](https://doi.org/10.1145/361598.361623) en el que proponía organizar el software de manera que cada módulo ocultase determinadas decisiones de diseño al resto del sistema.

Resulta especialmente interesante su propuesta de identificar aquellas decisiones que previsiblemente podrían cambiar y encapsularlas dentro de los módulos.

Algunos de estos conceptos están presentes en los principios de diseño orientado a objetos que Robert C. Martin sistematizó y que hoy conocemos como SOLID.

Volvamos al ejemplo de la gestión de pedidos. Una operación de creación de un pedido puede incluir la aplicación de reglas comerciales, su almacenamiento en una base de datos y el envío de una notificación al cliente.

Aunque estas actividades forman parte del mismo proceso, pueden evolucionar de manera independiente. El departamento comercial puede modificar los criterios para aplicar descuentos, mientras que el equipo de tecnología puede decidir sustituir el mecanismo de envío de las notificaciones.

Esta es una de las cuestiones que aborda el principio de responsabilidad única (SRP, *Single Responsibility Principle*). En su [artículo de 2014](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), Martin relaciona los motivos por los que cambia un módulo con las personas o grupos a cuyas necesidades responde.

Esta perspectiva permite entender mejor por qué un componente puede contener varias operaciones y mantener, sin embargo, una responsabilidad bien definida.

## La gestión de la variabilidad

Supongamos que nuestra aplicación necesita calcular los descuentos de un pedido aplicando diferentes políticas comerciales en función del tipo de cliente o del canal de venta.

Podríamos representar estas políticas mediante una interfaz en C#:

```csharp
public interface IDiscountPolicy
{
    // Returns the discount amount for the order.
    decimal CalculateDiscount(Order order);
}
```

De esta forma, el componente encargado de calcular el importe final del pedido puede utilizar diferentes políticas sin conocer los detalles de su implementación.

Si posteriormente necesitamos incorporar una nueva política que respete este contrato, podremos hacerlo sin modificar la lógica que calcula el importe final, aunque probablemente tengamos que modificar la configuración o el mecanismo de selección de las políticas.

Este es un ejemplo de aplicación del principio abierto/cerrado (OCP, *Open/Closed Principle*). Hemos diseñado un componente para admitir determinadas extensiones sin necesidad de modificar su implementación.

Para que esta solución funcione correctamente es necesario que todas las políticas respeten el contrato establecido.

Si una implementación devuelve el importe del descuento y otra devuelve el precio resultante después de aplicarlo, ambas serán compatibles desde el punto de vista del sistema de tipos de C#, pero su comportamiento será diferente del que espera el consumidor.

El principio de sustitución de Liskov (LSP, *Liskov Substitution Principle*), cuyos fundamentos se desarrollan en el [trabajo de Barbara Liskov y Jeannette Wing de 1994](https://doi.org/10.1145/197320.197383), nos ayuda a comprender la importancia de preservar estas garantías al sustituir una implementación por otra.

## Las dependencias entre componentes

Otro aspecto relevante en el diseño de nuestra aplicación es cómo establecemos las dependencias entre los componentes que implementan las reglas de negocio y aquellos que proporcionan los servicios de infraestructura.

Consideremos este ejemplo simplificado:

```csharp
public interface IOrderWriter
{
    void Save(Order order);
}

public sealed class OrderService
{
    private readonly IOrderWriter orderWriter;

    public OrderService(IOrderWriter orderWriter)
    {
        this.orderWriter = orderWriter;
    }

    public void PlaceOrder(Order order)
    {
        order.Confirm();
        orderWriter.Save(order);
    }
}
```

El servicio utiliza un contrato de persistencia que podemos definir en la propia capa de aplicación e implementar desde la capa de infraestructura.

De esta forma, el código que coordina la operación no necesita depender directamente de las bibliotecas utilizadas para acceder a la base de datos.

Esta organización responde al principio de inversión de dependencias (DIP, *Dependency Inversion Principle*). Es interesante observar que, aunque durante la ejecución el servicio utiliza un componente de infraestructura, es el código de infraestructura el que depende de la abstracción definida por la aplicación.

Por otro lado, si el servicio únicamente necesita almacenar pedidos, no parece necesario que su interfaz incluya también operaciones de consulta, búsqueda o eliminación.

Podemos proporcionar otros contratos a los componentes que necesiten realizar estas operaciones, evitando que el servicio de creación de pedidos dependa de ellas.

Este es el problema que aborda el principio de segregación de interfaces (ISP, *Interface Segregation Principle*).

## El coste de las abstracciones

En los ejemplos anteriores hemos identificado necesidades que pueden justificar la introducción de determinadas abstracciones.

Sin embargo, si nuestra aplicación únicamente necesita aplicar un descuento del 5 % a los pedidos de importe igual o superior a 100 euros, podríamos representar esta regla de una forma bastante más sencilla:

```csharp
public static decimal CalculateDiscount(Order order)
{
    return order.Total >= 100m ? order.Total * 0.05m : 0m;
}
```

Introducir desde el principio una jerarquía de clases y un mecanismo de selección de políticas puede dificultar la comprensión del código sin proporcionar una ventaja que podamos aprovechar.

También debemos ser cuidadosos al separar las responsabilidades de los componentes. Si dividimos entre numerosas clases operaciones que están estrechamente relacionadas y que habitualmente cambian juntas, comprender el funcionamiento de una determinada regla de negocio puede requerir examinar una parte considerable del código de la aplicación.

En este sentido, resulta interesante relacionar SOLID con el principio [YAGNI](https://martinfowler.com/bliki/Yagni.html) (*You Aren't Gonna Need It*) y las prácticas de diseño evolutivo.

Esto no significa que debamos esperar a disponer de varias implementaciones para introducir una interfaz. Separar las reglas de negocio de la tecnología de persistencia puede estar justificado desde el comienzo del desarrollo, aunque no tengamos previsto sustituir la base de datos.

Habrá que valorar qué ventajas proporciona esta separación y qué dificultades encontraríamos si decidiésemos realizarla posteriormente.

Disponer de buenas pruebas automatizadas y aplicar técnicas de refactorización nos permite, además, evolucionar el diseño con mayor seguridad a medida que conocemos mejor las necesidades del sistema.

## SOLID en el desarrollo de software actual

Los lenguajes y las arquitecturas de software han evolucionado considerablemente durante las últimas décadas.

En C#, por ejemplo, podemos utilizar delegados para representar diferentes comportamientos sin necesidad de definir una jerarquía de clases.

Desde el punto de vista arquitectónico, encontramos problemas similares a los que aborda SOLID al diseñar los módulos de una aplicación o establecer los límites entre sus diferentes capas.

La arquitectura hexagonal, propuesta por Alistair Cockburn, es un buen ejemplo de cómo podemos organizar las relaciones entre una aplicación y los sistemas externos con los que interactúa.

También merece la pena considerar estas cuestiones en el desarrollo asistido por inteligencia artificial.

Podemos pedir a un agente de programación que aplique los principios SOLID al código que genera. Será necesario valorar, sin embargo, si las abstracciones que introduce responden a necesidades del sistema y facilitan realmente su mantenimiento.

El esfuerzo necesario para generar el código puede ser pequeño en comparación con el que requerirá comprenderlo y mantenerlo durante la vida de la aplicación.

## Una perspectiva de ingeniería

Al diseñar una aplicación, me parece especialmente útil analizar qué partes del sistema pueden evolucionar de manera independiente, qué decisiones conviene encapsular y qué dependencias podrían dificultar su modificación.

Los principios SOLID proporcionan criterios para abordar algunas de estas cuestiones, aunque las decisiones concretas dependerán del conocimiento que tengamos del dominio de negocio, de las tecnologías utilizadas y de las necesidades de evolución del sistema.

Creo que buena parte del valor de estos principios sigue estando en su capacidad para ayudarnos a tomar decisiones de diseño que faciliten el mantenimiento del software sin introducir una complejidad mayor de la que requiere el problema que estamos tratando de resolver.

## Referencias

- David L. Parnas (1972). [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623).
- Frederick P. Brooks (1987). [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532).
- Barbara Liskov y Jeannette M. Wing (1994). [A Behavioral Notion of Subtyping](https://doi.org/10.1145/197320.197383).
- Robert C. Martin (2000). [Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf).
- Robert C. Martin (2014). [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html).
- Alistair Cockburn (2005). [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
- Martin Fowler (2015). [Yagni](https://martinfowler.com/bliki/Yagni.html).
