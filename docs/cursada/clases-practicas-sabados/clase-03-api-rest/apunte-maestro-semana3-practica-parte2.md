# Apunte Maestro — Semana 3 Práctica, Parte 2

## REST y consumo de APIs con Postman

> **Semana 3 — Sábado 11/04 — Profes: Juani (lidera), Valen (soporte en chat)**
>
> **Sobre esta parte:** Segunda de tres partes del apunte de la semana. En la Parte 1 vimos HTTP como protocolo. Acá vemos **REST**, una convención de diseño para construir APIs sobre HTTP, y usamos **Postman** para consumir APIs existentes. La Parte 3 pasa al desarrollo del backend con Express.

---

## 0. Conexión con la Parte 1

En la Parte 1 vimos HTTP como protocolo: cómo se estructura un request y una response, los verbos, los códigos de estado. Pero HTTP por sí solo **no te dice cómo diseñar tu API**. Te da las herramientas (verbos, códigos, headers) pero no las reglas de cómo combinarlas.

Ahí aparece **REST**: una convención que dice *"si querés que tu API sea clara, predecible y fácil de usar, seguí estas reglas sobre cómo diseñar URLs y usar los verbos HTTP."*

REST no es un protocolo ni una obligación técnica. Es una guía de diseño.

---

## 1. ¿Qué es una API? 🟡

Antes de entrar en REST, hay que tener claro qué es una API en general.

**API** (Application Programming Interface, Interfaz de Programación de Aplicaciones) es un conjunto de reglas y protocolos que definen **cómo dos programas se comunican entre sí**.

La idea clave: una API es el **contrato público** que un sistema expone para que otros sistemas interactúen con él, **sin necesidad de saber cómo está implementado por dentro**.

### Analogía

Piensa en un bar. Vos como cliente tenés una **API** con el bar: la carta. La carta lista qué podés pedir y cómo (por nombre, en voz alta, señalando, etc.). Vos no sabés cómo se cocina por dentro, qué marca de ingredientes usan, quién cocina. Solo sabés qué podés pedir y qué vas a recibir. Esa abstracción es la API del bar.

Una API de software funciona igual: vos le mandás un pedido en el formato que espera, y te devuelve una respuesta según reglas definidas, sin que sepas cómo está armado por dentro.

### Tipos de APIs que existen

Las APIs no son solo web:

- **APIs de sistema operativo:** POSIX, Win32 (cómo los programas hablan con el OS).
- **APIs de bibliotecas:** Java Stream API, DirectX.
- **APIs web:** las que nos interesan — expuestas por HTTP, consumibles desde cualquier cliente de red.

En esta materia, cuando decimos "API", nos referimos a **API web sobre HTTP**.

---

## 2. ¿Qué es REST? 🔴

**REST** = **Representational State Transfer** (Transferencia de Estado Representacional).

**Respuesta directa:** REST es un estilo arquitectónico para diseñar APIs web que define convenciones sobre cómo estructurar las URLs, usar los verbos HTTP, y manejar los recursos. **No es un protocolo**, es una convención.

### Características principales

1. **Cliente-servidor:** la API corre sobre HTTP, así que hereda este modelo.
2. **Sin estado (stateless):** cada request tiene toda la información necesaria. El servidor no guarda estado de sesión entre peticiones.
3. **Los recursos son lo central:** todo gira alrededor de **recursos**, identificados por URLs.
4. **Los verbos HTTP definen la acción:** no es la URL la que dice qué hacer, son los verbos.
5. **Representación flexible:** los datos se intercambian en un formato (típicamente JSON, a veces XML).

### Lo importante para entender bien

> **REST no es un protocolo, es una convención.** Si no la seguís, tu API va a funcionar igual, pero va a ser menos predecible y más difícil de usar. Seguir REST no te da nada "técnicamente" — te da buen diseño.

La cátedra espera que sigas REST en el TP. Si no lo hacés, la API funcionará pero te van a bajar puntos.

### ¿Qué significa "RESTful"?

Una API es **RESTful** cuando cumple todas (o la mayoría) de las convenciones REST. Es el adjetivo que se usa para describir APIs "bien diseñadas según REST". Las APIs que cumplen parcialmente o mezclan estilos se dicen "inspiradas en REST" o "REST-like".

> **Para el parcial, si te preguntan:** *REST es una convención de diseño de APIs sobre HTTP que organiza todo alrededor de recursos, usa los verbos HTTP para definir acciones, y devuelve datos en formatos como JSON o XML. No es un protocolo, es un estilo.*

