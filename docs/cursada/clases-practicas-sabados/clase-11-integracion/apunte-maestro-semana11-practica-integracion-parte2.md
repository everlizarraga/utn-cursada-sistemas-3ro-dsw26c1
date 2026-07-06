# 🔌 Apunte Maestro — Semana 11 Práctica · Parte 2
## Clase Práctica 11: Integración Front + Back con Axios

> **De qué va esta parte:** ya sabés hacer **una** llamada bien (Parte 1). Acá la receta se repite para cada funcionalidad de la app — paginar, traer el detalle, crear una reserva y mostrar un popup que aparece solo. En cada una vas a reconocer el mismo patrón: una función en el `api.js`, un estado en el componente, y un `useEffect` o un evento que dispara la llamada.

---

## 10. 🔴 Paginación: que el back no te mande *todo*

### 10.1 El problema

Cuando `getHotels` traía **todos** los hoteles de una, funcionaba con 6 registros. Pero con miles, eso **satura el navegador**: tenés que descargar, parsear y mantener en memoria una lista gigante, y la página se vuelve lenta o directamente revienta.

La solución es **paginar**: el back te manda de a "páginas" de N elementos, y el front pide la página que necesita. Esto requiere coordinación entre las dos puntas.

### 10.2 El lado del backend

El back tiene que **soportar** un parámetro de página. La cadena `controller → service → repository` queda así:

**Controller** — lee el query param y delega:
```js
async findAll(req, res, next) {
  try {
    const { page, limit, maxPrice } = req.query;   // ?page=2 → page = "2"

    const filters = {};
    if (maxPrice !== undefined) filters.maxPrice = parseFloat(maxPrice);

    const result = await this.alojamientoService.findAllPaginated(page, limit, filters);

    if (result.total === 0) return res.status(204).send();  // sin datos → 204 No Content
    res.json(result);
  } catch (error) {
    next(error);
  }
}
```

**Service** — valida/sanitiza y calcula el total de páginas:
```js
async findAllPaginated(page, limit = 5, filters = {}) {
  page  = Math.max(1, parseInt(page) || 1);              // nunca menor a 1
  limit = Math.min(100, Math.max(1, parseInt(limit) || 10)); // entre 1 y 100

  const result = await this.alojamientoRepository.findPaginated(page, limit, filters);
  const totalPaginas = Math.ceil(result.total / limit);  // ej: 6 items / 5 = 2 páginas

  return {
    pagina: page,
    perPage: limit,
    total: result.total,
    totalPaginas,
    data: result.data.map(a => this.toDTO(a))   // ← la lista va en .data
  };
}
```

**Repository** — la magia de Mongo: `skip` + `limit`:
```js
async findPaginated(page = 1, limit = 10, filters = {}) {
  const skip = (page - 1) * limit;   // página 2, limit 5 → salteo los primeros 5

  const [data, total] = await Promise.all([
    this.model.find(query).skip(skip).limit(limit),  // los N de esta página
    this.model.countDocuments(query)                  // cuántos hay en total
  ]);

  return { data, total, page, limit };
}
```

> 🟡 **Lo que tenés que registrar del back:** la respuesta de la API paginada es un **objeto con metadata**, no una lista pelada:
> ```json
> { "pagina": 2, "perPage": 5, "total": 6, "totalPaginas": 2, "data": [ ...los hoteles ] }
> ```
> Eso explica por qué en el front, después del `response.data`, todavía tenés que entrar a `.data` otra vez para sacar la lista (`hotelesCargados.data`). Hay dos `.data` en juego: el de Axios (sección 9 de la Parte 1) y el de tu propia API.

### 10.3 El lado del front

**La función del `api.js`** ya la viste en la Parte 1: `getHotels(page)` arma la URL con `?page=${page}`. Lo nuevo es **el componente que maneja en qué página estás**.

En `Home.jsx`, los estados relevantes:
```jsx
const [hoteles, setHoteles]           = useState([]);   // los de la página actual
const [currentPage, setCurrentPage]   = useState(1);    // en qué página estoy
const [totalPaginas, setTotalPaginas] = useState(1);    // cuántas hay en total
```

La función que carga una página:
```jsx
const cargarHoteles = async (page = 1) => {
  const hotelesCargados = await getHotels(page);   // pido la página al back
  setHoteles(hotelesCargados.data);                // la lista (ojo: .data de MI api)
  setCurrentPage(page);                             // recuerdo en qué página estoy
  setTotalPaginas(hotelesCargados.totalPaginas);   // cuántas páginas hay
}
```

