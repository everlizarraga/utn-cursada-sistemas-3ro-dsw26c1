# Apunte Resumen — Semana 11 Práctica

## Integración Front + Back con Axios (Clase Práctica 11)

> **Propósito:** repaso de repetición espaciada. Cubre **todos** los puntos del apunte maestro (partes 1 y 2) en forma condensada, con el código clave completo. Marcas: 🔴🟡🟢 = importancia | 🎯 = esencial para aplicar (TP) | 📘 = contexto para parcial.

---

## Info operativa 📘

- App de la demo: **CIrbnb** (hoteles, reservas, promociones). Front en **Create React App** (puerto 3001), back en **Express + Mongo** (puerto 3000).
- Tu TP usa **Next.js** (no CRA): variables de entorno con prefijo **`NEXT_PUBLIC_`**, no `REACT_APP_`.
- Próximas clases: `PUT`/`DELETE` (modificar/cancelar reserva) + contexto de usuario (sesión).
- Docs opcionales: Axios `axios-http.com/es/docs/intro` · errores CORS (MDN) `developer.mozilla.org/es/docs/Web/HTTP/Guides/CORS/Errors`.
- ⚠️ En el repo el service "bueno" es `src/api/api.js`. `src/service/hotelsService.js` es viejo y nadie lo usa.

---

# PARTE 1 — Anatomía de una llamada integrada

## 1. Qué es integrar 🔴📘

Reemplazar los **mocks** (lista hardcodeada en el front) por **datos reales del backend**. El front deja de inventar la lista y se la pide a Express, que la saca de Mongo.

```
FRONT (React, :3001)  ──HTTP request──>  BACK (Express, :3000) ──> MongoDB
                      <──HTTP response──  (controller→service→repository)
                         (JSON)
```

La cadena `controller→service→repository→Mongo` ya existía; la novedad es **quién la dispara**: ahora el front por HTTP, no Postman.

## 2. Qué dispara una llamada 🟡📘

Al **montar** una pantalla · al hacer **click** · al **cambiar un estado** de UI · por el **paso del tiempo** (polling).

## 3. Dónde viven las llamadas: capa service/api 🔴🎯

Las llamadas HTTP no van sueltas en los componentes: se concentran en archivos `service`/`api`. **Componente = UI; service = hablar con el back** (URL, verbo, headers, error de red). Misma separación de responsabilidades que controller↔service en el back. En proyectos grandes, un archivo por dominio (`alojamientosApi`, `reservasApi`...).

## 4. UX: estados del sistema 🟡🎯

La llamada tarda → si la pantalla se congela sin avisar, el usuario aprieta botones → reservas duplicadas / a medias. **Regla:** mientras carga → spinner/skeleton; si falla → mensaje de error. Nunca mudo.

```jsx
{loading ? <Spinner /> : <ListaDeHoteles />}   // condicional contra estado de carga
```

El repo lo hace simple, sin flag aparte: `{!hoteles.length ? <Spinner/> : <Contenido/>}` (array vacío → spinner). ⚠️ Bug del slide 9: hacía `setHoteles(false)` donde iba `setCargando(false)` → loader infinito.

## 5. Axios 🔴📘

Cliente HTTP **basado en promesas** (se usa con `async/await`). Características:

- **Isomórfico**: mismo código en navegador y Node.
- **Transforma JSON solo** (no hace falta `JSON.parse`).
- **Interceptores** de request/response · protección **XSRF**.

`npm install axios` → `import axios from 'axios';`

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es Axios y qué ventaja tiene?*
> Es un cliente HTTP basado en promesas, isomórfico (corre igual en navegador y Node). Frente a `fetch`, transforma JSON automáticamente (no requiere `.json()` ni `JSON.parse`), tiene interceptores de request/response, y maneja errores HTTP de forma más directa.

## 6. Primera llamada + variable de entorno 🔴🎯

```js
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL   // URL base del back, desde el .env

export const getHotels = async (page) => {
  try {
    const response = await axios.get(`${API_BASE_URL}/alojamiento?page=${page}`, {
      headers: { 'Cache-Control': 'no-cache' }   // siempre fresco (ver pto 8)
    });
    return response.data;   // los datos están en .data (ver pto 9)
  } catch (error) {
    console.error("Error obteniendo los hoteles", error);
    throw error;            // re-lanzo: que el componente decida qué mostrar
  }
}
```

