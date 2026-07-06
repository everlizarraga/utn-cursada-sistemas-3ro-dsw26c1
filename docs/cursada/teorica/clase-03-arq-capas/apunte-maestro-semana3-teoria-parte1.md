# Apunte Maestro — Semana 3 Teoría (Martes 14/04) — Parte 1

## Desarrollo de Software — UTN FRBA — 1C 2026

## Idempotencia, Arquitectura en Capas y Manejo de Errores

---

## 1. Idempotencia 🔴

Una operación es **idempotente** cuando puede ejecutarse varias veces con los mismos datos y el resultado siempre es el mismo — no genera efectos secundarios adicionales después de la primera ejecución.

### Idempotencia por verbo HTTP

**GET** → Sí es idempotente. Si hago GET `/users/123` cien veces, siempre me devuelve la misma información (salvo que el recurso haya cambiado del lado del servidor, pero eso no es por mi request).

**PUT** → Sí es idempotente. Si hago PUT `/users/123` con `{"nombre": "Juan"}` cien veces, siempre deja al usuario en el mismo estado. Reemplaza el recurso completo con el mismo contenido, no importa cuántas veces.

**DELETE** → Sí es idempotente. Si borro el usuario 123, la primera vez lo borra. Las siguientes veces puede devolver 404 o 200, pero el estado del sistema es el mismo: el usuario no está.

**POST** → En general **NO** es idempotente. Cada llamada crea un recurso nuevo distinto. Si hago POST `/users` con `{"nombre": "Juan"}` dos veces, tendría dos usuarios "Juan" con IDs distintos.

**PATCH** → Depende de la implementación, pero generalmente sí es idempotente si se aplica la misma modificación parcial repetidamente.

### ¿Cómo se hace idempotente un POST?

La idempotencia no viene "gratis" — hay que implementarla del lado del backend. Ejemplo: antes de crear un usuario, validar en la base de datos si ya existe uno con el mismo legajo. Si ya existe, devolver el recurso existente sin crear un duplicado. Si no existe, crearlo.

Lo importante: **la idempotencia se resuelve del lado del servidor, no del lado del request.** Vos podés mandar el mismo POST N veces — es el backend el que tiene que garantizar que no se generen efectos secundarios inesperados.

### ¿Para qué sirve?

Seguridad y confiabilidad. En la vida real hay reintentos automáticos (por timeouts, caídas de red, jobs que reenvían requests). Si el endpoint es idempotente, esos reintentos no generan problemas.

> **Para el parcial, si te preguntan:**
> *¿Qué es la idempotencia? ¿Qué verbos HTTP son idempotentes?*
> Un endpoint idempotente es aquel que, sin importar cuántas veces se llame con los mismos datos, siempre deja el recurso en el mismo estado. GET, PUT y DELETE son idempotentes. POST en general no lo es porque cada llamada crea un recurso nuevo, pero se puede hacer idempotente con validaciones del lado del servidor (por ejemplo, verificar si el recurso ya existe antes de crearlo).

---

## 2. Arquitectura en Capas — Backend 🔴

Cuando un proyecto crece, tener todo en un solo archivo se vuelve inmantenible: difícil encontrar cosas, duplicación de código, conflictos de merge si trabajan varias personas, difícil de testear, un cambio en un lugar puede romper cosas en otro.

La solución: dividir la aplicación en **capas**, donde cada capa tiene una responsabilidad clara. Misma filosofía de OOP: cada entidad se encarga de una cosa.

### Las tres capas del backend

**Presentación (Controller):** la cara de la aplicación hacia el mundo exterior. Acá vive la API que se expone. Responsabilidades: recibir los requests, validar el formato de los datos de entrada (¿me mandaron un JSON válido? ¿los campos obligatorios están?), llamar a la capa de dominio, y armar la respuesta que se devuelve al cliente (elegir qué campos mostrar, qué código de estado devolver).

