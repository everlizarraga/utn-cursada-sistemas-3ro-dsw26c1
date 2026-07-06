# Apunte Resumen (adaptado a MegaSuper) — Semana 11 Práctica

## Integración Front + Back con Axios, sobre el repo del MegaSuper

> **Propósito:** repaso de repetición espaciada de la versión adaptada a MegaSuper. Cubre **todos** los puntos del apunte maestro (partes 1 y 2) condensados, con el código clave completo. Material de estudio (no es el registro fiel de la clase oficial sobre CIrbnb); su valor extra es el **puente a tu TP (Sweet Medical, Entrega 3)**.
> Marcas: 🔴🟡🟢 importancia · 🎯 esencial para aplicar · 📘 contexto para parcial · 🧩 puente al TP.

---

## Info operativa 📘

- App: **MegaSuper**. Front en **Create React App** (:3001), back en **Express in-memory** (:3000).
- El back guarda **en memoria** → los datos se reinician al reiniciar. Cargá datos con `POST /productos/seed`.
- Tu TP es **Sweet Medical** (turnos médicos), stack **Next.js + React + Axios** → env var con prefijo **`NEXT_PUBLIC_`**, no `REACT_APP_`.
- Entrega 3 del TP = "UI + Integración con Backend": búsqueda de turnos integrada + preselección client-side + RNF (loaders, errores, responsive).

---

# PARTE 1 — Anatomía de una llamada integrada

## 0. Punto de partida del MegaSuper 🔴📘

El front carga productos desde un **mock**, no del back. Integrar = reemplazar el mock por Axios.

```js
// client/src/service/productsService.js — ESTADO ACTUAL (mock)
import { productos } from '../mockdata/Productos';

export const getProductsSlowly = () => new Promise((resolve) => {
  setTimeout(() => {
    resolve(productos);   // lista hardcodeada, simula 3s de "backend lento"
  }, 3000);
});
```

El back ya existe (`GET/POST /productos`, paginación, CORS, Swagger, tests); falta que el front le hable. 🧩 En tu TP esto es la pantalla de **búsqueda de turnos** dejando de ser estática.

## 1. Qué dispara una llamada 🟡📘

Montar pantalla · click · cambio de estado de UI · paso del tiempo (polling).

## 2. Dónde viven las llamadas: capa service 🔴🎯

Las llamadas van en `productsService.js`, no sueltas en componentes. **Componente = UI; service = hablar con el back.** 🧩 La Entrega 3 valora separar "lógica de integración" de vistas/componentes.

## 3. UX: estados del sistema 🟡🎯

Mientras carga → spinner/skeleton; si falla → error; si vuelve vacío → "sin resultados". El MegaSuper ya lo aplica:

```jsx
// Home.jsx (ya existente)
{!productos.length ? (
  <div className="spinner"><Spinner /></div>   // array vacío → spinner
) : (
  <ProductCarousel productos={productosFiltrados} />
)}
```

🧩 RNF explícito de tu Entrega 3: loaders/skeletons + mensajes de error/confirmación + estados de carga/error/vacío.

## 4. Axios 🔴📘

Cliente HTTP **basado en promesas** (`async/await`). **Isomórfico** (navegador y Node), **transforma JSON solo**, **interceptores**, protección **XSRF**. `npm install axios` → `import axios from 'axios';`. 🧩 Es tecnología **obligatoria** de tu Entrega 3.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es Axios y qué ventaja tiene?*
> Es un cliente HTTP basado en promesas, isomórfico (corre igual en navegador y Node). Frente a `fetch`, transforma JSON automáticamente (no requiere `.json()` ni `JSON.parse`), tiene interceptores de request/response, y maneja errores HTTP de forma más directa.

## 5. Primera llamada + variable de entorno 🔴🎯

```js
// client/src/service/productsService.js — INTEGRADO
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL;   // URL base, desde el .env

export const getProducts = async (page = 1) => {
  try {
    const response = await axios.get(`${API_BASE_URL}/productos?page=${page}`, {
      headers: { 'Cache-Control': 'no-cache' }   // respuesta fresca (pto 7)
    });
    return response.data;   // el back envuelve la respuesta (pto 8)
  } catch (error) {
    console.error('Error obteniendo productos', error);
    throw error;            // re-lanzo: el componente decide qué mostrar
  }
};
```

