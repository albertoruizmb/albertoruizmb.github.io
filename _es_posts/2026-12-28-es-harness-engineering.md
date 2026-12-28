---
layout: post
title: "Harness Engineering: diseñar el entorno de trabajo de los agentes de desarrollo"
date: 2026-12-28
slug: harness-engineering
categories: [engineering, architecture, ai]
tags: [harness-engineering, ai-agents, software-engineering, software-architecture]
author: "Alberto Ruiz"
excerpt: "Cómo diseñar los entornos en los que trabajan los agentes de desarrollo y aprovechar la evidencia de sus ejecuciones para mejorar la ingeniería de software."
image: /assets/images/posts/harness-engineering/header.webp
image_alt: "Procesador en un banco de pruebas de precisión, rodeado por dos circuitos concéntricos de cobre que representan los bucles de retroalimentación."
published: true
---

Tiempo de lectura: 8 min

Pensemos en una aplicación SaaS que utiliza una base de datos compartida por distintas empresas. Encargamos a un agente de IA la incorporación de una funcionalidad que permita a los usuarios exportar sus datos a un fichero CSV. Como la exportación puede tardar varios minutos, el agente decide ejecutarla mediante un proceso en segundo plano.

El código supera las pruebas existentes y el agente comprueba que es posible solicitar y descargar un fichero. Sin embargo, la exportación se realiza fuera del contexto de la petición HTTP, en el que hasta ahora se establecía y validaba a qué empresa podía acceder el usuario. Si el nuevo proceso no aplica las restricciones correspondientes, podría incluir en el fichero información de otros clientes.

Además de preguntarnos por qué el modelo no ha encontrado una solución adecuada, merece la pena examinar en qué condiciones ha trabajado. ¿Tenía el agente a su alcance la información y los medios necesarios para identificar el problema, reproducirlo y comprobar que su implementación preservaba el aislamiento entre clientes?

Esta cuestión me parece especialmente interesante desde la perspectiva del *Harness Engineering*.

## El entorno condiciona la capacidad del agente