Las validaciones de esta capa son **de formato**, no de negocio. Ejemplo: verificar que el campo "userId" sea un número (`isNaN(userId) → 400 Bad Request`). Eso no es lógica de negocio — es validar que el input tiene sentido.

**Dominio (Service / Model):** el corazón de la aplicación. Acá vive la **lógica de negocio**: las reglas, validaciones, orquestación de pasos. Es un **orquestador** — coordina una secuencia de operaciones.

Ejemplo: para procesar una venta, el service orquesta: (1) validar stock, (2) ejecutar el pago, (3) confirmar la venta, (4) devolver el resultado. Cada paso puede delegarse a otros servicios o a la capa de persistencia, pero la coordinación vive acá.

**Regla fundamental:** la lógica de negocio NO va en el controller ni en el repository. Va en el service. Si el controller tiene ifs de 20 líneas validando stock o calculando descuentos, algo está mal.

El código del service debería leerse como un "cuentito": `validarStock()`, `ejecutarPago()`, `confirmarVenta()`. Si una validación es compleja, se encapsula en un helper o validator que el service llama.

**Persistencia (Repository / Client / DAO / Provider):** todo lo que es entrada/salida de datos. Acá viven las consultas a la base de datos (`find`, `save`, `delete`) y las llamadas a servicios externos (APIs de terceros, otros microservicios). Esta capa obtiene datos y se los devuelve al dominio — no tiene lógica de negocio.

Si necesitás datos de la base de datos → Repository. Si necesitás datos de otro servicio externo → Client.

### Comunicación entre capas

La comunicación es **vertical o entre la misma capa**, nunca en diagonal:

Si el service de Users necesita las tareas de un usuario, **no puede llamar al repository de Tareas directamente**. Tiene que pedírselas al service de Tareas, que es el dueño de esa responsabilidad. Esto mantiene el bajo acoplamiento y hace que el código sea testeable.

En clase lo dibujaron así: Users tiene Controller → Service → Repository vertical, y Tareas tiene lo mismo. El service de Users puede llamar al service de Tareas (misma capa), pero nunca al repository de Tareas (sería diagonal = acoplamiento).

### Objetos entre capas: DTO y DAO

Cada capa puede tener su propio modelo de datos:

**DTO (Data Transfer Object):** el objeto que viaja entre componentes. Es lo que se muestra al exterior (capa de presentación) o lo que se envía/recibe al comunicarse con otros servicios. El controller arma un DTO eligiendo qué campos exponer — por ejemplo, mostrar nombre y legajo pero no el DNI.

**Modelo de dominio:** el objeto interno de la aplicación. Sin sufijo especial — la clase "pelada" (User, Producto, etc.).

**DAO (Data Access Object):** el objeto que se ajusta a la estructura de la base de datos. Puede tener campos técnicos que no tienen sentido fuera de la persistencia.

**Mappers:** clases/funciones que transforman de un modelo a otro entre capas (DTO → Dominio, Dominio → DAO, etc.).

En el TP probablemente el DTO, el modelo y el DAO terminen siendo el mismo objeto porque la app es chica. En la vida real se separan porque hay campos que querés guardar pero no mostrar, campos transformados, campos técnicos de la DB, etc.

> **Para el parcial, si te preguntan:**
> *¿Cuáles son las tres capas del backend y qué responsabilidad tiene cada una?*
> Presentación (Controller): expone la API, recibe requests, valida formato de entrada, arma la respuesta. Dominio (Service): contiene la lógica de negocio, orquesta los pasos de cada operación. Persistencia (Repository/Client): entrada/salida de datos — consultas a base de datos y llamadas a servicios externos. La comunicación es vertical (Controller → Service → Repository) o entre servicios de la misma capa, nunca en diagonal.

---

## 3. Arquitectura en Capas — Frontend: MVC 🟡

Para el frontend existe un patrón análogo llamado **MVC (Model-View-Controller)**:

**Model:** los objetos de negocio y datos.
**View:** la vista — lo que el usuario ve (pantallas, componentes, botones).
**Controller:** conecta las vistas con los modelos. Maneja la interacción del usuario.