**El componente `Paginacion`** es chiquito: arma un botón por cada página y avisa para arriba cuál se tocó.
```jsx
const Paginacion = ({ currentPage, totalPaginas, onPageChange }) => {
  return (
    <div className="paginacion">
      {/* genero un array [1, 2, ..., totalPaginas] y por cada número, un botón */}
      {Array.from({ length: totalPaginas }, (_, i) => i + 1).map((num) => (
        <button
          key={num}
          onClick={() => onPageChange(num)}                  // avisa: "tocaron la página num"
          className={num === currentPage ? 'active' : ''}    // resalta la página actual
        >
          {num}
        </button>
      ))}
    </div>
  );
};
```

Y cómo lo monta `Home`, conectando el click con la recarga:
```jsx
<Paginacion
  currentPage={currentPage}
  totalPaginas={totalPaginas}
  onPageChange={(page) => cargarHoteles(page)}   // al tocar un número, recargo esa página
/>
```

El ciclo completo: tocás el botón "2" → `onPageChange(2)` → `cargarHoteles(2)` → `getHotels(2)` → el back devuelve la página 2 → se actualiza el estado → React re-renderiza con los nuevos hoteles. **Patrón clásico de "estado arriba, evento que sube"**: el hijo (`Paginacion`) no sabe pedir datos, solo avisa qué se tocó; el padre (`Home`) reacciona.

> ⚠️ **Quirk del repo:** la paginación se muestra con `totalPaginas >= 1`, que es **siempre verdadero** → los botones aparecen aunque haya una sola página. Lo razonable sería `> 1` (si hay una sola página, no tiene sentido mostrar paginador). No rompe nada, pero si lo querés prolijo en tu TP, usá `> 1`.

> 🧩 **Puente a tu TP:** mismo patrón para paginar la "Búsqueda de turnos". El back devuelve `{ total, totalPaginas, data }`, el front guarda `currentPage`/`totalPaginas` y un componente de paginación sube el número tocado. Cambia el dominio, no la mecánica.

---

## 11. 🟡 Detalle por ID: traer un solo recurso

Cuando entrás al detalle de un hotel, antes lo buscabas en el **mock** (`hoteles.find(h => h.id === id)`). Eso ya no sirve: el ID que ahora maneja la app es el `_id` que genera Mongo, que **no coincide** con los IDs inventados del mock. Por eso pasaba lo de "Hotel no encontrado": buscaba un ID de Mongo dentro de la lista mockeada.

La solución es pedir **ese** hotel puntual al back por su ID.

**Función del `api.js`:**
```js
export const getHotelById = async (id) => {
  try {
    const response = await axios.get(`${API_BASE_URL}/alojamiento/${id}`);  // GET /alojamiento/:id
    return response.data;
  } catch (error) {
    console.error(`Error al obtener el hotel con id: ${id}:`, error);
    throw error;
  }
}
```

**En el componente `HotelDetailPage.jsx`:**
```jsx
const { id } = useParams();              // el ID viene de la URL (/hotel/:id)
const [hotel, setHotel] = useState(null);

useEffect(() => {
  const cargarHotel = async () => {
    const data = await getHotelById(id); // llamada al backend
    setHotel(data);
  };
  cargarHotel();
}, [id]);   // ← se vuelve a ejecutar si cambia el id

// mientras hotel sea null (todavía no llegó), muestro un mensaje;
// cuando llega, pinto el detalle
if (!hotel) {
  return <h1>Hotel no encontrado</h1>;
}
```

> 🔴 **Patrón a fijar (vale para cualquier "cargar datos al entrar a una pantalla"):**
> 1. Un estado que arranca "vacío" (`null` o `[]`).
> 2. Un `useEffect` que dispara la llamada cuando el componente se monta.
> 3. Un renderizado condicional: mientras está vacío → spinner/mensaje; cuando llega → el contenido.
>
> El array de dependencias `[id]` es clave: hace que si navegás de un hotel a otro (cambia el `id`), se vuelva a pedir el nuevo. Si lo dejaras en `[]`, cargaría una sola vez y no se actualizaría al cambiar de hotel.

---

## 12. 🔴 Crear una reserva: el primer POST

Hasta acá todo fue `GET` (traer datos). Crear una reserva es **mandar** datos: un `POST` con un body.

**Función del `api.js`** — el segundo argumento de `axios.post` es el **body** que viaja al server:
```js
export const crearReserva = async (idHotel, Nombre, FechaInicio, FechaFin) => {
  try {
    const response = await axios.post(`${API_BASE_URL}/reserva`, {
      // este objeto es el body; las claves deben coincidir con lo que espera el back
      diaInicio:     FechaInicio,
      diaFin:        FechaFin,
      nombreHuesped: Nombre,
      alojamiento:   idHotel
    });
    return response.data;
  } catch (error) {
    console.error(`Error al crear la reserva para el hotel con id: ${idHotel}:`, error);
    throw error;
  }
}
```

