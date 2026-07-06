# 📗 Apunte Resumen — React (Práctica)

**Qué es esto.** La versión **condensada** de los 4 apuntes maestros, para **repaso y repetición espaciada**. Va al hueso: cubre todos los puntos pero sin la prosa larga. Para entender por primera vez, andá al maestro o al recorrido; esto es para refrescar.

**Marcas.** Cada sección lleva dos: importancia + tipo de uso.

| Importancia (Sistema 1) | Uso (Sistema 2) |
|---|---|
| 🔴 central · 🟡 importante · 🟢 de paso | 🎯 esencial para aplicar (TP/código) · 📘 contexto para parcial (conceptos) |

---
---

# BLOQUE 1 — Fundamentos y Routing *(clase 9)*

### 1.1 SSR vs CSR · 🔴 📘

| | SSR (servidor) | CSR (cliente) |
|---|---|---|
| Arma la vista | Servidor | Navegador |
| Viaja | HTML terminado | HTML mínimo + JS |
| Carga inicial | Rápida | Más lenta |
| Tras cargar | Pide al servidor | Fluido, sin recargar |

React usa **CSR** → **SPA** (Single Page Application): una sola página HTML que no recarga; el JS reescribe el contenido.

### 1.2 DOM vs Virtual DOM · 🔴 📘

DOM = árbol de objetos que el navegador dibuja (tocarlo es caro). **Virtual DOM** = copia liviana en memoria. Al cambiar datos, React arma un VDOM nuevo, lo compara con el anterior (**reconciliación**) y aplica al DOM real solo las diferencias.

> 🎓 **Para el parcial — "¿Qué es el Virtual DOM y por qué se usa?"** Una copia liviana del DOM real en memoria (objetos JS). Al cambiar los datos, React crea un VDOM nuevo, lo compara con el anterior (reconciliación) y actualiza en el DOM real solo lo que cambió. Se usa porque tocar el DOM real es costoso.

### 1.3 Qué es React · 🔴 📘

Biblioteca de JS (Facebook, 2013) para UIs **declarativas** y **basadas en componentes**. Pilares: **componentes**, **Virtual DOM**, **JSX**. Declarativo = describís cómo se ve la UI según los datos; React actualiza la pantalla.

> 🎓 **Para el parcial — "¿Qué es React?"** Una biblioteca de JS para construir interfaces de usuario de forma declarativa y basada en componentes. Pilares: componentes reutilizables, Virtual DOM y JSX.

### 1.4 Componentes y JSX · 🔴 🎯

Componente = función que devuelve markup (JSX). Nombre con **mayúscula**.

```javascript
const Header = (props) => {
  return <header className="header">¡Hola {props.username}!</header>;
};
export default Header;
```

JSX = "HTML en JS". Reglas: un solo elemento padre (o Fragment), `className` (no `class`), `{ }` para meter JS, etiquetas auto-cerradas (`<img />`).

### 1.5 Create React App · 🟡 🎯

```bash
npx create-react-app megasuper   # crea el proyecto
npm start                         # levanta dev server (localhost:3000)
```
*(CRA está discontinuado; lo moderno es Vite. Lo usamos porque es lo del repo.)*

### 1.6 Estructura · 🟡 🎯

`src/components` (piezas reutilizables) · `src/features` (pantallas) · `src/service` (datos) · `src/mockdata` · `App.jsx` (rutas) · `index.js` (entrada).

### 1.7 Props · 🔴 🎯

Datos de padre a hijo, **solo lectura**. Dos formas de recibir:

```javascript
const Header = (props) => <p>{props.username}</p>;          // objeto props
const CarouselItem = ({ producto }) => <p>{producto.nombre}</p>;  // desestructurado
```

### 1.8 Fragments · 🟢 🎯

Devolver varios elementos sin `<div>` extra: `<>...</>`.

### 1.9 map + key · 🔴 🎯

```javascript
{productos.map((producto) => (
  <CarouselItem producto={producto} key={producto.id} />  // key única y estable
))}
```
La `key` (un id real, no el índice) identifica cada ítem en la reconciliación.

