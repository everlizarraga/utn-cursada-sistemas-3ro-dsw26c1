# 📘 Apunte Maestro — React (Práctica) · Parte 4

## Estado global: CSS-in-JS, Context y custom hooks

---

> **Cómo leer este apunte.** Última parte de la Fase 2. Cubre la parte técnica de la **clase 12**: cómo compartir estado entre componentes lejanos sin sufrir el prop drilling. Acá se **cierra el círculo**: el dolor del carrito enhebrado por props (Parte 3) queda resuelto. Condensado, con código real del repo y punteros **🔎 → Módulo X del recorrido**.
>
> *(El bloque de IA / Spec-Driven Development de esta clase está en el archivo aparte `apunte-maestro-react-clase-practica-anexo-sdd-ia.md`, marcado como no evaluable.)*

---
---

## 1. 🟡 CSS-in-JS

**CSS-in-JS** es un patrón para escribir estilos **con JavaScript**, dentro del componente, en vez de archivos `.css` separados. No es parte de React: lo dan librerías de terceros, principalmente **emotion** y **styled-components**.

Ventajas sobre el CSS común: los estilos quedan **encapsulados** (nombres de clase únicos automáticos, sin choques) y pueden ser **dinámicos** (cambiar según props o estado). El ejemplo de la clase: una barra de progreso que **cambia de color según cuán llena está** — esa lógica se puede meter directamente en el estilo, porque es JavaScript.

Es, sobre todo, una mejora de **experiencia de desarrollo**. Si ya usás una librería de componentes como MUI, gran parte de esto ya lo tenés resuelto.

> 🔎 Profundización (CSS-in-JS, librerías de componentes): **Módulo 10** del recorrido.

---

## 2. 🔴 El problema de pasar props (recap)

Recordá de la Parte 3: el carrito vive en `App` y hay que **pasarlo por props** por componentes intermedios que no lo usan (el `Layout` lo recibe solo para dárselo a la Navbar). Eso es el **prop drilling** (perforación de props): verboso y frágil.

Elevar el estado (lifting) es genial para compartir entre **pocos** componentes cercanos. Pero cuando el dato lo necesitan **muchos** componentes **lejanos** —como el carrito—, el ancestro común queda muy arriba y la prop hay que enhebrarla por todo el árbol. Ahí lifting + props se queda corto.

> 🔎 Profundización: **Módulos 6 y 9** del recorrido.

---

## 3. 🔴 Context: la alternativa a pasar props

El **Context API** permite que un componente padre provea un dato a **todo su subárbol**, y que cualquier descendiente lo lea **directo**, sin pasarlo por props nivel por nivel.

Son **3 pasos**:

1. **Crear** el contexto: `createContext()`.
2. **Proveer** ese contexto desde el componente que tiene los datos: se envuelve el subárbol en `<Contexto.Provider value={...}>`.
3. **Usar** ese contexto desde el componente que lo necesita: `useContext(Contexto)`.

> 🎓 **Para el parcial, si te preguntan — "¿Qué problema resuelve el Context y cuáles son sus 3 pasos?"**
> Resuelve el prop drilling: que un dato llegue a componentes profundos sin pasarlo por todos los intermedios. Los pasos son: crear el contexto (`createContext`), proveerlo (`<Contexto.Provider value={...}>` envolviendo el subárbol), y usarlo (`useContext(Contexto)`).

> 🔎 Profundización: **Módulo 9** del recorrido.

---

## 4. 🔴 El refactor real del carrito

Así quedó el carrito de MegaSuper usando Context. Un solo archivo encapsula todo: el contexto, un **Provider** que tiene el estado, y un **custom hook** para consumirlo:

```javascript
// context/CartContext.jsx (el archivo real, completo)
import { createContext, useContext, useState } from 'react';

const CartContext = createContext();                          // 1) crear

export const CartProvider = ({ children }) => {
  const [carrito, setCarrito] = useState([]);

  const actualizarCarrito = (producto) =>
    setCarrito((prev) => [...prev, producto]);                // ✅ forma de función
  const limpiarCarrito = () => setCarrito([]);

  return (                                                     // 2) proveer
    <CartContext.Provider value={{ carrito, actualizarCarrito, limpiarCarrito }}>
      {children}
    </CartContext.Provider>
  );
};

export const useCart = () => useContext(CartContext);          // 3) usar (custom hook)
```

En `App`, se envuelve todo con el Provider y **desaparecen las props del carrito**:

```javascript
// App.jsx (con Context)
<CartProvider>
  <Routes>
    <Route path="/" element={<Layout />}>          {/* ya NO recibe carrito */}
      <Route index element={<Home />} />
      <Route path="/productos/:id" element={<ProductDetailPage />} />
      <Route path="/checkout" element={<Checkout />} />
    </Route>
  </Routes>
</CartProvider>
```

Y cada componente que necesita el carrito lo lee directo, sin props:

```javascript
// components/headers/Navbar.jsx (con Context)
import { useCart } from '../../context/CartContext.jsx';

const Navbar = () => {
  const { carrito } = useCart();   // 👈 directo, sin prop drilling
  // ...
};
```

**El prop drilling desapareció.** El `Layout` ya no recibe ni pasa el carrito; la Navbar, el detalle y el checkout lo leen directo con `useCart()`.

> ✅ **Conexión con la Parte 3:** fijate que acá `actualizarCarrito` usa `setCarrito((prev) => [...prev, producto])` — **la forma de función**. Es exactamente la corrección de la verruga que te marqué en la Parte 3 (donde la versión vieja cerraba sobre `carrito`). La versión con Context quedó más correcta.

> 🔎 Profundización (patrón Provider, los 3 pasos a fondo): **Módulo 9** del recorrido.

---

## 5. 🔴 Custom hooks

Ese `useCart` es un **custom hook**: una función propia cuyo nombre empieza con `use` y que usa otros hooks adentro (acá, `useContext`). Sirve para **empaquetar lógica reutilizable** y esconder la plomería: en vez de que cada componente importe `useContext` y `CartContext`, todos hacen `useCart()`. El código pasa a **expresar la intención** ("dame el carrito"), no la implementación.

Los custom hooks no son solo para Context: sirven para **cualquier** lógica con estado reutilizable. El ejemplo de la clase, un hook que sabe si el usuario está en línea:

```javascript
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(true);
  useEffect(() => {
    const on = () => setIsOnline(true);
    const off = () => setIsOnline(false);
    window.addEventListener('online', on);
    window.addEventListener('offline', off);
    return () => {                                  // función de limpieza
      window.removeEventListener('online', on);
      window.removeEventListener('offline', off);
    };
  }, []);
  return isOnline;
}
```

> ⚠️ **Punto clave:** los custom hooks comparten **lógica, no estado**. Si dos componentes llaman a `useOnlineStatus()`, cada uno tiene su **propio** estado independiente. (Si querés que compartan los **datos**, eso es lo que hace el Context.)

> 🎓 **Para el parcial, si te preguntan — "¿Qué es un custom hook?"**
> Una función propia cuyo nombre empieza con `use` y que usa otros hooks por dentro, para extraer y reutilizar lógica con estado. Comparte lógica, no estado: cada componente que lo llama tiene su propia instancia.

> 🕳️ Detalle: el contexto se crea sin valor por defecto (`createContext()`), así que `useCart()` **fuera** del Provider daría `undefined`. No pasa porque el Provider envuelve toda la app, pero es bueno saberlo.

> 🔎 Profundización (custom hooks, `useCart`, hook con limpieza): **Módulo 9** del recorrido.

---
---

## ✅ Checkpoint — Parte 4

Sin mirar (respuestas en el complemento, si lo generás):

1. ¿Qué es **CSS-in-JS** y qué dos ventajas tiene sobre el CSS común? Nombrá dos librerías.
2. ¿Por qué **lifting state up** se queda corto para el carrito? ¿Qué es el prop drilling?
3. ¿Qué permite el **Context** y cuáles son sus **3 pasos**?
4. En el `CartProvider`, ¿dónde vive el estado del carrito y qué se expone en `value`?
5. ¿Cómo cambia `App` al usar Context? ¿Qué pasa con las props del carrito?
6. ¿Cómo consume la Navbar el carrito con Context?
7. ¿Qué corrige la versión con Context respecto del `actualizarCarrito` de la Parte 3?
8. ¿Qué es un **custom hook**? ¿Por qué `useCart` es uno?
9. Los custom hooks, ¿comparten **lógica** o **estado**? Si dos componentes usan el mismo hook, ¿comparten los datos?
10. ¿Qué pasaría si usaras `useCart()` fuera del `CartProvider`?

---
---

## 🎉 Fase 2 completa — y el material entero cerrado

Con esta parte terminaste los **apuntes maestros** de la clase unificada (clases 9, 10 y 12, sin errores, con el repo real). Sumado al recorrido, tenés el material de React completo:

```
FASE 1 · Recorrido desde cero (10 módulos)        ✅
FASE 2 · Apuntes maestros (4 partes)              ✅
         + Anexo SDD/IA (no evaluable)            ✅
         + Roadmap del recorrido                  ✅
```

Tenés el **por qué profundo** (recorrido) y la **consolidación ordenada como la dio la cátedra** (apuntes maestros), atados al código real y a tu TP. Si en algún momento querés, los siguientes pasos naturales del flujo serían:

- **Complemento** (respuestas de los checkpoints en formato examen + aclaraciones de dudas que charlemos).
- **Resumen** o **machete** para repaso/repetición espaciada.
- **Autoevaluación** antes de una entrega o evaluación.

Pero nada de eso es obligatorio: lo generás cuando lo necesites. Por ahora, tenés React entendido de punta a punta. 👏

---

**FIN DE LA PARTE 4 — FIN DE LA FASE 2**
