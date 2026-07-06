# 📘 04 — Variables y entornos

> **Qué vas a aprender acá:** cómo parametrizar tus requests con variables para no hardcodear URLs, cómo alternar entre entornos (local/staging/producción), qué NO compartir, y cómo exportar la colección de forma segura.

> **Pre-requisito:** tener una colección con requests funcionando (capítulos 01, 02, 03).

---

## 4.1 El problema que resolvés

Mirá tu colección actual. Cada request tiene la URL `https://jsonplaceholder.typicode.com` escrita a mano:

```
GET    https://jsonplaceholder.typicode.com/posts
GET    https://jsonplaceholder.typicode.com/posts/:id
POST   https://jsonplaceholder.typicode.com/posts
PUT    https://jsonplaceholder.typicode.com/posts/:id
PATCH  https://jsonplaceholder.typicode.com/posts/:id
DELETE https://jsonplaceholder.typicode.com/posts/:id
```

Cuando arranques con el TP, vas a querer pegarle a `http://localhost:3000`. Si seguís así, tenés dos opciones:

1. **Editar las 6 URLs a mano** cada vez que cambies de destino.
2. **Duplicar la colección entera** — una para local, otra para staging, etc.

Ambas son un desastre de mantenimiento. **La solución son variables de entorno.**

---

## 4.2 Conexión con teoría

Ya viste en la semana 1 que existen **ambientes** (desarrollo, staging, producción). Los **environments** de Postman son la representación práctica de eso — cada environment corresponde a un ambiente de tu API.

```
                      EN EL MUNDO REAL              EN POSTMAN
                      ────────────────              ──────────

    Producción        https://api.tusalud.com  →   📁 Environment "prod"
                                                     baseUrl = https://api.tusalud.com

    Staging           https://staging.tusalud.com → 📁 Environment "staging"
                                                     baseUrl = https://staging.tusalud.com

    Local (tu máquina) http://localhost:3000   →   📁 Environment "local"
                                                     baseUrl = http://localhost:3000
```

Con un dropdown cambiás de ambiente y **todos tus requests se actualizan automáticamente**, sin tocar ninguna URL.

---

## 4.3 Los ámbitos de variables en Postman

Postman tiene varios "ámbitos" donde pueden vivir las variables. De más local a más global:

```
┌─────────────────────────────────────────────────────────────────┐
│  GLOBALES  (accesibles en todo el workspace)                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  ENVIRONMENT  (se activa/desactiva, para local/staging)   │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │  COLLECTION VARIABLES  (pegadas a la colección)     │  │  │
│  │  │  ┌───────────────────────────────────────────────┐  │  │  │
│  │  │  │  LOCAL  (solo el request actual, efímeras)    │  │  │  │
│  │  │  └───────────────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Regla práctica:**

- **Lo que cambia entre ambientes** (URLs base, tokens, credenciales) → **Environment**
- **Lo que es fijo para toda la colección** (un prefijo de API como `/api/v1`) → **Collection variable**
- **Lo que compartís entre colecciones distintas** → **Globals** (casi nunca al principio)

Para el TP te va a alcanzar con environments + algunas collection variables.

---

## 4.4 Crear tu primer environment

En la sidebar izquierda, abajo, está la sección **Environments** (probablemente colapsada). Expandila y clickeá el **`+`**.

```
┌─────────────────────────────────────────────────────────────┐
│  ENVIRONMENTS                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  JSONPlaceholder                          [Save]    │   │
│  │  ────────────────                                   │   │
│  │                                                     │   │
│  │  ┌──────────┬──────────────────────────────────┐   │   │
│  │  │ Variable │ Value                            │   │   │
│  │  ├──────────┼──────────────────────────────────┤   │   │
│  │  │ baseUrl  │ https://jsonplaceholder.typ...   │   │   │
│  │  │ ─────────                                   │   │   │
│  │  │ (Add variable)                              │   │   │
│  │  └──────────┴──────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

Ponele de nombre **JSONPlaceholder**. Agregá una variable:

- **Variable:** `baseUrl`
- **Value:** `https://jsonplaceholder.typicode.com`

Guardá con **Ctrl+S** (o Cmd+S en Mac).

### Sobre las columnas "Value" y "Shared Value"

En algunas versiones de Postman vas a ver **dos columnas**:

```
┌──────────┬─────────────────────┬─────────────────────┐
│ Variable │ Value               │ Shared Value        │
├──────────┼─────────────────────┼─────────────────────┤
│ baseUrl  │ https://...         │ https://...         │
└──────────┴─────────────────────┴─────────────────────┘
           ↑ local, no se        ↑ se sincroniza y
             comparte              se exporta
```

- **Value** (o "Current value"): el valor local, el que Postman usa realmente al mandar requests.
- **Shared Value** (o "Initial value"): el que se sincroniza con la nube y se exporta.

Para valores no sensibles (URLs públicas, IDs de ejemplo), llenás **las dos iguales**. Para secrets, solo la columna Value (lo veremos en la sección 4.7).

---

## 4.5 Activar el environment

Crear el environment no alcanza — hay que **activarlo**. Arriba a la derecha de la ventana principal hay un dropdown que dice **"No environment"** (o el nombre del environment activo).

```
┌─────────────────────────────────────────────────────────┐
│                                    JSONPlaceholder ▼    │ ← acá
│                                    ────────────────     │
│  [GET ▼] ...                                [Send]      │
└─────────────────────────────────────────────────────────┘
```

Clickealo y elegí tu environment. A partir de ahora, cuando uses `{{baseUrl}}` en un request, Postman lo reemplaza por el valor del environment activo.

También vas a ver un **check verde** en la sidebar al lado del environment activo:

```
ENVIRONMENTS
├── ✓ JSONPlaceholder    ← activo
└── DSW-26c1-TP-local
```

---

## 4.6 Usar la variable en los requests

Abrí tu `GET - Listar todos los posts`. La URL actual es:

```
https://jsonplaceholder.typicode.com/posts
```

Cambiala por:

```
{{baseUrl}}/posts
```

Mientras escribís `{{baseUrl}}`, fijate dos cosas:

1. **El color cambia.** La variable aparece coloreada (naranja si existe en el environment activo, rojo si no existe).
2. **Hover sobre la variable.** Pasá el mouse sobre `{{baseUrl}}` y te muestra un tooltip con el valor actual que va a usar.

```
┌─────────────────────────────────────────────────────────┐
│  [GET ▼] {{baseUrl}}/posts                    [Send]    │
│           ━━━━━━━━━                                     │
│           ↑                                             │
│           ┌──────────────────────────────┐              │
│           │ Current Value:               │              │
│           │ https://jsonplaceholder.typ… │              │
│           │ Environment: JSONPlaceholder │              │
│           └──────────────────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

Send. Debería funcionar **exactamente igual que antes** — el response idéntico. La diferencia es que ahora la URL base no está hardcodeada.

Hacé lo mismo con los 6 requests restantes de la colección:

```
┌──────────────────────────────────────┬────────────────────────┐
│ Request                              │ URL nueva              │
├──────────────────────────────────────┼────────────────────────┤
│ GET - Listar todos los posts         │ {{baseUrl}}/posts      │
│ GET - Obtener un post por ID         │ {{baseUrl}}/posts/:id  │
│ GET - Filtrar posts por usuario      │ {{baseUrl}}/posts      │
│ POST - Crear un post                 │ {{baseUrl}}/posts      │
│ PUT - Reemplazar un post             │ {{baseUrl}}/posts/:id  │
│ PATCH - Modificar un post parc...    │ {{baseUrl}}/posts/:id  │
│ DELETE - Eliminar un post            │ {{baseUrl}}/posts/:id  │
└──────────────────────────────────────┴────────────────────────┘
```

---

## 4.7 La prueba de fuego: un segundo environment

Para sentir la utilidad, creá un **segundo environment**. Llamalo `DSW-26c1-TP-local` (prefijo materia, cuatrimestre, propósito — una convención de nombres que te sirve cuando sumes más).

Variables:

```
┌──────────┬───────────────────────────┐
│ Variable │ Value                     │
├──────────┼───────────────────────────┤
│ baseUrl  │ http://localhost:3000     │
└──────────┴───────────────────────────┘
```

Guardá. Ahora desde el dropdown de environments, **alterná entre los dos**:

```
      Con "JSONPlaceholder" activo:
      ┌────────────────────────────┐
      │ {{baseUrl}}/posts          │
      │      ↓                     │
      │ https://jsonplaceholder.…  │
      └────────────────────────────┘

      Con "DSW-26c1-TP-local" activo:
      ┌────────────────────────────┐
      │ {{baseUrl}}/posts          │
      │      ↓                     │
      │ http://localhost:3000/posts│
      └────────────────────────────┘
