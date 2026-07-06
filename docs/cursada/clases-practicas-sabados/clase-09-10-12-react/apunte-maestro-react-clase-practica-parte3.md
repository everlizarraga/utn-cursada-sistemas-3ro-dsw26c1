# 📘 Apunte Maestro — React (Práctica) · Parte 3

## El hands-on: la app armándose de verdad

---

> **Cómo leer este apunte.** Tercera parte de la Fase 2. Cubre la **segunda mitad de la clase 10**: el hands-on donde MegaSuper pasa de piezas sueltas a una app que carga datos, busca, arma el carrito y hace checkout. Condensado, con código real del repo y punteros **🔎 → Módulo X del recorrido**. Acá también señalo, con honestidad, un par de verrugas del código en vivo.

---
---

## 1. 🟡 Librerías de componentes: Material UI

En vez de estilar cada botón y campo desde cero, la clase usa **Material UI (MUI)**: componentes ya hechos y lindos. Se configuran por **props** (como cualquier componente). Y para que todos usen la identidad de la marca, se define un **tema** con `createTheme` y se envuelve la app con `ThemeProvider`:

```javascript
// App.jsx
import { createTheme, ThemeProvider } from '@mui/material';

const theme = createTheme({
  palette: { primary: { main: '#ff8c00' } },        // el naranja de MegaSuper
  typography: { fontFamily: "'Poppins', sans-serif" },
});

// <ThemeProvider theme={theme}> ...toda la app... </ThemeProvider>
```

Desde ahí, cada `<Button>`, `<TextField>`, `<Card>` de MUI usa ese color y esa fuente.

> 🔎 Profundización (CSS-in-JS, MUI, `ThemeProvider`): **Módulo 10** del recorrido (y Parte 4 de estos apuntes).

---

## 2. 🔴 Inputs controlados

Un **input controlado** tiene su valor en el estado: `value` lo lee del estado y `onChange` lo actualiza en cada tecleo. La barra de búsqueda lo hace (con un `TextField` de MUI, que por dentro **es** un input controlado):

```javascript
// components/productSearchBar/ProductSearchBar.jsx (fragmento)
const [searchText, setSearchText] = useState('');

<TextField
  value={searchText}                               // muestra el estado
  onChange={(e) => setSearchText(e.target.value)}  // al escribir, actualiza el estado
  placeholder="¿Qué buscas?"
/>
```

Así el estado es la **única fuente de verdad** del texto, y se puede usar para buscar.

> 🎓 **Para el parcial, si te preguntan — "¿Qué es un input controlado?"**
> Un input cuyo valor está gobernado por el estado: `value` se lee del estado y `onChange` lo actualiza. El estado es la única fuente de verdad y queda siempre sincronizado con lo que se ve.

> 🔎 Profundización: **Módulo 4** del recorrido.

---

## 3. 🔴 La capa de servicio

La obtención de datos se separa en un archivo aparte (el **service**), para que los componentes no se ocupen del "cómo". Como todavía no hay backend, se simula con una Promesa + `setTimeout`:

```javascript
// service/productsService.js
import { productos } from '../mockdata/Productos';

export const getProductsSlowly = () => new Promise((resolve) => {
  setTimeout(() => { resolve(productos); }, 3000);   // simula 3s de red
});
```

El componente llama a `getProductsSlowly()` y espera la Promesa, igual que si fuera un servidor real. El día que haya backend, se cambia el adentro del service y el componente sigue igual.

> 🔎 Profundización (servicio, `useEffect` para cargar, errores): **Módulo 5** del recorrido.

---

## 4. 🔴 Lifting state up: el `Home` orquestando

Acá está el patrón clave de la clase. El `Home` es el **padre** que tiene el estado y coordina a dos hijos: la barra de búsqueda (`ProductSearchBar`) y el carrusel (`ProductCarousel`). El estado vive en el `Home`; a la barra le pasa una **función** (callback) para buscar, y al carrusel le pasa los **datos** ya filtrados:

```javascript
// features/home/Home.jsx (fragmento)
const [productos, setProductos] = useState([]);
const [productosFiltrados, setProductosFiltrados] = useState([]);

const filtrarProductos = (searchText) => {
  if (searchText.trim() === '') {
    setProductosFiltrados(productos);
  } else {
    const texto = searchText.toLowerCase();
    setProductosFiltrados(
      productos.filter(p =>
        p.nombre.toLowerCase().includes(texto) ||
        p.categoria.toLowerCase().includes(texto)
      )
    );
  }
};

return (
  <>
    <ProductSearchBar filtrarProductos={filtrarProductos} />  {/* callback hacia abajo */}
    {/* ...spinner o... */}
    <ProductCarousel productos={productosFiltrados} />        {/* datos hacia abajo */}
  </>
);
```

La barra, cuando el usuario aprieta "Buscar", **llama a la función del padre**: `onClick={() => filtrarProductos(searchText)}`. El `Home` recalcula la lista filtrada y se la pasa al carrusel. **Datos para abajo (props), eventos para arriba (callbacks).**

> 🎓 **Para el parcial, si te preguntan — "¿Qué es lifting state up?"**
> Mover un estado compartido al componente padre común de los que lo necesitan. El padre lo maneja como única fuente de verdad: distribuye datos a los hijos por props y recibe los cambios por callbacks. Se usa cuando dos o más componentes necesitan compartir un dato.

> 🔎 Profundización: **Módulo 6** del recorrido.

---

## 5. 🟡 Loading con spinner

Mientras los datos viajan (los 3s del service), se muestra un spinner en vez de una pantalla vacía. El `Home` lo decide con renderizado condicional, usando `react-bootstrap`:

```javascript
{!productos.length ? (
  <div className="spinner"><Spinner /></div>     // mientras carga
) : (
  <ProductCarousel productos={productosFiltrados} />   // cuando llegó
)}
```

> 🔎 Profundización (estados de carga, skeleton): **Módulo 5** del recorrido.

---

## 6. 🔴 El carrito como estado global (en `App`)

El carrito lo necesitan varias pantallas, así que su estado vive bien arriba, en `App`, junto con las funciones para modificarlo. `App` se las pasa a las páginas por **props** a través de las rutas:

```javascript
// App.jsx (fragmento)
function App() {
  const [carrito, setCarrito] = useState([]);

  const actualizarCarrito = (producto) => setCarrito([...carrito, producto]);
  const limpiarCarrito = () => setCarrito([]);

  return (
    <ThemeProvider theme={theme}>
      <Routes>
        <Route path="/" element={<Layout carrito={carrito} />}>
          <Route index element={<Home />} />
          <Route path="/productos/:id"
            element={<ProductDetailPage carrito={carrito} actualizarCarrito={actualizarCarrito} />} />
          <Route path="/checkout"
            element={<Checkout carrito={carrito} limpiarCarrito={limpiarCarrito} />} />
        </Route>
      </Routes>
    </ThemeProvider>
  );
}
```

> ⚠️ **Verruga honesta del código en vivo:** `actualizarCarrito` hace `setCarrito([...carrito, producto])`, que cierra sobre el `carrito` del render actual. Funciona, pero la forma robusta es la de función: `setCarrito(prev => [...prev, producto])`. **La versión de la clase 12 (Context) justamente la corrige así** — lo vas a ver en la Parte 4.

> 🔎 Profundización: **Módulo 6** del recorrido.

---

## 7. 🔴 La página de detalle: agregar al carrito

`ProductDetailPage` usa **`useParams`** para saber qué producto es, tiene un selector de **unidades** (estado local) y, al agregar, llama a la función del padre (`actualizarCarrito`) y vuelve al inicio con `useNavigate`:

```javascript
// features/products/ProductDetailPage.jsx (fragmento)
const { id } = useParams();
const producto = productos.find((p) => p.id === parseInt(id));   // ⚠️ parseInt: el id viene como string
const [unidades, setUnidades] = useState(0);

useEffect(() => { setUnidades(0); }, [id, carrito]);   // ⚠️ ver nota

const agregarAlCarrito = () => {
  actualizarCarrito(conUnidades(unidades, producto));   // avisa al padre (App)
  navigate('/');                                         // vuelve al inicio
};
```

> ⚠️ **Verruga honesta:** ese `useEffect(() => setUnidades(0), [id, carrito])` resetea el selector de unidades. Resetear cuando cambia `id` está bien (es otro producto). Meter **`carrito`** como dependencia es lo discutible: hace que el selector se reinicie cada vez que cambia el carrito. Es el punto que en la clase quedó "fuera del guion". No es un error grave, pero sabelo.

