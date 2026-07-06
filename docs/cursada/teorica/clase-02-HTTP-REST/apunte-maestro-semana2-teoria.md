# Apunte Maestro — Semana 2 Teoría (Martes 07/04)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## 1. Arquitectura de Software 🔴

La arquitectura de software es una descripción de la solución completa de un sistema: comprende decisiones de tecnología, diseño, infraestructura e incluso hardware. Todo eso está íntimamente relacionado y forma un sistema.

Lo clave: **la arquitectura se define a partir de los requerimientos funcionales y no funcionales.** No se elige una arquitectura "porque está de moda" ni se sobrediseña "por si acaso". Siempre depende del contexto: qué necesita el cliente, para dónde va la empresa, cuánto presupuesto y tiempo hay.

Los profes insistieron mucho en esto durante la clase: no sobrediseñar. Si necesitás una clase sola, hacé una clase sola — no metas herencias y abstracciones "por si el día de mañana las necesito". Ese día de mañana probablemente no llegue, y cuando llegue se refactoriza. Esto conecta con el principio **KISS (Keep It Simple, Stupid)** que van a ver (o ya vieron) en Diseño.

> 🔵 **Conexión con Diseño:** cohesión, acoplamiento y KISS son conceptos que se profundizan en esa materia. Acá se usan como herramientas para tomar decisiones de arquitectura.

---

## 2. Modelo Cliente-Servidor 🔴

La base de casi todo lo que van a ver en la materia:

**Cliente:** quien pide recursos o envía órdenes. Generalmente es una aplicación frontend (web o mobile) — lo que el usuario ve e interactúa.

**Servidor:** quien recibe las peticiones del cliente, las procesa y responde. Generalmente es una aplicación backend.

La comunicación siempre es: el cliente envía un **request** (petición) → el servidor procesa → el servidor devuelve un **response** (respuesta). Nunca al revés: el servidor no "llama" al cliente espontáneamente (al menos en el modelo HTTP clásico).

Ejemplo concreto que dieron: vos entrás a Mercado Libre y buscás "remeras". Tu navegador (cliente/frontend) le envía un request al servidor (backend) pidiendo todos los productos de tipo remera. El backend va a la base de datos, recolecta la información y se la devuelve al frontend para que la muestre.

---

## 3. Tipos de Arquitectura 🔴

### Monolito

Un solo servidor que hace todo. Todo el código vive junto en una sola aplicación: la lógica de negocio, el acceso a datos, las rutas, todo. Tiene **alto acoplamiento** (las partes dependen mucho entre sí) y potencialmente **baja cohesión** (un mismo componente tiene muchas responsabilidades mezcladas).

**¿Está mal hacer un monolito?** No. Depende del contexto. Los profes fueron explícitos en esto: casi toda startup arranca con un monolito. Si tenés que hacer un MVP para validar una idea, o un equipo chico de 2-3 personas, un monolito es la decisión correcta. Sobrediseñar con microservicios desde el día uno es gastar tiempo y plata en complejidad que no necesitás.

### Microservicios

El monolito se divide en múltiples servicios pequeños, cada uno con una **responsabilidad acotada**. Se busca **alta cohesión** (cada servicio hace una cosa bien definida) y **bajo acoplamiento** (los servicios dependen lo menos posible entre sí).

**Cohesión:** mide qué tan relacionadas y enfocadas están las responsabilidades dentro de un servicio. Alta cohesión = el servicio hace una cosa y la hace bien.

**Acoplamiento:** mide el grado de dependencia entre servicios. Bajo acoplamiento = si cambio un servicio, los demás no se rompen.

Ejemplo de Despegar: en vez de tener una sola aplicación que vende vuelos, hoteles, autos y maneja cancelaciones, cambios y facturación, se separa en: un servicio de reservas, uno de cancelaciones, uno de facturación, etc. Cada uno tiene su responsabilidad clara.

**¿Cuándo migrar de monolito a microservicios?** Cuando el equipo crece (de 3 personas a 20-40 tocando el mismo código), cuando los deploys se vuelven complicados, cuando un cambio en una parte rompe otra. Pero la migración tiene costo (plata y tiempo), así que también es una decisión de negocio.

