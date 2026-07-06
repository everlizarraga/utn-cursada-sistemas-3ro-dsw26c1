# 🛒 Apunte Maestro (adaptado a MegaSuper) — Semana 11 Práctica · Parte 1
## Clase Práctica 11: Integración Front + Back, sobre el repo del MegaSuper

> **Qué es este archivo.** La clase oficial de integración se grabó sobre otra app (CIrbnb, hoteles). Este apunte **reconstruye la misma clase pero sobre el repo del MegaSuper** que venís usando, para que no tengas que saltar de contexto. No reemplaza al registro fiel de la clase: es material de estudio para mantener la continuidad y, sobre todo, **tender el puente a tu TP (Sweet Medical, Entrega 3: UI + Integración)**.
>
> Marcas: 🔴🟡🟢 importancia · 🎯 esencial para aplicar · 📘 contexto para parcial · 🧩 puente a tu TP.

> **De qué va esta parte:** todo lo que rodea a **una** llamada al backend (Axios, variable de entorno, CORS, el "sobre" de la respuesta, el caché). Cuando una llamada funciona de punta a punta, las demás son la misma receta. Eso es la Parte 2.

---

## 0. 🔴 Punto de partida: dónde está hoy el MegaSuper

El MegaSuper está **justo en el checkpoint anterior a integrar**. El front carga los productos desde un **mock**, no desde el backend. Mirá el service actual:

```js
// client/src/service/productsService.js  — ESTADO ACTUAL (mock)
import { productos } from '../mockdata/Productos';

export const getProductsSlowly = () => new Promise((resolve) => {
  setTimeout(() => {
    resolve(productos);   // devuelve la lista hardcodeada, simulando 3s de "backend lento"
  }, 3000);
});
```

Ese `setTimeout` de 3 segundos es un disfraz: imita la latencia de una llamada real para que el spinner tenga sentido. **Integrar = reemplazar este mock por una llamada de verdad al backend de Express.**

El backend ya existe y está completo (lo venís construyendo desde las semanas de Express): tiene `GET /productos`, `GET /productos/:id`, `POST /productos`, paginación, CORS, Swagger y tests. Solo falta que el front le hable.

```
┌──────────────────────┐        HTTP         ┌───────────────────────┐
│  FRONT (React/CRA)   │  ── GET /productos ─>│  BACK (Express)       │
│  localhost:3001      │                      │  localhost:3000       │
│  hoy: lee del mock   │  <── JSON ──         │  controller→service→  │
│  meta: leer del back │   {status,data,...}  │  repository (memoria) │
└──────────────────────┘                      └───────────────────────┘
```

> 🟢 El back del MegaSuper guarda los productos **en memoria** (no en Mongo). Consecuencia práctica: los datos se reinician cada vez que reiniciás el server. Para tener productos, primero pegale una vez a `POST /productos/seed` (carga una lista inicial de Coca-Cola, Agua, Yerba, etc.).

> 🧩 **Puente al TP:** en Sweet Medical, este mismo paso es la pantalla de **"Búsqueda y visualización de turnos"** de la Entrega 3, que debe dejar de ser estática y empezar a traer los turnos reales del backend. La mecánica es idéntica.

---

## 1. 🟡 ¿Qué eventos disparan una llamada al backend? 📘

- **Al montar una pantalla** — la Home pide la lista de productos apenas aparece.
- **Al hacer click** — "Guardar" en el checkout, o "Agregar al carrito".
- **Al cambiar un estado de UI** — escribir en el buscador, elegir una categoría.
- **Por el paso del tiempo** — revisar notificaciones cada X segundos (el polling de la Parte 2).

---

## 2. 🔴 ¿Dónde viven las llamadas? La capa service 🎯

Las llamadas HTTP no van sueltas en los componentes: se concentran en `productsService.js`. **El componente se ocupa de la UI; el service, de hablar con el back** (URL, verbo, headers, error de red). Es la misma separación de responsabilidades que ya tenés en el back (`controller → service → repository`).

En el MegaSuper el archivo ya existe (`service/productsService.js`) con la función del mock. Lo que vamos a hacer es **reemplazar/ampliar** ese archivo con funciones que usan Axios.

> 🧩 **Puente al TP:** la Entrega 3 valora explícitamente "cómo separaron componentes reutilizables, vistas y **lógica de integración**". Tener un `service`/`api` aparte es exactamente esa separación que te van a pedir defender.

---

## 3. 🟡 UX: el usuario tiene que ver el estado del sistema

Una llamada al back tarda. Si la pantalla se congela sin avisar, el usuario piensa que se colgó y aprieta botones de más → compras duplicadas o a medias. **Regla:** mientras carga → spinner/skeleton; si falla → mensaje de error.