---

## 3. Recursos: el concepto central de REST 🔴

En REST, todo gira alrededor de **recursos**. Un recurso es cualquier entidad que tu API expone: un usuario, un producto, una orden, un comentario, una imagen.

### Identificación por URL

Cada recurso (o colección de recursos) se identifica con una URL. Convenciones clave:

- **Sustantivos, no verbos.** La URL describe *qué* recurso, no *qué acción* ejecutar. ❌ `/crearUsuario` ✓ `/usuarios`.
- **En plural.** Las colecciones van en plural: `/usuarios`, `/productos`, `/ordenes`. No `/usuario`, `/producto`.
- **Identificador para recursos específicos.** Se accede a un recurso concreto agregando un id al path: `/usuarios/42` es "el usuario con id 42".

### La acción la dice el verbo, no la URL

Este es el punto central de REST:

- ❌ **Anti-REST:** `GET /obtenerProductos`, `POST /crearProducto`, `DELETE /borrarProducto/5`
- ✓ **REST:** `GET /productos`, `POST /productos`, `DELETE /productos/5`

La URL identifica el recurso; **el verbo HTTP dice qué hacer con él**. La misma URL `/productos` puede usarse para listar (GET), crear (POST), o borrar todo (DELETE) — el servidor distingue por el método.

Esto tiene ventajas enormes:
- La URL queda limpia y predecible.
- Si conocés los verbos, adivinás cómo usar cualquier API RESTful sin leer docs.
- Se pueden usar los mismos endpoints con distintos verbos para distintas operaciones.

> **Para el parcial, si te preguntan:** *En REST, las URLs son sustantivos en plural que identifican recursos. Los verbos HTTP definen la acción sobre esos recursos. `/productos` no es "obtener productos", es "la colección de productos"; lo que hagas con ella depende del verbo.*

---

## 4. Mapeo típico de operaciones CRUD en REST 🔴

**CRUD** son las cuatro operaciones básicas sobre datos: **Create, Read, Update, Delete**. REST las mapea directamente a verbos HTTP:

| Operación | Verbo HTTP | URL típica (ejemplo con "users") | Código de respuesta |
|---|---|---|---|
| **Leer todos** | GET | `/users` | 200 OK |
| **Leer uno** | GET | `/users/1` | 200 OK |
| **Crear** | POST | `/users` | 201 Created |
| **Modificar total** | PUT | `/users/1` | 200 OK |
| **Modificar parcial** | PATCH | `/users/1` | 200 OK |
| **Eliminar** | DELETE | `/users/1` | 204 No Content |

Lee el patrón:

- **Para operar sobre la colección completa**, usás la URL sin id: `/users`.
  - GET → listar.
  - POST → crear.
- **Para operar sobre un recurso individual**, usás la URL con id: `/users/1`.
  - GET → obtener ese.
  - PUT/PATCH → modificar ese.
  - DELETE → borrar ese.

### Body en cada verbo

- **GET /users** → sin body. Respuesta: array de usuarios.
- **GET /users/1** → sin body. Respuesta: objeto del usuario.
- **POST /users** → body con los datos del usuario nuevo. Respuesta: el usuario creado (con su id asignado).
- **PUT /users/1** → body con el usuario completo actualizado. Respuesta: el usuario actualizado.
- **PATCH /users/1** → body solo con los campos a modificar. Respuesta: el usuario actualizado.
- **DELETE /users/1** → sin body. Respuesta: sin contenido (204).

---

## 5. URLs: las tres partes 🟡

Una URL completa tiene tres partes:

```
https://api.megasuper.com  /v1/productos/7  ?categoria=Bebidas&precio_lt=3000
└──── dominio/servidor ────┘└─── path ────┘└──── query string ────┘
```

### 5.1 Dominio

Identifica al servidor en Internet. **No es parte del protocolo HTTP en sí**, sino de cómo funciona el enrutamiento de Internet. Desde el punto de vista de REST, el dominio importa poco.

### 5.2 Path

La parte obligatoria de la URL, después del dominio. Identifica el recurso o colección. Puede incluir **variables de ruta** (path variables): partes del path que representan valores dinámicos.

Ejemplos:
- `/productos` → la colección de productos.
- `/productos/7` → el producto con id 7. El `7` es una path variable.
- `/usuarios/42/direcciones` → las direcciones del usuario 42 (recurso anidado).
- `/usuarios/42/direcciones/3` → la dirección 3 del usuario 42.