### 1.10 useState (1ª aparición) · 🟡 🎯

```javascript
const [index, setIndex] = useState(0);   // memoria que sobrevive renders
```
Acá solo se presenta; el estado en serio es la clase 10.

### 1.11 Eventos y condicional (intro) · 🟡 🎯

`onClick={fn}` (sin paréntesis). Condicional con `if` (early return), ternario, `&&`.

### 1.12 React Router · 🔴 🎯

`npm install react-router-dom`. Piezas: `BrowserRouter` (envuelve la app), `Routes`/`Route` (URL→componente), `Link` (navega sin recargar), `Outlet` (dónde va la página en el layout), `useParams` (lee `:id`), `useNavigate` (navega por código).

```javascript
<Routes>
  <Route path="/" element={<Layout />}>          {/* navbar fija + Outlet */}
    <Route index element={<Home />} />                      {/* "/" */}
    <Route path="/productos/:id" element={<ProductDetailPage />} />
    <Route path="/checkout" element={<Checkout />} />
  </Route>
</Routes>
```
```javascript
const Layout = () => (<><Navbar /><Outlet /></>);   // Outlet = página de turno
```
`useParams` devuelve string → `parseInt(id)` para comparar con id numéricos.

> ⚠️ Las slides usan la API vieja (`Switch`); la correcta es esta (`Routes`/`element`/`Outlet`).

> 🎓 **Para el parcial — "¿Por qué `Link` y no `<a>`?"** Porque `<a href>` recarga toda la página y rompe la SPA (se pierde el estado). `<Link to>` cambia la URL y el componente sin recargar.

### 1.13 CSS y extras · 🟢 📘

Media queries (responsive), `react-icons` (íconos como componentes), Bootstrap/React-Bootstrap (estilos y componentes, ej. `<Spinner />`).

---
---

# BLOQUE 2 — Estado y hooks *(clase 10 · parte 1)*

### 2.1 Componentes de clase · 🟢 📘

Forma vieja (`class X extends Component`, `this.state`, método `render()`). Hoy usamos funcionales con hooks. Solo reconocerlos.

### 2.2 Árbol de renderizado · 🔴 📘

Componentes anidados forman un árbol padre/hijo que React renderiza. Con condicional, un padre puede renderizar hijos distintos.

### 2.3 Renderizado condicional · 🔴 🎯

```javascript
if (lista.length === 0) return <p>Vacío</p>;   // if / early return
{isPacked ? name + ' ✅' : name}                // ternario (esto o aquello)
{name} {isPacked && '✅'}                        // && (esto o nada)
```
> ⚠️ `&&` con números: `{lista.length && <X/>}` dibuja `0`. Usá `lista.length > 0 && ...`.

### 2.4 Estado · 🔴 📘

Objeto con los datos dinámicos de un componente: cambian con el tiempo y al cambiar **redibujan**. Diferencia con props: props vienen del padre y son solo lectura; el estado es interno y el componente lo modifica.

> 🎓 **Para el parcial — "¿Estado vs props?"** El estado son los datos internos que pueden cambiar (al cambiar, re-renderizan). Las props vienen del padre y son de solo lectura. El componente controla su estado pero no sus props.

### 2.5 Hooks · 🔴 📘 🎯

Función (`use...`) que permite usar características de React (estado, ciclo de vida) en componentes funcionales. **3 reglas:** (1) solo en componentes funcionales, (2) solo en el nivel superior (nunca en `if`/bucles/funciones anidadas), (3) siempre en el mismo orden.

> 🎓 **Para el parcial — "¿Reglas de los hooks?"** Solo dentro de componentes funcionales (o de otros hooks), solo en el nivel superior (nunca en `if`, bucles o funciones anidadas), y siempre en el mismo orden. React los identifica por orden de llamada.

### 2.6 Tipos de hooks · 🟡 📘

| Tipo | Hooks | Marca |
|---|---|---|
| Estado | `useState`, `useReducer` | 🔴 |
| Efecto | `useEffect` | 🔴 |
| Contexto | `useContext` | 🟡 (clase 12) |
| Referencia | `useRef` | 🟢 |
| Performance | `useMemo`, `useCallback` | 🟢 |

