# 🛒 Apunte Maestro (adaptado a MegaSuper) — Semana 11 Práctica · Parte 2
## Clase Práctica 11: Integración Front + Back, sobre el repo del MegaSuper

> **De qué va esta parte:** aplicar la receta de la Parte 1 a cada funcionalidad del MegaSuper — paginar, traer el detalle, mandar un POST — y un apéndice de notificaciones con polling que conecta directo con tu TP. Mismo patrón siempre: función en el service, estado en el componente, disparador (`useEffect` o evento).
>
> Marcas: 🔴🟡🟢 · 🎯 aplicar · 📘 parcial · 🧩 puente al TP (Sweet Medical).

---

## 9. 🔴 Paginación: el back ya la soporta, el front todavía no 🎯

### 9.1 El problema

Hoy la Home del MegaSuper trae **todos** los productos de una (vía mock) y filtra del lado del cliente. Con pocos productos va bien; con miles, satura el navegador. La solución es **paginar**: el back manda de a N, el front pide la página que necesita.

Lo bueno: **el backend del MegaSuper YA pagina**. Solo falta que el front lo aproveche.

### 9.2 El lado del backend (ya hecho)

```js
// server/controllers/ProductoController.js — findAll (resumido)
findAll = async (req, res, next) => {
  const paginacion = this.extraerPaginacion(req.query)  // page (def 1), limit (def 10)
  const filtros    = this.extraerFiltros(req.query)     // precioMin, precioMax, categoria
  const resultado  = this.productoService.obtenerTodos({ ...paginacion, filtros })

  return res.status(200).json({
    status: "success",
    data: resultado.productos,                  // la lista de esta página
    paginacion: {
      numeroPagina:   resultado.numeroPagina,
      limitePorPagina: resultado.limitePorPagina,
      totalPaginas:   resultado.totalPaginas,   // ← cuántas páginas hay en total
      totalProductos: resultado.totalProductos
    }
  })
}
```

El service valida y calcula el total de páginas; el repository corta el array en memoria (es el equivalente "casero" del `skip`/`limit` de Mongo):

```js
// server/services/ProductoService.js — obtenerTodos (resumido)
const { productos, totalProductos } = this.productoRepository.obtenerPaginados(
  numeroPagina, limitePorPagina, filtros
)
const totalPaginas = totalProductos === 0 ? 0 : Math.ceil(totalProductos / limitePorPagina)
```

🟡 Fijate los **nombres de los campos**: `numeroPagina`, `limitePorPagina`, `totalPaginas`, `totalProductos`. (En el video de CIrbnb se llamaban distinto — `pagina`, `perPage`, `total`. Da igual el nombre; lo que importa es que el front lea **los del MegaSuper**.)

### 9.3 El lado del front (lo que hay que agregar)

Hoy la Home no tiene estado de paginación. Habría que agregarlo y un componente de paginación (el MegaSuper no trae uno, lo armás vos):

```jsx
// Home.jsx — agregando paginación
const [productos, setProductos]       = useState([]);
const [currentPage, setCurrentPage]   = useState(1);
const [totalPaginas, setTotalPaginas] = useState(1);

const cargarProductos = async (page = 1) => {
  const respuesta = await getProducts(page);     // service de la Parte 1
  setProductos(respuesta.data);                  // ← .data (la lista, dentro del sobre)
  setCurrentPage(respuesta.paginacion.numeroPagina);
  setTotalPaginas(respuesta.paginacion.totalPaginas);
};

useEffect(() => { cargarProductos(1); }, []);    // carga la página 1 al montar
```

```jsx
// Componente Paginacion (a crear): un botón por página, avisa cuál se tocó
const Paginacion = ({ currentPage, totalPaginas, onPageChange }) => (
  <div className="paginacion">
    {Array.from({ length: totalPaginas }, (_, i) => i + 1).map((num) => (
      <button key={num}
              onClick={() => onPageChange(num)}                 // sube el número tocado
              className={num === currentPage ? 'active' : ''}>{num}</button>
    ))}
  </div>
);
```

```jsx
// En la Home, conectando el click con la recarga:
{totalPaginas > 1 && (
  <Paginacion currentPage={currentPage} totalPaginas={totalPaginas}
              onPageChange={(page) => cargarProductos(page)} />
)}
```