**`.env` (carpeta client):** `REACT_APP_API_URL=http://localhost:3000`

**Por qué env y no hardcode:** la URL del back cambia entre dev (`localhost:3000`) y prod (`https://api.miapp.com`). Se define una vez.

🔴 **Reglas de CRA:** (1) el nombre **debe empezar con `REACT_APP_`** o `process.env` da `undefined`; (2) si tocás el `.env`, **reiniciá `npm start`**. ⚠️ En clase la nombraron `..._API_BASE_URL` pero en el repo es `REACT_APP_API_URL` — vale lo del `.env`. 🧩 **TP (Next.js):** prefijo `NEXT_PUBLIC_`.

## 7. CORS 🔴🎯📘

**Mecanismo de seguridad** del navegador (cabeceras HTTP) que controla desde qué **origen** se le puede pedir recursos a un server. **Origen = esquema + dominio + puerto** → `localhost:3001` y `localhost:3000` son orígenes distintos (cambia el puerto) → petición de **origen cruzado** → bloqueada por defecto.

**Preflight:** antes de la request real, el navegador manda un `OPTIONS` (se ve como `204 preflight`) preguntando si el server acepta ese origen/método. Si sí, responde:
```
Access-Control-Allow-Origin:  http://localhost:3001
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

**Se habilita en el BACK** (no en el front), con el paquete `cors`:
```js
import cors from "cors";

this.#app.use(cors({
  origin: 'http://localhost:3001',            // solo este front puede pegarle
  methods: ['GET', 'POST', 'PUT', 'DELETE'],  // verbos aceptados
  credentials: true                            // permite cookies/credenciales
}));
```

🔴 **Es seguridad, NO un error a apagar.** Bloquea que un clon malicioso en otro dominio le pegue a tu back. Nunca `origin: '*'` en prod. 🟡 En prod el origin sale de una env var.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es CORS y por qué da error al integrar?*
> Es un mecanismo de seguridad del navegador basado en cabeceras HTTP que restringe qué orígenes (esquema + dominio + puerto) pueden pedirle recursos a un servidor. Da error cuando el front (un origen, ej. localhost:3001) le pega a un back en otro origen (ej. localhost:3000) y el servidor no declaró ese origen como permitido. Se resuelve **en el backend**, habilitando el origen, los métodos y, si hace falta, las credenciales. No es un error a "desactivar": es protección contra requests de orígenes no autorizados.

## 8. 304 / Cache-Control 🟡🎯

Si la llamada vuelve **304 (Not Modified)**, el navegador devolvió la respuesta cacheada (el server dice "no cambió nada"). Para datos que querés siempre frescos, se fuerza con header:
```js
headers: { 'Cache-Control': 'no-cache' }   // en getHotels y getPromocion
```

## 9. response.data 🔴🎯📘

`axios.get(...)` devuelve un **objeto de respuesta** (status, headers, config, **data**), NO los datos directos. Tus datos están en **`.data`**.

```js
const response = await axios.get(url);
return response.data;   // ✓ los datos     |  return response; ✗ el sobre entero
```

Si te olvidás del `.data`, el componente recibe el objeto Axios y el `.map()` explota (la lista no está en la raíz). Axios ya parseó el JSON → no hace falta `JSON.parse`.

> **🎯 Para el parcial, si te preguntan:**
> *Hacés `axios.get` y al recorrer la respuesta con `.map()` falla. ¿Por qué?*
> Porque `axios.get` resuelve a un objeto de respuesta (con `status`, `headers`, etc.), no a los datos directamente. Los datos de la API están en `response.data`. Hay que devolver/usar `response.data`, no `response`.

---

# PARTE 2 — Aplicar la receta a cada funcionalidad

## 10. Paginación 🔴🎯

**Problema:** traer *todos* los registros satura el navegador (memoria, lentitud). Solución: el back manda de a páginas de N; el front pide la que necesita.

**Back — controller → service → repository:**
```js
// CONTROLLER: lee el query param y delega
const { page, limit, maxPrice } = req.query;
const result = await this.alojamientoService.findAllPaginated(page, limit, filters);
if (result.total === 0) return res.status(204).send();   // sin datos → 204
res.json(result);