### 5.3 Query string

Opcional. Va después de un `?` y contiene pares **clave=valor** separados por `&`. Se usan principalmente para filtros, ordenamientos y paginación.

Ejemplos:
- `/productos?categoria=Bebidas` → filtro por categoría.
- `/productos?precio_lt=1000&categoria=Alimentos` → dos filtros combinados.
- `/usuarios?ordenar=nombre&direccion=asc` → ordenamiento.
- `/productos?pagina=2&limite=10` → paginación.

### Path variable vs query param: ¿cuál usar?

Regla práctica:

| Usás path variable | Usás query param |
|---|---|
| Para **identificar** un recurso específico | Para **filtrar, ordenar o modificar** una búsqueda |
| `/productos/7` | `/productos?categoria=X` |
| `DELETE /usuarios/100` | `GET /usuarios?edad_min=18` |

El criterio final: si el valor es **parte de la identidad** del recurso, va en el path. Si es un **modificador opcional** de la consulta, va en query.

> **Para el parcial, si te preguntan:** *Path variables (ej: `/productos/:id`) identifican recursos específicos; query params (ej: `?categoria=X`) modifican búsquedas. Usar path para identidad, query para filtros.*

---

## 6. Formato de intercambio: JSON vs XML 🟡

REST no obliga a usar un formato específico para el body. Los dos más comunes son JSON y XML. En 2026, el estándar de facto es JSON.

### 6.1 JSON

**JSON** (JavaScript Object Notation) es el formato dominante en APIs modernas.

Ejemplo:

```json
{
  "id": 2,
  "email": "janet.weaver@reqres.in",
  "first_name": "Janet",
  "last_name": "Weaver",
  "friends": ["John", "Jenny"]
}
```

Ventajas:
- **Compacto:** menos caracteres que XML para representar lo mismo.
- **Legible:** fácil de leer para humanos y para máquinas.
- **Natural en JavaScript:** literalmente es la sintaxis de objetos JS.
- **Soporte universal:** todos los lenguajes tienen librerías para parsearlo.

### 6.2 XML

Formato más antiguo, basado en etiquetas tipo HTML.

Ejemplo del mismo dato:

```xml
<User>
  <id>2</id>
  <email>janet.weaver@reqres.in</email>
  <first_name>Janet</first_name>
  <last_name>Weaver</last_name>
</User>
```

Desventajas comparado con JSON:
- Requiere el doble de caracteres aproximadamente.
- Más verboso visualmente.
- Consume más ancho de banda (en sistemas con millones de requests esto pesa).

XML sigue en uso en sistemas corporativos antiguos, algunos servicios gubernamentales, y estándares como SOAP. Para APIs nuevas, JSON es la elección por default.

### Content-Type

El formato se declara en el header `Content-Type`:
- `application/json` para JSON.
- `application/xml` para XML.

Así el cliente sabe cómo parsear el body.

> **Para el parcial, si te preguntan:** *JSON y XML son formatos de intercambio típicos en REST. JSON es preferido hoy por ser más compacto y natural en JavaScript. XML es más viejo y verboso pero sigue usándose en sistemas legacy.*

---

## 7. Conversaciones importantes que pasaron en clase 🟡

Durante la clase hubo varias discusiones valiosas sobre casos límite del diseño REST. Las condenso acá.

### 7.1 ¿Cuándo devolver 200 con array vacío vs 404?

Caso: un cliente hace `GET /productos?categoria=X` y no hay productos de esa categoría.

**Respuesta correcta:** 200 con `[]` (array vacío).

**Por qué:** la URL `/productos` existe, la búsqueda se ejecutó correctamente, simplemente no hay resultados que matcheen. No es "no encontré el recurso", es "encontré cero resultados para ese filtro". 404 se reserva para cuando el recurso específicamente identificado no existe (`GET /productos/999` con id 999 inexistente).

### 7.2 ¿403 o 404 cuando no hay permisos?

Caso: un usuario intenta acceder a un recurso que existe pero sobre el que no tiene permisos.

- **403 Forbidden** técnicamente es lo más preciso: "existe pero no podés".
- **404 Not Found** se usa a veces por seguridad, para no revelar que el recurso existe.

Ambas opciones son válidas según el contexto. Si la existencia del recurso es pública, 403. Si querés ocultar la existencia misma, 404.

### 7.3 Recurso anidado vs query param

Caso: querés obtener todos los posts de un usuario específico.

