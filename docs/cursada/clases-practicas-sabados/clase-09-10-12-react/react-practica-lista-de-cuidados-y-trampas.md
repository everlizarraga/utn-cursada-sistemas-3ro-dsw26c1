# ⚠️ React — Lista de cuidados y trampas

**Qué es esto.** El radar consolidado de todo lo que conviene tener en cuenta para que no te muerda: los **errores reales** que se cometieron en clase, las **verrugas** del código en vivo, y las **trampas comunes** de React que le pasan a cualquiera al codear. Un solo lugar para escanear antes de meterte con el TP.

**Cómo usarlo.** Cada renglón es el "click": lo leés, si te alcanza seguís; si querés el detalle, vas al puntero. Los avisos ⚠️ siguen estando *inline* en los apuntes y el recorrido (donde el contexto importa); esto es el resumen de arriba.

**Punteros:** `Parte N §X` = apunte maestro de práctica · `MX` = módulo del recorrido.

---

## 🟥 1. Errores reales de la clase — *no copiar*

Cosas que estaban mal en las slides o se dijeron mal. No las uses.

| ⚠️ El error | ✅ Lo correcto | 🔎 Dónde |
|---|---|---|
| Las slides del **Router** usan la API vieja (`Switch`, `Route` con hijos, "ruta más larga a la más corta") | Usá `Routes` + `Route element={...}` + `Outlet` (la del repo y tu TP) | Parte 1 §12 · M7 |
| Typo en slide: `function MyButton {` (sin paréntesis) | `function MyButton() {` — toda función lleva `()` | Parte 1 §4 |

---

## 🟨 2. Verrugas del código en vivo — *funcionan, pero mejorables*

El código de la clase anda, pero tiene estos puntos flojos. Bueno saberlos para no copiarlos como "la forma correcta".

| ⚠️ La verruga | ✅ Mejor así | 🔎 Dónde |
|---|---|---|
| `setCarrito([...carrito, p])` cierra sobre el `carrito` del render actual | `setCarrito(prev => [...prev, p])` (la versión con Context **ya lo corrige**) | Parte 3 §6 → Parte 4 §4 |
| `useEffect(() => setUnidades(0), [id, carrito])` — `carrito` como dependencia | Resetear por `id` alcanza; el `carrito` reinicia el selector de más | Parte 3 §7 |

---

## 🟦 3. Trampas comunes de React — *te pueden pasar a vos*

Estas no son "de la clase": son los pozos clásicos en los que cae cualquiera al codear React. La mayoría **fallan en silencio** o de forma confusa, que es lo peor. Tenelas en el radar.

| ⚠️ La trampa | ✅ Cómo evitarla | 🔎 Dónde |
|---|---|---|
| `{lista.length && <X/>}` **dibuja un `0`** si la lista está vacía | `{lista.length > 0 && <X/>}` | Parte 2 §3 · M3 |
| `useEffect(async () => ...)` **rompe** | Definí una función `async` adentro y llamala | Parte 2 §8 · M5 |
| Efecto que cambia estado **sin array** → **bucle infinito** | Poné `[]` o dependencias bien elegidas | Parte 2 §8 · M5 |
| `useParams` devuelve **string** → tu `find` no matchea | `parseInt(id)` antes de comparar con id numéricos | Parte 1 §12 · M7 |
| `onClick={fn()}` se ejecuta **al renderizar**, no en el clic | `onClick={fn}` (sin paréntesis) o `onClick={() => fn()}` | M4 |
| Cambiar estado con `count = ...` o `count++` **no redibuja** | Solo con el setter: `setCount(...)` | M4 |
| Leer el estado justo después de setearlo da el **valor viejo** | El cambio aplica en el próximo render; si depende del previo: `setX(prev => ...)` | M4 §5 |
| `key={index}` da **bugs al reordenar/borrar** de la lista | Usá un id real: `key={item.id}` | Parte 1 §9 · M3 |
| Olvidar el `...form` en `setForm({ ...form, [name]: value })` **borra los demás campos** | Siempre el spread `...form` primero | M8 |
| `<a href>` en una SPA **recarga toda la página** | Usá `<Link to=...>` | Parte 1 §12 · M7 |
| Un `<form>` **recarga** al enviar | `e.preventDefault()` como primera línea del submit | M8 |

---

## 🧠 Recordatorios rápidos de JSX (fallan al toque, pero por las dudas)

| ⚠️ | ✅ |
|---|---|
| `class="..."` | `className="..."` |
| Devolver dos elementos sueltos | Envolver en un padre o en un Fragment `<>...</>` |
| Etiqueta sin cerrar (`<img>`) | Auto-cerrarla (`<img />`) |

---

**FIN — LISTA DE CUIDADOS Y TRAMPAS**