// SERVICE: valida y calcula totalPaginas
page  = Math.max(1, parseInt(page) || 1);
limit = Math.min(100, Math.max(1, parseInt(limit) || 10));
const totalPaginas = Math.ceil(result.total / limit);     // 6 items / 5 = 2 páginas
return { pagina: page, perPage: limit, total: result.total, totalPaginas, data: [...] };

// REPOSITORY: skip + limit de Mongo
const skip = (page - 1) * limit;                          // pág 2, limit 5 → salteo 5
const [data, total] = await Promise.all([
  this.model.find(query).skip(skip).limit(limit),         // los N de la página
  this.model.countDocuments(query)                         // cuántos hay en total
]);
```

🟡 La respuesta de la API es un **objeto con metadata**, no lista pelada: `{ pagina, perPage, total, totalPaginas, data:[...] }`. → hay **dos `.data`**: el de Axios y el de tu API (`hotelesCargados.data`).

**Front — estados + carga + componente:**
```jsx
const [currentPage, setCurrentPage]   = useState(1);
const [totalPaginas, setTotalPaginas] = useState(1);

const cargarHoteles = async (page = 1) => {
  const hotelesCargados = await getHotels(page);
  setHoteles(hotelesCargados.data);             // lista (.data de MI api)
  setCurrentPage(page);
  setTotalPaginas(hotelesCargados.totalPaginas);
}
```
```jsx
// Componente Paginacion: un botón por página, avisa cuál se tocó
{Array.from({ length: totalPaginas }, (_, i) => i + 1).map((num) => (
  <button key={num}
          onClick={() => onPageChange(num)}                // sube el número tocado
          className={num === currentPage ? 'active' : ''}>{num}</button>
))}
```
```jsx
<Paginacion currentPage={currentPage} totalPaginas={totalPaginas}
            onPageChange={(page) => cargarHoteles(page)} />   // click → recarga esa página
