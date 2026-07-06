# 📘 Apunte Maestro — React (Práctica) · Parte 2

## El corazón: estado, hooks, `useState` y `useEffect`

---

> **Cómo leer este apunte.** Segunda parte de la Fase 2. Cubre la **primera mitad de la clase 10**: la parte conceptual y más importante de React. Condensado, con código real del repo y punteros **🔎 → Módulo X del recorrido** para la profundidad. Esta es la parte más densa: tomate tu tiempo.

---
---

## 1. 🟢 Bonus: componentes de clase

Antes de los hooks, los componentes con estado se escribían como **clases**. Hoy es la forma **vieja** — sirve saber que existe porque te lo podés cruzar en código legado:

```javascript
import React, { Component } from 'react';

class Saludo extends Component {
  constructor(props) {
    super(props);
    this.state = { nombre: 'Valentín' };
  }
  render() {
    return <h1>Hola, {this.state.nombre}!</h1>;
  }
}
```

Usan un método `render()` para devolver JSX y manejan el estado con `this.state`. **Nosotros usamos componentes funcionales con hooks** (todo lo que sigue). No hace falta que sepas escribir clases; solo reconocerlas.

---

## 2. 🔴 Árbol de renderizado

Al anidar componentes aparece la relación **padre / hijo**, y cada padre puede ser hijo de otro. React arma con eso un **árbol de renderizado**: la estructura de componentes que se renderizan en un pase. Con renderizado condicional, un padre puede renderizar hijos distintos según los datos.

El árbol real de MegaSuper, por ejemplo:

```
App
└── Layout
      ├── Header
      ├── Navbar
      └── Outlet → Home
                    ├── ProductSearchBar
                    └── ProductCarousel
                          └── CarouselItem (×N)
```

> 🔎 Profundización (composición y árbol de componentes): **Módulo 3** del recorrido.

---

## 3. 🔴 Renderizado condicional

Mostrar JSX distinto según una condición, usando sintaxis de JavaScript. Tres formas:

**`if` (early return)** — cuando cambia todo lo que devuelve el componente:
```javascript
if (productos.length === 0) {
  return <p>No hay productos disponibles</p>;
}
```

**Ternario `? :`** — una cosa u otra, dentro del JSX:
```javascript
{isPacked ? name + ' ✅' : name}
```

**Operador `&&`** — mostrar algo o nada:
```javascript
{name} {isPacked && '✅'}
```

En el repo, el `Home` usa el ternario para elegir entre el spinner y el carrusel:
```javascript
// features/home/Home.jsx (fragmento)
{!productos.length ? (
  <div className="spinner"><Spinner /></div>
) : (
  <ProductCarousel productos={productosFiltrados} />
)}
```

> ⚠️ Trampa del `&&` con números: `{productos.length && <Lista/>}` dibuja un `0` si la lista está vacía. Compará explícito: `{productos.length > 0 && <Lista/>}`.

> 🔎 Profundización: **Módulos 3 y 4** del recorrido.

---

## 4. 🔴 El estado

> El **estado** (*state*) es un **objeto que representa los datos dinámicos** de un componente: la información que puede **cambiar con el tiempo** y que, al cambiar, hace que el componente se **vuelva a renderizar**.

Ejemplos: el valor de un campo de texto, si un botón está activo, el contenido de un carrito.

Diferencia con las **props**: las props vienen del padre y son de **solo lectura**; el estado es **interno** del componente y **él lo modifica**. Al cambiar el estado, React redibuja.

> 🎓 **Para el parcial, si te preguntan — "¿Qué es el estado y en qué difiere de las props?"**
> El estado son los datos internos de un componente que pueden cambiar con el tiempo; al cambiar, el componente se re-renderiza. Las props vienen del padre y son de solo lectura. El componente controla su estado pero no sus props.

> 🔎 Profundización (por qué una variable normal no alcanza, ciclo de render): **Módulo 4** del recorrido.

---

## 5. 🔴 Hooks

> Un **hook** es una **función de JavaScript** (su nombre empieza con `use`) que permite usar características de React —como el manejo del **estado** y el **ciclo de vida**— dentro de **componentes funcionales**.

**Las 3 reglas:**
1. Solo se llaman **dentro de componentes funcionales**.
2. Solo se llaman en el **nivel superior** del componente — **no** dentro de condicionales, bucles ni funciones anidadas.
3. **No** pueden ser condicionales (siempre se ejecutan, en el mismo orden).

Si tenés lógica con estado que se repite en varios componentes, podés crear tus **propios hooks personalizados** (custom hooks).

> 🎓 **Para el parcial, si te preguntan — "¿Cuáles son las reglas de los hooks?"**
> Se llaman solo dentro de componentes funcionales (o de otros hooks), solo en el nivel superior (nunca dentro de `if`, bucles o funciones anidadas), y siempre en el mismo orden en cada render. React los identifica por orden de llamada; por eso no pueden ser condicionales.

> 🔎 Profundización (reglas a fondo: **Módulo 4**; custom hooks: **Módulo 9**).

---

## 6. 🟡 Tipos de hooks

La cátedra presentó la taxonomía. Con su marca de importancia para vos:

| Tipo | Para qué | Hooks | Cuándo lo ves |
|---|---|---|---|
| 🔴 **Estado** | "Recordar" información que cambia | `useState`, `useReducer` | Esta clase |
| 🔴 **Efecto** | Ejecutar código tras el render (datos, timers) | `useEffect` | Esta clase |
| 🟡 **Contexto** | Recibir datos de componentes lejanos sin props | `useContext` | Clase 12 |
| 🟢 **Referencia** | Guardar info que no dispara render (nodo DOM, id) | `useRef` | Mención |
| 🟢 **Performance** | Optimizar el rerenderizado (cachear, omitir trabajo) | `useMemo`, `useCallback` | Mención |

Para esta clase, los que importan son **`useState`** y **`useEffect`**. El resto: saber que existen.

> 🕳️ `useReducer` es el "hermano mayor" de `useState` para estado complejo. `useRef`, `useMemo` y `useCallback` son refinamientos. No se usan en el TP base.

---

## 7. 🔴 `useState`

Le da memoria al componente. Se importa de React y devuelve **un valor y su setter**:

```javascript
import { useState } from 'react';

const [count, setCount] = useState(0);   // valor inicial 0
// leer: count   ·   cambiar: setCount(count + 1)
```

Reglas de oro: el valor se **lee** con la variable (`count`), pero solo se **cambia** con el setter (`setCount`). Cambiarlo dispara un re-render. **Nunca** `count = ...` ni `count++`.

En el repo, el carrusel lo usa para la posición actual:
```javascript
// ProductCarousel.jsx
const [index, setIndex] = useState(0);
const avanzar = () => { if (puedeAvanzar) setIndex(index + 1); };
```

> 🔎 Profundización (ciclo de render, `setX(prev => ...)`): **Módulo 4** del recorrido.

---

## 8. 🔴 `useEffect` y el array de dependencias

`useEffect` ejecuta código **después** del render — para **efectos**: cosas que tocan el mundo exterior (pedir datos, timers, suscripciones), que no van en el render puro. Recordá: **React renderiza primero, ejecuta efectos después.**

Su forma: una **función** + un **array de dependencias** que controla **cuándo** se ejecuta.

```javascript
import { useEffect } from 'react';

useEffect(() => {
  // código del efecto
}, [dependencias]);
```

**Las tres formas del array** (esto es lo más importante de la sección):

| Forma | Cuándo corre el efecto |
|---|---|
| `useEffect(fn)` *(sin array)* | Después de **cada** render |
| `useEffect(fn, [])` | **Una vez**, al montar |
| `useEffect(fn, [x])` | Al montar **y** cada vez que `x` cambia |

Ejemplo canónico (actualizar el título de la pestaña cuando cambia `count`):
```javascript
useEffect(() => {
  document.title = `Hiciste ${count} clics`;
}, [count]);   // corre al montar y cada vez que cambia count
```

En el repo, el `Home` lo usa con `[]` para **cargar los productos una sola vez al montar**:
```javascript
// features/home/Home.jsx (fragmento)
const cargarProductos = async () => {
  const productosCargados = await getProductsSlowly();
  setProductos(productosCargados);
  setProductosFiltrados(productosCargados);
};

useEffect(() => {
  cargarProductos();
}, []);   // [] → una vez, al aparecer
```

> ⚠️ El efecto **no puede ser `async` directamente** (`useEffect(async () => ...)` rompe). Por eso se define una función async adentro (`cargarProductos`) y se la llama. Y ojo con el **bucle infinito**: si un efecto cambia un estado, no lo dejes sin array.

> 🎓 **Para el parcial, si te preguntan — "¿Qué hace el array de dependencias de `useEffect`?"**
> Controla cuándo se ejecuta el efecto: sin array, después de cada render; con array vacío `[]`, una sola vez al montar; con dependencias `[x]`, al montar y cada vez que alguna cambia.

> 🔎 Profundización (efectos, capa de servicio, estados de carga, limpieza): **Módulo 5** del recorrido.

---
---

## ✅ Checkpoint — Parte 2

Sin mirar (respuestas en el complemento, si lo generás):

1. ¿Qué es un **componente de clase** y por qué hoy usamos componentes funcionales con hooks?
2. ¿Qué es el **árbol de renderizado**? Dibujá el de MegaSuper de memoria.
3. Nombrá las **tres formas** de renderizado condicional y cuándo conviene cada una. ¿Cuál es la trampa del `&&`?
4. ¿Qué es el **estado**? Dos diferencias con las props.
5. ¿Qué es un **hook**? Enumerá las **3 reglas**.
6. Nombrá los **tipos de hooks** y al menos un hook de cada uno. ¿Cuáles importan para esta clase?
7. Explicá `const [count, setCount] = useState(0)`. ¿Cómo se lee y cómo se cambia el estado?
8. ¿Para qué sirve **`useEffect`**? ¿Cuándo corre respecto del render?
9. Explicá las **tres formas** del array de dependencias. ¿Cuál se usa para "cargar datos al montar"?
10. ¿Por qué `useEffect(async () => ...)` no funciona y cómo se resuelve?

---

## 👉 Qué viene en la Parte 3

La **clase 10, segunda mitad** (el hands-on): librerías de componentes (Material UI, `ThemeProvider`), **inputs controlados**, la **capa de servicio**, **lifting state up** (el `Home` orquestando), loading con spinner, el **carrito** en `App`, el **formulario de checkout** y el problema del **prop drilling** (que la clase 12 va a resolver).

---

**FIN DE LA PARTE 2**