```

**Un click. Cero edición de requests.** Esto es lo que las variables de entorno te dan.

Cuando tengas tu Express del TP corriendo, los mismos requests (adaptando las rutas: `/medicos`, `/turnos` en vez de `/posts`) van a funcionar apuntando a tu servidor local.

---

## 4.8 Secrets — qué NO compartir

Acá viene un tema crítico. No todas las variables son seguras para compartir.

### Qué es un "secret"

Un secret es cualquier dato que, si cae en manos equivocadas, te perjudica:

- **Passwords** — del usuario de tu app, de la base de datos, de servicios externos.
- **API keys** — llaves que servicios externos (Stripe, SendGrid, OpenAI) te dan para usar sus APIs. Si alguien las tiene, puede usar tu cuenta y te factura.
- **Tokens de autenticación** — el típico `Bearer eyJhbGc...` que te devuelve el backend al loguearte. Mientras no expire, es equivalente a tu usuario y contraseña.
- **Connection strings** — URLs que incluyen credenciales, tipo `postgres://admin:password123@servidor.com/db`.

### Qué es un "valor personal"

Un valor personal es específico tuyo, no del proyecto. Por ejemplo, el token que obtuviste **vos** cuando te logueaste como `ever.lizarraga@alumno.utn.edu.ar`. Ese token te identifica — si lo compartís, técnicamente alguien puede suplantarte.

### Valores que sí se pueden compartir

URLs públicas (`http://localhost:3000`), IDs de ejemplo que no son sensibles, nombres de recursos.

---

## 4.9 Ejemplo concreto aplicado al TP

Imaginá que en la Entrega 3 del TP implementan autenticación (login con email y password). El flujo:

1. POST a `/auth/login` con email y password → backend devuelve un token.
2. Todos los requests siguientes llevan `Authorization: Bearer <token>` en el header.

Variables de environment esperables:

```
┌────────────────┬────────────────────────────┬─────────────┐
│ Variable       │ Valor                      │ ¿Compartir? │
├────────────────┼────────────────────────────┼─────────────┤
│ baseUrl        │ http://localhost:3000      │   SÍ        │
│ userEmail      │ ever@alumno.utn.edu.ar     │   NO        │
│ userPassword   │ miPasswordSuperSecreta123  │   NUNCA     │
│ authToken      │ eyJhbGc... (dinámico)      │   NUNCA     │
└────────────────┴────────────────────────────┴─────────────┘
```

Cuando exportes el environment para commitearlo al repo:

- `baseUrl` se exporta con su valor → todos tienen la URL correcta.
- `userEmail`, `userPassword`, `authToken` → se exporta **solo el nombre** de la variable, **no el valor**. Tu compañero importa el environment y ve que existen esas variables vacías, para que cada uno ponga las suyas.

Así cada persona del grupo usa sus propias credenciales, pero comparten la estructura del environment.

---

## 4.10 Cómo marcar una variable como secret

En las versiones recientes de Postman, cuando creás una variable, al lado del Value hay íconos:

```
┌──────────┬──────────────────────────────────────────────────┐
│ Variable │ Value                                            │
├──────────┼──────────────────────────────────────────────────┤
│ baseUrl  │ https://jsonplaceholder.typicode.com    ☁ ▼      │
│          │                                          ↑       │
│          │                                  toggle de sync  │
│          │                                                  │
│ password │ ••••••••••                              ⊘  ☁     │
│          │                                          ↑  ↑    │
│          │                              "Mark as    │  Share│
│          │                              sensitive"  │       │
└──────────┴──────────────────────────────────────────────────┘
```

### Los dos controles que te importan

**1. El toggle de sync (nube):** decide si esa variable específica se sincroniza al cloud y se exporta.

```
  ☁ (nube activa)    →  se sincroniza y se exporta
  "Share" (texto)    →  NO se sincroniza (es local)
```

**2. El botón "Mark as sensitive" (⊘):** decide si el valor se muestra con puntitos (oculto) o en texto claro.