```

Ciclo: click "2" → `onPageChange(2)` → `cargarHoteles(2)` → `getHotels(2)` → back devuelve pág 2 → estado → re-render. Patrón **estado arriba, evento que sube** (el hijo avisa, el padre reacciona). ⚠️ Quirk repo: muestra paginación con `>= 1` (siempre); lo prolijo es `> 1`.

## 11. Detalle por ID 🟡🎯

Antes buscaba en el mock (`hoteles.find(...)`) → fallaba ("Hotel no encontrado") porque el ID es el `_id` de Mongo, que no coincide con los del mock. Solución: pedir ese hotel al back por ID.

```js
export const getHotelById = async (id) => {
  const response = await axios.get(`${API_BASE_URL}/alojamiento/${id}`);  // GET /alojamiento/:id
  return response.data;
}
```
```jsx
const { id } = useParams();                  // ID desde la URL
const [hotel, setHotel] = useState(null);
useEffect(() => {
  const cargarHotel = async () => setHotel(await getHotelById(id));
  cargarHotel();
}, [id]);                                     // se re-ejecuta si cambia el id
if (!hotel) return <h1>Hotel no encontrado</h1>;   // mientras null → mensaje
```

🔴 **Patrón "cargar datos al entrar a una pantalla":** (1) estado que arranca vacío (`null`/`[]`); (2) `useEffect` que dispara al montar; (3) render condicional (vacío → spinner/mensaje; lleno → contenido). El `[id]` hace que al navegar a otro hotel se vuelva a pedir.

## 12. Crear reserva — POST 🔴🎯

Primer `POST`: **mandar** datos. El **2º argumento de `axios.post` es el body**.

```js
export const crearReserva = async (idHotel, Nombre, FechaInicio, FechaFin) => {
  const response = await axios.post(`${API_BASE_URL}/reserva`, {
    diaInicio:     FechaInicio,    // ⚠️ las claves DEBEN coincidir con lo que espera el back
    diaFin:        FechaFin,
    nombreHuesped: Nombre,
    alojamiento:   idHotel
  });
  return response.data;
}
```
```jsx
const handleGuardar = async () => {
  try {
    for (const hotel of carrito) {              // una reserva por habitación del carrito
      await crearReserva(hotel.id, nombreCompleto,
                         campos.fechaEntrada.valor, campos.fechaSalida.valor);
    }
    alert('Reserva(s) guardada(s) exitosamente');   // feedback de éxito
    limpiarCarrito(); navigate("/");
  } catch (error) {
    alert('Hubo un error al guardar la reserva.');   // feedback de error (UX del pto 4)
  }
};
```

🔴 El contrato front↔back está en los **nombres del body**: si mandás `fechaInicio` en vez de `diaInicio`, el back recibe `undefined` y la validación falla.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cómo se manda data al backend con Axios y dónde va?*
> Con `axios.post(url, body)` (o `put`). El **segundo argumento es el body**: un objeto JS que Axios serializa a JSON automáticamente. Las claves del body tienen que coincidir con lo que el endpoint del back espera. La respuesta vuelve, como siempre, en `response.data`.

## 13. Popup de promoción — polling 🔴🎯📘

Disparada por el **tiempo**: cada X segundos revisar si hay promo nueva.

- **Ideal:** servidor empuja (push) vía **broker pub/sub** — eficiente, tiempo real, complejo.
- **Lo que usamos:** **polling** — el cliente pregunta (pull) cada X seg. Simple, gasta requests, tiene latencia.

```js
export const getPromocion = async () => {
  const response = await axios.get(`${API_BASE_URL}/notificacion`, {
    headers: { 'Cache-Control': 'no-cache' }
  });
  return response.data;   // back devuelve la última notificación NO leída (o 204)
}
```
```jsx
const [promocion, setPromocion] = useState(null);
const verificarPromocion = async () => {
  const promo = await getPromocion();
  setPromocion(promo.mensaje);
};
useEffect(() => {
  cargarHoteles();                                        // carga inicial
  const intervalo = setInterval(verificarPromocion, 30000); // reloj cada 30s
  return () => clearInterval(intervalo);                  // 🔑 limpieza al desmontar
}, []);                                                   // [] → corre una vez al montar
```
```jsx
const PromocionPopup = ({ mensaje, onClose }) => {
  if (!mensaje) return null;                              // sin promo → no renderiza
  return <div className="popup-overlay">...{mensaje}...<button onClick={onClose}>Cerrar</button></div>;
};
```

🔴 **Por qué el `clearInterval` es obligatorio:** React re-monta componentes muchas veces (sobre todo en dev). Cada montaje crea un `setInterval`. Sin limpiar, los intervalos **se acumulan** → varios relojes en paralelo pegándole al back (catarata de requests, memory leak). La función que retorna el `useEffect` (cleanup) la corre React **antes de re-ejecutar el efecto y al desmontar** → cada intervalo se destruye antes de crear el siguiente.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué un `setInterval` dentro de un `useEffect` necesita `clearInterval` en el return?*
> Porque cada vez que el efecto se ejecuta (montaje / re-render con deps que cambian) crea un nuevo intervalo. Sin limpieza, los intervalos se acumulan y se ejecutan en paralelo (requests multiplicadas, fugas de memoria). La función que el `useEffect` retorna es la de limpieza: React la corre antes de re-ejecutar el efecto y al desmontar el componente, garantizando que cada intervalo se destruya. Es el patrón general de cleanup para cualquier suscripción, timer o listener.

🟢 En el repo el intervalo es 30s; en clase lo bajaron a 5-15s para verlo. Mejora no incluida: marcar la notificación como leída al consultarla.

## 14. Qué viene 🟢📘

`PUT` (modificar reserva) / `DELETE` (cancelar) — mismo patrón, otro verbo; el back ya tiene esas rutas. **Contexto de usuario** (sesión) para operar sobre *sus* reservas.

---

## Resumen del patrón de integración 🔴🎯

Toda integración = misma receta, cambia verbo/URL/body:

1. **Función en `api.js`**: `axios.<verbo>(URL, [body])` → devuelve `response.data`, con `try/catch`.
2. **Estado** que arranca vacío (`null`/`[]`).
3. **Disparador**: `useEffect` (montaje/dep) o evento (`onClick`).
4. **Feedback**: spinner mientras carga, mensaje en el `catch` si falla.
5. **Back**: CORS habilitado para tu origen (una vez, en el server).

---

**FIN DEL APUNTE RESUMEN — SEMANA 11 PRÁCTICA**