El MegaSuper **ya aplica el patrón** en la Home (no hace falta inventarlo):

```jsx
// client/src/features/home/Home.jsx (ya existente)
{!productos.length ? (
  <div className="spinner"><Spinner /></div>   // si el array está vacío → spinner
) : (
  <ProductCarousel productos={productosFiltrados} />  // si hay datos → carrusel
)}
```

> 🧩 **Puente al TP:** los RNF de la Entrega 3 piden explícitamente **loaders/skeletons** y **mensajes de error y confirmación**. Y en la exposición preguntan "cómo se resuelven los estados de carga" y "cómo se presentan los errores de integración o **resultados vacíos**". Este patrón es la respuesta directa.

---

## 4. 🔴 Axios: el cliente HTTP

**Axios es un cliente HTTP basado en promesas** (se usa con `async/await`). Lo usamos en el front para pedirle al back, en vez de `fetch`. Características:

- **Isomórfico** — el mismo código corre en navegador y Node.
- **Transforma JSON automáticamente** — no hace falta `JSON.parse` ni `.json()`.
- **Intercepta** requests/responses · protege contra **XSRF**.

`npm install axios` → `import axios from 'axios';`

> 🧩 **Puente al TP:** Axios es **tecnología obligatoria** de tu Entrega 3 ("Axios como Cliente HTTP para integrar Frontend con Backend"). Lo que practiques acá es literalmente lo que entregás.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es Axios y qué ventaja tiene?*
> Es un cliente HTTP basado en promesas, isomórfico (corre igual en navegador y Node). Frente a `fetch`, transforma JSON automáticamente (no requiere `.json()` ni `JSON.parse`), tiene interceptores de request/response, y maneja errores HTTP de forma más directa.

---

## 5. 🔴 La primera llamada real + la variable de entorno 🎯

Así queda el service una vez integrado (la versión que reemplaza al mock):

```js
// client/src/service/productsService.js — INTEGRADO con Axios
import axios from 'axios';

// La URL base del back NO se hardcodea: se lee de una variable de entorno.
const API_BASE_URL = process.env.REACT_APP_API_URL;

export const getProducts = async (page = 1) => {
  try {
    // GET http://localhost:3000/productos?page=1
    const response = await axios.get(`${API_BASE_URL}/productos?page=${page}`, {
      headers: { 'Cache-Control': 'no-cache' }   // respuesta fresca (ver pto 7)
    });
    return response.data;   // OJO: el back envuelve la respuesta (ver pto 8)
  } catch (error) {
    console.error('Error obteniendo productos', error);
    throw error;            // re-lanzo: que el componente decida qué mostrar
  }
};
```

### 5.1 ¿Por qué la URL va en una variable de entorno?

Porque cambia según el ambiente: en tu compu es `http://localhost:3000`, en producción será otra. Se define **una sola vez** en un `.env` y se lee desde el código.

**Archivo `client/.env`:**
```
REACT_APP_API_URL=http://localhost:3000
```

🔴 **Reglas de Create React App (CRA):**
1. El nombre **debe empezar con `REACT_APP_`** o `process.env` devuelve `undefined`.
2. Si tocás el `.env`, **reiniciá `npm start`** (las env vars se leen al arrancar).

> 🧩 **Puente al TP — ojo acá, es una trampa real:** tu TP **no usa CRA, usa Next.js**. En Next el prefijo es **`NEXT_PUBLIC_`** (ej.: `NEXT_PUBLIC_API_URL`), no `REACT_APP_`. Si copiás `REACT_APP_` a tu TP, te va a quedar `undefined`. El concepto (URL base en env var) es el mismo; cambia el prefijo y que en Next el `.env` va en la raíz del proyecto.

---

## 6. 🔴 CORS: por qué el navegador puede bloquear tu llamada 🎯📘

Cuando el front (origen `localhost:3001`) le pega al back (origen `localhost:3000`), para el navegador eso es una petición **de origen cruzado** y, por seguridad, la controla con **CORS**.

**CORS** (Cross-Origin Resource Sharing) es un mecanismo de seguridad basado en cabeceras HTTP que define desde qué **origen** (esquema + dominio + puerto) un navegador puede pedirle recursos a un servidor. Antes de la request real, el navegador manda un **preflight** (`OPTIONS`, se ve como `204`) preguntando si el server acepta ese origen y método.

**Se habilita en el BACKEND.** El MegaSuper ya lo tiene puesto en `app.js`:

```js
// server/app.js (estado actual)
app.use(cors());   // ← habilita CORS, pero ABIERTO: acepta CUALQUIER origen
```