Los profes contaron un caso real: en Despegar tenían un microservicio que existía desde hace 8 años, no hacía nada útil (solo pasaba datos de un servicio a otro), costó mucho tiempo crearlo y mucho tiempo borrarlo. Consecuencia del sobrediseño.

### Backend-for-Frontend (BFF)

Un servidor intermedio entre el frontend y los backends reales. El cliente le habla al BFF, y el BFF se encarga de hablar con los backends que correspondan.

**¿Para qué sirve?** Para que el frontend no tenga que saber cómo pegarle a 5 backends distintos, procesar cada respuesta de forma diferente, y manejar toda esa complejidad. El BFF abstrae eso: el front le pega a un solo lugar, y el BFF "mastica" la información — junta datos de varios servicios, los transforma, y le devuelve al front algo listo para mostrar.

También sirve para seguridad: no exponés todos tus backends directamente a internet, sino que el BFF actúa como capa intermedia.

**Regla importante:** cada frontend tiene su propio BFF. No tiene sentido un BFF compartido entre muchos fronts, porque entonces deja de ser un "backend para el frontend" y se convierte en un backend más. Cada BFF "mastica" la información específica que su frontend particular necesita.

Ejemplo de Despegar: tenían un frontend compartido por 4 equipos, cada equipo con su propio backend. El BFF recibía las peticiones del front y las distribuía al backend correcto de cada equipo.

> **Para el parcial, si te preguntan:**
> *¿Qué diferencia hay entre arquitectura monolítica y de microservicios? ¿Cuándo conviene cada una?*
> En una arquitectura monolítica, toda la aplicación vive en un solo servidor con alto acoplamiento entre sus partes. En microservicios, se divide en múltiples servicios pequeños con alta cohesión (cada uno con una responsabilidad definida) y bajo acoplamiento (mínima dependencia entre servicios). El monolito conviene para proyectos chicos, MVPs o equipos pequeños. Los microservicios convienen cuando el equipo y el proyecto crecen y se necesita escalar, pero implican mayor complejidad de mantenimiento. La decisión depende del contexto, los requerimientos y los recursos disponibles.

---

## 4. Comunicación entre Cliente y Servidor: HTTP 🔴

Cliente y servidor se comunican mediante un **protocolo de comunicación**: un conjunto de reglas que definen cómo se hablan, qué formato usan, qué se puede pedir y qué se puede responder.

El protocolo que vamos a usar en la materia (y el más usado en la web) es **HTTP (HyperText Transfer Protocol)**. Define la estructura del mensaje: verbo, URL, headers, body, códigos de respuesta.

El flujo siempre es: **Request** (del cliente al servidor) → **Response** (del servidor al cliente).

Un request HTTP tiene: URL (a dónde le pego), Method/verbo (qué quiero hacer), Headers (metadata), y opcionalmente Body (datos adicionales).

Un response HTTP tiene: Status Code (código de resultado), Headers (metadata), y opcionalmente Body (datos de respuesta).

> 🟡 **Dato de clase:** REST es **stateless** (sin estado). Cada request es independiente — el servidor no "recuerda" requests anteriores. Si el request 2 necesita información del request 1, esa información tiene que viajar explícitamente (por headers, cookies, tokens, etc.). Esto es importante para entender por qué existen las cookies y los tokens de autenticación.

---

## 5. Formatos de Mensaje 🟡

Cuando cliente y servidor se intercambian datos, esos datos van en algún formato. Los tres que vieron en clase:

### JSON (JavaScript Object Notation)

El más usado en APIs modernas. Es un mapa de clave-valor, legible, liviano. Ejemplo:

```json
{
  "legajo": 1479999,
  "nombre": "Figo"
}
```

Ya lo conocés del entrenamiento de async/fetch. Es el formato que van a usar en el TP.

### XML (eXtensible Markup Language)

Usa etiquetas (tags) de apertura y cierre. Más verboso que JSON. Menos común en APIs modernas, pero sigue existiendo (el POM de Maven es XML, por ejemplo):

