# Apunte Resumen — Semana 9 Teoría

## React: UI, Arquitecturas, Modelo Mental y Hooks

> **Para qué es este archivo:** repaso de repetición espaciada de cara al parcial. Condensa las cuatro partes del apunte maestro de la clase 09 sin la prosa pedagógica extensa. Va al hueso. Es autocontenido: no necesitás abrir nada más.
>
> **Cómo leer las marcas (dos sistemas que conviven):**
> - **Importancia (Sistema 1):** 🔴 central / casi seguro entra · 🟡 importante secundario · 🟢 mencionado al pasar.
> - **Tipo de uso (Sistema 2):** 🎯 esencial para *aplicar* (código, decisiones, lo que harías en el TP/parcial práctico) · 📘 contexto para *responder teoría* (definiciones, "por qués").
> - Si vas corto de tiempo y querés un machete improvisado: **leé solo los bloques 🎯.**
>
> **Lo que el profe marcó como SÍ O SÍ del parcial:** las **arquitecturas de front** (§4) y **useState / useEffect** (§12, §13). El parcial es teórico-práctico, una **extensión del TP**: te dan una funcionalidad nueva para agregar y tenés que fundamentar qué componentes, qué hooks, qué estado y por qué esa solución y no otra.

---

# BLOQUE 1 — UI y Arquitecturas de Front

## 1. Componentización 🔴 📘

Un **componente** es un bloque de código reutilizable con una responsabilidad clara. React te obliga a pensar en componentes (armás un árbol de piezas, no una página corrida).

Las **tres ventajas** (memorizar): **Legibilidad** (la interfaz se descompone en piezas chicas con funciones claras), **Reutilización** (cada componente se usa en distintos escenarios sin reescribirlo) y **Parametrización** (recibe argumentos que lo adaptan: texto, color, tamaño, función a ejecutar).

Ejemplo calculadora: el botón `=` y el botón `1` **no** son 18 componentes distintos, son **un componente `Botón` usado 18 veces con parámetros distintos**.

> **Para el parcial, si te preguntan — ¿Qué es la componentización y qué ventajas aporta?**
> R: Es dividir una interfaz en componentes: bloques reutilizables con una responsabilidad clara. Aporta **legibilidad** (piezas chicas con funciones claras), **reutilización** (cada componente se usa en distintos escenarios) y **parametrización** (recibe argumentos como texto, color, tamaño o la función a ejecutar). Un mismo `Botón` se invoca muchas veces con parámetros distintos en lugar de definir uno nuevo cada vez.

## 2. Patrones de UI 🟡 📘

Un **patrón de UI** es una **solución reutilizable a un problema común** de diseño e interacción. La trampa de la pregunta: **los patrones NO son código, son ideas/guías de diseño; después se *implementan* con componentes.** El patrón es el *qué/por qué*; el componente es el *cómo*. (Misma idea que los patrones de diseño de software, otro dominio.)

Ejemplos: login, formulario de creación de usuario, listado con paginado, toasts (notificaciones success/error/warning/info), modal de confirmación, card, navbar, barra de búsqueda.

> **Para el parcial, si te preguntan — ¿Qué es un patrón de UI? ¿Es lo mismo que un componente?**
> R: Es una solución reutilizable a un problema común de diseño e interacción. **No** es un componente: el patrón es una idea/guía de diseño (no código), y el componente es su implementación. Un mismo patrón puede implementarse con distintos componentes. Ejemplos: login, listado con paginado, toasts, modal, card.

## 3. Client Side Rendering vs Server Side Rendering 🔴 📘

**Renderizar** = unir datos + vista y mostrarlo al usuario. La pregunta de CSR/SSR es **dónde** ocurre esa unión.

