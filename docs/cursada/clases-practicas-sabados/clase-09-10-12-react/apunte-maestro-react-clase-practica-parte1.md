# 📘 Apunte Maestro — React (Práctica) · Parte 1

## Fundamentos de React y Routing

---

> **Cómo leer este apunte.** Esta es la **Fase 2**: la clase reconstruida sin tropiezos, **condensada**, con el **código real del repo** de MegaSuper. Como ya hiciste el recorrido completo, acá no re-explico todo desde cero: voy al grano y te dejo punteros **🔎 → Módulo X del recorrido** cuando quieras la profundidad. Las marcas 🔴🟡🟢 indican importancia. Esta parte cubre la primera clase de React: del "qué es" hasta tener una app con varias páginas.

---
---

## 1. 🔴 SSR vs CSR

Dos formas de armar la página que ve el usuario:

| Aspecto | **SSR** (servidor) | **CSR** (cliente) |
|---|---|---|
| Quién arma la vista | El servidor | El navegador |
| Qué viaja | HTML ya terminado | HTML mínimo + JavaScript |
| Carga inicial | Rápida | Más lenta (baja y corre el JS) |
| Después de cargar | Pide al servidor en cada navegación | Fluido, sin recargar |
| Procesamiento / memoria | Más en el servidor | Más en el cliente |

React, en su forma estándar, construye apps **CSR**, conocidas como **SPA** (*Single Page Application*): una sola página HTML que no se recarga; el JavaScript reescribe el contenido al vuelo.

> 🔎 Profundización: **Módulo 1** del recorrido.

---

## 2. 🔴 DOM vs Virtual DOM

El **DOM** es la representación de la página como un árbol de objetos que el navegador mantiene y dibuja. **Tocar el DOM real es caro** (recalcula y redibuja).

El **Virtual DOM** es una copia liviana del DOM, hecha de objetos JavaScript en memoria. Cuando cambian los datos, React arma un nuevo Virtual DOM, lo compara con el anterior (proceso llamado **reconciliación**) para detectar **solo las diferencias**, y aplica al DOM real **únicamente esos cambios mínimos**. Así consigue ser eficiente sin redibujar todo.

> 🎓 **Para el parcial, si te preguntan — "¿Qué es el Virtual DOM y por qué se usa?"**
> Es una copia liviana del DOM real, en memoria, hecha de objetos JavaScript. Cuando los datos cambian, React crea un Virtual DOM nuevo, lo compara con el anterior (reconciliación) para detectar solo las diferencias, y actualiza en el DOM real solo lo que cambió. Se usa porque tocar el DOM real es costoso.

> 🔎 Profundización: **Módulo 1** del recorrido.

---

## 3. 🔴 Qué es React

> Una **biblioteca de JavaScript** creada por Facebook (2013) para construir **interfaces de usuario declarativas** y **basadas en componentes**.

Características principales:
- **Componentes:** bloques reutilizables de UI.
- **Virtual DOM:** el mecanismo eficiente de actualización (sección 2).
- **JSX:** sintaxis que combina JavaScript y HTML.

"Declarativa" significa que describís **cómo se ve la UI para un estado de datos**, y React se encarga de actualizar la pantalla — no manipulás el DOM paso a paso.

> 🎓 **Para el parcial, si te preguntan — "¿Qué es React?"**
> Una biblioteca de JavaScript para construir interfaces de usuario de forma declarativa y basada en componentes. Sus pilares son los componentes reutilizables, el Virtual DOM y JSX.

> 🔎 Profundización: **Módulo 1** del recorrido.

---

## 4. 🔴 Componentes y JSX

Un **componente** es una **función de JavaScript que devuelve markup** (marcado) usando **JSX**. Su nombre empieza con **mayúscula**. Así se ve uno real del repo (la barra superior de MegaSuper):

```javascript
// components/headers/Header.jsx
import './Header.css';

const Header = (props) => {
  return (
    <header className="header">
        ¡Hola {props.username}, aprovecha 3 y 6 cuotas sin interés en toda tu compra!
    </header>
  );
};

export default Header;
```

- Recibe datos por **props** (sección 7) y los inserta con **llaves** (`{props.username}`).
- Usa **`className`** (no `class`).
- Se **exporta** para usarlo en otro archivo.

**JSX** es el "HTML dentro de JavaScript". Reglas que importan: un solo elemento padre (o un Fragment), `className` en vez de `class`, `{ }` para meter JavaScript, y etiquetas auto-cerradas (`<img />`).

> ⚠️ **Corrección de la slide.** La slide define el componente como `function MyButton {` — le **faltan los paréntesis**. La sintaxis correcta es `function MyButton() {`. Una función siempre lleva `()`.

> 🔎 Profundización: componentes y JSX en el **Módulo 2**, props y JSX a fondo en el **Módulo 3**.

---

## 5. 🟡 Create React App

**Create React App** crea una app SPA de React lista para usar, sin configuración. Se crea y se levanta con:

```bash
npx create-react-app megasuper   # crea el proyecto (descarga React)
cd megasuper
npm start                         # levanta el server de desarrollo (localhost:3000)
```

> ⚠️ **Nota honesta:** Create React App es lo que usa el proyecto, pero **está discontinuado**; la herramienta moderna para proyectos nuevos es **Vite**. Lo usamos igual porque es lo que tiene el repo.

> 🔎 Profundización (instalación, `.gitignore`, `npm install`, cadena de booteo): **Módulo 2** del recorrido.

---

## 6. 🟡 Estructura del proyecto

El código vive en `src/`, organizado en dos carpetas clave:

```
src/
├── components/    ← piezas reutilizables (Header, Navbar, ProductCarousel, ...)
├── features/      ← pantallas/funcionalidades (home, layout, products, checkout)
├── service/       ← obtención de datos (capa de servicio)
├── mockdata/      ← datos de prueba
├── App.jsx        ← define las rutas
└── index.js       ← punto de entrada
```

La distinción **`components` vs `features`**: en `components` van las piezas chicas reutilizables; en `features`, las pantallas o funcionalidades completas.

> 💡 **Para tu TP:** esta misma separación te sirve para organizar tu app (piezas reutilizables vs pantallas).

---

## 7. 🔴 Props

Las **props** son los datos que un componente padre le pasa a un hijo. Hay dos formas de recibirlas, las dos en el repo:

**Forma 1 — el objeto `props` completo** (como en `Header`):

```javascript
const Header = (props) => {
  return <header>¡Hola {props.username}!</header>;
};
```

**Forma 2 — desestructurando** (la más usada, como en `CarouselItem`):

```javascript
// components/productItem/CarouselItem.jsx
const CarouselItem = ({ producto }) => {   // saca 'producto' directo de las props
  return (
    <div className="carousel-card">
      <img src={producto.imagen} alt={producto.nombre} />
      <h3>{producto.nombre}</h3>
      <span>${producto.precio.toLocaleString("es-AR")}</span>
      <Link to={`/productos/${producto.id}`}>Ver Detalles</Link>
    </div>
  );
};
```

Las props son de **solo lectura**: el hijo las usa pero no las modifica. Los datos fluyen de **padre a hijo**.

> 🔎 Profundización (props, flujo de datos, `children`): **Módulo 3** del recorrido.

---

## 8. 🟢 Fragments

Cuando un componente devuelve varios elementos sin querer agregar un `<div>` extra, se usa un **Fragment**: las etiquetas vacías `<>...</>`. (En el repo, `Home` y `Layout` los usan.)

---

## 9. 🔴 Renderizar listas con `map`

Para dibujar una lista de datos se usa `.map()`, transformando cada dato en un componente. El carrusel del repo lo hace:

```javascript
// components/productCarousel/ProductCarousel.jsx (fragmento)
{productos.map((producto) => (
  <CarouselItem producto={producto} key={producto.id} />
))}
```

Cada elemento lleva una **`key`** única (acá `producto.id`): React la usa en la reconciliación para identificar cada ítem cuando la lista cambia. La key debe ser única y estable (un `id` real, no el índice).

> 🔎 Profundización (map, key, por qué): **Módulo 3** del recorrido.

---

## 10. 🟡 Primera aparición del estado: `useState` (el carrusel)

En esta clase aparece `useState` por primera vez, en el carrusel, para recordar qué producto se está mostrando:

```javascript
const [index, setIndex] = useState(0);   // posición actual del carrusel
// ...
const avanzar = () => { if (puedeAvanzar) setIndex(index + 1); };
```

`useState` le da al componente **memoria** que sobrevive entre renders y, al cambiar con el setter, redibuja. Acá solo lo presentamos; **el estado se trata en serio en la clase siguiente.**

> 🔎 El estado completo (por qué una variable no alcanza, ciclo de render): **Módulo 4** del recorrido. Lo vas a ver consolidado en la **Parte 2** de estos apuntes.

---

## 11. 🟡 Eventos y renderizado condicional (intro)

- **Eventos:** se responden con manejadores en camelCase. En el carrusel: `<button onClick={avanzar}>`. Se pasa la función **sin paréntesis** (`onClick={avanzar}`, no `avanzar()`).
- **Renderizado condicional:** mostrar algo según una condición. El carrusel, si la lista está vacía, corta antes: `if (productos.length === 0) return <p>No hay productos...</p>;`.

> 🔎 Profundización (eventos, condicional con `if`/ternario/`&&`): **Módulos 3 y 4** del recorrido.

---

## 12. 🔴 React Router (el tema grande de la clase)

Como una SPA no recarga pero queremos varias "páginas", se usa **React Router** (`react-router-dom`). Se instala con `npm install react-router-dom`.

**Las piezas** (todas se importan de `'react-router-dom'`):