> 🔴 **El contrato front↔back está en los nombres del body.** El back (su service de reserva) espera exactamente `diaInicio`, `diaFin`, `nombreHuesped` y `alojamiento`. Si en el front mandás `fechaInicio` en vez de `diaInicio`, el back recibe `undefined` en ese campo y la validación falla. Cuando integres, **mirá qué nombres espera el back** y mandá esos.

**En el componente `Checkout.jsx`**, el handler del botón "Guardar":
```jsx
const handleGuardar = async () => {
  const nombreCompleto = `${campos.nombre.valor} ${campos.segundoNombre.valor} ${campos.apellido.valor}`.trim();

  try {
    // el carrito puede tener varias habitaciones → una reserva por cada una
    for (const hotel of carrito) {
      await crearReserva(
        hotel.id,
        nombreCompleto,
        campos.fechaEntrada.valor,
        campos.fechaSalida.valor
      );
    }
    alert('Reserva(s) guardada(s) exitosamente');   // feedback de éxito al usuario
    limpiarCarrito();
    navigate("/");
  } catch (error) {
    console.error('Error al crear la reserva:', error);
    alert('Hubo un error al guardar la reserva. Intenta nuevamente.');  // feedback de error
  }
};
```

Fijate cómo se cierra el círculo de UX de la Parte 1: el `try/catch` **siempre** termina avisándole algo al usuario — éxito o error. Nunca queda mudo.

> 🟢 **Detalle de la demo:** el formulario pide email, repetir email, segundo nombre, etc., pero al back solo se mandan las 4 cosas obligatorias. Se podría guardar más, pero habría que tocar el back también. Para el ejemplo alcanza con lo mínimo.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cómo se manda data al backend con Axios y dónde va?*
> Con `axios.post(url, body)` (o `put`). El **segundo argumento es el body**: un objeto JS que Axios serializa a JSON automáticamente. Las claves del body tienen que coincidir con lo que el endpoint del back espera. La respuesta vuelve, como siempre, en `response.data`.

---

## 13. 🔴 Popup de promoción: integración disparada por el tiempo (polling)

La última funcionalidad es distinta: no la dispara un click ni la carga de pantalla, sino **el paso del tiempo**. Queremos que, cada cierto rato, la app revise si hay una promoción nueva y, si la hay, muestre un popup.

### 13.1 La solución "correcta" vs la que usamos

Lo ideal en un sistema real sería que el **servidor avise** al cliente cuando hay novedad (un componente *broker* con patrón **publicador/suscriptor** — el server publica, el cliente está suscripto). Pero eso es pesado para el ejemplo.

En su lugar usamos **polling**: el cliente le pregunta al server *"¿hay algo nuevo?"* cada X segundos. Más simple, menos eficiente, perfecto para la clase.

> **Diferencia conceptual (puede caer en parcial):**
> - **Pub/Sub (broker):** el servidor **empuja** (push) la novedad cuando ocurre. Eficiente, en tiempo real, más complejo.
> - **Polling:** el cliente **pregunta** (pull) cada cierto tiempo. Simple, pero gasta requests aunque no haya nada nuevo y tiene latencia (hasta el próximo "tic").

### 13.2 La función y el endpoint

```js
export const getPromocion = async () => {
  try {
    const response = await axios.get(`${API_BASE_URL}/notificacion`, {
      headers: { 'Cache-Control': 'no-cache' }   // siempre fresco (sección 8, Parte 1)
    });
    return response.data;
  } catch (error) {
    console.error("Error obteniendo la promoción:", error);
    throw error;
  }
}
```

Del lado del back, el endpoint `/notificacion` devuelve la última notificación **no leída** (o un `204` si no hay ninguna). El objeto trae un `mensaje`, que es lo que el popup muestra.

### 13.3 El polling con `setInterval` dentro de `useEffect`

Acá está la parte conceptualmente más rica de toda la clase. En `Home.jsx`:

```jsx
const [promocion, setPromocion] = useState(null);

const verificarPromocion = async () => {
  try {
    const promo = await getPromocion();
    setPromocion(promo.mensaje);   // si hay promo, guardo el mensaje
  } catch (error) {
    console.error("Error obteniendo promoción:", error);
  }
};

useEffect(() => {
  cargarHoteles();   // carga inicial de hoteles (al montar)

  // arranco un "reloj": cada 30 segundos ejecuta verificarPromocion
  const intervalo = setInterval(verificarPromocion, 30000);

  // 🔑 función de limpieza: se ejecuta cuando el componente se desmonta
  return () => clearInterval(intervalo);
}, []);   // [] → el efecto corre una sola vez, al montar
```