```xml
<alumno>
  <legajo>1479999</legajo>
  <nombre>Figo</nombre>
</alumno>
```

### YAML (Yet Another Markup Language)

Parecido a JSON pero con indentación en vez de llaves (como Python). Se usa en archivos de configuración: Docker Compose (`.yml`), GitHub Actions, etc.

```yaml
alumno:
  legajo: 123
  nombre: "..."
```

Lo importante no es memorizar los tres formatos, sino entender que la API define qué formato espera recibir y en qué formato responde. Eso se indica en los **headers** (Content-Type, Accept).

---

## 6. API y API REST 🔴

### ¿Qué es una API?

**API = Application Programming Interface.** Es un **contrato entre dos componentes** que define cómo se van a comunicar: qué se puede pedir, en qué formato, qué se va a recibir como respuesta.

La analogía que usaron en clase (y que es muy buena): es como la interfaz de una clase en OOP. Si tenés una clase `Pepita` con métodos `volar()` y `comer(gramos)`, esos métodos públicos son la "API" de Pepita — definen cómo interactuar con ella, qué parámetros recibe y qué devuelve. Una API HTTP es exactamente lo mismo pero entre servicios que se comunican por red.

Una API no tiene por qué ser REST. Hay APIs con distintos estilos (REST, RPC, GraphQL, etc.). Pero en la materia el foco es REST.

### REST (Representational State Transfer)

Es un estilo de arquitectura para APIs que define reglas específicas. Una API que cumple estas reglas se llama **RESTful**.

**Regla fundamental: se trabaja con recursos, no con acciones.** Las URLs describen sustantivos (recursos), no verbos (acciones).

Correcto (REST): `/cursos/K3553/estudiantes`
Incorrecto (sería RPC): `/obtenerEstudiantesDeCurso`

**Los recursos van en plural** por convención: `/cursos`, `/estudiantes`, `/reservas`.

### Estructura de una URL REST

```
host/cursos/K3553/estudiantes?orderBy=surnameDesc&filterBy=surname
|________| |_______________| |___________________________________|
 dominio    path variables              query params
```

- **Path variables:** identifican recursos específicos dentro de la jerarquía. Van de lo más general a lo más particular: `/cursos` → `/cursos/K3553` → `/cursos/K3553/estudiantes` → `/cursos/K3553/estudiantes/42`.
- **Query params:** parámetros opcionales para filtrar, ordenar, paginar. Van después del `?` separados por `&`.

> **Para el parcial, si te preguntan:**
> *¿Qué es una API? ¿Qué significa que sea RESTful?*
> Una API (Application Programming Interface) es un contrato entre dos componentes que define cómo se comunican: qué se puede pedir, en qué formato y qué se espera como respuesta. Una API es RESTful cuando sigue las reglas de REST: trabaja con recursos (sustantivos, no verbos) en las URLs, usa verbos HTTP para las acciones (GET, POST, PUT, DELETE), los recursos van en plural, y es stateless (cada request es independiente).

---

## 7. Verbos HTTP y CRUD 🔴

Los verbos HTTP definen **qué acción** queremos hacer sobre un recurso. Se mapean al modelo CRUD (Create, Read, Update, Delete):

**GET** → Obtener/leer recursos. No lleva body. Un GET a `/cursos` devuelve todos los cursos. Un GET a `/cursos/K3553` devuelve ese curso específico.

**POST** → Crear un recurso nuevo. Lleva body con los datos del recurso a crear. Un POST a `/cursos/K3553/estudiantes` con body `{"nombre": "Juan Carlos"}` crea un estudiante nuevo en ese curso.

**PUT** → Actualizar un recurso completo. Lleva body con el objeto entero (pisás todo). Un PUT a `/cursos/K3553/estudiantes/42` con body `{"legajo": 2, "nombre": "Juan Carlos"}` reemplaza todo el recurso.

**PATCH** → Actualizar parcialmente un recurso. Lleva body solo con los campos que querés modificar. Un PATCH con body `{"nombre": "Juan Carlos"}` cambia solo el nombre, el resto queda igual. Pensalo como un "parchecito".