**`client/.env`:** `REACT_APP_API_URL=http://localhost:3000`

🔴 Reglas CRA: (1) el nombre **debe empezar con `REACT_APP_`** o da `undefined`; (2) si tocás el `.env`, **reiniciá `npm start`**. 🧩 **TP (Next.js): prefijo `NEXT_PUBLIC_`**, no `REACT_APP_` (si no, `undefined`).

## 6. CORS 🔴🎯📘

**Mecanismo de seguridad** del navegador (cabeceras HTTP): controla desde qué **origen** (esquema+dominio+puerto) se le puede pedir recursos a un server. `localhost:3001` ≠ `localhost:3000` → origen cruzado. Antes de la request real, el navegador manda un **preflight** (`OPTIONS`, `204`). **Se habilita en el BACK.**

```js
// server/app.js — ESTADO ACTUAL (abierto, inseguro)
app.use(cors());   // acepta CUALQUIER origen

// versión segura / recomendada (la de la clase)
app.use(cors({
  origin: 'http://localhost:3001',            // solo este front
  methods: ['GET', 'POST', 'PUT', 'DELETE'],  // verbos permitidos
  credentials: true                            // cookies/credenciales
}));
```

🔴 Es seguridad, no se "apaga". `cors()`/`origin:'*'` deja entrar a cualquiera → peligroso en prod (ahí el origin sale de env var).

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es CORS y por qué da error al integrar?*
> Es un mecanismo de seguridad del navegador basado en cabeceras HTTP que restringe qué orígenes (esquema + dominio + puerto) pueden pedirle recursos a un servidor. Da error cuando el front (un origen, ej. localhost:3001) le pega a un back en otro origen (ej. localhost:3000) y el servidor no declaró ese origen como permitido. Se resuelve **en el backend**, habilitando el origen, los métodos y, si hace falta, las credenciales. No es un error a "desactivar": es protección contra requests de orígenes no autorizados.

## 7. 304 / Cache-Control 🟡🎯

Si vuelve **304 (Not Modified)**, el navegador devolvió lo cacheado. Para datos siempre frescos:
```js
headers: { 'Cache-Control': 'no-cache' }
```

## 8. El "sobre" de la respuesta: `response.data.data` 🔴🎯📘

`axios.get` devuelve un objeto de respuesta; los datos están en **`.data`**. Pero el back del MegaSuper **envuelve** en su propio sobre → hay **dos niveles**:

```js
// GET /productos devuelve: { status: "success", data: [...], paginacion: {...} }
const response = await axios.get(`${API_BASE_URL}/productos`);

// response            → objeto Axios { data, status, headers, ... }
// response.data       → el sobre de TU API { status, data, paginacion }
// response.data.data  → la lista de productos posta
// response.data.paginacion → info de páginas
```

Si hacés `.map()` sobre `response.data` (que es un objeto), explota. La lista está en `response.data.data`.

> **🎯 Para el parcial, si te preguntan:**
> *Hacés `axios.get` y al recorrer la respuesta con `.map()` falla. ¿Por qué?*
> Porque `axios.get` resuelve a un objeto de respuesta (con `status`, `headers`, etc.), no a los datos directamente. Los datos de la API están en `response.data`. Hay que devolver/usar `response.data`, no `response`. (Y si la API envuelve su payload en otro objeto, hay que entrar un nivel más, ej. `response.data.data`.)

---

# PARTE 2 — Aplicar la receta a cada funcionalidad

## 9. Paginación 🔴🎯

El back **ya pagina** (`?page=&limit=`); el front todavía no (hoy trae todo + filtra client-side). Respuesta del back: `{ status, data:[...], paginacion:{ numeroPagina, limitePorPagina, totalPaginas, totalProductos } }`.

```jsx
// Home.jsx — agregando paginación
import { useState, useEffect } from 'react';

const [productos, setProductos]       = useState([]);
const [currentPage, setCurrentPage]   = useState(1);
const [totalPaginas, setTotalPaginas] = useState(1);

const cargarProductos = async (page = 1) => {
  const respuesta = await getProducts(page);            // service del pto 5
  setProductos(respuesta.data);                         // .data = la lista (dentro del sobre)
  setCurrentPage(respuesta.paginacion.numeroPagina);
  setTotalPaginas(respuesta.paginacion.totalPaginas);
};
useEffect(() => { cargarProductos(1); }, []);           // página 1 al montar
```

