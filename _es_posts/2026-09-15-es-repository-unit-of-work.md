---
layout: post
title: "Repository y Unit of Work: los límites de la persistencia"
date: 2026-09-15
slug: repository-unit-of-work
categories: [engineering, architecture]
tags: [repository, unit-of-work, persistence, entity-framework-core, software-architecture]
author: "Alberto Ruiz"
excerpt: "Repositorios, unidades de trabajo y Entity Framework Core: cómo establecer límites de persistencia sin duplicar responsabilidades."
image: /assets/images/posts/repository-unit-of-work/header.webp
image_alt: "Bandeja de archivo con compartimentos para objetos individuales y una caja que reúne documentos relacionados."
published: true
---

Tiempo de lectura: 5 min

En el [artículo sobre arquitectura hexagonal](/es/blog/2026/08/15/hexagonal-architecture/) comentaba la conveniencia de establecer límites entre la aplicación y las tecnologías utilizadas para almacenar información o comunicarse con otros sistemas.

En las aplicaciones empresariales, una parte importante de estas decisiones afecta a la persistencia. Necesitamos recuperar objetos, modificar su estado y conservar los cambios de forma que se respeten las reglas del negocio.

Repository y Unit of Work son dos patrones descritos en *Patterns of Enterprise Application Architecture* que permiten organizar estas responsabilidades. Resulta interesante estudiar su aportación teniendo en cuenta las capacidades que ofrecen los mecanismos de persistencia actuales.

## Repository: acceder a los objetos del dominio

Pensemos en una aplicación que gestiona las inscripciones de alumnos en actividades formativas. Una inscripción puede contener información sobre el alumno, la actividad, las condiciones de participación y las modificaciones realizadas durante su ciclo de vida.

La aplicación necesita recuperar inscripciones para realizar operaciones como confirmar su participación o solicitar su cancelación.

Si el modelo está distribuido entre varias tablas de una base de datos relacional, será necesario reconstruir los objetos con los que trabaja la aplicación y trasladar posteriormente sus modificaciones a las estructuras de almacenamiento.

En la descripción de Repository realizada por Edward Hieatt y Rob Mee, el patrón actúa como intermediario entre el dominio y los mecanismos de mapeo de datos. Proporciona una forma de acceder a los objetos persistidos similar, desde el punto de vista conceptual, a una colección de objetos del dominio.

Esto permite que las operaciones que utilizan esos objetos puedan expresarse sin incorporar necesariamente los detalles del acceso a la base de datos.

En el contexto de [Domain-Driven Design](/es/blog/2026/07/31/domain-driven-design-around-the-business/), resulta especialmente útil relacionar los repositorios con las raíces de los agregados. Si la inscripción constituye un agregado, podemos recuperar su raíz y realizar las modificaciones mediante las operaciones del modelo, sin exponer mecanismos de escritura independientes para cada uno de sus elementos internos.

No todas las consultas necesitan reconstruir agregados. Para mostrar un listado de actividades con el número de alumnos inscritos puede resultar más adecuado obtener directamente una proyección de los datos necesarios.

## Unit of Work: coordinar los cambios

Una operación de negocio puede afectar a varios objetos. Registrar una inscripción podría requerir incorporar una nueva entidad y modificar la disponibilidad de plazas de la actividad.

En lugar de escribir cada cambio inmediatamente en la base de datos, podemos registrar las modificaciones pendientes y aplicar los cambios cuando termine la operación.

Martin Fowler describe *Unit of Work* como un mecanismo que identifica los objetos afectados por una transacción de negocio y coordina su escritura, incluyendo la gestión de problemas de concurrencia.