Dos diseños posibles:
1. **Recurso anidado:** `GET /usuarios/42/posts`
2. **Query param:** `GET /posts?userId=42`

Las dos son aceptables. La primera enfatiza la relación (posts pertenecen al usuario); la segunda es un filtro más. Si necesitás múltiples filtros (por usuario, por fecha, por categoría), la opción 2 escala mejor. Si la relación es fuerte y el filtro único, la opción 1 expresa mejor la semántica.

### 7.4 GraphQL: un adelanto (para que el nombre te suene)

Durante la clase apareció brevemente el término **GraphQL**. Es otro estilo de API, distinto a REST. En GraphQL, el cliente puede pedir **exactamente los campos que necesita** en una sola petición, sin traer datos extra.

Ejemplo conceptual: en REST, `GET /usuarios/42` te trae TODO del usuario. En GraphQL, el cliente dice *"quiero solo el nombre y el email de este usuario"* y el servidor devuelve solo eso.

No lo usamos en la materia (la cátedra mencionó que quizás en el segundo cuatrimestre), pero conviene que el nombre te suene.

### 7.5 La desventaja de "REST puro"

Una discusión que levantó Juani en clase: una de las desventajas de una API 100% RESTful es que podés terminar haciendo **muchas peticiones para obtener info relacionada**. Ejemplo: traés un post, y después tenés que hacer otro GET al usuario autor, y otro a los comentarios, etc. Cada recurso es una petición.

GraphQL soluciona esto porque el cliente puede pedir todo junto. En REST puro, se mitiga con buen diseño de endpoints (recursos anidados, expansión opcional, etc.), pero es una limitación conocida.

---

## 8. Postman: el cliente HTTP que vas a usar todo el cuatrimestre 🔴

**Postman** es una aplicación que te permite armar y ejecutar peticiones HTTP manualmente. Es tu herramienta principal para probar tu API mientras la desarrollás.

### Por qué es importante

Un navegador web solo hace GETs fácilmente. Para hacer un POST con body JSON, un PUT, un DELETE, o agregar headers custom, un navegador no alcanza. Postman te da una interfaz visual para construir cualquier tipo de petición HTTP.

En términos de REST: Postman es **tu lado cliente** mientras desarrollás tu API. Armás peticiones, las mandás, y ves qué responde tu servidor.

### Lo que Postman te permite hacer

- Elegir método (GET, POST, PUT, PATCH, DELETE, etc.).
- Ingresar una URL con path y query params.
- Configurar headers custom (Authorization, Content-Type, etc.).
- Adjuntar un body (JSON, form-data, texto plano, etc.).
- Enviar la petición y ver:
  - El código de estado de la respuesta.
  - Los headers de respuesta.
  - El body de respuesta (con formato automático si es JSON).
- Guardar peticiones en **colecciones** para reutilizarlas.

### Flujo típico en la clase

Juani fue usando Postman contra **JSONPlaceholder**, una API pública de práctica (`https://jsonplaceholder.typicode.com`). Iba armando requests con distintos verbos y viendo cómo respondía.

---

## 9. JSONPlaceholder: caso práctico visto en clase 🟡

**JSONPlaceholder** es una API pública que expone recursos falsos (posts, comentarios, usuarios) para practicar. No guarda cambios reales (cuando hacés un POST o DELETE, devuelve una respuesta "como si" se hubiera hecho, pero no persiste).

En clase se vieron estos ejemplos:

### 9.1 GET de todos los posts

```
GET https://jsonplaceholder.typicode.com/posts
```

Respuesta: array de 100 posts. Código 200.

Mismo resultado si ponés esa URL en el navegador, porque el navegador hace GET por default.

### 9.2 GET de un post específico

```
GET https://jsonplaceholder.typicode.com/posts/1
```

Path variable `1` en la URL. Respuesta: objeto del post con id 1. Código 200.

Si pedís un id que no existe (ej: `/posts/999`), respuesta: 404.

### 9.3 POST para crear un post

```
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "Mi post nuevo",
  "body": "contenido",
  "userId": 1
}
```

Respuesta: el post creado, con un `id` asignado (101). Código 201.

(Al ser API de práctica, no lo guarda realmente — si hacés GET al 101 después, no lo encontrás. Pero la mecánica de la respuesta es idéntica a una API real.)

### 9.4 PUT para modificar total

```
PUT https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json

{
  "title": "Nuevo título",
  "body": "Nuevo cuerpo",
  "userId": 1
}
```