Ciclo: click "2" → `onPageChange(2)` → `cargarProductos(2)` → `getProducts(2)` → el back devuelve la página 2 → estado → re-render. Patrón **estado arriba, evento que sube**.

> ⚠️ **Tensión de diseño que vas a chocar:** hoy el buscador del MegaSuper filtra **del lado del cliente** sobre la lista cargada. Con paginación server-side, eso se rompe (solo filtraría la página actual). Lo coherente es mover el filtro **al back** — que ya acepta `?categoria=` y `?precioMin/Max=`. O sea: buscar = pedirle al back la página filtrada, no filtrar en memoria.

> 🧩 **Puente al TP — esto es el corazón de tu Entrega 3:** la "Búsqueda de turnos" de Sweet Medical pide exactamente esto — filtros (profesional, especialidad, práctica, sede, rango de fechas), **paginación** y **ordenamiento**, todo resuelto contra el backend. La exposición pregunta literalmente "cómo se integran filtros, paginación u ordenamiento". El patrón de arriba (estado de página + llamada parametrizada al back) es la base; le sumás los filtros como query params.

---

## 10. 🟡 Detalle por ID: del `find` en el mock a `GET /productos/:id` 🎯

Hoy el detalle busca en el **mock**:

```jsx
// ProductDetailPage.jsx (estado actual)
const { id } = useParams();
const producto = productos.find((p) => p.id === parseInt(id));   // busca en el mock
```

Integrado, se pide al back ese producto puntual:

```js
// productsService.js
export const getProductById = async (id) => {
  const response = await axios.get(`${API_BASE_URL}/productos/${id}`);
  return response.data.data;   // {status, data} → el producto está en .data.data
};
```

```jsx
// ProductDetailPage.jsx (integrado)
const { id } = useParams();
const [producto, setProducto] = useState(null);

useEffect(() => {
  const cargar = async () => setProducto(await getProductById(id));
  cargar();
}, [id]);                          // se re-ejecuta si cambia el id (navegás a otro producto)

if (!producto) {
  return <h1>Producto no encontrado</h1>;   // mientras null → mensaje (o spinner)
}
```

🔴 **Patrón "cargar datos al entrar a una pantalla":** (1) estado que arranca vacío (`null`); (2) `useEffect` que dispara al montar; (3) render condicional (vacío → spinner/mensaje; lleno → contenido). El `[id]` hace que al navegar a otro producto se vuelva a pedir.

> ⚠️ **Dos detalles propios del MegaSuper que te van a morder si no los ves:**
>
> 1. **El back no devuelve todos los campos que el mock tenía.** El mock de productos trae `imagen` y `descripcion`, pero el modelo `Producto` del back es solo `{ id, nombre, precio, cantidad, categoria }`. Al integrar, `producto.imagen` y `producto.descripcion` van a llegar **`undefined`** → imagen rota y descripción vacía. Esto es **el contrato front↔back**: si el back no devuelve un campo, el front lo recibe `undefined`. Solución: o agregás esos campos al modelo/persistencia del back, o ajustás el front para no depender de ellos.
>
> 2. **Los IDs son numéricos** en el mock y en el back (no hay `_id` de Mongo, porque es in-memory). Por eso el `parseInt(id)` ya estaba bien. Acá **no** tenés el problema de "id del mock vs `_id` de Mongo" que sí aparecía en el video — el back valida que el `id` sea un entero positivo.

> 🧩 **Puente al TP:** la pantalla de detalle de un turno/servicio en Sweet Medical es el mismo patrón. Y el "contrato de campos" es clave: en la búsqueda de turnos te van a pedir mostrar profesional, especialidad, fecha, sede y **costo según el plan del paciente** — asegurate de que el back devuelva todos esos campos, o el front los va a recibir `undefined`.

---

## 11. 🔴 Mandar datos: el POST 🎯

Hasta acá todo fue `GET`. Mandar datos es un `POST` con un **body**. En Axios, el body es el **segundo argumento**.

El MegaSuper tiene `POST /productos` (alta de un producto). Lo usamos para ver la mecánica del POST de forma **real y ejecutable**:

```js
// productsService.js
export const crearProducto = async (nuevoProducto) => {
  try {
    // el 2º argumento es el BODY; las claves deben coincidir con lo que espera el back
    const response = await axios.post(`${API_BASE_URL}/productos`, {
      nombre:    nuevoProducto.nombre,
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

```jsx
// patrón en un componente (ej. un form de alta), con feedback al usuario
const handleGuardar = async () => {
  try {
    await crearProducto(form);
    alert('Producto creado con éxito');     // feedback de éxito
  } catch (error) {
    alert('Hubo un error al crear el producto');   // feedback de error (UX del pto 3)
  }
};
```

🔴 **El contrato está en los nombres del body.** El back valida que vengan exactamente `nombre`, `precio`, `cantidad`, `categoria` y **rechaza campos no permitidos** (devuelve `BadRequestError` si mandás de más o de menos). Si mandás `nombreProducto` en vez de `nombre`, falla.

### 11.1 ⚠️ Lo que el MegaSuper NO tiene (y por qué importa)

En el video, el POST era **crear una reserva** al confirmar el carrito. En el MegaSuper, el checkout actual **no persiste nada**: `handleGuardar` solo hace un `alert` y vacía el carrito. **No hay endpoint de "orden/compra"** — el único POST que existe es el de productos.

O sea: el "checkout que guarda la compra" necesitaría un endpoint nuevo en el back (`POST /ordenes` o similar) que hoy no está. Por eso usamos `POST /productos` para enseñar la mecánica.

> 🧩 **Puente al TP — y acá encaja perfecto:** en Sweet Medical, el POST equivalente es **reservar un turno**. Y mirá la trayectoria de tu TP:
> - **Entrega 3 (ahora):** el carrito / **preselección de turnos vive solo en el cliente, sin persistir** — igual que el carrito del MegaSuper.
> - **Entrega 4:** recién ahí se integra todo y se persiste la reserva (el POST real).
>
> Es decir: "carrito client-side ahora, POST de confirmación después" **es exactamente el plan de tu TP**, no una limitación del ejemplo. Lo que aprendés del POST acá lo vas a usar en la Entrega 4.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cómo se manda data al backend con Axios y dónde va?*
> Con `axios.post(url, body)` (o `put`). El **segundo argumento es el body**: un objeto JS que Axios serializa a JSON automáticamente. Las claves del body tienen que coincidir con lo que el endpoint del back espera. La respuesta vuelve, como siempre, en `response.data`.

---

## 12. 🟢 El carrito (Context API): ya está, y es clave para tu TP

El MegaSuper maneja el carrito con **Context API** (`CartContext`), no con props pasadas mano a mano. El provider expone `carrito`, `actualizarCarrito` y `limpiarCarrito`, y cualquier componente los usa con `useCart()`:

```jsx
// context/CartContext.jsx (ya existente, resumido)
const CartContext = createContext();
export const CartProvider = ({ children }) => {
  const [carrito, setCarrito] = useState([]);
  const actualizarCarrito = (producto) => setCarrito((prev) => [...prev, producto]);
  const limpiarCarrito = () => setCarrito([]);
  return <CartContext.Provider value={{ carrito, actualizarCarrito, limpiarCarrito }}>
    {children}
  </CartContext.Provider>;
};
export const useCart = () => useContext(CartContext);
```

No es parte de la "integración" (vive 100% en el front, no toca el back), pero lo incluyo porque…

> 🧩 **Puente al TP — directo:** la Entrega 3 te pide un **"módulo de preselección de turnos, similar a un carrito, que vive exclusivamente en el frontend"**: preseleccionar varios turnos, ver el resumen, eliminar de la preselección. Eso es **este `CartContext`**, cambiando productos por turnos. La exposición pregunta "cómo resolvieron el almacenamiento del estado del carrito/preselección" → Context API es una respuesta válida y prolija.

---

## 13. 🔵 Apéndice: notificaciones con polling 🎯📘

> ⚠️ **Esto NO está en el repo del MegaSuper** (no tiene entidad de notificaciones). Lo incluyo como apéndice conceptual por dos razones: (1) es muy probable que el `setInterval` + cleanup del `useEffect` caiga en parcial; (2) **tu TP sí lo necesita** (ver el puente al final). Tomalo como "así se haría", no como parte del MegaSuper.

### 13.1 El problema y las dos soluciones

Queremos que la app revise cada cierto tiempo si hay una notificación nueva.

- **Lo ideal:** el servidor **empuja** (push) la novedad cuando ocurre — patrón **publicador/suscriptor** (broker). Eficiente, tiempo real, complejo.
- **Lo simple (polling):** el cliente **pregunta** (pull) cada X segundos. Gasta requests aunque no haya nada, y tiene latencia, pero es fácil.

### 13.2 El polling con `setInterval` dentro de `useEffect`

```jsx
const [notificacion, setNotificacion] = useState(null);