**DELETE** → Eliminar un recurso. Un DELETE a `/cursos/K3553/estudiantes/42` elimina ese estudiante.

### Regla importante: GET no lleva body

Los profes lo dijeron literalmente: "Muere un gatito bebé cada vez que alguien hace un GET con body." Las herramientas ni te dejan hacerlo fácilmente — si tenés que hackear algo para mandar un body en un GET, algo estás haciendo mal.

### Baja lógica vs baja física

Cuando hacés un DELETE, no siempre se borra el registro de la base de datos. En muchos sistemas se hace una **baja lógica**: se marca como eliminado (por ejemplo, con un campo `activo: false`) pero la información se conserva. Así, si fue un error, se puede recuperar.

> **Para el parcial, si te preguntan:**
> *Dado un contexto, ¿qué verbo HTTP y qué ruta usarías?*
> Esto lo van a preguntar seguro (los profes lo dijeron explícitamente). Te van a dar una captura de pantalla de una app y pedirte que definas rutas REST con verbos. Ejemplo: "Botón de crear un alumno" → POST `/cursos/{id}/estudiantes` con body JSON conteniendo los datos. "Ver todos los productos" → GET `/productos`. "Eliminar un producto" → DELETE `/productos/{id}`.

---

## 8. Códigos de Respuesta HTTP 🔴

Cuando el servidor responde un request, incluye un **código de estado** (status code) que indica cómo salió la operación. Se agrupan en familias:

### Familia 2xx — Éxito

Todo salió bien. Los más comunes:

- **200 OK:** la operación se completó exitosamente. Típico de un GET exitoso: devuelve 200 + body con los datos pedidos.
- **201 Created:** se creó el recurso exitosamente. Típico de un POST exitoso: devuelve 201 (generalmente sin body, o con el recurso creado).
- **204 No Content:** la operación fue exitosa pero no hay nada que devolver en el body.

### Familia 4xx — Error del cliente

El servidor recibió el request pero hay un problema con lo que le mandaron:

- **400 Bad Request:** el request está mal formado. Ejemplo: mandaste un POST sin un campo obligatorio (falta el legajo).
- **401 Unauthorized:** no estás autenticado. No mandaste token o el token es inválido.
- **403 Forbidden:** estás autenticado pero no tenés permisos. Sos estudiante y querés borrar otro estudiante.
- **404 Not Found:** el recurso que pedís no existe. Ejemplo: GET `/cursos/K9999` y ese curso no existe.

### Familia 5xx — Error del servidor

El servidor se rompió al procesar el request:

- **500 Internal Server Error:** error genérico del servidor. Algo explotó internamente (una división por cero, un null no manejado, un bug).
- **504 Gateway Timeout:** el servidor estaba hablando con otro servicio (una base de datos, otro backend) y no le respondió a tiempo.

### Familia 3xx — Redirección

Menos comunes. Indican que el recurso se movió a otra ubicación. El servidor le dice al cliente "ya no estoy acá, pegale a esta otra URL". No van a usarlos en el TP.

> ⚠️ **Importante para parcial/final:** Los profes dijeron textualmente que hay un punto entero de REST y códigos de respuesta en el final. Te dan un contexto y tenés que decir qué código devolverías. Error típico: devolver 500 cuando un estudiante no tiene permisos (eso es un 403, no un 500 — el servidor no se rompió, simplemente rechazó la operación).

> **Para el parcial, si te preguntan:**
> *¿Qué código de respuesta devolverías si...?*
> Un usuario quiere eliminar un recurso pero no tiene permisos → **403 Forbidden** (error del cliente, no del servidor). Un POST llega sin un campo obligatorio → **400 Bad Request**. Un GET pide un recurso que no existe → **404 Not Found**. Un GET exitoso → **200 OK** + body con los datos. Un POST exitoso que crea un recurso → **201 Created**. El servidor explotó internamente → **500 Internal Server Error**.

---

## 9. Headers 🟡

Los headers son pares **clave:valor** que viajan junto con el request o el response. Son metadata: información sobre la información. Van antes del body.

### Headers automáticos (los pone el navegador/framework)

