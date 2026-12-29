---
layout: post
title: "La gestión de la deuda técnica"
date: 2026-08-04
slug: technical-debt-management
categories: [engineering, architecture]
tags: [technical-debt, maintainability, software-design]
author: "Alberto Ruiz"
excerpt: "Cómo valorar el coste de las decisiones técnicas y priorizar su revisión conforme evoluciona el software."
image: /assets/images/posts/technical-debt-management/header.webp
image_alt: "Viga de acero con reparaciones antiguas acumuladas junto a un refuerzo estructural nuevo."
published: true
---

Tiempo de lectura: 3 min

Las decisiones que tomamos durante el desarrollo de una aplicación están condicionadas por la información y los recursos de los que disponemos en ese momento. Algunas nos permiten satisfacer una necesidad inmediata, aunque dificulten determinadas modificaciones posteriores.

La metáfora de la deuda técnica resulta útil para analizar estas circunstancias y comprender sus consecuencias económicas.

## El coste de una decisión

Pensemos en una compañía que incorpora un nuevo canal de contratación a su aplicación de seguros. Para cumplir la fecha acordada, el equipo decide adaptar un componente existente que calcula las tarifas, incorporando condiciones específicas del canal.

La solución puede ser perfectamente válida. Sin embargo, si las condiciones de cada canal terminan repartidas entre diferentes operaciones, introducir nuevas modalidades comerciales puede requerir modificar y comprobar cada una de ellas.

La deuda no reside necesariamente en la presencia de una estructura concreta de código. Está relacionada con el esfuerzo adicional que esa estructura puede ocasionar cuando necesitemos evolucionarla.

Martin Fowler distingue en su [cuadrante de deuda técnica](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) entre decisiones deliberadas e inadvertidas, y entre aquellas que se toman de forma prudente y las que no. Es una distinción importante: una decisión provisional puede responder a un razonamiento adecuado, y una dificultad de mantenimiento puede aparecer incluso cuando hemos trabajado cuidadosamente con el conocimiento disponible.

## Identificar las consecuencias

En nuestro ejemplo, el equipo puede observar que introducir una tarifa nueva requiere modificar seis componentes y dedicar varios días a verificar las condiciones de los canales existentes.

Esta información proporciona una referencia más útil que una valoración genérica de la calidad del código. Permite relacionar la dificultad técnica con una actividad que la compañía necesita realizar.

También podemos encontrar consecuencias en otros ámbitos. Una versión antigua de una biblioteca puede dificultar la incorporación de correcciones de seguridad; una infraestructura configurada manualmente puede aumentar el esfuerzo necesario para recuperar un entorno.

Conviene distinguir las consecuencias observadas de las que estimamos que podrían producirse. No todas las deficiencias identificadas mediante una herramienta de análisis estático representan el mismo riesgo ni tienen el mismo impacto.

## Priorizar la inversión

Supongamos que simplificar el cálculo de las tarifas exige aproximadamente diez jornadas de trabajo y que, a partir de las modificaciones anteriores, estimamos que permitirá ahorrar dos jornadas por cada nuevo canal.

Si esperamos incorporar varios canales durante los próximos meses, la inversión puede resultar razonable. Si la aplicación va a retirarse y no esperamos introducir nuevas modalidades, quizá sea preferible dedicar ese esfuerzo a otras necesidades.

Estas cifras son ilustrativas. El ahorro real dependerá de las modificaciones que finalmente se produzcan y del diseño que adoptemos. También hay que considerar los riesgos de realizar el cambio y el coste de oportunidad.

La estimación económica resulta menos directa cuando las consecuencias están relacionadas con la seguridad, la continuidad de negocio o la capacidad de recuperar datos. En esos casos, una actuación puede estar justificada aunque no esperemos obtener un ahorro recurrente de trabajo.

## Incorporar la deuda al desarrollo

No es necesario organizar toda la gestión de la deuda técnica como un proyecto independiente.

En el [artículo sobre refactorización](/es/blog/2026/06/23/refactoring-engineering-practice/) analizaba cómo podemos preparar el diseño existente antes de introducir una nueva funcionalidad. Esta práctica permite abordar parte de la deuda precisamente cuando sus consecuencias empiezan a ser relevantes.

Otras actuaciones requieren coordinación entre equipos o afectan a componentes que no se modificarán durante el desarrollo habitual. Conviene conservar un registro de estos casos que describa el problema, las consecuencias, el alcance de una posible intervención y las condiciones bajo las que debería priorizarse.

La información debe revisarse a medida que cambien las necesidades. Mantener indefinidamente una lista de problemas técnicos sin tomar decisiones sobre ellos aporta poco valor.

## Evitar nuevas dificultades innecesarias

La reducción de deuda no justifica introducir cualquier estructura que prometa facilitar cambios futuros. Un diseño con numerosas abstracciones puede incrementar el esfuerzo de mantenimiento si no responde a necesidades que podamos identificar.

Creo que una de las prácticas más útiles consiste en documentar las decisiones que asumimos como provisionales y las razones que las justifican. Si las condiciones cambian, podremos valorar si sigue siendo conveniente mantenerlas.

La deuda técnica forma parte de la evolución de muchos sistemas. Su gestión requiere comprender cómo influyen las decisiones de ingeniería en la capacidad de la organización para atender sus necesidades, y dedicar el esfuerzo a aquellas mejoras cuyo beneficio justifique el trabajo.

## Referencias

- Martin Fowler (2009). [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).
- Martin Fowler. [Refactoring](https://martinfowler.com/books/refactoring.html).