- **CSR (navegador):** el servidor manda un sitio "pelado" sin datos; el cliente le pega al servidor para traerlos. Carga inicial **lenta**, interactividad **muy rápida** (solo se actualiza la partecita que cambió), recursos del **dispositivo del usuario**, ideal para **apps dinámicas/interactivas**.
- **SSR (servidor):** la página llega ya armada con los datos. Carga inicial **rápida**, interactividad **requiere recargar** toda la página, recursos de la **infraestructura de servidores**, ideal para **SEO/blogs**.

| | CSR | SSR |
|---|---|---|
| Dónde se genera la UI | Navegador | Servidor |
| Carga inicial | Más lenta | Más rápida |
| Interactividad | Muy rápida | Requiere cargar |
| Recursos | Dispositivo del usuario | Infraestructura de servidores |
| Ideal para | Apps dinámicas/interactivas | SEO/blogs |

**La realidad: modelo mixto.** Hoy se combina: dato principal por servidor, pegadas secundarias por cliente. No hay un "ganador".

> **Para el parcial, si te preguntan — Diferenciá CSR de SSR.**
> R: Renderizar es unir datos con vista y mostrarlos. En **CSR** ocurre en el navegador: el servidor manda un sitio básico sin datos y el cliente le pega para traerlos; carga inicial más lenta, interactividad muy rápida, procesa el dispositivo del usuario, ideal para apps dinámicas. En **SSR** ocurre en el servidor: la página llega armada; carga inicial más rápida, cada cambio requiere recargar, consume infraestructura de servidor, ideal para SEO/blogs. En la práctica se usa un modelo **mixto**.

## 4. Arquitecturas de Front: MVC / MVVM / Flux 🔴 📘

**⚠️ Clave:** son arquitecturas de **front**, NO la arquitectura en capas del backend (Controller→Service→Repository). El "Controller" de MVC ≠ el controller de Express.

**MVC (Model-View-Controller):** **Model** = datos + lógica de negocio · **View** = muestra datos y gestiona la UI · **Controller** = intermediario que recibe entradas del usuario, actualiza el modelo y decide qué vista mostrar. Flujo: usuario → Controller → Model (procesa/devuelve) → Controller elige vista → View renderiza. *Problema:* difícil de escalar en UIs muy dinámicas.

**MVVM (Model-View-ViewModel):** reemplaza el Controller por un **ViewModel**, capa intermedia que expone datos a la vista mediante **binding bidireccional** (sincronización automática vista↔datos en las dos direcciones). La usan **Angular** y Knockout.

**Flux:** propuesto por **Facebook para React** (React nace sobre Flux). **Flujo unidireccional** en 4 capas: **Action** (describe el evento) → **Dispatcher** (distribuye la acción) → **Store** (guarda/actualiza el estado) → **View** (se actualiza y re-renderiza; genera nuevas Actions). Clave: la única forma de actualizar la vista es **cambiando el estado**.

| Arquitectura | Capa intermedia | Flujo | Marca |
|---|---|---|---|
| MVC | Controller | Cíclico/bidireccional | Cuesta escalar en UIs dinámicas |
| MVVM | ViewModel (binding) | **Bidireccional** | Angular, Knockout |
| Flux | Dispatcher + Store | **Unidireccional** | React (Facebook) |

> **Para el parcial, si te preguntan — Explicá MVC, MVVM y Flux. ¿Qué las diferencia?**
> R: **MVC:** Model (datos + lógica), View (muestra datos y gestiona UI), Controller (intermediario que recibe entradas, actualiza el modelo y decide qué vista mostrar); cuesta escalar en UIs dinámicas. **MVVM:** reemplaza el Controller por un ViewModel que expone datos a la vista mediante **binding bidireccional** (sincronización automática en ambas direcciones); la usan Angular y Knockout. **Flux:** propuesta por Facebook para React, define un **flujo unidireccional** en cuatro capas (Action → Dispatcher → Store → View). La diferencia central es la direccionalidad: MVVM es bidireccional, Flux es unidireccional, y en Flux la única forma de actualizar la vista es cambiando el estado de un componente.

