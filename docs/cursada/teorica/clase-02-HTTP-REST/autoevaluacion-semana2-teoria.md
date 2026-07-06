# Autoevaluación — Semana 2 Teoría (Martes 07/04)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## Parte 1: Comprensión Conceptual

---

**1. Verdadero o Falso (justificar las falsas):**

a) La arquitectura de software se elige en función de las tecnologías que más le gusten al equipo de desarrollo.

b) Un monolito siempre es una mala decisión de arquitectura.

c) En microservicios se busca alta cohesión y bajo acoplamiento.

d) Un BFF es un backend genérico compartido entre todos los frontends de una empresa.

e) REST es stateless: cada request es independiente y el servidor no recuerda requests anteriores.

f) En una API REST, la URL `/obtenerTodosLosProductos` sigue las convenciones correctamente.

g) Un GET con body está técnicamente permitido y es una práctica válida en REST.

h) Un código 500 indica que el cliente envió un request mal formado.

i) Las cookies permiten mantener estado en un protocolo que por defecto es sin estado.

j) Un framework define cómo tenés que trabajar, mientras que una library la usás donde y cuando querés.

---

**2. Relacionar. Uní cada código HTTP con su significado:**

| Código | Significado |
|---|---|
| 1. 200 | A. Recurso no encontrado |
| 2. 201 | B. Error interno del servidor |
| 3. 400 | C. Request exitoso |
| 4. 401 | D. Recurso creado exitosamente |
| 5. 403 | E. Request mal formado |
| 6. 404 | F. No autenticado |
| 7. 500 | G. Sin permisos (autenticado pero no autorizado) |

---

**3. Completar la tabla. Para cada acción, indicá verbo HTTP, URL REST y si lleva body:**

| Acción | Verbo | URL | ¿Body? |
|---|---|---|---|
| Obtener todos los productos | | | |
| Obtener el producto con ID 42 | | | |
| Crear un producto nuevo | | | |
| Actualizar completamente el producto 42 | | | |
| Cambiar solo el precio del producto 42 | | | |
| Eliminar el producto 42 | | | |

---

**4. Pregunta de desarrollo corto:**

Explicá con tus palabras la diferencia entre cohesión y acoplamiento. ¿Por qué en microservicios se busca alta cohesión y bajo acoplamiento? Dá un ejemplo concreto de una mala separación de microservicios (baja cohesión o alto acoplamiento).

---

## Parte 2: Aplicación Práctica

---

**5. Escenario de arquitectura:**

Un amigo te cuenta que quiere crear una app para gestionar turnos en su peluquería. Va a ser él solo programando, tiene un presupuesto mínimo, y quiere algo funcionando en 2 semanas para probarlo con sus clientes.

a) ¿Qué tipo de arquitectura le recomendarías: monolito, microservicios o BFF? Justificá.

b) Si después de un año la app crece, tiene 50 peluquerías usándola, y contrata 10 desarrolladores, ¿cambiarías la recomendación? ¿Por qué?

---

**6. Escenario REST — Diseñá la API:**

Te piden diseñar la API REST para una app de biblioteca. Los recursos principales son: libros, autores y préstamos. Definí al menos 6 endpoints con verbo, URL y una breve descripción de qué hacen. Incluí al menos un ejemplo de recurso anidado (ej: los libros de un autor).

---

**7. Escenario de códigos de respuesta:**

Para cada situación, indicá qué código HTTP devolverías y justificá brevemente:

a) Un usuario hace GET `/libros/999` y el libro con ID 999 no existe.

b) Un usuario hace POST `/libros` enviando un JSON sin el campo "título" que es obligatorio.

c) Un usuario no logueado intenta hacer DELETE `/libros/5`.

d) Un usuario logueado como "lector" (no como "admin") intenta hacer DELETE `/libros/5`.

e) El servidor intenta guardar un libro nuevo en la base de datos pero la conexión a la DB se cayó.

f) Un usuario hace GET `/libros` y la consulta sale bien pero no hay ningún libro cargado.

---

**8. Escenario BFF:**

Tenés una app de delivery con tres backends independientes: uno de restaurantes, uno de pedidos y uno de pagos. Tu frontend mobile necesita mostrar una pantalla de "resumen del pedido" que incluye datos de los tres.

a) Sin BFF, ¿qué tendría que hacer el frontend para armar esa pantalla?

b) ¿Cómo resolvería esto un BFF? Describí el flujo.

c) Mencioná una ventaja y una desventaja de agregar el BFF.

---

---

## Respuestas

---

**1. Verdadero o Falso:**

a) **FALSO.** La arquitectura se define a partir de los requerimientos funcionales y no funcionales, el contexto del proyecto, el presupuesto y el tiempo — no por preferencias personales del equipo.

b) **FALSO.** Un monolito es una decisión válida en muchos contextos: proyectos chicos, MVPs, equipos pequeños, presupuestos acotados. Casi toda startup arranca con un monolito. La decisión siempre depende del contexto.

c) **VERDADERO.** Alta cohesión (cada servicio con una responsabilidad enfocada) y bajo acoplamiento (mínima dependencia entre servicios) son los principios fundamentales de microservicios.

d) **FALSO.** Un BFF es específico para un frontend particular. Cada frontend tiene su propio BFF que "mastica" la información que ese frontend necesita. Un BFF compartido entre muchos fronts pierde su propósito y se convierte en un backend genérico.

e) **VERDADERO.** REST es stateless: cada request es independiente. Si se necesita mantener estado (sesiones, autenticación), la información tiene que viajar explícitamente en cada request mediante headers, cookies o tokens.

f) **FALSO.** En REST las URLs usan sustantivos (recursos), no verbos (acciones). Lo correcto sería `GET /productos`. Una URL con verbo como `/obtenerTodosLosProductos` corresponde al estilo RPC, no REST.