Los profes lo mencionaron brevemente. Se profundiza cuando vean React y patrones de UI (semanas 10-11).

---

## 4. Scaffolding: Organización de Carpetas 🟡

Dos enfoques principales para organizar las carpetas del proyecto:

**Por capa (el más común):** una carpeta por tipo de componente — `/controllers`, `/services`, `/clients`, `/routes`. El ~95% de los proyectos usa este enfoque.

**Por dominio/funcionalidad:** una carpeta por feature — `/vuelos` (con su controller, service, repository adentro), `/hoteles`, `/autos`. Ventaja: si necesitás extraer una funcionalidad a un microservicio, agarrás la carpeta y la movés.

Lo importante: ser **consistente**. Elegir una forma y mantenerla en todo el proyecto.

En clase mostraron la estructura real del proyecto de ejemplo con carpetas: `clients/` (todos.client.js, user.client.js), `controllers/` (controller.js), `routes/` (routes.js, users.routes.js, posts.routes.js), `services/` (todos-assignment.service.js).

---

## 5. Manejo de Errores en APIs REST 🔴

Cuando algo sale mal, la forma en que se informa el error es tan importante como la funcionalidad misma.

### Reglas

**Devolver el status code correcto:** error del cliente → 4xx, error del servidor → 5xx. Nunca un 500 genérico para todo.

**Tipificar los errores:** devolver un JSON estructurado con tipo de error, código, mensaje y detalles. En clase mostraron un ejemplo real con un error 503 que devolvía: `errorType: "DEPENDENCY_HEALTH_CHECK_FAILED"`, `code`, `title`, `message`, `severity`, `details`.

**Nunca hacer un catch genérico que devuelva siempre 500.** Si atrapás todo con un catch genérico, cuando entre un bug nuevo no vas a poder determinar qué está pasando.

**No incluir el stack trace en la respuesta.** Es información técnica interna que puede exponer vulnerabilidades. Se loguea internamente, no se devuelve al cliente.

**En errores de validación, dar información completa.** Si faltan 3 campos obligatorios, decir cuáles son los 3. Evitar el ida y vuelta innecesario.

**Loguear errores críticos** para que la salud de la app pueda ser monitoreada.

### Validaciones por capa

**Controller:** validaciones de formato (¿es un número? ¿llegaron los campos obligatorios?). También validaciones de salida (¿qué campos expongo?).

**Service:** validaciones de negocio (¿hay stock? ¿el usuario tiene permisos?).

**Repository/Client:** validaciones de datos (¿la conexión a la DB está activa?).

> **Para el parcial, si te preguntan:**
> *¿Cómo se deben manejar los errores en una API REST?*
> Responder con el status code correspondiente (4xx para errores del cliente, 5xx para errores del servidor), devolver un JSON estructurado con tipo de error y mensaje descriptivo sin incluir el stack trace, tipificar los errores, dar información completa en errores de validación, y loguear internamente los errores críticos para monitoreo.

---

## Checkpoint — Parte 1

1. ¿Qué es la idempotencia y por qué es importante en APIs REST?
2. ¿POST es idempotente? ¿Cómo se puede hacer idempotente?
3. Nombrá las tres capas del backend y la responsabilidad principal de cada una.
4. ¿Por qué la lógica de negocio no debe estar en el controller?
5. Si el service de Pedidos necesita datos de usuarios, ¿puede llamar directamente al repository de Usuarios? ¿Por qué?
6. ¿Qué es un DTO y un DAO? ¿Para qué sirven los mappers?
7. ¿Qué diferencia hay entre organizar carpetas por capa y por dominio?
8. ¿Por qué no se debe hacer un catch genérico que devuelva siempre 500?
9. ¿Qué tipo de validaciones se hacen en el controller vs en el service?

---

**FIN DEL APUNTE MAESTRO — SEMANA 3 TEORÍA — PARTE 1**