Eso "funciona" para desarrollo, pero **es la versión insegura**. La forma correcta (la que mostró la clase) es **restringir** a tu front:

```js
// versión segura / recomendada
app.use(cors({
  origin: 'http://localhost:3001',            // solo este front puede pegarle
  methods: ['GET', 'POST', 'PUT', 'DELETE'],  // verbos permitidos
  credentials: true                            // permite cookies/credenciales
}));
```

🔴 **CORS es seguridad, no un error que haya que "apagar".** `cors()` a secas (o `origin: '*'`) deja entrar a cualquiera — peligroso en producción, porque un sitio malicioso en otro dominio podría pegarle a tu back. En prod, el `origin` debería salir de una env var del back.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es CORS y por qué da error al integrar?*
> Es un mecanismo de seguridad del navegador basado en cabeceras HTTP que restringe qué orígenes (esquema + dominio + puerto) pueden pedirle recursos a un servidor. Da error cuando el front (un origen, ej. localhost:3001) le pega a un back en otro origen (ej. localhost:3000) y el servidor no declaró ese origen como permitido. Se resuelve **en el backend**, habilitando el origen, los métodos y, si hace falta, las credenciales. No es un error a "desactivar": es protección contra requests de orígenes no autorizados.

---

## 7. 🟡 El 304 y el `Cache-Control: no-cache`

Si una llamada vuelve **304 (Not Modified)**, el navegador devolvió la respuesta cacheada en vez de datos frescos. Para datos que querés siempre actualizados, se fuerza con un header en la llamada de Axios:

```js
const response = await axios.get(`${API_BASE_URL}/productos?page=${page}`, {
  headers: { 'Cache-Control': 'no-cache' }   // no me des la versión cacheada
});
```

Es un parche pragmático; no todas las llamadas lo necesitan.

---

## 8. 🔴 El "sobre" de la respuesta: `response.data` … y `response.data.data` 🎯

El error más común al estrenar Axios — y en el MegaSuper tiene **una vuelta de tuerca extra**.

Primero, lo de siempre: `axios.get(...)` no devuelve tus datos directos, devuelve un **objeto de respuesta** con metadata. Tus datos están en **`.data`**.

Pero además, **el back del MegaSuper envuelve todo en un sobre propio**. Su controller responde así:

```js
// lo que devuelve GET /productos (server/controllers/ProductoController.js)
{
  "status": "success",
  "data": [ {...}, {...} ],          // ← la lista de productos
  "paginacion": { "numeroPagina": 1, "limitePorPagina": 10,
                  "totalPaginas": 3, "totalProductos": 25 }
}
```

Entonces hay **dos niveles de `.data`**:

```js
const response = await axios.get(`${API_BASE_URL}/productos`);

// response            → objeto Axios { data, status, headers, ... }
// response.data       → el sobre de TU API { status, data, paginacion }
// response.data.data  → la lista de productos posta
// response.data.paginacion → la info de páginas
```

Si te quedás en `response.data` y hacés `.map()`, explota: estás mapeando un objeto `{status, data, paginacion}`, no un array. La lista está un nivel más adentro, en `response.data.data`.

> 🟡 **Decisión de diseño:** en el service podés devolver `response.data` (el sobre completo, y que el componente saque `.data` y `.paginacion`), o devolver ya desmenuzado. Lo importante es que **sepas dónde está cada cosa** y seas consistente. En este apunte el service devuelve `response.data` (el sobre) y el componente entra a `.data`/`.paginacion`.

> **🎯 Para el parcial, si te preguntan:**
> *Hacés `axios.get` y al recorrer la respuesta con `.map()` falla. ¿Por qué?*
> Porque `axios.get` resuelve a un objeto de respuesta (con `status`, `headers`, etc.), no a los datos directamente. Los datos de la API están en `response.data`. Hay que devolver/usar `response.data`, no `response`. (Y si la API envuelve su payload en otro objeto, hay que entrar un nivel más, ej. `response.data.data`.)

---

## Cierre de la Parte 1

Ya tenés una llamada que puede ir de punta a punta en el MegaSuper: el front le pide al back con Axios, leyendo la URL del `.env`, con CORS habilitado (idealmente restringido) en el server, sin que el caché te devuelva un 304, y sabiendo que la lista está en `response.data.data`.

La **Parte 2** aplica esta receta a cada funcionalidad: paginación (que el back ya soporta), detalle por ID, el POST, y un apéndice de notificaciones con polling que conecta directo con tu TP.

---

**FIN — APUNTE MAESTRO (MEGASUPER) SEMANA 11 PRÁCTICA · PARTE 1**