Y el popup, que se muestra **solo si hay mensaje**:
```jsx
const PromocionPopup = ({ mensaje, onClose }) => {
  if (!mensaje) return null;   // sin promo → no renderiza nada

  return (
    <div className="popup-overlay">
      <div className="popup-contenido">
        <p>{mensaje}</p>
        <button onClick={onClose}>Cerrar</button>
      </div>
    </div>
  );
};
```

### 13.4 🔴 Por qué el `clearInterval` es obligatorio (no opcional)

Este es **el** concepto a entender de la sección. React **re-renderiza y re-monta** componentes muchas veces, sobre todo en desarrollo. Cada vez que se monta el componente, el `useEffect` corre y crea **un** `setInterval`.

Si no limpiás el intervalo viejo cuando el componente se desmonta, los intervalos **se acumulan**: tenés dos, tres, diez relojes corriendo a la vez, todos pegándole al back. En vez de una request cada 30 segundos, terminás con una catarata de requests. Memory leak clásico de React.

La función que devolvés en el `useEffect` (`return () => clearInterval(intervalo)`) es la **función de limpieza** (*cleanup*): React la ejecuta automáticamente **antes de re-ejecutar el efecto y cuando el componente se desmonta**. Así, cada intervalo que se crea se destruye antes de crear el siguiente → nunca se acumulan.

```
montaje    → useEffect corre → crea intervalo A
desmontaje → cleanup corre   → clearInterval(A)   ✓ limpio
remontaje  → useEffect corre → crea intervalo B
...
```

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué un `setInterval` dentro de un `useEffect` necesita `clearInterval` en el return?*
> Porque cada vez que el efecto se ejecuta (montaje / re-render con deps que cambian) crea un nuevo intervalo. Sin limpieza, los intervalos se acumulan y se ejecutan en paralelo (requests multiplicadas, fugas de memoria). La función que el `useEffect` retorna es la de limpieza: React la corre antes de re-ejecutar el efecto y al desmontar el componente, garantizando que cada intervalo se destruya. Es el patrón general de cleanup para cualquier suscripción, timer o listener.

> 🟢 **Detalle de la demo:** en el repo el intervalo es de **30 segundos** (`30000`). En la clase lo bajaron a 5-15 segundos solo para poder verlo rápido en vivo. También se mencionó una mejora del lado del back (marcar la notificación como "leída" al consultarla, para que no reaparezca), pero la dejaron afuera por simplicidad.

---

## 14. 🟢 Qué viene después + cierre

Lo que quedó pendiente para próximas clases, mencionado al cierre:

- **`PUT` y `DELETE`** — para **modificar** una reserva (cambiar fechas → `PUT`) o **cancelarla** (`DELETE`). Mismo patrón de Axios, otros verbos. El back ya tiene esos endpoints (las rutas de `reserva` soportan `put` y `delete`).
- **Contexto de usuario** (sesión) — para saber *quién* está logueado y, por ejemplo, mostrar/cancelar solo *sus* reservas. Eso es tema de la parte de sesión/estado global.

**Material que dejó la cátedra:**
- Documentación de Axios (para ver el resto de métodos): `https://axios-http.com/es/docs/intro`
- Artículo de errores de CORS de MDN: `https://developer.mozilla.org/es/docs/Web/HTTP/Guides/CORS/Errors`

(Te los dejo como **opcionales para profundizar** — todo lo que necesitás para la clase ya está en este apunte.)

---

## Resumen del patrón de integración (lo que te llevás)

Toda integración, sea la funcionalidad que sea, es la **misma receta**:

1. **Una función en el `api.js`** que hace `axios.<verbo>(URL, [body])` y devuelve `response.data`, envuelta en `try/catch`.
2. **Un estado** en el componente que arranca vacío (`null`/`[]`).
3. **Un disparador**: `useEffect` (al montar / al cambiar una dep) o un evento (`onClick`).
4. **Feedback al usuario**: spinner mientras carga, mensaje en el `catch` si falla.
5. Del lado del back, **CORS habilitado** para tu origen (una sola vez, en el server).

Cambian el verbo (`GET`/`POST`/`PUT`/`DELETE`), la URL y el body. El esqueleto es siempre este.

---

**FIN — APUNTE MAESTRO SEMANA 11 PRÁCTICA · PARTE 2**

*Con esta Parte 2 queda cerrado el apunte maestro completo de la Clase Práctica 11 (Integración Front + Back).*