> 🔎 Profundización (`useParams`, `useNavigate`): **Módulo 7** del recorrido.

---

## 8. 🔴 El formulario de checkout

`Checkout` es un **formulario controlado con varios campos**. Guarda todo en un objeto de estado, valida que los requeridos estén completos, y **deshabilita** el botón hasta que esté todo bien. Al guardar, limpia el carrito y redirige:

```javascript
// features/checkout/Checkout.jsx (fragmentos)
const [campos, setCampos] = useState(inicializarCampos());

// ¿están todos los campos requeridos completos?
const camposCompletos = Object.values(campos).every(
  campo => !campo.requerido || campo.valor.length
);

const handleGuardar = () => {
  alert(`${valorDe('nombre')} ${valorDe('apellido')}, compraste ...`);
  limpiarCarrito();   // vacía el carrito (función del padre)
  navigate('/');      // vuelve al inicio
};

// el botón se habilita solo si el form está completo Y hay algo en el carrito
<Button
  disabled={!camposCompletos || carrito.length === 0}
  onClick={handleGuardar}
>
  Guardar
</Button>
```

> 🔎 Profundización (formularios, un solo manejador, `preventDefault`, validación): **Módulo 8** del recorrido (y Parte 4 si querés el patrón completo con `<input>`).

---

## 9. 🔴 El problema del prop drilling

Fijate el camino que recorre el **carrito**: nace en `App`, y para llegar a donde se usa hay que **pasarlo por props** por componentes intermedios:

```
App  [carrito]
 ├──► Layout (carrito)  ──►  Navbar (carrito)        ← lo usa (contador)
 ├──► ProductDetailPage (carrito, actualizarCarrito) ← lo usa (agregar)
 └──► Checkout (carrito, limpiarCarrito)             ← lo usa (listar/vaciar)
```

El `Layout` recibe `carrito` **solo para pasárselo a la Navbar** — no lo usa. Ese ir enhebrando la prop por niveles intermedios es el **prop drilling**: verboso y frágil. Cuantos más niveles, peor.

> 🎓 **Para el parcial, si te preguntan — "¿Qué es el prop drilling?"**
> Es tener que pasar una prop por muchos componentes intermedios que no la usan, solo para que llegue a uno profundo que sí la necesita. Es tedioso y frágil; se resuelve con Context.

Esto es exactamente lo que la **clase 12** viene a resolver con el **Context API** (Parte 4).

> 🔎 Profundización: **Módulo 6** (lifting/prop drilling) y **Módulo 9** (Context) del recorrido.

---
---

## ✅ Checkpoint — Parte 3

Sin mirar (respuestas en el complemento, si lo generás):

1. ¿Qué es **Material UI** y para qué sirven `createTheme` y `ThemeProvider`?
2. ¿Qué es un **input controlado**? ¿Qué dos props lo definen?
3. ¿Qué es la **capa de servicio** y por qué se separa? ¿Cómo se simula la demora de red?
4. En el `Home`, ¿quién es el dueño del estado y cómo se lo reparte a la barra y al carrusel? (datos vs eventos)
5. ¿Cómo se muestra el **spinner** mientras cargan los datos?
6. ¿Dónde vive el estado del **carrito** y cómo llega a las páginas?
7. ¿Cuál es la **verruga** del `actualizarCarrito` y cómo se corrige?
8. ¿Cómo sabe la página de detalle **qué producto** mostrar? ¿Por qué el `parseInt`?
9. ¿Cómo valida el **checkout** y cómo se conecta la validación con el botón?
10. ¿Qué es el **prop drilling**? Mostrá el camino del carrito. ¿Qué lo resuelve?

---

## 👉 Qué viene en la Parte 4 (la última)

La **clase 12**: **CSS-in-JS** (emotion / styled-components), el **Context API** (que mata el prop drilling del carrito) y los **custom hooks** (`useCart`). Acá se cierra el círculo: el dolor del prop drilling que viste en esta parte queda resuelto. (El bloque de IA/SDD de esa clase está en el anexo aparte.)

---

**FIN DE LA PARTE 3**