```jsx
// Componente Paginacion (a crear): un botón por página, sube el número tocado
const Paginacion = ({ currentPage, totalPaginas, onPageChange }) => (
  <div className="paginacion">
    {Array.from({ length: totalPaginas }, (_, i) => i + 1).map((num) => (
      <button key={num}
              onClick={() => onPageChange(num)}
              className={num === currentPage ? 'active' : ''}>{num}</button>
    ))}
  </div>
);
// uso en Home: {totalPaginas > 1 && <Paginacion ... onPageChange={(p)=>cargarProductos(p)} />}
```

⚠️ Con paginación server-side, el **buscador client-side se rompe** (solo filtra la página actual) → mover el filtro al back (que acepta `?categoria=`, `?precioMin/Max=`). 🧩 **Esto es el core de tu Entrega 3**: búsqueda de turnos con filtros + paginación + orden contra el back.

## 10. Detalle por ID 🟡🎯

Del `find` en el mock a `GET /productos/:id`:

```js
// productsService.js
export const getProductById = async (id) => {
  const response = await axios.get(`${API_BASE_URL}/productos/${id}`);
  return response.data.data;   // {status, data} → producto en .data.data
};
```
```jsx
// ProductDetailPage.jsx (integrado)
import { useState, useEffect } from 'react';
import { useParams } from 'react-router-dom';

const { id } = useParams();
const [producto, setProducto] = useState(null);
useEffect(() => {
  const cargar = async () => setProducto(await getProductById(id));
  cargar();
}, [id]);                          // re-pide si cambia el id
if (!producto) return <h1>Producto no encontrado</h1>;   // null → mensaje/spinner
```

🔴 Patrón "cargar al entrar a una pantalla": estado vacío → `useEffect` al montar → render condicional. ⚠️ Dos arrugas del MegaSuper: (1) el mock tiene `imagen`/`descripcion` que el back **no** devuelve → llegan `undefined` (contrato front↔back); (2) IDs **numéricos** en mock y back (sin `_id` de Mongo, no pasa el lío del video). 🧩 En tu TP, asegurá que el back devuelva todos los campos del turno (profesional, especialidad, fecha, sede, costo según plan) o el front los recibe `undefined`.

## 11. Mandar datos: POST 🔴🎯📘

El body es el **2º argumento** de `axios.post`. MegaSuper tiene `POST /productos`:

```js
// productsService.js
export const crearProducto = async (nuevoProducto) => {
  try {
    const response = await axios.post(`${API_BASE_URL}/productos`, {
      nombre:    nuevoProducto.nombre,      // las claves DEBEN coincidir con lo que espera el back
      precio:    nuevoProducto.precio,
      cantidad:  nuevoProducto.cantidad,
      categoria: nuevoProducto.categoria
    });
    return response.data.data;   // el producto creado (dentro del sobre)
  } catch (error) {
    console.error('Error al crear el producto', error);
    throw error;
  }
};
```

🔴 El contrato está en los nombres del body; el back rechaza campos de más o de menos. ⚠️ El **checkout del MegaSuper no persiste** (solo `alert` + vacía carrito): no hay endpoint de orden, por eso enseñamos el POST con `/productos`. 🧩 En tu TP el POST equivalente es **reservar turno**, y recién va en **Entrega 4** (en la 3 el carrito es client-side) → "carrito ahora, POST después" es el plan de tu TP.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cómo se manda data al backend con Axios y dónde va?*
> Con `axios.post(url, body)` (o `put`). El **segundo argumento es el body**: un objeto JS que Axios serializa a JSON automáticamente. Las claves del body tienen que coincidir con lo que el endpoint del back espera. La respuesta vuelve, como siempre, en `response.data`.

## 12. El carrito (Context API) 🟢🎯

No es integración (vive 100% en el front), pero es clave para tu TP. El MegaSuper usa Context:

```jsx
// context/CartContext.jsx (ya existente, resumido)
import { createContext, useContext, useState } from 'react';

const CartContext = createContext();
export const CartProvider = ({ children }) => {
  const [carrito, setCarrito] = useState([]);
  const actualizarCarrito = (producto) => setCarrito((prev) => [...prev, producto]);
  const limpiarCarrito = () => setCarrito([]);
  return <CartContext.Provider value={{ carrito, actualizarCarrito, limpiarCarrito }}>
    {children}
  </CartContext.Provider>;
};
export const useCart = () => useContext(CartContext);   // hook para consumirlo
```

🧩 Esto es, tal cual, tu **"módulo de preselección de turnos"** de la Entrega 3 (carrito client-side, sin persistir): preseleccionar varios, ver resumen, eliminar.

## 13. Apéndice: notificaciones con polling 🟡🎯📘

⚠️ **No está en MegaSuper** (no tiene notificaciones). Apéndice conceptual: probable en parcial **y** lo necesita tu TP.

- **Ideal:** server empuja (push) vía **pub/sub** (broker) — eficiente, complejo.
- **Polling:** el cliente pregunta (pull) cada X seg — simple, gasta requests, latencia.

```jsx
import { useState, useEffect } from 'react';

const [notificacion, setNotificacion] = useState(null);
const verificarNotificaciones = async () => {
  try {
    const data = await getNotificacionesSinLeer();   // GET al back
    setNotificacion(data[0] ?? null);
  } catch (e) { console.error(e); }
};
useEffect(() => {
  const intervalo = setInterval(verificarNotificaciones, 30000);  // cada 30s
  return () => clearInterval(intervalo);   // 🔑 limpieza al desmontar / re-ejecutar
}, []);
```

🔴 **Por qué el `clearInterval`:** React re-monta seguido; cada montaje crea un intervalo; sin limpiar se **acumulan** (requests multiplicadas, memory leak). La función que retorna el `useEffect` (cleanup) la corre React antes de re-ejecutar el efecto y al desmontar. 🧩 Tu Entrega 2 pide endpoints de notificaciones (sin leer / leídas / marcar leída) y la 3 pide mostrarlas → este polling es una forma directa.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué un `setInterval` dentro de un `useEffect` necesita `clearInterval` en el return?*
> Porque cada vez que el efecto se ejecuta (montaje / re-render con deps que cambian) crea un nuevo intervalo. Sin limpieza, los intervalos se acumulan y se ejecutan en paralelo (requests multiplicadas, fugas de memoria). La función que el `useEffect` retorna es la de limpieza: React la corre antes de re-ejecutar el efecto y al desmontar el componente, garantizando que cada intervalo se destruya. Es el patrón general de cleanup para cualquier suscripción, timer o listener.

---

## Resumen del patrón de integración 🔴🎯

Misma receta, cambia verbo/URL/body:

1. **Función en `productsService.js`**: `axios.<verbo>(URL, [body])` → devuelve `response.data` (o `.data.data` si hay sobre), con `try/catch`.
2. **Estado** que arranca vacío (`null`/`[]`).
3. **Disparador**: `useEffect` (montaje/dep) o evento (`onClick`).
4. **Feedback**: spinner al cargar, mensaje en el `catch`, aviso de "sin resultados" si viene vacío.
5. **Back**: CORS habilitado para tu origen (idealmente restringido, no `cors()` abierto).

## Mapa MegaSuper → tu TP (Sweet Medical, Entrega 3) 🧩📘

| En MegaSuper | En tu TP |
|---|---|
| Home: lista + buscador | **Búsqueda y visualización de turnos** (filtros + paginación + orden, contra el back) |
| `getProducts` con Axios | Llamadas a tu API de turnos con Axios |
| Detalle de producto por ID | Detalle de turno/servicio |
| `CartContext` (carrito client-side) | **Módulo de preselección de turnos** (cliente, sin persistir) |
| `POST /productos` (mecánica) | Reservar turno (POST) — recién en Entrega 4 |
| Apéndice: polling de notificaciones | **Visualización de notificaciones** (endpoints de Entrega 2) |
| Spinner / `{!length ? ...}` | Loaders/skeletons + estados carga/error/vacío (RNF Entrega 3) |
| `REACT_APP_API_URL` (CRA) | `NEXT_PUBLIC_API_URL` (Next.js) |

---

**FIN DEL APUNTE RESUMEN (MEGASUPER) — SEMANA 11 PRÁCTICA**