En una aplicación con repositorios propios podríamos utilizar contratos como los siguientes (el fragmento de C# es ilustrativo):

```csharp
public interface IEnrollmentRepository
{
    Task<Enrollment?> FindAsync(
        Guid id, CancellationToken cancellationToken);

    void Add(Enrollment enrollment);
}

public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken cancellationToken);
}
```

El repositorio permite recuperar o incorporar inscripciones. La unidad de trabajo proporciona una operación para persistir las modificaciones pendientes.

Si también disponemos de un repositorio de actividades y ambos utilizan la misma unidad de trabajo, el servicio de aplicación puede coordinar las modificaciones requeridas y solicitar su persistencia al finalizar.

Esta organización requiere que los repositorios compartan realmente el mecanismo que registra los cambios. La presencia de una interfaz `IUnitOfWork` no garantiza que las modificaciones se apliquen de forma atómica.

## Las capacidades de Entity Framework Core

Entity Framework Core ya proporciona buena parte de estas responsabilidades. Un `DbSet<TEntity>` permite consultar entidades y registrar operaciones sobre ellas. El contexto, `DbContext`, puede realizar el seguimiento de las entidades y detectar los cambios que deben trasladarse a la base de datos.

La llamada a `SaveChangesAsync` permite persistir esos cambios. Con la configuración habitual y un proveedor que soporte transacciones, las modificaciones incluidas en una llamada se aplican de forma atómica.

El contexto está diseñado para gestionar una unidad de trabajo de duración limitada y no debe utilizarse de forma concurrente desde varios hilos. En una aplicación web, asociar su ciclo de vida al de una petición puede ser una buena opción, aunque no todas las unidades de trabajo tienen que coincidir con una petición HTTP.

Hay operaciones que requieren controlar una transacción de manera diferente. Si necesitamos que varias llamadas a `SaveChangesAsync` formen parte de una misma transacción, tendremos que establecer ese límite mediante un mecanismo adecuado y tener en cuenta la estrategia de reintentos del proveedor.

Tampoco debe confundirse la atomicidad con la protección de todas las reglas de consistencia. Dos solicitudes concurrentes podrían observar que queda una plaza disponible e intentar reservarla simultáneamente. Será necesario diseñar el control de concurrencia y las restricciones que preserven la capacidad de la actividad.

Una unidad de trabajo de EF Core no garantiza por sí sola la consistencia entre una base de datos y un servicio externo.

## El coste de los repositorios genéricos

Es habitual encontrar aplicaciones .NET que definen una interfaz genérica de repositorio con operaciones para buscar, añadir, modificar y eliminar cualquier entidad.

Si su implementación se limita a delegar cada llamada en un `DbSet`, conviene analizar qué problema adicional resuelve esta abstracción. Por ejemplo, devolver un `IQueryable<TEntity>` permite que los consumidores construyan consultas, pero también puede trasladarles restricciones propias de la traducción de expresiones y de la ejecución diferida.

Un repositorio orientado a las necesidades del dominio puede ofrecer un contrato más preciso. Puede encapsular las decisiones relativas a la recuperación de un agregado y evitar que el código de aplicación tenga que conocer su representación en la base de datos.

La reutilización de código mediante tipos genéricos puede ser conveniente dentro de las implementaciones de persistencia. No implica necesariamente que todos los agregados deban exponer las mismas operaciones.

También podemos decidir utilizar EF Core directamente desde la capa de aplicación, especialmente cuando se trata de operaciones sencillas de mantenimiento de datos y hemos aceptado esa dependencia tecnológica.

## La persistencia y las pruebas

Un repositorio puede facilitar las pruebas de la lógica de aplicación mediante implementaciones que proporcionen objetos conocidos sin acceder a una base de datos.

Sin embargo, esas pruebas no comprueban que las consultas se traduzcan correctamente a SQL, que las restricciones de la base de datos se respeten o que las transacciones tengan el comportamiento esperado.

La propia documentación de EF Core recomienda valorar las pruebas con el mismo sistema gestor de base de datos que utilizaremos en producción. Si utilizamos dobles de prueba, interesa comprender qué comportamiento estamos sustituyendo y qué aspectos deben comprobarse mediante pruebas de integración.

Me parece especialmente útil distinguir las abstracciones que protegen el modelo y facilitan las pruebas de aquellas que se limitan a reproducir la interfaz de la tecnología de persistencia.

La decisión de introducir un repositorio o una unidad de trabajo propios debería responder a las necesidades de consistencia, evolución y organización del sistema, teniendo en cuenta las capacidades que ya proporciona el ORM.

## Referencias

- Edward Hieatt y Rob Mee (2003). [Repository](https://martinfowler.com/eaaCatalog/repository.html). Patterns of Enterprise Application Architecture.
- Martin Fowler (2003). [Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html). Patterns of Enterprise Application Architecture.
- Microsoft. [Design the infrastructure persistence layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design).
- Microsoft. [DbContext Lifetime, Configuration, and Initialization](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/).
- Microsoft. [Using Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions).
- Microsoft. [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy).
