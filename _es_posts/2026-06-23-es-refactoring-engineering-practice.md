---
layout: post
title: "Refactoring como práctica de ingeniería"
date: 2026-06-23
slug: refactoring-engineering-practice
categories: [engineering]
tags: [refactoring, software-engineering, software-design, testing, maintainability]
author: "Alberto Ruiz"
excerpt: "La evolución incremental del diseño, las garantías de comportamiento y el papel de la refactorización en el mantenimiento del software."
image: /assets/images/posts/refactoring-engineering-practice/header.webp
image_alt: "Estructura cúbica de madera que conserva su forma exterior mientras sus uniones se simplifican."
published: true
---

Tiempo de lectura: 4 min

A medida que conocemos mejor el problema que estamos resolviendo, es frecuente encontrar formas más adecuadas de organizar el código de una aplicación.

Algunas de estas mejoras no requieren modificar las funcionalidades que proporciona el software. Podemos cambiar la distribución de responsabilidades, simplificar determinadas expresiones o reorganizar las relaciones entre componentes conservando el comportamiento de la aplicación.

Me parece importante distinguir este tipo de trabajo de otras modificaciones que realizamos durante la evolución del software. La refactorización proporciona una forma de abordar cambios en el diseño limitando los riesgos asociados a su realización.

## Preservar el comportamiento

Martin Fowler describe en su libro [Refactoring](https://martinfowler.com/books/refactoring.html) un conjunto de transformaciones que permiten mejorar la estructura interna del software conservando su comportamiento observable.

Esta condición tiene implicaciones prácticas. Si modificamos el algoritmo de cálculo de una tarifa y el resultado cambia para determinadas entradas, estaremos introduciendo un cambio de comportamiento, aunque la nueva implementación resulte más sencilla.

La distinción no siempre será evidente. El tiempo de respuesta de una operación puede formar parte de las garantías que esperan los consumidores. También pueden ser relevantes el orden de determinadas acciones, los errores devueltos por una API o las modificaciones realizadas sobre los datos.

Conviene comprender qué propiedades necesitamos preservar antes de comenzar a modificar la implementación.

## Preparar el código para un cambio

Pensemos en una aplicación que calcula el importe de los servicios de reparación de una empresa de asistencia técnica.

La tarifa depende del número de horas de trabajo, del coste por hora y de si el servicio debe prestarse con carácter urgente. En una primera implementación podríamos encontrar un método como el siguiente:

```csharp
public static decimal CalculateCharge(
    decimal hours, decimal hourlyRate, bool urgent)
{
    decimal labor = hours * hourlyRate;

    if (urgent)
        labor += labor * 0.25m;

    return labor;
}
```

Supongamos que los importes y horas son válidos y no negativos, y que las reglas de redondeo monetario se aplican posteriormente. La operación establece un recargo del 25 % sobre el importe del trabajo cuando el servicio es urgente.

Si la empresa quiere incorporar nuevas modalidades de servicio, puede resultar útil separar el cálculo del trabajo y la política de recargo antes de modificar las reglas.

Podríamos realizar primero una transformación relativamente sencilla:

```csharp
public static decimal CalculateCharge(
    decimal hours, decimal hourlyRate, bool urgent)
{
    decimal labor = hours * hourlyRate;
    return labor + UrgencySurcharge(labor, urgent);
}

private static decimal UrgencySurcharge(
    decimal labor, bool urgent) =>
    urgent ? labor * 0.25m : 0m;
```

La segunda versión conserva la operación aritmética para servicios urgentes y devuelve el mismo importe numérico en los demás casos. Hemos dado un nombre a una decisión que probablemente necesitemos revisar posteriormente.

Esta separación no implica que debamos introducir desde el principio una jerarquía de clases para representar todas las posibles políticas comerciales. Podemos valorar esa alternativa cuando comprendamos mejor las nuevas modalidades de servicio.

## El papel de las pruebas

Antes de realizar la transformación, conviene disponer de pruebas que permitan comprobar el comportamiento de la operación.

En nuestro ejemplo, podríamos verificar que un servicio de dos horas a 80 euros por hora tiene un importe de 160 euros y que, si es urgente, el importe asciende a 200 euros.

También sería razonable considerar valores límite y las condiciones de utilización de la operación. Las pruebas deben representar las garantías que esperamos preservar, no simplemente reproducir los detalles de la implementación actual.

En aplicaciones que carecen de pruebas adecuadas, parte del trabajo previo puede consistir en establecer cómo se comportan actualmente las operaciones relevantes. Las pruebas de caracterización permiten conservar esa información mientras modificamos la estructura del software.

No todo comportamiento observado merece conservarse indefinidamente. Podemos descubrir errores durante este trabajo. Conviene identificarlos y decidir cómo corregirlos, distinguiendo esa corrección de las transformaciones que únicamente pretenden mejorar el diseño.

## Cambios de alcance reducido

En sus reflexiones sobre [las formas de aplicar refactoring](https://martinfowler.com/articles/workflowsOfRefactoring/), Fowler recupera la idea de distinguir el trabajo que incorpora funcionalidades del que reorganiza el software sin alterar su comportamiento.

Esta distinción facilita comprender por qué se realiza cada modificación y qué comprobaciones deberían acompañarla.

Cuando necesitamos incorporar una funcionalidad, podemos preparar primero la parte del código que dificultaría su implementación. Una vez realizada y verificada esa transformación, introducimos el cambio de comportamiento.

En ocasiones, una mejora importante del diseño requerirá numerosas modificaciones. Podemos dividirlas en pasos que mantengan el sistema en condiciones de funcionar y utilizar mecanismos que permitan sustituir gradualmente componentes existentes.

La posibilidad de verificar e integrar esos cambios con frecuencia reduce la dificultad de localizar el origen de una regresión. También facilita revisar el código sin tener que comprender simultáneamente una reorganización extensa y varias reglas de negocio nuevas.

## La refactorización con asistencia de IA

Los asistentes de programación pueden facilitar tareas como la extracción de métodos, la reorganización de dependencias y la identificación de fragmentos de código similares.

Conviene proporcionarles información sobre el comportamiento que debe conservarse, el alcance permitido de las modificaciones y las comprobaciones necesarias para evaluar el resultado.

Si solicitamos una refactorización y el asistente modifica también las condiciones de validación o el tratamiento de los errores, es posible que haya introducido cambios que requieren una decisión diferente.

La facilidad para generar modificaciones no reduce la necesidad de comprenderlas. Una reorganización aparentemente correcta puede eliminar una comprobación necesaria o introducir una dependencia que dificulte el mantenimiento posterior.

Creo que merece la pena incorporar la refactorización al trabajo habitual de los equipos, especialmente cuando una modificación del negocio pone de manifiesto dificultades en el diseño existente.

Su valor reside en que permite adaptar progresivamente la organización del software al conocimiento que vamos adquiriendo, manteniendo bajo control los cambios de comportamiento y el riesgo que asumimos en cada modificación.

## Referencias

- Martin Fowler. [Refactoring: Improving the Design of Existing Code](https://martinfowler.com/books/refactoring.html).
- Martin Fowler (2004). [Refactoring Boundary](https://martinfowler.com/bliki/RefactoringBoundary.html).
- Martin Fowler (2014). [Workflows of Refactoring](https://martinfowler.com/articles/workflowsOfRefactoring/).