---

# BLOQUE 2 — Modelo mental de React

## 5. Componente y JSX 🔴 📘

**Componente en React = función JS que recibe datos (props) y devuelve UI en formato JSX.** Lo particular: devuelve **JSX**, no un número/string. Entrada = props · Salida = JSX · Estado interno = useState, etc.

**JSX** = sintaxis tipo HTML dentro de JavaScript. En React **no hay archivos `.html`**: todo es JSX, pero en el fondo **todo termina siendo HTML nativo**. Convención: componentes propios con **mayúscula** inicial (`<Saludo />`), nativos con minúscula (`<div>`).

```jsx
import Saludo from './Saludo';      // importo otro componente
function App() {
  return (
    <div>
      <Saludo />                     {/* uso el componente */}
      <p>Espero que les guste react :)</p>
    </div>
  );
}
// Saludo.js
function Saludo() {
  return <h2>¡Hola DDSW!</h2>;       // función que devuelve JSX
}
```

## 6. Props vs State 🔴 🎯

- **Props (properties):** datos **externos e inmutables** que un componente recibe de su **padre**. El hijo no debe mutarlas (mala práctica; el linter lo marca). Para que el hijo "modifique" algo del padre, el padre le pasa una **función**. Pueden ser valores, funciones u otros componentes.
- **State:** estado **interno y mutable**, propio del componente. Al cambiar, **re-renderiza** el componente.

```jsx
// App (padre) pasa la prop materia
<Saludo materia="DDSW" />

// Saludo (hijo)
function Saludo({ materia }) {                       // materia = PROP (externa, inmutable)
  const [despedir, setDespedir] = useState(false);   // despedir = STATE (interno, mutable)
  return (
    <div>
      <h2>{despedir ? `Chau ${materia}` : `Hola ${materia}`}</h2>
      <Checkbox checked={despedir}
                onChange={() => setDespedir(!despedir)} />  {/* al tildar, cambia el state → re-render */}
    </div>
  );
}
```

| | Props | State |
|---|---|---|
| Origen | Externo (padre) | Interno (propio) |
| Mutabilidad | Inmutables | Mutables (con setter) |
| Lo controla | El padre | El propio componente |

> **Para el parcial, si te preguntan — Diferenciá props de state.**
> R: Las **props** son datos externos e inmutables que un componente recibe de su padre; el hijo no debe modificarlas (la única forma es que el padre le pase una función). El **state** es el estado interno y mutable del propio componente, que puede cambiar durante su ciclo de vida con su setter. Diferencia central: las props vienen de afuera y son inmutables; el state es propio y mutable. En ambos casos, al cambiar, React re-renderiza el componente.

## 7. Unidireccionalidad y prop drilling 🔴 🎯

Los datos **siempre viajan de padre a hijo** (de arriba hacia abajo), nunca al revés ni entre hermanos. Si dos hermanos necesitan el mismo dato, hay que **subir el estado** (lifting state up) a un ancestro común que se lo baje a ambos como props.

**Prop drilling** = el costo de esto: para que un dato llegue a un componente profundo, lo propagás por capas intermedias **que no lo usan**, solo de paso. Engorroso en árboles grandes. → Lo resuelve **`useContext`** (§14).

> **Para el parcial, si te preguntan — ¿Qué es la unidireccionalidad y qué problema genera?**
> R: Los datos siempre viajan de componentes superiores a inferiores, nunca al revés ni entre hermanos. Si dos hermanos necesitan el mismo dato, hay que subir el estado (lifting state up) a un ancestro común. El problema es el **prop drilling**: propagar un dato por capas intermedias que no lo usan, solo para que llegue a un componente profundo. Lo resuelve `useContext`.

## 8. Ciclo de vida 🔴 📘

Tres momentos: **Mount** (montaje, primer render), **Update** (re-render, cuando cambia state o props), **Unmount** (desmontaje, se elimina del DOM).