g) **FALSO.** Hacer un GET con body va contra las convenciones de REST y la mayoría de herramientas ni lo permiten. Si necesitás mandar datos en un GET, se usan query params o path variables.

h) **FALSO.** Un código 500 indica error del servidor, no del cliente. Un request mal formado del cliente sería un 400 (Bad Request).

i) **VERDADERO.** Las cookies permiten que el servidor "recuerde" información entre requests, manteniendo estado (sesiones, preferencias, tracking) en un protocolo que por defecto es stateless.

j) **VERDADERO.** Un framework impone reglas, estructura y convenciones a todo el proyecto (inversión de control). Una library se importa y se usa puntualmente donde el desarrollador lo decide, sin definir la estructura del proyecto.

---

**2. Relacionar:**

1-C (200 = request exitoso), 2-D (201 = recurso creado), 3-E (400 = request mal formado), 4-F (401 = no autenticado), 5-G (403 = sin permisos), 6-A (404 = no encontrado), 7-B (500 = error interno del servidor).

---

**3. Completar la tabla:**

| Acción | Verbo | URL | ¿Body? |
|---|---|---|---|
| Obtener todos los productos | GET | `/productos` | No |
| Obtener el producto con ID 42 | GET | `/productos/42` | No |
| Crear un producto nuevo | POST | `/productos` | Sí (datos del producto) |
| Actualizar completamente el producto 42 | PUT | `/productos/42` | Sí (objeto completo) |
| Cambiar solo el precio del producto 42 | PATCH | `/productos/42` | Sí (solo el campo precio) |
| Eliminar el producto 42 | DELETE | `/productos/42` | No |

---

**4. Cohesión y acoplamiento:**

Cohesión mide qué tan enfocadas están las responsabilidades dentro de un servicio. Acoplamiento mide cuánto depende un servicio de otros. En microservicios se busca alta cohesión y bajo acoplamiento para que cada servicio sea independiente: si modifico uno, los demás no se rompen; si un servicio cae, el resto sigue funcionando; y cada equipo puede trabajar sobre su servicio sin pisar a otros.

Ejemplo de mala separación: tener un microservicio de "cancelación de vuelos" que para funcionar necesita llamar obligatoriamente al servicio de "reservas", al de "facturación" y al de "notificaciones" en ese orden, y si alguno falla se rompe todo. Eso es alto acoplamiento — los servicios son "micro" en nombre pero están tan atados entre sí que funcionan como un monolito distribuido.

---

**5. Escenario peluquería:**

a) **Monolito.** Es una persona sola, con presupuesto mínimo y 2 semanas para tener algo funcionando. Montar microservicios o BFF sería sobrediseñar: más tiempo de desarrollo, más complejidad de deploy, más infraestructura que mantener — todo innecesario para validar la idea.

b) **Sí, consideraría migrar a microservicios.** Con 50 peluquerías, 10 desarrolladores tocando el mismo código, y probablemente distintas funcionalidades creciendo (turnos, pagos, notificaciones, reportes), un monolito se vuelve difícil de mantener. Separar en servicios permitiría que cada subequipo trabaje de forma independiente, deployar sin afectar a los demás, y escalar los componentes que más demanda tengan. Pero la migración tiene costo, así que es una decisión de negocio.

---

**6. API de biblioteca:**

| Verbo | URL | Descripción |
|---|---|---|
| GET | `/libros` | Obtener todos los libros |
| GET | `/libros/5` | Obtener el libro con ID 5 |
| POST | `/libros` | Crear un libro nuevo (body con título, ISBN, etc.) |
| DELETE | `/libros/5` | Eliminar el libro con ID 5 |
| GET | `/autores/3/libros` | Obtener todos los libros del autor con ID 3 (recurso anidado) |
| POST | `/prestamos` | Crear un préstamo nuevo (body con ID del libro, ID del usuario, fecha) |
| GET | `/prestamos?estado=activo` | Obtener todos los préstamos activos (query param para filtrar) |

---

**7. Códigos de respuesta:**

a) **404 Not Found.** El recurso (libro 999) no existe.

b) **400 Bad Request.** El request está mal formado: falta un campo obligatorio.

c) **401 Unauthorized.** El usuario no está autenticado (no se logueó).

d) **403 Forbidden.** El usuario está autenticado pero no tiene permisos de admin para eliminar libros.

e) **500 Internal Server Error.** El problema es del servidor (la conexión a la base de datos se cayó), no del cliente.

f) **200 OK** con un body que contiene una lista vacía (`[]`). El request está bien formado y el servidor respondió correctamente — simplemente no hay libros cargados. No es un 404 porque el recurso `/libros` sí existe, solo que está vacío.

---

**8. Escenario BFF:**

a) Sin BFF, el frontend tendría que pegarle directamente a los tres backends (restaurantes, pedidos, pagos), conocer la API de cada uno, procesar tres respuestas diferentes, y combinar los datos para armar la pantalla. Si un backend cambia su formato de respuesta, hay que actualizar el frontend.

b) Con BFF: el frontend le pega a un solo endpoint del BFF (ej: `GET /resumen-pedido/123`). El BFF se encarga de pegarle internamente a los tres backends, juntar la información de restaurante + pedido + pago, transformarla en un formato unificado, y devolvérsela al frontend lista para mostrar.

c) Ventaja: simplifica el frontend (una sola pegada, un solo formato), y si un backend cambia, solo hay que actualizar el BFF sin tocar el front. Desventaja: es un componente más que mantener, deployar y monitorear — agrega complejidad a la infraestructura.

---

**FIN DE LA AUTOEVALUACIÓN — SEMANA 2 TEORÍA**