- **Host:** a qué dominio le estoy pegando.
- **User-Agent:** qué navegador/dispositivo está haciendo el request.
- **Content-Type:** qué formato tienen los datos que estoy enviando (ej: `application/json`).
- **Accept:** qué formatos acepto como respuesta.
- **Content-Length:** cuántos bytes tiene el body.

### Headers custom

Los equipos pueden definir headers propios para su API. Ejemplos que dieron en clase: un header `Authorization` con un token para identificarse (esto ya es estándar, `Authorization: Bearer <token>`), o un header custom para apuntar a un ambiente de prueba.

---

## 10. Cookies 🟡

Una cookie es un pequeño fragmento de datos que el servidor envía al cliente y el cliente guarda localmente. En cada request subsiguiente al mismo servidor, el cliente reenvía la cookie automáticamente.

**¿Para qué?** Para mantener estado en un protocolo que es stateless. REST no recuerda nada entre requests, pero con cookies podés:

- Mantener sesiones de usuario (login).
- Guardar preferencias (idioma, tema oscuro).
- Hacer tracking de actividad (qué productos viste, qué buscaste — esto es lo que usan Mercado Libre, Despegar, etc. para mandarte publicidad personalizada).

**Cookies de terceros:** cuando un sitio comparte tus cookies con otras empresas para hacer tracking cruzado. Es lo que genera el spam y los emails sospechosos. Por eso cuando un sitio te pide "aceptar cookies", conviene aceptar solo las obligatorias.

> 🟢 **Para el TP:** van a tener que implementar sesiones y tipos de usuario. Los profes dijeron que habrá una clase dedicada a cómo programar el inicio de sesión y la autenticación.

---

## 11. Framework vs Library 🟡

**Library (biblioteca):** una herramienta externa que importás y usás para algo puntual. Vos controlás cuándo y cómo la usás. No cambia la estructura de tu proyecto. Ejemplo: una librería de manejo de fechas, o Material UI para componentes de frontend.

**Framework (marco de trabajo):** mucho más que una biblioteca. Define **cómo tenés que trabajar** — te impone reglas, estructura de archivos, convenciones. Está presente en todo tu proyecto, no en un uso puntual. Ejemplo: Spring en Java (te dice cómo definir controllers, servicios, con annotations específicas), Next.js para React (te dice cómo estructurar las páginas, los archivos, el routing).

La diferencia clave: con una library, vos llamás a la library. Con un framework, el framework te llama a vos (inversión de control).

**¿Y React?** Es técnicamente una library. Pero en la práctica casi nadie usa React "pelado" — se usa a través de un framework como Next.js. Para el TP, van a usar React con Next.js.

> **Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia entre un framework y una library?*
> Una library es una herramienta externa que se importa para un uso puntual — el desarrollador controla cuándo y cómo usarla, sin que defina la estructura del proyecto. Un framework define un marco de trabajo completo: impone reglas, estructura y convenciones a todo el proyecto. Con una library, vos la llamás; con un framework, el framework te llama a vos (inversión de control).

---

## Checkpoint

1. ¿Qué es la arquitectura de software y qué la define?
2. Explicá el modelo cliente-servidor con un ejemplo concreto.
3. ¿Qué diferencia hay entre un monolito y microservicios? ¿Cuándo conviene cada uno?
4. ¿Qué es un BFF y qué problema resuelve?
5. ¿Qué es cohesión y acoplamiento? ¿Qué valores se buscan en microservicios?
6. ¿Qué es una API? ¿En qué se parece a la interfaz de una clase en OOP?
7. ¿Qué reglas define REST para las URLs? Dá un ejemplo de una URL RESTful y una que no lo sea.
8. Para cada verbo HTTP (GET, POST, PUT, PATCH, DELETE), explicá qué hace y si lleva body.
9. ¿Qué código de respuesta devolverías en cada caso: request exitoso que devuelve datos, recurso creado exitosamente, recurso no encontrado, request con campo obligatorio faltante, error interno del servidor?
10. ¿Cuál es la diferencia entre un framework y una library?

---

**FIN DEL APUNTE MAESTRO — SEMANA 2 TEORÍA**