**⚠️ Matiz:** que un componente no se **vea** no significa que se haya **desmontado**. Un modal con estado interno "mostrarse: no" puede seguir montado (devuelve un div vacío) y conserva sus states → por eso un modal de 3 pasos que cerrás en el paso 3 puede reabrir directo en el paso 3.

> **Para el parcial, si te preguntan — ¿Cuáles son las fases del ciclo de vida?**
> R: **Mount** (se renderiza por primera vez), **Update** (se re-renderiza cuando cambia state o props) y **Unmount** (se elimina del DOM). Que un componente no esté visible no implica que se haya desmontado: puede estar montado sin renderizar nada, conservando su estado.

## 9. Reactividad 🔴 📘

**Cuando los datos cambian, la interfaz reacciona automáticamente.** En React: si cambia el **state** o las **props**, React **vuelve a renderizar** el componente para reflejar el nuevo estado.

Clave: React es **declarativo** (declarás cómo se ve la UI en función del estado y React se encarga), a diferencia de JS puro que es **imperativo** (actualizás el DOM a mano, paso a paso).

> **Para el parcial, si te preguntan — ¿Qué es la reactividad y en qué se diferencia de JS puro?**
> R: Es el mecanismo por el cual, al cambiar los datos, la interfaz reacciona sola. En React, si cambia el state o las props, React re-renderiza el componente. La diferencia con JS puro es que JS puro es **imperativo** (actualizás el DOM manualmente) y React es **declarativo** (declarás cómo debe verse la UI según el estado y React decide cómo aplicar los cambios eficientemente con el Virtual DOM).

## 10. DOM vs Virtual DOM 🔴 📘

- **DOM:** toda la estructura del documento HTML en pantalla; lo que el navegador lee y dibuja.
- **Virtual DOM:** copia ligera del DOM en memoria.

Al ocurrir un cambio, se aplica primero sobre el Virtual DOM; React **compara** (diffing) Virtual vs DOM real, detecta qué nodos cambiaron y **actualiza (patch) solo esos nodos**, no toda la página. Eficiente para sitios que cambian constantemente. Se apoya en la **inmutabilidad funcional**: una función pura con los mismos parámetros da siempre lo mismo, así que React no recalcula los componentes cuyos datos no cambiaron. **Es la característica distintiva de React.**

> **Para el parcial, si te preguntan — ¿Qué es el Virtual DOM y por qué es distintivo de React?**
> R: El **DOM** es la estructura HTML que se muestra en pantalla. El **Virtual DOM** es una copia ligera del DOM en memoria. Al ocurrir un cambio, React lo aplica primero al Virtual DOM, lo **compara** con el DOM real (*diffing*), detecta qué nodos cambiaron y **actualiza solo esos** en el DOM real, sin re-renderizar toda la página. Es eficiente para sitios que cambian constantemente y se apoya en la inmutabilidad funcional: una función pura con los mismos parámetros da siempre el mismo resultado, por lo que no recalcula lo que no cambió.

---

# BLOQUE 3 — Hooks

## 11. Qué es un hook 🔴 🎯

**Hook = función especial de React que permite acceder al estado, al ciclo de vida y otras funcionalidades dentro de componentes funcionales**, sin escribir una clase. Dos reglas: **(1)** todos empiezan con `use`; **(2)** solo funcionan en **componentes funcionales** (no de clase). Antes de los hooks, el ciclo de vida se accedía con componentes de clase y métodos `componentDidMount` / `componentDidUpdate` / `componentWillUnmount`.

## 12. useState 🔴 🎯

Maneja **estado en componentes funcionales**. Recibe un valor inicial y **devuelve un array de 2** (desestructuración): `[valorActual, setter]`. Convención: el setter es `set` + nombre. El valor puede ser de cualquier tipo. Llamar al setter **re-renderiza** con el nuevo valor; no se asigna directo (`count = 24` ❌ → `setCount(24)` ✅).