### 2.7 useState · 🔴 🎯

```javascript
const [count, setCount] = useState(0);   // [valor, setter], valor inicial 0
setCount(count + 1);                      // SOLO con el setter (nunca count = ...)
```
Leer con la variable, cambiar con el setter (dispara re-render).

### 2.8 useEffect + array de dependencias · 🔴 🎯

Ejecuta efectos (datos, timers) **después** del render.

```javascript
useEffect(() => { /* efecto */ }, [deps]);
```
| Forma | Cuándo corre |
|---|---|
| sin array | después de cada render |
| `[]` | una vez, al montar |
| `[x]` | al montar y cuando `x` cambia |

```javascript
useEffect(() => {                         // cargar datos al montar
  async function cargar() {
    const data = await getProductsSlowly();
    setProductos(data);
  }
  cargar();
}, []);                                    // [] → una vez
```
> ⚠️ No puede ser `async` directo (función async adentro). Sin array + setState → bucle infinito.

> 🎓 **Para el parcial — "¿Qué hace el array de dependencias?"** Sin array, el efecto corre tras cada render; con `[]`, una vez al montar; con `[x]`, al montar y cuando alguna dependencia cambia.

---
---

# BLOQUE 3 — La app armada *(clase 10 · parte 2)*

### 3.1 Material UI · 🟡 🎯

Componentes ya hechos, configurados por props. Tema global con `createTheme` + `ThemeProvider`:

```javascript
const theme = createTheme({ palette: { primary: { main: '#ff8c00' } } });
// <ThemeProvider theme={theme}>...</ThemeProvider>
```

### 3.2 Inputs controlados · 🔴 🎯

```javascript
const [searchText, setSearchText] = useState('');
<TextField value={searchText} onChange={(e) => setSearchText(e.target.value)} />
```
`value` lee del estado, `onChange` lo actualiza. El estado = única fuente de verdad.

> 🎓 **Para el parcial — "¿Input controlado?"** Un input cuyo valor está gobernado por el estado: `value` se lee del estado y `onChange` lo actualiza. El estado es la única fuente de verdad.

### 3.3 Capa de servicio · 🔴 🎯

Separa la obtención de datos. Mock con Promesa + setTimeout:
```javascript
export const getProductsSlowly = () =>
  new Promise((resolve) => setTimeout(() => resolve(productos), 3000));
```

### 3.4 Lifting state up · 🔴 🎯

El padre tiene el estado; reparte **datos** (props) a los hijos y recibe **eventos** (callbacks).

```javascript
// Home (padre)
const filtrarProductos = (texto) => setProductosFiltrados(/* ...filtra... */);
<ProductSearchBar filtrarProductos={filtrarProductos} />   // callback ↓
<ProductCarousel productos={productosFiltrados} />          // datos ↓
// La barra llama: onClick={() => filtrarProductos(searchText)}   // evento ↑
```

> 🎓 **Para el parcial — "¿Lifting state up?"** Mover el estado compartido al padre común de los componentes que lo necesitan. El padre lo maneja como única fuente de verdad: reparte datos por props y recibe cambios por callbacks.

### 3.5 Loading / spinner · 🟡 🎯

```javascript
{!productos.length ? <Spinner /> : <ProductCarousel productos={productosFiltrados} />}
```

### 3.6 Carrito en App · 🔴 🎯

Estado global arriba, pasado por props por las rutas:
```javascript
const [carrito, setCarrito] = useState([]);
const actualizarCarrito = (p) => setCarrito([...carrito, p]);   // ⚠️ ver abajo
const limpiarCarrito = () => setCarrito([]);
```
> ⚠️ `setCarrito([...carrito, p])` cierra sobre `carrito`. Robusto: `setCarrito(prev => [...prev, p])` (la versión Context lo corrige).

### 3.7 Página de detalle · 🔴 🎯