const verificarNotificaciones = async () => {
  try {
    const data = await getNotificacionesSinLeer();   // GET al back
    setNotificacion(data[0] ?? null);                // la más reciente, si hay
  } catch (e) { console.error(e); }
};

useEffect(() => {
  const intervalo = setInterval(verificarNotificaciones, 30000);  // cada 30s
  return () => clearInterval(intervalo);   // 🔑 limpieza al desmontar / re-ejecutar
}, []);
```

### 13.3 🔴 Por qué el `clearInterval` es obligatorio

React re-monta componentes muchas veces (sobre todo en desarrollo). Cada montaje crea un `setInterval`. Sin limpiar, los intervalos **se acumulan** → varios relojes en paralelo pegándole al back (catarata de requests, memory leak). La función que retorna el `useEffect` (cleanup) la corre React **antes de re-ejecutar el efecto y al desmontar** → cada intervalo se destruye antes de crear el siguiente.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué un `setInterval` dentro de un `useEffect` necesita `clearInterval` en el return?*
> Porque cada vez que el efecto se ejecuta (montaje / re-render con deps que cambian) crea un nuevo intervalo. Sin limpieza, los intervalos se acumulan y se ejecutan en paralelo (requests multiplicadas, fugas de memoria). La función que el `useEffect` retorna es la de limpieza: React la corre antes de re-ejecutar el efecto y al desmontar el componente, garantizando que cada intervalo se destruya. Es el patrón general de cleanup para cualquier suscripción, timer o listener.

> 🧩 **Puente al TP — acá se vuelve muy concreto:** tu Entrega 2 pide endpoints de notificaciones (**sin leer**, **leídas**, **marcar como leída**), y la Entrega 3 pide **feedback visual de notificaciones** en la UI. Una forma de surfacearlas en el front es justamente este polling: cada X segundos pegarle a "notificaciones sin leer" y mostrar las nuevas. No es la única forma, pero es la más directa con lo que ya tenés en el back.

---

## Resumen del patrón de integración (lo que te llevás)

Toda integración del MegaSuper (y de tu TP) es la **misma receta**, cambiando verbo/URL/body:

1. **Función en `productsService.js`**: `axios.<verbo>(URL, [body])` → devuelve `response.data` (o `.data.data` si hay sobre), con `try/catch`.
2. **Estado** en el componente que arranca vacío (`null`/`[]`).
3. **Disparador**: `useEffect` (al montar / al cambiar una dep) o un evento (`onClick`).
4. **Feedback al usuario**: spinner mientras carga, mensaje en el `catch` si falla, aviso de "sin resultados" si viene vacío.
5. Del lado del back, **CORS habilitado** para tu origen (idealmente restringido, no `cors()` abierto).

---

## Mapa rápido MegaSuper → tu TP (Sweet Medical, Entrega 3)

| En MegaSuper | En tu TP |
|---|---|
| Home: lista de productos + buscador | **Búsqueda y visualización de turnos** (filtros + paginación + orden, contra el back) |
| `getProducts` con Axios | Las llamadas a tu API de turnos con Axios |
| Detalle de producto por ID | Detalle de turno/servicio |
| `CartContext` (carrito client-side) | **Módulo de preselección de turnos** (cliente, sin persistir) |
| `POST /productos` (mecánica) | Reservar turno (POST) — recién en Entrega 4 |
| Apéndice: polling de notificaciones | **Visualización de notificaciones** (endpoints de Entrega 2) |
| Spinner / `{!length ? ...}` | Loaders/skeletons + estados de carga/error/vacío (RNF Entrega 3) |
| `REACT_APP_API_URL` (CRA) | `NEXT_PUBLIC_API_URL` (Next.js) |

---

**FIN — APUNTE MAESTRO (MEGASUPER) SEMANA 11 PRÁCTICA · PARTE 2**

*Adaptación de estudio sobre el repo del MegaSuper. El registro fiel de la clase oficial es el apunte sobre CIrbnb; este existe para mantener continuidad y tender el puente a Sweet Medical.*