Respuesta: el post 1 actualizado. Código 200.

### 9.5 PATCH para modificar parcial

```
PATCH https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json

{
  "title": "Solo cambio el título"
}
```

Respuesta: el post 1 con el título modificado, resto igual. Código 200.

### 9.6 DELETE

```
DELETE https://jsonplaceholder.typicode.com/posts/1
```

Sin body. Respuesta: código 200 (algunas APIs devuelven 204). Sin contenido significativo.

---

## 10. Patrones a notar cuando uses Postman 🟡

### 10.1 Status bien arriba

El primer dato que mirás cuando llega la respuesta es el **código de estado** (esquina superior derecha en Postman). Te dice inmediatamente si la petición fue exitosa o no. Si esperabas 201 y recibiste 400, ya sabés que algo en el body está mal.

### 10.2 Body formateado

Postman auto-formatea el body de respuesta si es JSON. Los campos aparecen indentados y con colores, no como un string apretado. Es una ayuda visual enorme para leer.

### 10.3 Colecciones

Podés guardar tus requests en una **colección** (nombre del proyecto, ej: "MegaSuper") y organizarlas. En clase Juani creó la colección `Mega` y fue agregando requests: healthcheck, productos, productos por id, post de producto, etc.

Esto te permite:
- Ejecutar la misma request rápido (sin re-tipearla).
- Compartir la colección con tu equipo (exportás un archivo JSON con todas las requests).
- Tener documentación viva de tu API.

### 10.4 Variables de entorno

Postman permite definir variables como `{{baseUrl}}`, `{{token}}`, etc., para no repetir `http://localhost:3000` en cada request. Cambiás el valor una vez y se actualiza todo. No lo vas a usar ahora pero conviene saber que existe.

---

## 11. Resumen compacto para repaso rápido

| Concepto | Dato clave |
|---|---|
| API | Contrato que expone un sistema para que otros interactúen con él |
| REST | Convención de diseño de APIs sobre HTTP |
| RESTful | API que cumple con las convenciones REST |
| Recurso | Entidad que expone la API (producto, usuario, etc.) |
| URL | Identifica un recurso: dominio + path + query string |
| Verbos y URLs | La URL identifica el recurso; el verbo define la acción |
| Convenciones de URL | Sustantivos, en plural, sin verbos (`/productos`, no `/crearProducto`) |
| Path variable | Parte dinámica del path (`/productos/:id`). Para identificar. |
| Query param | Después del `?` (`?categoria=X`). Para filtrar/ordenar. |
| Formato | JSON dominante hoy; XML existe en sistemas legacy |
| Content-Type | Header que declara el formato del body |
| Postman | Cliente HTTP para probar APIs mientras desarrollás |
| JSONPlaceholder | API pública de práctica con posts, users, etc. |

---

## Checkpoint de Parte 2

Antes de pasar a la Parte 3, respondete:

1. ¿REST es un protocolo o una convención? ¿Qué implicaciones tiene esa distinción?
2. ¿Cuál es la diferencia entre `/crearUsuario` y `/usuarios` desde el punto de vista de REST? ¿Por qué la segunda es correcta?
3. ¿Por qué en REST las URLs son sustantivos en plural y no verbos?
4. Si querés obtener el producto con id 5, ¿cómo es el request completo?
5. Si querés listar todos los productos de categoría "Bebidas" y precio menor a 1000, ¿cómo sería la URL?
6. ¿Cuándo usás path variable y cuándo query param?
7. ¿Por qué JSON se prefiere sobre XML en APIs modernas?
8. Si consumís una API y recibís un 201 como respuesta a un POST, ¿qué significa?
9. Un cliente hace GET a tu API con un filtro que no matchea nada, ¿le devolvés 404 o 200 con array vacío?
10. ¿Qué es Postman y por qué no alcanza con un navegador para probar tu API?

Las respuestas consolidadas están en el **complemento-semana3-practica**.

---

## Qué viene en la Parte 3

**Parte 3 — Desarrollo del backend con Express + Zod.** La parte más técnica y la más importante para el TP. Vamos a construir desde cero nuestra propia API REST: el servidor con Express, la validación de datos con Zod, los endpoints CRUD del MegaSuper, y el análisis del código real visto en clase con sus bugs y arreglos. Todo lo que vimos en teoría (Parte 1) y consumo (Parte 2) ahora lo **escribimos nosotros**.

---

**FIN DE PARTE 2**
