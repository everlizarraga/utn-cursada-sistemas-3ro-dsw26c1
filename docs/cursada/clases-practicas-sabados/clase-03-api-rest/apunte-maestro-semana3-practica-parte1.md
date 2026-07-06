# Apunte Maestro — Semana 3 Práctica, Parte 1

## HTTP: el protocolo debajo de toda la web

> **Semana 3 — Sábado 11/04 — Profes: Juani (lidera), Valen (soporte en chat)**
>
> **Sobre esta parte:** Primera de tres partes del apunte de la semana. Acá cubrimos el protocolo HTTP: qué es, cómo funciona, estructura de mensajes, métodos, códigos de estado. Es la base teórica sobre la que se apoya todo lo demás. La Parte 2 cubre REST y consumo con Postman; la Parte 3 cubre el desarrollo del backend con Express.

---

## Info operativa

- **Horario sábados:** 9:00 a ~11:30 virtual, todas las comisiones juntas.
- **Profes del sábado:** Juani y Valen. Ezequiel coordina.
- **Comunicación:** Discord para consultas.
- **Importante para el parcial:** el profe mencionó explícitamente que REST, verbos HTTP y códigos de respuesta son **tema asegurado de parcial**. Conviene dominar esto sin dudar.
- **Material subido al Drive:** grabaciones + slides + código.

---

## 0. Contexto de la clase y conexión con semanas previas

Esta es la primera clase donde nos metemos **de lleno en el backend real**. Hasta la semana 2 trabajamos con JavaScript puro: clases, polimorfismo, funciones sobre listas, Git, asincronismo. Todo eso son **herramientas** con las que vamos a construir ahora el backend del TP MegaSuper.

En la clase de teoría del martes (semana 2) ya vieron el modelo cliente-servidor, arquitectura de capas, intro a APIs REST, verbos HTTP, y códigos de respuesta desde la perspectiva conceptual. Esta clase del sábado **aterriza todo eso en código**: primero entendemos bien el protocolo HTTP (lo que se comunica entre cliente y servidor), después vemos cómo consumir una API REST con Postman, y finalmente construimos nuestra propia API REST con Node + Express.

La conexión es directa: lo que el martes se explica como *"el cliente manda un GET y el servidor responde con un JSON"*, el sábado lo escribimos línea por línea.

---

## 1. ¿Qué es HTTP? 🔴

**HTTP** (HyperText Transfer Protocol, Protocolo de Transferencia de Hipertexto) es el protocolo de comunicación sobre el que se construye prácticamente toda la web moderna. Es el idioma común que hablan **los clientes** (navegadores, apps móviles, otros servidores) y **los servidores web** para intercambiar información.

### Características principales

- Está basado en el modelo **cliente-servidor**: la comunicación siempre arranca del lado del cliente, que envía una solicitud; el servidor recibe, procesa, y responde.
- Es un protocolo de **aplicación**, dentro de la pila de protocolos de Internet. Corre sobre TCP (generalmente en el puerto **80** para HTTP y **443** para HTTPS).
- Es **stateless** (sin estado): cada petición es independiente. El servidor no recuerda peticiones anteriores del mismo cliente por sí solo. Para mantener estado se usan mecanismos adicionales como cookies o tokens.

### Analogía

HTTP es como una conversación por carta con reglas estrictas sobre cómo se escribe la carta. El cliente manda un sobre con un formato específico (solicitud), el servidor abre el sobre, entiende qué le pidieron, y responde con otro sobre con el mismo formato (respuesta). La carta va y vuelve — no hay una línea abierta permanente.

### HTTP vs HTTPS

- **HTTP** transmite datos en **texto plano**. Cualquiera que intercepte la conexión puede leer todo.
- **HTTPS** (HTTP Secure) usa **TLS/SSL** para cifrar los datos. La información viaja codificada y solo el destinatario puede descifrarla.

En la materia trabajamos con HTTP directo porque es suficiente para desarrollo local. En producción real, todo el tráfico pasa por HTTPS sin excepción.

> **Para el parcial, si te preguntan:** *HTTP es un protocolo de aplicación basado en el modelo cliente-servidor que corre sobre TCP (puerto 80 o 443 para HTTPS) y define cómo se intercambian datos en la web.*

---

## 2. Flujo básico de una comunicación HTTP 🔴

El ciclo completo, paso a paso:

