# 📘 01 — Primeros pasos con Postman

> **Qué vas a aprender acá:** qué es Postman, para qué sirve en el contexto de la materia, cómo identificar las partes principales de la interfaz, y cómo hacer tu primer request a una API pública.

---

## 1.1 Qué es Postman y por qué lo necesitás

**Postman es un cliente HTTP con interfaz gráfica.** Dicho más simple: es una herramienta que te permite mandar requests HTTP (GET, POST, PUT, PATCH, DELETE) a una API y ver las respuestas, sin tener que programar un cliente ni usar el navegador.

Cuando en la materia empiecen a construir APIs REST con Express (semana 3 de práctica en adelante), vas a necesitar probarlas. El navegador solo te deja hacer GETs fáciles. Para POST, PUT, PATCH, DELETE — que son los verbos con los que creás, modificás y borrás recursos — necesitás una herramienta aparte. Postman es el estándar de la industria para esto.

🎯 **Aplicación al TP:** en la Entrega 1 del TP vas a implementar un CRUD de médicos, un CRUD de turnos y un health check. Cada uno de esos endpoints lo vas a probar en Postman **apenas lo termines de codear**, antes de commitear. Eso te va a ahorrar horas de debug.

---

## 1.2 Instalación

1. Andá a [postman.com/downloads](https://www.postman.com/downloads/) y bajá la versión para tu sistema operativo.
2. Instalalo como cualquier otra aplicación.
3. Al abrirlo por primera vez, te va a pedir crear una cuenta o saltear. **Creá la cuenta** (es gratis y la vas a necesitar para sincronizar tus colecciones entre máquinas o compartir con el grupo del TP).
4. El plan **gratis** te alcanza de sobra para toda la cursada. El botón de **Upgrade** que ves arriba a la derecha lo podés ignorar.

---

## 1.3 La interfaz — mapa general

Cuando abras Postman por primera vez vas a ver algo así:

```
┌───────────────────────────────────────────────────────────────────────────┐
│  < >  🏠  Ever Lizarraga's Workspace ▼   [🔍 Search]        [Invite] [👤] │
├────────┬──────────────────────────────────────────────────────────┬───────┤
│        │  [📄 Overview]   [+]                    No environment ▼ │       │
│        │                                                          │       │
│ 📦 📁  │  Ever Lizarraga's Workspace                              │  🤖   │
│        │  ───────────────────────                                 │  AI   │
│ COLLEC │                                                          │       │
│ TIONS  │   Acá se abren las pestañas de request                   │  (lat)│
│  + ••• │   y el workspace.                                        │       │
│        │                                                          │       │
│ ▸ My   │                                                          │       │
│   Coll │                                                          │       │
│        │                                                          │       │
├────────┤                                                          │       │
│ ENVIRO │                                                          │       │
│ NMENTS │                                                          │       │
│ ▸      │                                                          │       │
├────────┤                                                          │       │
│ SPECS  │                                                          │       │
├────────┤                                                          │       │
│ FLOWS  │                                                          │       │
└────────┴──────────────────────────────────────────────────────────┴───────┘
 Console │ Terminal
```

Las zonas que te importan al principio (las otras las podés ignorar):

- **Sidebar izquierda — Collections:** donde viven tus requests, agrupados en carpetas. Es tu espacio de trabajo principal.
- **Sidebar izquierda — Environments:** conjuntos de variables que podés activar/desactivar (lo vemos en el capítulo 04).
- **Centro — pestañas de request:** cada pestaña es un request abierto. Podés tener varios abiertos a la vez.
- **Panel derecho — AI/Variables/etc.:** paneles informativos que Postman abre solo. **Cerralos**, distraen. Se cierran con los íconos de arriba a la derecha.
- **Abajo — Console:** la consola de debug (la vas a usar más adelante para ver `console.log` de scripts).

Lo que podés ignorar por ahora: **Specs, Flows, Vault, Tools, Globals** — features específicas que no se usan al arrancar.

---

## 1.4 Limpieza inicial

Cuando abrís Postman por primera vez, te crea una colección de ejemplo llamada **"My Collection"** con dos requests pre-cargados (un GET y un POST a una API demo de Postman). Esos no los hiciste vos — son ejemplos.

**Te recomiendo borrarlos y renombrar la colección** antes de empezar, para trabajar limpio:

1. Click derecho sobre cada request de ejemplo → **Delete**.
2. Click derecho sobre "My Collection" → **Rename** → ponele algo como `JSONPlaceholder - Práctica` (porque vamos a usar esa API en los próximos capítulos).

```
Antes:                           Después:
─────                            ────────
COLLECTIONS                      COLLECTIONS
 ▾ My Collection                  ▾ JSONPlaceholder - Práctica
   GET Get data                       (vacía, lista para empezar)
   POST Post data
```

De paso aprendiste dos operaciones básicas (borrar y renombrar) que vas a usar constantemente.

---

## 1.5 Tu primer request — un GET

Vamos a pegarle a **JSONPlaceholder**, una API pública gratuita pensada para aprender. No requiere autenticación, soporta todos los verbos HTTP, y devuelve JSON.

La URL base es: `https://jsonplaceholder.typicode.com`

Los recursos disponibles son: `/posts`, `/comments`, `/albums`, `/photos`, `/todos`, `/users`.

### Paso a paso

**1. Abrir una pestaña de request nueva.** En el centro de la pantalla, al lado de "Overview", hay un botón **`+`**. Clickealo. Se abre una pestaña en blanco.

**2. Configurar el request.**

```
┌──────────────────────────────────────────────────────────────┐
│  [GET ▼]  https://jsonplaceholder.typicode.com/posts  [Send] │
│   ↑       ↑                                           ↑      │
│   │       │                                           │      │
│   │       └─ URL                                      │      │
│   └─ Verbo HTTP                                       │      │
│                                            Botón Send ┘      │
└──────────────────────────────────────────────────────────────┘
```

- Dejá el verbo en **GET** (es el default).
- En el campo de URL, pegá: `https://jsonplaceholder.typicode.com/posts`
- Click en **Send**.

**3. Leer la respuesta.**

Abajo se llena el panel de response:

```
┌──────────────────────────────────────────────────────────────┐
│  Body    Cookies    Headers    Test Results  │    200 OK     │ ← status
│                                               │  47 ms        │ ← tiempo
│  {} JSON ▼   Preview    Visualize             │  7.99 KB      │ ← tamaño
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ [                                                       │ │
│  │   {                                                     │ │
│  │     "userId": 1,                                        │ │
│  │     "id": 1,                                            │ │
│  │     "title": "sunt aut facere repellat...",             │ │
│  │     "body": "quia et suscipit\n..."                     │ │
│  │   },                                                    │ │
│  │   { ... 99 objetos más ... }                            │ │
│  │ ]                                                       │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

**Qué mirar, en orden:**

1. **Status code** (arriba a la derecha del response): `200 OK` en verde. Esto es lo que estudiás en teoría — familia 2xx, operación exitosa.
2. **Tiempo**: `47 ms` — cuánto tardó el request.
3. **Tamaño**: `7.99 KB` — peso del response.
4. **Body**: el JSON que devolvió el servidor. Son 100 posts de mentira.

### ¿Dónde está "Pretty / Raw / Preview"?

En versiones recientes de Postman:
- **Pretty** es el **estado por default** (lo que ya estás viendo: JSON formateado con indentación y colores).
- **Raw** está adentro del dropdown **`{} JSON`** (al lado de otras opciones como Hex y Base64).
- **Preview** solo es útil para respuestas HTML.
- **Visualize** es para casos específicos donde la API devuelve instrucciones de renderizado. No lo vas a usar.

---

## 1.6 Sobre el panel de AI

Postman tiene un asistente de IA a la derecha. **Recomendación: cerralo mientras aprendés.**

Dos razones concretas:

1. Si el AI te resuelve cosas automáticamente, no entendés qué hace cada parte.
2. Ocupa espacio visual valioso y distrae.

Para cerrarlo: arriba a la derecha hay tres íconos cerca del borde. El botón **"AI"** es un toggle — clickealo y se cierra.

Más adelante, cuando ya manejes Postman con los ojos cerrados, podés volver a prenderlo si te sirve. Para la cursada no lo necesitás.

---

## 1.7 Qué te llevás de este capítulo

- Postman es un cliente HTTP con interfaz gráfica. Lo vas a usar para probar la API de tu TP.
- La UI tiene cuatro zonas clave: Collections (izquierda), pestañas de request (centro), paneles laterales (derecha), y Console (abajo).
- Ya hiciste tu primer GET a JSONPlaceholder y viste un response 200 OK con un array de 100 objetos.
- Sabés limpiar los ejemplos default y renombrar colecciones.

---

**Siguiente:** [02 — Verbos HTTP y CRUD](./02-verbos-http-crud.md)