```
  Sin marcar:         Value visible como "miPassword123"
  Marcado sensitive:  Value oculto como "••••••••••"
```

### Flujo recomendado al crear variables

Preguntate desde el primer momento: **¿esto es secret o personal?**

**Si es secret:**
1. Ponele valor en Value.
2. Clickeá "Mark as sensitive" (⊘) para que quede oculto.
3. Asegurate de que esté NO compartida (debería decir "Share" o tener la nube desactivada).

**Si NO es secret (URL pública, ID de ejemplo):**
1. Ponele valor.
2. Dejala como compartida (nube activa).

Con esas dos reglas, tu environment queda seguro para exportar en cualquier momento.

---

## 4.11 Usar variables en otros lugares (no solo URLs)

Las variables `{{nombre}}` funcionan en **cualquier campo de texto** de Postman, no solo en URLs:

- **En el body JSON:**
  ```json
  {
    "email": "{{userEmail}}",
    "password": "{{userPassword}}"
  }
  ```

- **En los headers:**
  ```
  Authorization: Bearer {{authToken}}
  ```

- **En query params y path variables también.**

🎯 **Aplicación al TP:** la regla de oro es **nunca hardcodear tokens o passwords en los requests**.

```
❌ Mal (el valor viaja al exportar):
   Authorization: Bearer eyJhbGc123miTokenReal...

✅ Bien (solo viaja la referencia):
   Authorization: Bearer {{authToken}}
```

El request exportado contiene `{{authToken}}` como texto, no el valor real. El valor vive en el environment (local, con sync desactivado para esa variable). **Separás lógica compartible (requests) de valores no compartibles (secrets).**

---

## 4.12 Exportar la colección y el environment

### Por qué exportar

1. **Trabajar en equipo:** que todo el grupo del TP use los mismos requests.
2. **Entregar:** tener la colección en el repo como evidencia de testing manual.
3. **Backup:** si se te rompe Postman, no perdés el trabajo.

### Cómo exportar

**Colección:** click derecho sobre la colección → **More** → **Export**. Te genera un `.json`.

**Environment:** click derecho sobre el environment → **Export**. Otro `.json`.

Guardá ambos en el repo del TP, en una carpeta `/postman`. El README del proyecto explica cómo importarlos (import es un botón arriba a la izquierda en las secciones de Collections y Environments).

### Tres niveles de seguridad al exportar

```
┌──────────────────────────────────────────────────────────┐
│  Nivel 1 — REQUESTS                                      │
│  Solo tienen {{variables}}, nunca valores hardcodeados.  │
│  Seguro commitear.                                       │
├──────────────────────────────────────────────────────────┤
│  Nivel 2 — ENVIRONMENT, columna Shared                   │
│  Solo valores no sensibles (URLs, IDs de ejemplo).       │
│  Seguro commitear.                                       │
├──────────────────────────────────────────────────────────┤
│  Nivel 3 — ENVIRONMENT, columna Value (local)            │
│  Acá pueden ir secrets. NO se exporta.                   │
│  Queda en tu máquina.                                    │
└──────────────────────────────────────────────────────────┘
```

Si seguís esta estructura, tus archivos exportados son siempre seguros de commitear.

### Para tu colección de JSONPlaceholder

**No hace falta exportarla.** Es práctica. El ejercicio de exportar/importar cobra sentido cuando tengas la colección del TP armada.

---

## 4.13 Qué te llevás de este capítulo

- Las variables de entorno (`{{baseUrl}}`) te evitan hardcodear valores que cambian entre ambientes.
- Un **environment** es una configuración con nombre que se activa/desactiva con un click.
- Los **ámbitos** van de local (efímero) a global (todo el workspace). Para el TP te alcanza con environments.
- **Nunca compartas secrets.** Marcá variables sensibles con "Mark as sensitive" (⊘) y asegurate de que no se sincronicen.
- Al exportar la colección, los requests llevan solo referencias `{{variable}}`, no valores reales. El environment exportado trae solo los valores "Shared", nunca los sensibles.
- Para el TP: tené un environment `DSW-26c1-TP-local` con `baseUrl = http://localhost:3000` desde el día 1.

---

**Siguiente:** [05 — Collection Runner](./05-collection-runner.md)