```jsx
import { useState } from 'react';
const [count, setCount] = useState(0);   // count = valor, setCount = setter, 0 = inicial
// ...
<button onClick={() => setCount(count + 1)}>Sumar</button>
```

**⚠️ Gotcha:** el setter **no actualiza al instante**; impacta en el **próximo render**. Tras `setCount(count + 1)`, en la línea siguiente `count` **todavía vale lo viejo**.

> **Para el parcial, si te preguntan — ¿Qué es useState y cómo funciona?**
> R: Es el hook que maneja estado en componentes funcionales. Recibe un valor inicial y devuelve un array de dos elementos: el valor actual y la función para actualizarlo (`set` + nombre por convención). El valor inicial se usa en el primer render y puede ser de cualquier tipo. No se modifica asignándolo directo, sino con el setter, lo que **re-renderiza** el componente. La actualización **no es inmediata**: el nuevo valor recién está disponible en el siguiente render.

## 13. useEffect 🔴 🎯

Ejecuta **código secundario (efectos)** luego de que el componente se renderiza (uso estrella: **fetch** al back). Recibe una **función** + un **array de dependencias** que controla cuándo se re-ejecuta:

```jsx
// CON dependencias: corre en el render Y cuando cambia nombre o apellido
useEffect(() => { /* ... */ }, [nombre, apellido]);

// VACÍO []: corre SOLO una vez, en el montaje (ideal para fetch inicial)
useEffect(() => { /* ... */ }, []);

// SIN array: corre después de CADA render (no recomendado)
useEffect(() => { /* ... */ });
```

**⚠️ Precisión:** "sin array" no es "cuando cambia un estado" — corre **después de cada render**. Regla práctica: **siempre poné el array, aunque sea vacío.** Buenas prácticas: todo lo que uses adentro va en el array de dependencias (lo marca el linter).

> **Para el parcial, si te preguntan — ¿Qué es useEffect y para qué sirve el array de dependencias?**
> R: Ejecuta código secundario (efectos) luego del render; lo más común es un fetch. Recibe una función y un **array de dependencias** que controla cuándo se re-ejecuta: con dependencias corre en el render y cuando cambian; vacío (`[]`) corre una sola vez en el montaje (fetch inicial); sin array corre después de cada render (no recomendado). Buena práctica: todo lo usado dentro debe estar en el array.

## 14. useContext 🔴 🎯

Resuelve el **prop drilling**: comparte datos de forma **global** entre componentes sin pasar props por cada nivel. Casos: sesión, estilos, idioma, carrito. Tres pasos:

```jsx
// 1) crear
import { createContext } from 'react';
export const LanguageContext = createContext();

// 2) proveer (solo acceden los componentes ENVUELTOS por el Provider)
<LanguageContext.Provider value="es">
  <Saludo />
</LanguageContext.Provider>

// 3) consumir
const idioma = useContext(LanguageContext);   // lee "es" sin que se lo pasen por props
```

**"Context Hell":** como cada contexto (idioma, tema, sesión…) envuelve la app, terminás con providers anidados en pirámide. **No abusar:** es para datos realmente globales, no para evitar pasar una prop 2-3 niveles.

> **Para el parcial, si te preguntan — ¿Qué es useContext y qué problema resuelve?**
> R: Permite compartir datos entre componentes sin pasar props por cada nivel, resolviendo el **prop drilling**. Se usa en tres pasos: se **crea** con `createContext`, se **provee** con su `Provider` (con un `value`) envolviendo a los consumidores, y se **consume** con `useContext`. Solo acceden los componentes envueltos por el Provider, por eso suele envolver toda la app. Casos: sesión, estilos, idioma, carrito. No conviene abusar.

## 15. useReducer 🔴 🎯

Para **estados complejos** (ej: form con muchos campos), más ordenado que useState. Se basa en un **reducer**: `(state, action) => nuevoState` (es el `reduce`/`fold` funcional y la idea de Flux). Antes este rol lo cumplía **Redux**; hoy es nativo (+ Context).