1. El **cliente** (por ejemplo, un navegador) necesita acceder a un recurso. Construye una **solicitud HTTP** (*request*) con todo lo necesario para que el servidor entienda qué le pide.
2. El cliente envía esa solicitud por la red al **servidor**.
3. El servidor procesa la solicitud: mira qué método se usó, qué recurso se pidió, y ejecuta la lógica correspondiente.
4. El servidor construye una **respuesta HTTP** (*response*) con el resultado (o un código de error si algo falló).
5. El servidor envía la respuesta al cliente.
6. El cliente recibe la respuesta y hace lo que corresponde (renderizar la página, mostrar datos, actualizar la UI, etc.).

Esquemáticamente:

```
  Cliente                             Servidor
    │                                     │
    │──── Request (método + URL + ...) ──>│
    │                                     │  procesa
    │<── Response (código + datos) ───────│
    │                                     │
```

Un punto clave: **toda la conversación la inicia el cliente**. El servidor nunca le habla al cliente por su cuenta — solo responde a lo que le preguntan.

---

## 3. Estructura de un mensaje HTTP 🔴

Un mensaje HTTP (sea request o response) tiene **tres partes** bien definidas:

1. **Línea inicial** (distinta en request y en response).
2. **Headers** (encabezados): metadatos sobre la petición o respuesta.
3. **Body** (cuerpo): contenido útil, opcional.

Entre los headers y el body hay una línea vacía que funciona como separador.

### 3.1 Mensaje de petición (request)

Ejemplo de un GET al índice de una página:

```
GET /index.html HTTP/1.1         ← Línea de solicitud
Host: www.ejemplo.com            ← Headers
User-Agent: Mozilla/5.0
Accept: text/html, application/json
Authorization: Bearer abc123
                                 ← línea vacía
                                 ← (no hay body en GET)
```

**Línea de solicitud** (primera línea): tres cosas separadas por espacios:
- **Método** (verbo HTTP): `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **Path**: la ruta del recurso (`/index.html`, `/productos/7`, etc.).
- **Versión de HTTP**: `HTTP/1.1` (la más común hoy).

**Headers**: metadatos clave-valor. Los más típicos:
- `Host`: dominio al que va la petición.
- `User-Agent`: identifica al cliente (navegador, app, curl, etc.).
- `Accept`: formatos que el cliente acepta como respuesta.
- `Authorization`: credenciales, típicamente en formato `Bearer <token>`.
- `Cookie`: cookies guardadas del dominio.

**Body**: opcional. En `GET` y `DELETE` usualmente no hay body. En `POST`, `PUT`, `PATCH` sí va — es donde viajan los datos que se crean o modifican.

### 3.2 Mensaje de respuesta (response)

Ejemplo de una respuesta exitosa:

```
HTTP/1.1 200 OK                  ← Línea de respuesta
Content-Type: application/json   ← Headers
Content-Length: 143
Set-Cookie: session=xyz

