---
layout: post
title: "Specification-Driven Development: entre el vibecoding y la sobreingeniería"
date: 2026-10-31
slug: specification-driven-development-beyond-vibe-coding
categories: [engineering, architecture, ai]
tags: [sdd, ai-sdlc, software-engineering, ai-agents]
author: "Alberto Ruiz"
excerpt: "Criterios para adaptar las especificaciones y los controles del desarrollo asistido por IA al impacto, la reversibilidad y la incertidumbre de los cambios."
image: /assets/images/posts/specification-driven-development-beyond-vibe-coding/header.webp
image_alt: "Plano técnico transparente alineado con una pieza mecanizada y un calibre."
published: true
---

Tiempo de lectura: 6 min

En los artículos sobre [Specification-Driven Development](/es/blog/2026/05/21/specification-driven-development-ai-agents/) y [Spec Kit](/es/blog/2026/06/01/spec-kit-practical-application-specification-driven-development/) reflexionaba acerca del papel de las especificaciones en el desarrollo asistido por agentes de inteligencia artificial y de cómo podemos incorporarlas a nuestros procesos de ingeniería.

La posibilidad de generar código y documentación mediante estas herramientas nos lleva a considerar otra cuestión: hasta qué punto necesitamos formalizar las especificaciones y el proceso de desarrollo para obtener una solución que podamos mantener y evolucionar.

## Del vibecoding al desarrollo dirigido por especificaciones

El término *vibe coding*, popularizado por Andrej Karpathy en febrero de 2025, describe una forma de trabajar con modelos de inteligencia artificial en la que el usuario puede llegar a prescindir de la revisión y comprensión del código generado.

Esta forma de trabajo puede resultar útil para experimentar con una idea, explorar las posibilidades de una tecnología o construir un prototipo que nos ayude a comprender mejor un problema.

Cuando necesitamos incorporar ese software a un sistema empresarial y mantenerlo durante un periodo prolongado, debemos conocer las restricciones que tiene que satisfacer, comprender las decisiones tomadas durante su implementación y disponer de mecanismos que nos permitan comprobar su comportamiento.

Specification-Driven Development (SDD) propone utilizar las especificaciones como referencia para orientar estas actividades. Como señala Birgitta Böckeler en su [análisis de diferentes herramientas de SDD](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), existen aproximaciones que difieren, entre otras cuestiones, en el papel que desempeña la especificación durante la evolución del software.

## El valor de las especificaciones

Pensemos en una aplicación empresarial a la que necesitamos incorporar la posibilidad de cancelar un pedido.

Podemos pedir a un agente de programación que implemente esta funcionalidad proporcionándole una descripción relativamente breve de lo que necesitamos.

Sin embargo, existen diferentes cuestiones que pueden condicionar su implementación.

¿En qué situaciones se puede cancelar un pedido? ¿Qué sucede si ya se ha expedido la mercancía? ¿Es necesario liberar las reservas de inventario o devolver un importe previamente cobrado?

El agente puede examinar el código existente y obtener información relevante para resolver algunas de estas cuestiones. Otras requerirán decisiones sobre el funcionamiento del negocio que difícilmente podremos deducir únicamente a partir del código.

Disponer de una especificación que recoja estas decisiones nos permite establecer una referencia común para quienes participan en el desarrollo y para los agentes que intervienen en él.

También facilita definir las pruebas que necesitaremos realizar y revisar si las modificaciones introducidas respetan las restricciones funcionales y arquitectónicas del sistema.

Creo que buena parte del valor de las especificaciones reside precisamente en las cuestiones que nos obligan a resolver antes de aceptar una determinada implementación.

## El coste de especificar

En el [artículo sobre los principios SOLID](/es/blog/2026/04/30/solid-principles-managing-software-complexity/) recuperaba la distinción que Frederick P. Brooks establecía entre la complejidad esencial del software y aquella de carácter accidental, asociada a su representación e implementación.

Me parece interesante aplicar esta perspectiva también a los procesos de desarrollo.

Supongamos que decidimos establecer un procedimiento de trabajo en el que cada modificación requiere elaborar una especificación funcional, un documento de diseño técnico, un plan de implementación y diferentes registros de validación.

En determinados proyectos, esta información puede resultar necesaria para coordinar el trabajo de varios equipos, gestionar riesgos o satisfacer requisitos de trazabilidad.

En otros casos, parte de estos documentos podría contener información que ya se encuentra en el propio código, en las pruebas automatizadas o en otros artefactos del proyecto.

Aunque podamos utilizar inteligencia artificial para generar y actualizar estos documentos, necesitaremos comprobar su contenido y mantener su coherencia a medida que evolucione el software.

Conviene valorar qué información debe conservarse una vez integrado un cambio. Un plan de implementación puede dejar de ser útil cuando se ha completado el trabajo, mientras que las reglas de negocio y las decisiones arquitectónicas que siguen condicionando el funcionamiento del sistema necesitan una referencia vigente. Cuando existan requisitos de auditoría, habrá que preservar también las evidencias correspondientes.