```jsx
const initialState = { count: 0 };

function reducer(state, action) {            // (estado, acción) → nuevo estado
  switch (action.type) {
    case 'incrementar': return { count: state.count + 1 };
    case 'reset':       return { count: 0 };
    case 'set':         return { count: action.payload };  // payload = dato que mando
    default:            return state;
  }
}

const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: 'incrementar' });           // no seteás: DESPACHÁS una acción
dispatch({ type: 'set', payload: 42 });
```

`dispatch` lanza acciones (objeto con **`type`** y opcional **`payload`**); el reducer (un `switch` sobre `type`) decide el nuevo estado. Buena práctica: el reducer en su propio archivo (`reducers/`).

> **Para el parcial, si te preguntan — ¿Qué es useReducer y en qué se diferencia de useState?**
> R: Es un hook para estados **complejos**, más ordenado que useState. Se basa en un **reducer**: una función que recibe el estado y una **acción** y devuelve un **nuevo estado** (idea del `reduce`/`fold` funcional). Devuelve `[state, dispatch]`; para cambiar el estado se **despacha** una acción (objeto con `type` y opcional `payload`) y el reducer, con un `switch` sobre el `type`, decide el nuevo estado. useState es para estados simples; useReducer centraliza la lógica de un estado complejo en un solo lugar. Antes lo hacía **Redux**; hoy es nativo, combinado con Context.

## 16. Hooks secundarios: useRef 🟡 🎯 · useMemo 🟡 🎯 · useCallback 🟢 🎯

- **useRef:** como una variable que **persiste entre renders** y que al actualizarse **NO dispara re-render** (el state sí). Usos: acceder a elementos del DOM (scroll a un componente) y guardar un flag instantáneo (ej: "ya cargando") sin esperar al próximo render.
- **useMemo:** **memoriza el resultado de un cálculo pesado** (ej: ordenar/filtrar 5000 médicos) para no rehacerlo en cada render si sus dependencias no cambian. Optimización de performance.
- **useCallback:** **memoriza una función** para no recrearla en cada render. Casi nunca se usa; caso típico: llamar una función externa desde dentro de un useEffect.

## 17. Custom hooks 🟡 🎯

Tu propio hook (`use` + nombre) que encapsula lógica reutilizable usando otros hooks. **No hacen falta para el TP**, pero conviene entenderlos. Ejemplo: un fetch reutilizable + patrón **early return**:

```jsx
function useObtenerInformacion(url) {
  const [data, setData] = useState(null);       // null: todavía sin datos
  const [loading, setLoading] = useState(true); // true: al llamar, cargando
  const [error, setError] = useState(null);
  useEffect(() => {
    fetch(url)
      .then((r) => r.json())
      .then((d) => { setData(d); setLoading(false); })
      .catch((e) => { setError(e); setLoading(false); });
  }, [url]);                                     // re-fetchea si cambia la url
  return { data, loading, error };
}

function InfoUsuario({ idUsuario }) {
  const { data, loading, error } = useObtenerInformacion('https://api.com/usuario/' + idUsuario);
  if (loading) return <p>Cargando...</p>;        // early return: corto antes de mostrar data
  if (error)   return <p>Error</p>;
  return <p>{data.nombre}</p>;                    // (mostrar un objeto entero rompería)
}
```

---

# BLOQUE 4 — Los ejemplos en código

## 18. La progresión de los 5 ejemplos 🔴 🎯

El mismo problema (un contador) resuelto de formas cada vez más completas:

1. **Callbacks (componente de clase)** — estado en el padre (`this.state`, `this.setState`); el hijo recibe `valor` + `onIncrementar` (callback) y llama `props.onIncrementar()`. El componente de clase **no puede usar hooks**. Con varios callbacks se vuelve tedioso.
2. **useState (funcional)** — el contador maneja su **propio** estado con `useState`; sin callbacks, más limpio. El estado vive donde corresponde.
3. **Context + useReducer** — `Counter` + `InputPersonalizado` + `ValidadorEstado` comparten estado vía contexto; cada uno toma del contexto solo lo que necesita (`state`, `dispatch`, o ambos) con desestructuración; en vez de setear, **despachan** acciones. El input usa `onChange={(e) => ...(e.target.value)}`.
4. **+ Validación** — suma `BotonAvanzar` con `puedeAvanzar` (validación: par y < 100). El estado tiene varios campos, así que el reducer usa **`...state`** para no pisar los otros campos al actualizar uno.
5. **+ Loading/Error** — caso realista (síntesis, ver §19).

## 19. El patrón loading/error 🔴 🎯

Al hacer una pegada hay tres estados: **cargando / error / ok**. Se manejan con un `status` en el reducer y componentes dedicados: **`Loader`** (spinner) y **`ErrorBanner`** (mensaje + "Reintentar"). Se **componentizan** porque se repiten en casi todas las pantallas con pegadas. Convención UX: mostrá el loader aunque tarde poco, para no dejar pantalla en blanco.

```jsx
function App() {                                  // App solo PROVEE el contexto
  return <ContadorProvider><AppContent /></ContadorProvider>;
}

function AppContent() {                            // ⚠️ va ADENTRO para poder consumir el contexto
  const { state, dispatch } = useContext(ContadorContext);

  useEffect(() => {
    dispatch({ type: 'setFormStatus', payload: PageStatus.LOADING });
    Promise.all([fetchPegada1(), fetchPegada2()]) // dos pegadas en paralelo
      .then(([r1, r2]) => {
        if (!r1.ok || !r2.ok) throw new Error('Alguna pegada falló');
        dispatch({ type: 'setFormStatus', payload: PageStatus.IN_PROGRESS });
      })
      .catch((e) => dispatch({ type: 'status:error', payload: e.message }));
  }, [dispatch]);                                 // corre al montar

  switch (state.status) {                          // según el status, muestro una cosa u otra
    case PageStatus.LOADING:     return <Loader />;
    case PageStatus.ERROR:       return <ErrorBanner message={state.errorMessage} onRetry={retry} />;
    case PageStatus.IN_PROGRESS: return <><Counter /><InputPersonalizado /><ValidadorEstado /><BotonAvanzar /></>;
    default:                     return null;
  }
}
```

**⚠️ Por qué `App` se parte en dos:** un componente no puede consumir un contexto que él mismo provee en el mismo nivel; el consumidor (`AppContent`) tiene que estar **adentro** del Provider.

## 20. Debugging 🟡 🎯

- **Consola** (F12 / Inspeccionar → Console): mensajes, errores, `undefined`/`null` inesperados; acceso al DOM. Primer lugar para mirar.
- **Network:** ves las pegadas al back — si falló o devolvió 200, y el JSON de la respuesta. Si un componente sale vacío, comparás el `response` real con cómo lo mapeás.
- **React DevTools** (extensión de Chrome): pestaña **Components** muestra el árbol de componentes y el valor del estado de cada uno en ese momento.

## 21. Conexión con el parcial 🔴 📘

El parcial es **teórico-práctico, extensión del TP**: te dan una funcionalidad nueva (ej: "agregá una wishlist") y fundamentás: **qué componentes** y en qué pantallas, **cómo manejás el estado** (¿useState local? ¿useContext porque aparece en varias pantallas?), **qué hook** para traer/guardar del back (useEffect), si tocás el **modelo de la base** (colección nueva o existente) y qué **ruta/controller**, y **por qué esa solución y no otra** (igual que justificar un patrón en Diseño). La idea: **no escribir código** (o mínimo), sino explicar **dónde** y **por qué**.

---

**FIN DEL APUNTE RESUMEN — SEMANA 9 TEORÍA**