{"id": 1, "nombre": "Coca"}      ← Body
```

**Línea de respuesta**: tres cosas:
- **Versión de HTTP**: `HTTP/1.1`.
- **Código de estado**: número de 3 dígitos (`200`, `404`, `500`, etc.).
- **Mensaje de estado**: descripción corta (`OK`, `Not Found`, `Internal Server Error`).

**Headers**: metadatos sobre la respuesta (tipo de contenido, longitud, cookies a setear, etc.).

**Body**: el contenido real que el servidor devuelve (JSON, HTML, imagen, lo que sea).

> **Para el parcial, si te preguntan:** *Un mensaje HTTP tiene tres partes: línea inicial (método + path + versión en request, o versión + código + estado en response), headers (metadatos clave-valor), y body (contenido, opcional).*

---

## 4. Métodos HTTP (verbos) 🔴

Los **métodos** (también llamados **verbos**) son palabras reservadas que le dicen al servidor qué tipo de operación se quiere hacer sobre un recurso. Los 5 que importan:

| Método | Qué significa semánticamente |
|---|---|
| **GET** | Solicita un recurso sin modificarlo. Lectura pura. |
| **POST** | Envía datos para que el servidor los procese. Típicamente crea un recurso nuevo. |
| **PUT** | Actualiza un recurso (o lo crea si no existe), reemplazándolo **completo**. |
| **PATCH** | Modifica **parcialmente** un recurso: solo los campos que se envíen. |
| **DELETE** | Elimina un recurso. |

### Observaciones importantes

- **GET nunca debe modificar datos.** Es una convención fuerte: los clientes (incluidos los buscadores como Google) asumen que hacer un GET es seguro y se puede repetir sin consecuencias.
- **POST, PUT y PATCH llevan body** en la mayoría de los casos, donde viajan los datos.
- **GET y DELETE usualmente no llevan body.** Toda la info necesaria va en el path y query params.
- **PUT vs PATCH:** PUT reemplaza el recurso completo (si mandás el body sin un campo, ese campo se pierde). PATCH solo cambia los campos que envías (el resto queda igual). PATCH es más flexible pero más difícil de implementar correctamente.

### No es obligatorio respetar la semántica

Técnicamente, nada te impide usar un POST para borrar o un DELETE para crear. El servidor va a funcionar. Pero es **pésima práctica** porque rompe las expectativas de cualquier persona que consuma tu API. La convención existe para que el código sea predecible y mantenible.

> **Para el parcial, si te preguntan:** *GET obtiene, POST crea, PUT modifica total, PATCH modifica parcial, DELETE elimina. GET y DELETE típicamente sin body; POST/PUT/PATCH con body.*

---

## 5. Códigos de estado HTTP 🔴

Cuando el servidor responde, el **código de estado** es un número de 3 dígitos que le dice al cliente qué pasó con la petición. Los códigos se agrupan en **familias** según el primer dígito:

| Familia | Significado general |
|---|---|
| **1xx** | Respuestas informativas — la petición fue recibida y sigue procesándose. Muy raras de ver. |
| **2xx** | **Respuestas exitosas** — todo salió bien. |
| **3xx** | Redirecciones — el cliente necesita hacer algo más para completar la petición. |
| **4xx** | **Errores del cliente** — el cliente mandó algo mal. |
| **5xx** | **Errores del servidor** — algo falló del lado del servidor. |

Como regla mental:
- Si vos sos el servidor y devolvés un **4xx**, estás diciendo *"el cliente hizo algo mal"*.
- Si devolvés un **5xx**, estás diciendo *"yo fallé"*. Debería ser lo menos frecuente posible.

### 5.1 Familia 2xx — éxito 🟡

| Código | Nombre | Cuándo usarlo |
|---|---|---|
| **200** | OK | Respuesta correcta genérica. Default para GET exitoso. |
| **201** | Created | Un recurso fue creado exitosamente. Default para POST exitoso. |
| **204** | No Content | Operación exitosa sin contenido que devolver. Default para DELETE exitoso. |
| **206** | Partial Content | Respuesta parcial. Raro en APIs comunes; se usa en descargas por rangos. |

### 5.2 Familia 4xx — errores del cliente 🔴

| Código | Nombre | Cuándo usarlo |
|---|---|---|
| **400** | Bad Request | El cliente mandó datos mal formados. Ej: body JSON inválido, campos faltantes, tipos incorrectos. |
| **401** | Unauthorized | El cliente no está autenticado (no mandó credenciales, o son inválidas). |
| **403** | Forbidden | El cliente está autenticado pero no tiene permisos para acceder a este recurso. |
| **404** | Not Found | El recurso solicitado no existe. |
| **409** | Conflict | Conflicto con el estado actual del servidor. Ej: intentar crear algo con un nombre que ya existe. |

### 5.3 Familia 5xx — errores del servidor 🟢

| Código | Nombre | Cuándo usarlo |
|---|---|---|
| **500** | Internal Server Error | Algo explotó en el servidor y no sabemos bien qué. |
| **502, 503, 504** | Varios errores de gateway, servicio no disponible, timeout | Usualmente infraestructura, no código. |

En la materia vas a usar mucho los 2xx y los 4xx. Los 5xx son típicamente bugs: si tu API devuelve un 500, es porque algo explotó y hay que arreglarlo.

### Distinciones sutiles importantes

#### 403 vs 404

Cuando un usuario intenta acceder a un recurso que existe pero sobre el que no tiene permisos, la respuesta correcta sería **403 Forbidden**. Pero a veces se prefiere devolver **404 Not Found** intencionalmente, para **no revelar que el recurso existe** (si alguien no tiene permiso de ver algo, ni siquiera queremos que sepa que está ahí). Ambas respuestas son aceptables según el contexto.

#### 404 vs 200 con lista vacía

Una confusión frecuente: si un cliente hace `GET /productos?categoria=X` y **no hay productos** de esa categoría, ¿qué devolvés?

- **NO devolvés 404.** El recurso `/productos` existe, la búsqueda se ejecutó correctamente; simplemente no hay resultados que matcheen los filtros.
- **Devolvés 200 con una lista vacía `[]`.** Indica "todo bien, buscué, no encontré nada".

404 se reserva para cuando el recurso **identificado específicamente** no existe (ej: `GET /productos/999` y no hay producto con id 999).

### ¿Por qué conviene respetar los códigos?

Porque los clientes (especialmente otros programas) los usan para decidir qué hacer. Si tu API devuelve 200 para todo (incluso cuando hubo error), el cliente no sabe que algo falló y actúa como si todo hubiera salido bien. Usar los códigos correctos es parte esencial de una API bien hecha.

> **Para el parcial, si te preguntan:** *2xx éxito, 4xx error del cliente, 5xx error del servidor. Los imprescindibles: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 409 Conflict, 500 Internal Server Error.*

---

## 6. Versiones de HTTP 🟢

Solo como cultura general, no es evaluable a fondo:

- **HTTP/1.0** (1996) — versión original, muy simple.
- **HTTP/1.1** (1997) — la que más se ve todavía. Introduce conexiones persistentes, chunked encoding, más headers.
- **HTTP/2** (2015) — multiplexación, compresión de headers, push desde el servidor. Más eficiente.
- **HTTP/3** (2022) — corre sobre QUIC en lugar de TCP. Latencia más baja.

En la materia siempre se asume HTTP/1.1. No importa demasiado la versión para entender el modelo.

---

## 7. Recursos y cómo se identifican 🟡

En HTTP, todo gira alrededor del concepto de **recurso**. Un recurso es cualquier "cosa" que el servidor expone: un usuario, un producto, una foto, una orden de compra, un artículo, etc.

Cada recurso se identifica mediante una **URL** (Uniform Resource Locator) o, más genéricamente, una **URI** (Uniform Resource Identifier). La URL tiene tres partes:

```
https://api.ejemplo.com  /productos/7  ?categoria=Bebidas
└─────── dominio ───────┘└── path ───┘└── query string ──┘
```

- **Dominio** (no es parte del protocolo HTTP en sí): identifica al servidor en la red.
- **Path**: identifica el recurso o colección de recursos dentro del servidor. Es la parte obligatoria.
- **Query string**: opcional, pares clave-valor para modificar la petición (filtros, orden, etc.). Se separa del path con `?` y los pares entre sí con `&`.

**Variables de ruta (path variables):** pueden ser partes del path que representan valores dinámicos. Ejemplo: en `/productos/7`, el `7` es el id del producto. Lo veremos aplicado en las partes 2 y 3.

> **Para el parcial, si te preguntan:** *Una URL tiene tres partes: dominio (servidor), path (identifica el recurso), y query string (filtros opcionales separados por `&`).*

---

## 8. Headers comunes 🟡

Algunos headers que vas a ver con frecuencia:

| Header | Lado | Qué hace |
|---|---|---|
| `Host` | Request | Dominio del servidor al que va la petición. |
| `User-Agent` | Request | Identifica al cliente (navegador, app, etc.). |
| `Accept` | Request | Formatos que el cliente acepta como respuesta (`application/json`, `text/html`, etc.). |
| `Authorization` | Request | Credenciales del cliente. Formato típico: `Bearer <token>`. |
| `Cookie` | Request | Cookies del dominio guardadas en el cliente. |
| `Content-Type` | Ambos | Formato del body. `application/json` es el más común en APIs. |
| `Content-Length` | Ambos | Tamaño del body en bytes. |
| `Set-Cookie` | Response | Servidor le pide al cliente que guarde una cookie. |

Los headers son cómo se comunican **metadatos** entre cliente y servidor, sin meter esa info en el body.

### Cookies: un caso especial

Las cookies son el mecanismo clásico para **mantener estado** sobre un protocolo stateless como HTTP. Cuando un usuario inicia sesión en una web, el servidor le manda un `Set-Cookie` con un identificador de sesión. En las siguientes peticiones, el cliente reenvía esa cookie automáticamente en el header `Cookie`, y el servidor puede reconocer al usuario.

Hoy en día las cookies se usan mucho para sesiones, tracking y preferencias. En APIs modernas se prefieren tokens en el header `Authorization` porque son más flexibles.

---

## 9. Preguntas frecuentes que aparecieron en clase 🟡

### 9.1 ¿Qué significa "recurso" exactamente?

Un recurso es cualquier entidad que el servidor expone y que un cliente puede manipular a través de la API. Ejemplos: un usuario, un producto, un post, un comentario. Son los "objetos" que maneja tu sistema desde la perspectiva del consumidor de la API.

### 9.2 ¿El body se puede mandar en un GET?

Técnicamente sí, pero es **pésima práctica**. La especificación HTTP permite body en GET, pero muchos clientes y proxies lo ignoran o lo bloquean. Convención: GET usa path y query params para pasar info. Si necesitás mandar datos más complejos, usá POST.

### 9.3 ¿Por qué existen tantas versiones de HTTP?

Porque el uso de la web fue cambiando. HTTP/1.1 está optimizado para páginas estáticas simples. HTTP/2 aparece cuando las páginas tienen cientos de recursos (imágenes, scripts, CSS) y hay que cargarlas rápido. HTTP/3 soluciona problemas de latencia en redes móviles. Cada versión agrega eficiencia sin romper la compatibilidad conceptual.

---

## 10. Resumen visual: request y response completos

Para fijar la estructura, acá un ejemplo completo de un POST y su respuesta:

### Request

```
POST /productos HTTP/1.1
Host: api.megasuper.com
Content-Type: application/json
Content-Length: 73
Authorization: Bearer abc123xyz