```javascript
const { id } = useParams();
const producto = productos.find((p) => p.id === parseInt(id));   // parseInt: id es string
const agregarAlCarrito = () => { actualizarCarrito(conUnidades(unidades, producto)); navigate('/'); };
```
> ⚠️ `useEffect(() => setUnidades(0), [id, carrito])` — el `carrito` como dependencia es discutible.

### 3.8 Checkout (formulario) · 🔴 🎯

Form controlado con varios campos en un objeto de estado, validación, botón `disabled`:
```javascript
const camposCompletos = Object.values(campos).every(c => !c.requerido || c.valor.length);
<Button disabled={!camposCompletos || carrito.length === 0} onClick={handleGuardar}>Guardar</Button>
// handleGuardar: limpiarCarrito(); navigate('/');
```

### 3.9 Prop drilling · 🔴 📘

Pasar el carrito por props por componentes intermedios que no lo usan (`Layout` lo recibe solo para dárselo a `Navbar`). Verboso y frágil.

> 🎓 **Para el parcial — "¿Prop drilling?"** Pasar una prop por muchos componentes intermedios que no la usan, solo para que llegue a uno profundo. Es tedioso y frágil; se resuelve con Context.

---
---

# BLOQUE 4 — Estado global *(clase 12)*

### 4.1 CSS-in-JS · 🟡 📘

Estilos escritos con JS (emotion, styled-components) en vez de `.css`. Ventajas: encapsulados (clases únicas, sin choques) y dinámicos (según props/estado). Mejora de experiencia de desarrollo.

### 4.2 Context — 3 pasos · 🔴 🎯

Un padre provee un dato a todo su subárbol; cualquier descendiente lo lee directo, sin props. **Pasos:** (1) crear `createContext()`, (2) proveer `<Contexto.Provider value={...}>`, (3) usar `useContext(Contexto)`.

> 🎓 **Para el parcial — "¿Qué resuelve el Context y sus 3 pasos?"** Resuelve el prop drilling. Pasos: crear (`createContext`), proveer (`<Contexto.Provider value={...}>` envolviendo el subárbol) y usar (`useContext(Contexto)`).

### 4.3 Refactor del carrito (CartContext) · 🔴 🎯

```javascript
// context/CartContext.jsx
import { createContext, useContext, useState } from 'react';

const CartContext = createContext();                       // 1) crear

export const CartProvider = ({ children }) => {
  const [carrito, setCarrito] = useState([]);
  const actualizarCarrito = (p) => setCarrito((prev) => [...prev, p]);  // forma de función ✅
  const limpiarCarrito = () => setCarrito([]);
  return (                                                  // 2) proveer
    <CartContext.Provider value={{ carrito, actualizarCarrito, limpiarCarrito }}>
      {children}
    </CartContext.Provider>
  );
};

export const useCart = () => useContext(CartContext);       // 3) usar (custom hook)
```
En `App`: `<CartProvider>` envuelve las rutas → desaparecen las props del carrito. En cada componente: `const { carrito } = useCart();`.

### 4.4 Custom hooks · 🔴 🎯

Función propia (`use...`) que usa otros hooks adentro. Empaqueta lógica reutilizable y esconde la plomería (`useCart` envuelve `useContext`). Ejemplo general con limpieza:

```javascript
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(true);
  useEffect(() => {
    const on = () => setIsOnline(true), off = () => setIsOnline(false);
    window.addEventListener('online', on);
    window.addEventListener('offline', off);
    return () => {                                  // limpieza al desmontar
      window.removeEventListener('online', on);
      window.removeEventListener('offline', off);
    };
  }, []);
  return isOnline;
}
```
> ⚠️ Comparten **lógica, no estado**: cada componente que llama al hook tiene su propio estado. (Para compartir datos → Context.)

> 🎓 **Para el parcial — "¿Qué es un custom hook?"** Una función propia cuyo nombre empieza con `use` que usa otros hooks por dentro, para extraer y reutilizar lógica con estado. Comparte lógica, no estado.

---
---

**FIN DEL APUNTE RESUMEN — REACT (PRÁCTICA)**