En 2024, John Yang y sus colaboradores publicaron un trabajo sobre [SWE-agent](https://arxiv.org/abs/2405.15793), un sistema en el que estudiaron cómo afectaba al rendimiento de los agentes el diseño de las interfaces que utilizaban para trabajar sobre repositorios de código.

En SWE-bench Lite, un conjunto de 300 tareas de resolución de problemas de software, el sistema resolvió el 18 % de los casos utilizando GPT-4 Turbo y una interfaz diseñada para agentes, frente al 11 % obtenido con el mismo modelo utilizando una interfaz basada únicamente en la terminal.

Estos resultados no permiten estimar el rendimiento de los agentes actuales, pero ilustran hasta qué punto el diseño de las herramientas puede influir en su desempeño sin necesidad de cambiar el modelo.

Aunque la terminología no se utiliza de forma uniforme, podemos distinguir el modelo de lenguaje, el agente que utiliza sus capacidades para resolver una tarea y el *agent harness*, los mecanismos que gestionan la ejecución, las llamadas al modelo y a las herramientas, así como la información que se incorpora al contexto durante la interacción.

El término *Harness Engineering* se utiliza también en un sentido más amplio en el ámbito de la ingeniería de software. Abarca el diseño del entorno en el que trabaja el agente, incluyendo las capacidades del repositorio y las comprobaciones que se realizan fuera de su propio runtime. Este es el sentido en el que lo utilizaré a lo largo del artículo.

En el artículo sobre [la evolución de las plataformas de desarrollo hacia las ADP](/es/blog/2026/12/08/idp-to-adp-platform-engineering/) analizaba cómo proporcionar parte de estas capacidades desde una plataforma común. Aquí me interesa cómo configurar y complementar esas capacidades para trabajar sobre una aplicación concreta.

## Preparar el entorno de ingeniería

En nuestra aplicación SaaS, el agente puede inspeccionar cómo se realizan las consultas a la base de datos, pero quizá no encuentre en el código la razón por la que se adoptó un determinado mecanismo de aislamiento. Si estas decisiones se encuentran documentadas y son localizables desde el repositorio, podrá tenerlas en cuenta al diseñar la exportación. La restricción que interesa preservar, característica del [aislamiento entre clientes de una aplicación SaaS](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html), es que toda operación sobre los datos de un cliente esté limitada a su ámbito autorizado, con independencia de que se ejecute en una petición HTTP o en un proceso en segundo plano.

A partir de ahí, el agente debe poder iniciar la aplicación, incluida la infraestructura necesaria para ejecutar una exportación. La preparación automatizada del entorno, con dependencias versionadas y datos de prueba reproducibles, facilita esta tarea.

La forma en que preparemos esos datos condicionará, sin embargo, lo que el agente pueda comprobar. Si todos los registros pertenecen a una única empresa, la exportación podría devolver todos los datos de la base de datos y su resultado seguiría pareciendo correcto.

Necesitamos un entorno en el que sea posible observar el comportamiento asociado a las propiedades que queremos preservar.

El agente debería poder crear empresas y usuarios ficticios, iniciar procesos de exportación y consultar sus registros sin acceder a datos ni credenciales de producción. Para acotar las consecuencias de sus operaciones, podemos utilizar entornos aislados y limitar los permisos de ejecución y acceso a la red. OpenAI describe mecanismos de este tipo en su [artículo sobre el sandbox de Codex](https://openai.com/index/inside-the-codex-sandbox/). El hecho de trabajar sobre una rama de Git diferente no proporciona por sí solo este aislamiento.

## Hacer posible la comprobación del comportamiento

Con estas condiciones de trabajo podemos preparar un escenario de prueba con dos empresas cuyos registros cumplen los mismos filtros de búsqueda. Un usuario de la primera empresa solicita una exportación y la prueba espera a que el proceso termine, obtiene el fichero y comprueba que contiene los registros esperados de esa empresa y ninguno de la segunda.

Al recorrer el proceso completo podemos detectar una pérdida del contexto de seguridad que no sería evidente en una prueba unitaria de la función que genera el CSV.

Si la prueba falla, el agente necesita información para investigar la causa. Las trazas que correlacionen la solicitud de exportación con el proceso que la ejecuta y las operaciones de acceso a los datos podrían ayudarle a localizar en qué punto se ha perdido el ámbito de seguridad.

En febrero de 2026, Ryan Lopopolo describía en un [artículo sobre Harness Engineering](https://openai.com/index/harness-engineering/) cómo el equipo de OpenAI que desarrollaba un producto interno con Codex había proporcionado a los agentes instancias de la aplicación asociadas a sus entornos de trabajo, junto con acceso a herramientas de navegación y observabilidad. El equipo también había introducido comprobaciones para hacer cumplir determinadas restricciones arquitectónicas.

En nuestra aplicación, podríamos complementar las pruebas funcionales con una comprobación de las dependencias entre componentes que detecte si el proceso de exportación utiliza directamente una biblioteca de persistencia, en lugar de la abstracción de acceso a datos prevista por la arquitectura. Así podríamos detectar determinadas desviaciones de diseño incluso antes de ejecutar la aplicación. La comprobación de dependencias no demuestra que esa abstracción aplique bien las restricciones de acceso; de ahí la importancia de mantener las pruebas de comportamiento.

## Los límites del bucle de corrección

Con la información que obtiene de estas comprobaciones, el agente puede revisar su implementación y realizar nuevas pruebas. Se establece así un bucle de trabajo en el que cada modificación puede contrastarse con el comportamiento observado.

En su [trabajo sobre agentes de larga duración](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), Anthropic describía cómo había facilitado el avance entre sesiones mediante artefactos persistentes, cambios incrementales y pruebas de la aplicación. También observó que sus agentes podían considerar terminada una funcionalidad que no habían validado de forma adecuada.

Si después de varios intentos el agente no consigue resolver el problema de la exportación, quizá esté tratando de compensar una limitación del mecanismo de acceso a datos que requiera una decisión arquitectónica. Conviene establecer límites de ejecución y conservar los cambios, las evidencias obtenidas y el problema pendiente para que el equipo pueda decidir cómo proseguir.

También debemos considerar que el agente puede modificar tanto el código como las pruebas que ejecuta. Si interpreta incorrectamente los requisitos de aislamiento, podría expresar la misma interpretación en ambos y obtener un resultado aparentemente satisfactorio.

En una aplicación como la nuestra, mantendría un conjunto de pruebas de aislamiento cuyos criterios y ejecución estén controlados por el equipo responsable de la aplicación. El agente podría ejecutarlas durante su trabajo y proponer modificaciones en ellas, pero no debería poder alterar unilateralmente las comprobaciones con las que se aceptará su implementación.

La integración continua puede ejecutar las comprobaciones aprobadas sobre la versión que se pretende incorporar al repositorio, utilizando un entorno y unas políticas de aceptación protegidos frente al agente implementador. El resultado favorable de estas pruebas constituye una evidencia adicional, no una demostración de que la aplicación sea segura. Lo interesante es que podemos ampliar la autonomía con la que el agente realiza su trabajo sin concederle por ello la autoridad para aceptar su resultado.

## La evolución del entorno

Supongamos que el equipo detecta durante la revisión de la exportación que el agente ha tenido dificultades para trasladar el contexto de seguridad a un proceso en segundo plano. Se trata de un problema que podría volver a aparecer unos meses después, cuando otro agente reciba el encargo de generar informes periódicamente.

Quizá merezca la pena proporcionar un mecanismo común mediante el que los procesos en segundo plano recuperen y validen el ámbito de seguridad de las operaciones que realizan, y ampliar las pruebas de aislamiento para cubrir estos escenarios. Parte del conocimiento adquirido durante la primera revisión se conservaría así en un mecanismo reutilizable, también por los desarrolladores.

Además del bucle de trabajo en el que el agente va construyendo y comprobando una solución, aparece un segundo bucle, a través del cual las evidencias de las ejecuciones y las revisiones sirven para mejorar el propio entorno de ingeniería.

Introducir una nueva restricción o herramienta ante cada problema puede acabar haciendo que trabajar sobre la aplicación resulte considerablemente más complejo. Conviene valorar la recurrencia y las consecuencias de los errores, así como el esfuerzo de mantener los mecanismos que introducimos. En [otro trabajo publicado en marzo de 2026](https://www.anthropic.com/research/harness-design-long-running-apps), Anthropic llegó a simplificar parte del diseño de su harness al utilizar un modelo más capaz, algo que ilustra la conveniencia de revisar periódicamente estas decisiones.

Para determinar si una mejora merece la pena, podemos comparar el desempeño de una misma versión y configuración del modelo antes y después de introducirla, repitiendo ejecuciones sobre tareas representativas con criterios de aceptación estables. Para poder interpretar los resultados, interesa conservar también la versión de las herramientas, el entorno y las comprobaciones utilizadas. Además de los resultados, interesa observar el esfuerzo de revisión, el consumo de recursos y las incidencias que llegan a producción.

En nuestra aplicación, quizá el mayor beneficio de incorporar un agente para desarrollar las exportaciones sea haber identificado una limitación de la arquitectura y haber mejorado las condiciones en las que se desarrollarán las siguientes funcionalidades.

Creo que ahí reside una de las oportunidades más interesantes del Harness Engineering: aprovechar la incorporación de agentes para identificar qué parte del conocimiento y del criterio de ingeniería de una organización podemos trasladar a mecanismos que contribuyan de forma continuada a la calidad del software.

## Referencias

- John Yang et al. (2024). [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793).
- AWS. [SaaS Architecture Fundamentals: Tenant isolation](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html).
- Anthropic (2025). [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).
- Ryan Lopopolo, OpenAI (2026). [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
- Anthropic (2026). [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps).
- Michael Bolin, OpenAI (2026). [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/).