{"nombre":"Pepsi","descripcion":"1,5lt","precioBase":2500,"categoria":"Bebidas"}
```

### Response

```
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 82

{"id":5,"nombre":"Pepsi","descripcion":"1,5lt","precioBase":2500,"categoria":"Bebidas"}
```

Lee cada parte:
- **Línea de solicitud:** `POST /productos HTTP/1.1` → verbo, path, versión.
- **Headers de request:** Host, Content-Type (indica que el body es JSON), Content-Length, Authorization con token.
- **Body de request:** el JSON del producto a crear.
- **Línea de respuesta:** `HTTP/1.1 201 Created` → versión, código, mensaje.
- **Headers de response:** Content-Type (respondemos con JSON), Content-Length.
- **Body de response:** el producto creado, con un `id` asignado por el servidor.

Es el patrón que vas a ver mil veces. Fijate que la estructura es siempre la misma.

---

## 11. Resumen compacto para repaso rápido

| Concepto | Dato clave |
|---|---|
| HTTP | Protocolo cliente-servidor sobre TCP (puertos 80/443) |
| HTTPS | HTTP cifrado con TLS/SSL |
| Modelo | Stateless, el cliente inicia siempre |
| Request | Línea (método + path + versión) + headers + body opcional |
| Response | Línea (versión + código + estado) + headers + body |
| GET | Lee, no modifica, sin body |
| POST | Crea, con body |
| PUT | Modifica total, con body |
| PATCH | Modifica parcial, con body |
| DELETE | Elimina, sin body |
| 200 | OK (GET genérico) |
| 201 | Created (POST exitoso) |
| 204 | No Content (DELETE exitoso) |
| 400 | Bad Request (cliente mandó mal algo) |
| 401 | Unauthorized (no autenticado) |
| 403 | Forbidden (autenticado sin permisos) |
| 404 | Not Found (recurso no existe) |
| 409 | Conflict (choca con estado actual) |
| 500 | Internal Server Error (falló el servidor) |

---

## Checkpoint de Parte 1

Antes de pasar a la Parte 2, respondete mentalmente:

1. ¿Cuáles son las tres partes de un mensaje HTTP?
2. ¿Qué diferencia hay entre la línea de solicitud de un request y la línea de respuesta de un response?
3. ¿Cuándo usás POST y cuándo PUT? ¿Cuál es la diferencia con PATCH?
4. Si un cliente pide un recurso que no existe, ¿qué código devolvés? ¿Y si pide una búsqueda con filtros que no matcheó nada?
5. ¿Qué significan las familias 2xx, 4xx y 5xx?
6. ¿Qué es un header y para qué sirve? Dame tres ejemplos.
7. ¿Por qué GET y DELETE usualmente no llevan body?

Las respuestas consolidadas están en el **complemento-semana3-practica** (se genera después de los tres apuntes).

---

## Qué viene en la Parte 2

**Parte 2 — REST + consumo con Postman.** Vamos a ver qué significa que una API sea "REST", cómo se diseñan las URLs siguiendo esa convención, y vamos a usar Postman para consumir APIs existentes (JSONPlaceholder como caso práctico). La Parte 2 es el puente entre la teoría HTTP que acabamos de ver y la construcción del backend en la Parte 3.

---

**FIN DE PARTE 1**