- **`BrowserRouter`** envuelve la app (en `index.js`) y enciende el routing.
- **`Routes` / `Route`** definen qué componente se muestra en cada URL.
- **`Link`** navega **sin recargar** (en vez de `<a href>`, que recargaría y rompería la SPA).
- **`Outlet`** marca dónde, dentro de un layout, se dibuja la página de turno.
- **`useParams`** lee parámetros de la URL (el `:id`).

Así se ve el ruteo real del repo (en `App.jsx`):

```javascript
// App.jsx (estructura de rutas)
import { Routes, Route } from 'react-router-dom';

<Routes>
  <Route path="/" element={<Layout />}>          {/* layout con navbar fija + Outlet */}
    <Route index element={<Home />} />                      {/* URL "/" */}
    <Route path="/productos/:id" element={<ProductDetailPage />} />
    <Route path="/checkout" element={<Checkout />} />
  </Route>
</Routes>
```

Y el layout que se mantiene en todas las páginas (`Layout.jsx`):

```javascript
// features/layout/Layout.jsx
import { Outlet } from "react-router-dom";

const Layout = () => (
  <>
    <Header username="Alumno/a de DDSO" />
    <Navbar />
    <Outlet />          {/* 👈 acá se dibuja la página que coincida con la URL */}
  </>
);
```

- **`<Route index>`** es la página por defecto del padre (la home, en `/`).
- **`Link`** se usa para navegar; lo viste en `CarouselItem`: `<Link to={`/productos/${producto.id}`}>`.
- **`useParams`** se usa en la página de detalle para saber qué producto mostrar: `const { id } = useParams();` (devuelve string → `parseInt(id)` para comparar con id numéricos).
- **`useNavigate`** (en `Navbar`) navega desde el código: `navigate('/checkout')`.

> ⚠️ **Corrección importante de las slides.** Las slides muestran la **API vieja** de React Router (`<Switch>` y `<Route path="...">` con el contenido como hijo, más la nota de "ruta más larga a la más corta"). **Eso ya no se usa.** La API actual —y la del repo y de tu TP— es la de arriba: `<Routes>`, `<Route element={...}>`, rutas anidadas con `<Outlet/>`. Estudiá esta, no la de la slide.

> 🎓 **Para el parcial, si te preguntan — "¿Por qué se usa `Link` y no `<a>`?"**
> Porque `<a href>` recarga toda la página y rompe la SPA (se pierde el estado y la fluidez). `<Link to>` cambia la URL y el componente sin recargar.

> 🔎 Profundización (routing completo, `Outlet`, `useParams`, `useNavigate`): **Módulo 7** del recorrido.

---

## 13. 🟢 CSS y extras

Mencionados de pasada en la clase, para que sepas que existen:
- **Media queries** en los `.css` para diseño responsive.
- **`react-icons`** (`npm install react-icons`): íconos como componentes. En el repo, `<FaShoppingCart />` en la navbar.
- **Bootstrap / React-Bootstrap:** estilos y componentes ya hechos. En el repo, el `<Spinner />` de `react-bootstrap` en el Home.

> 🔎 Las librerías de componentes y el estilado se ven en serio en el **Módulo 10** del recorrido (y en la Parte 4 de estos apuntes).

---

## 📝 Dato operativo de la clase

**Actividad opcional propuesta:** agregar un **Footer** a la plataforma, hecho en **2 componentes** de React, usando **props** para reutilizar código. Buen ejercicio para fijar props y composición si querés practicar.

---
---

## ✅ Checkpoint — Parte 1

Sin mirar (respuestas en el complemento, si lo generás):

1. Diferencia entre **SSR** y **CSR**. ¿Cuál usa React y cómo se llama ese tipo de app?
2. ¿Qué es el **Virtual DOM** y qué es la **reconciliación**?
3. Definí **React** en una frase y nombrá sus tres pilares.
4. ¿Qué es un **componente**? ¿Por qué su nombre va en mayúscula? ¿Qué es **JSX**?
5. ¿Qué comando crea el proyecto y cuál lo levanta? ¿Qué advertencia hay sobre Create React App?
6. ¿Qué diferencia hay entre las carpetas **`components`** y **`features`**?
7. ¿Qué son las **props**? Mostrá las dos formas de recibirlas (objeto vs desestructuración).
8. ¿Cómo se renderiza una **lista**? ¿Para qué sirve la **`key`**?
9. Nombrá las piezas de **React Router**: ¿qué hace cada una (`BrowserRouter`, `Routes`/`Route`, `Link`, `Outlet`, `useParams`)?
10. ¿Cuál es el error de las slides sobre el Router y cuál es la API correcta?

---

## 👉 Qué viene en la Parte 2

La **clase 10**, primera mitad: árbol de renderizado, renderizado condicional a fondo (`if` / ternario / `&&`), el **estado** en serio, los **hooks** (reglas y tipos), y **`useState`** y **`useEffect`**. El corazón de React, consolidado.

---

**FIN DE LA PARTE 1**