También existe el riesgo de dedicar demasiado esfuerzo a especificar aspectos del sistema sobre los que todavía no disponemos de suficiente conocimiento.

El principio [YAGNI](https://martinfowler.com/bliki/Yagni.html), que habitualmente asociamos al diseño evolutivo del software, puede ayudarnos a valorar algunas de estas decisiones.

Puede resultar conveniente posponer determinadas decisiones de diseño hasta que conozcamos mejor las necesidades del sistema, siempre que hacerlo no comprometa su seguridad ni dificulte excesivamente su evolución posterior.

## Adaptar el proceso al problema

No todas las modificaciones requieren el mismo grado de especificación.

Para corregir un problema de presentación en una interfaz de usuario puede ser suficiente describir el comportamiento esperado, identificar las restricciones relevantes y establecer cómo comprobaremos que se ha resuelto.

La incorporación de una nueva capacidad de negocio puede requerir un trabajo más elaborado de modelado, identificación de reglas y definición de contratos con otros componentes.

Por su parte, una modificación que afecta a los mecanismos de autorización de una plataforma empresarial puede justificar un análisis más detallado de los requisitos de seguridad, las alternativas arquitectónicas y las posibles consecuencias de una implementación incorrecta.

Al establecer el grado de formalización del proceso, considero especialmente útil valorar el impacto que puede tener un cambio, la dificultad de revertirlo y la incertidumbre que tenemos sobre sus requisitos y su implementación.

Una mayor incertidumbre no implica necesariamente que debamos elaborar una especificación más extensa. Cuando todavía desconocemos aspectos importantes del problema, puede resultar más productivo realizar un pequeño experimento en un entorno controlado que nos permita adquirir ese conocimiento.

Las conclusiones obtenidas durante la experimentación pueden incorporarse posteriormente a la especificación y servir de referencia para desarrollar la solución definitiva.

De esta forma, podemos ir evolucionando tanto las especificaciones como el software a medida que comprendemos mejor el problema.

## La continuidad de los principios de ingeniería

Al examinar las propuestas de desarrollo dirigido por especificaciones, encontramos numerosas cuestiones que llevamos años tratando en la ingeniería de software.

[Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/) nos proporciona criterios para comprender el negocio y representar sus conceptos y reglas.

[Test-Driven Development](/es/blog/2026/08/31/test-driven-development-tests-as-design-tool/) nos permite expresar mediante pruebas determinados comportamientos esperados y utilizar sus resultados para orientar el desarrollo.

Los principios de diseño y las técnicas de refactorización nos ayudan a organizar el software de manera que podamos modificarlo conforme evolucionan sus necesidades.

Por su parte, las prácticas de [integración y entrega continuas](/es/blog/2026/09/30/continuous-integration-delivery-building-confidence/) nos proporcionan mecanismos para incorporar cambios, comprobar sus efectos y gestionar los riesgos asociados a su puesta en producción.

Estas prácticas pueden desempeñar un papel importante en un proceso de desarrollo dirigido por especificaciones.

No parece necesario trasladar toda la información que manejamos durante el desarrollo a un nuevo conjunto de documentos. Podemos utilizar los artefactos existentes como referencia, complementándolos cuando necesitemos recoger información que no esté suficientemente representada en ellos.

## Una cuestión de criterio

La capacidad de los agentes de programación para generar código y documentación nos proporciona nuevas posibilidades para organizar el trabajo de ingeniería.

Será necesario valorar qué actividades conviene automatizar, qué información debemos conservar y en qué momentos resulta especialmente importante la intervención de los profesionales responsables del desarrollo.

Creo que una de las cuestiones más interesantes de Specification-Driven Development es cómo podemos aprovechar estas capacidades para mejorar la comprensión del problema y el control sobre la solución sin introducir procesos cuya complejidad resulte desproporcionada.

Los conocimientos y principios de ingeniería que hemos desarrollado durante las últimas décadas siguen proporcionando criterios útiles para tomar estas decisiones.

El reto estará, en buena medida, en adaptarlos a una forma de desarrollar software en la que determinadas tareas de implementación pueden realizarse con mayor rapidez, pero en la que seguimos siendo responsables de comprender, validar y mantener las soluciones que construimos.

## Referencias

- Frederick P. Brooks (1987). [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532).
- Martin Fowler. [Yagni](https://martinfowler.com/bliki/Yagni.html).
- Martin Fowler. [Is Design Dead?](https://martinfowler.com/articles/designDead.html).
- Birgitta Böckeler (2025). [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html).
- GitHub. [Spec Kit](https://github.com/github/spec-kit).
- Andrej Karpathy (2025). [Publicación original sobre vibe coding](https://x.com/karpathy/status/1886192184808149383).
