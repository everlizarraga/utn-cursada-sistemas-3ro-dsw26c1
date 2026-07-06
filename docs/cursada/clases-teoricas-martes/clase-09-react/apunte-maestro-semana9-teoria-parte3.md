# Apunte Maestro — Semana 9 Teoría, Parte 3

## Hooks

> **Clase 09 — Teoría (martes noche)**
>
> **Sobre esta parte:** Tercera de cuatro partes del apunte de teoría de la clase 09. Es **el bloque más grande y más importante** de toda la clase. El profe lo dijo textual: *"esta parte es muy importante"* y, sobre `useState` y `useEffect`, *"esto entra en el parcial sí o sí"*. Acá se cierran dos hilos que venimos arrastrando: el **prop drilling** de la Parte 2 (lo resuelve `useContext`) y el **flujo unidireccional / `reduce`** de la Parte 1 (es exactamente `useReducer`).
>
> **Qué hay y qué no hay acá:** acá vive la teoría de cada hook, con fragmentos de código ilustrativos. El recorrido completo por los ejemplos del repo en código —los tres ejemplos progresivos: callbacks → useState → Context+useReducer con loading/error— va en la **Parte 4**. Si querés ver todo esto funcionando junto, esa es la parte.

---

## 0. Dónde estamos

En la Parte 2 quedó claro el modelo mental de React: componentes que reciben props, manejan state, y se re-renderizan cuando algo de eso cambia. También quedaron dos deudas: el **prop drilling** (pasar props por capas que no las usan) y la mención de que el **estado** se maneja con algo llamado `useState` que todavía no formalizamos.

Los **hooks** son la pieza que faltaba. Son la herramienta con la que, desde un componente, accedés al estado, al ciclo de vida y a otras capacidades de React. Vamos uno por uno, arrancando por los dos que el profe marcó como obligatorios.

---

## 1. Qué es un hook 🔴

### 1.1 Definición

Un **hook** es una **función especial de React que permite acceder al estado, al ciclo de vida y a otras funcionalidades de React dentro de componentes funcionales**, sin necesidad de escribir una clase.

La traducción literal ayuda: *hook* es "gancho". Un hook te deja "engancharte" a las capacidades internas de React (el estado, los tres momentos del ciclo de vida que viste en la Parte 2) de forma fácil.

Son **la forma moderna y recomendada** de extraer y reutilizar lógica de estado y efectos entre componentes funcionales.

### 1.2 Las dos reglas que tenés que saber

1. **Todos los hooks empiezan con `use`.** `useState`, `useEffect`, `useContext`, `useReducer`, `useRef`… Es una convención que decidió React: si ves algo que arranca con `use`, es un hook. (Cuando armes tus propios hooks, también van con `use` — sección 7.)
2. **Solo funcionan en componentes funcionales.** No se pueden usar en componentes de clase. Esto es importante para la Parte 4: vas a ver un ejemplo con un componente de clase (`class App extends React.Component`) donde **no se puede** usar ningún hook, y por eso se resuelve con callbacks.

### 1.3 Para entender por qué existen: cómo era antes

Antes de los hooks (React arrancó alrededor de 2013; los hooks llegaron alrededor de 2018), para acceder al ciclo de vida tenías que usar **componentes de clase** y tres métodos específicos:

- `componentDidMount` — cuando el componente se **monta**.
- `componentDidUpdate` — cuando el componente se **actualiza**.
- `componentWillUnmount` — cuando el componente se va a **desmontar**.

Tenías que saber exactamente en qué método meter cada cosa. Los hooks simplificaron todo eso: hoy un solo hook (`useEffect`) maneja automáticamente lo que antes requería esos tres métodos. Por eso el profe los celebra. *(No necesitás memorizar los nombres de clase para el parcial, pero saber que "antes era con clases y tres métodos, ahora es con hooks" sí suma.)*

---

## 2. useState 🔴

El profe sobre este: *"esto tiene que ser la Biblia del parcial"*, *"esto entra sí o sí"*.

### 2.1 Qué hace

Como su nombre lo indica, `useState` **permite manejar el estado en componentes funcionales**. Es el hook que le da a un componente su estado interno mutable (el "state" de la Parte 2).

### 2.2 Anatomía

```jsx
import { useState } from 'react';   // siempre se importa de 'react'

const [count, setCount] = useState(initial);
```

Pieza por pieza:

- `useState` es una **función** que recibe un **valor inicial** (`initial`) y **devuelve un array de 2 elementos**.
- Eso de `[count, setCount]` es **desestructuración de arrays** — lo mismo que hacías para desestructurar objetos (`const { algo } = objeto`), pero con un array, partiéndolo en dos variables.
- `result[0]` (acá `count`) es el **valor actual del estado**.
- `result[1]` (acá `setCount`) es la **función para actualizar ese estado**.
- **Convención de nombres:** el setter siempre se llama `set` + nombre del estado. Si el estado es `count`, el setter es `setCount`. Si es `nombre`, es `setNombre`. Esto es ley; un código que no lo respete está mal hecho.

Más cosas que dijo:

- Durante el **render inicial**, el estado vale `initial`.
- **No podés** hacer `count = 24` para cambiarlo. Tenés que usar el setter: `setCount(24)`. (Analogía que dio el profe: es como en Java, el de la izquierda es el *getter* y el de la derecha el *setter*.)
- Llamar al setter **provoca que el componente se re-renderice** con el nuevo estado.
- El valor del estado puede ser **de cualquier tipo**: números, strings, objetos, arrays.

### 2.3 ⚠️ El gotcha que te va a morder: el setter no actualiza al instante

Esto es lo más importante de `useState` a nivel práctico, y el profe lo contó como algo que a él lo hizo sufrir en el trabajo. **Cuando llamás al setter, el valor NO cambia inmediatamente. El cambio impacta en el PRÓXIMO render, no en la línea siguiente.**

```jsx
const [count, setCount] = useState(0);   // supongamos que count vale 4
// ...
setCount(count + 1);    // pido que count pase a 5... pero en el PRÓXIMO render

if (count > 5) {         // ⚠️ OJO: acá count TODAVÍA vale 4
  // ...                 // esto NO se ejecuta, aunque "creas" que count ya es 5
}
```

Es decir: en la línea inmediatamente posterior al `setCount`, `count` **sigue teniendo el valor viejo**. El valor nuevo recién está disponible después del re-render. Esto genera el clásico "¿por qué no me actualiza? ¿qué está pasando?" — y la respuesta es que el estado no se actualiza al toque, sino en el siguiente render. No te asustes cuando te pase: es esperable.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es `useState` y cómo funciona?**
>
> **R:** `useState` es el hook que permite manejar estado en componentes funcionales. Recibe un valor inicial y devuelve un array de dos elementos que se desestructura: el primero (`count`) es el valor actual del estado, y el segundo (`setCount`) es la función para actualizarlo. Por convención, el setter se llama `set` + nombre del estado. El valor inicial se usa en el primer render, y el valor puede ser de cualquier tipo (número, string, objeto, array). No se modifica el estado asignándolo directamente, sino llamando al setter, lo cual provoca que el componente se **re-renderice** con el nuevo valor. Un detalle clave: la actualización **no es inmediata**; el nuevo valor recién está disponible en el siguiente render, no en la línea siguiente al setter.

---

## 3. useEffect 🔴

El otro hook que entra sí o sí.

### 3.1 Qué hace

`useEffect` **ejecuta código secundario (efectos) luego de que el componente se renderiza**, y **controla cuándo debe volver a ejecutarse** mediante un **array de dependencias**.

"Efecto" o "código secundario" significa cosas que no son el render en sí: típicamente, **hacer un fetch al backend**. El uso estrella: cuando se renderiza la página, hacés una pegada al back para traer el listado de médicos (o lo que sea). También: re-fetchear cuando cambia un estado, como el número de página actual o un filtro.

`useEffect` recibe **dos cosas**: una **función** (lo que se va a ejecutar) y un **array de dependencias** (que controla cuándo se vuelve a ejecutar, además de en el render).

### 3.2 El array de dependencias: los tres casos

Este es el corazón del tema. Hay tres formas de usarlo, y la diferencia está toda en ese array:

```jsx
// CASO 1 — Con dependencias: corre en el render Y cada vez que cambie nombre o apellido
useEffect(() => {
  console.log("El nombre o apellido cambiaron");
}, [nombre, apellido]);

// CASO 2 — Dependencias vacías []: corre SOLO una vez, en el primer render (montaje)
useEffect(() => {
  console.log("Componente cargado");
}, []);

// CASO 3 — Sin array: corre después de CADA render (NO recomendado)
useEffect(() => {
  console.log("Se ejecutó el efecto");
});
```

- **Caso 1 (con dependencias `[nombre, apellido]`):** el efecto corre al renderizar y, además, **cada vez que cambie alguna de las dependencias** del array. Ejemplo útil: si `nombre` es un input que el usuario completa, podés disparar una búsqueda de médicos cada vez que cambia el nombre. O poner `[paginaActual]` para re-fetchear cuando cambia la página.
- **Caso 2 (array vacío `[]`):** el efecto corre **una sola vez**, en el montaje, y nunca más. Es el "one shot", ideal para el **fetch inicial** de información (traés los datos una vez cuando carga el componente).
- **Caso 3 (sin array):** ver la precisión de abajo.

### 3.3 ⚠️ Precisión sobre el Caso 3 (donde el material es impreciso)

El material oficial dice que sin array de dependencias el efecto corre "cuando cambia cualquier estado del componente". **Eso es impreciso.** La verdad técnica es: **sin array de dependencias, el efecto corre después de CADA render del componente** — y como cualquier cambio de estado o de props provoca un render, en la práctica corre todo el tiempo. Por eso **no se recomienda** usarlo así.

La regla práctica que dio el profe es buena: **siempre poné el array de dependencias, aunque sea vacío.** Si no lo ponés, el efecto se dispara ante cualquier cambio en la pantalla y te puede meter en loops o en re-ejecuciones innecesarias.

### 3.4 Buenas prácticas

Lo que imponen las buenas prácticas (y el linter te lo marca): **todo lo que uses adentro del efecto debería estar declarado en el array de dependencias.** Si adentro usás `nombre`, `nombre` va en el array. Esto mantiene el efecto sincronizado con los datos de los que realmente depende.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es `useEffect` y para qué sirve el array de dependencias?**
>
> **R:** `useEffect` ejecuta código secundario (efectos) luego de que el componente se renderiza; el uso más común es hacer un fetch de datos al backend. Recibe una función (el efecto a ejecutar) y un **array de dependencias** que controla cuándo se vuelve a ejecutar. Con dependencias (`[a, b]`), corre en el render y cada vez que cambia alguna dependencia. Con array vacío (`[]`), corre una sola vez en el montaje (ideal para el fetch inicial). Sin array, corre después de cada render (no recomendado). La buena práctica es que todo lo que se use dentro del efecto esté declarado en el array de dependencias.

---

## 4. useContext 🔴

Acá se cierra el hilo del **prop drilling** que dejamos abierto en la Parte 2.

### 4.1 El problema que resuelve

Recordá la calculadora: para que un dato llegue a un componente profundo, había que propagarlo como prop por capas intermedias que ni lo usan. Eso era el prop drilling, y es engorroso. Pensá ahora en un **carrito de Mercado Libre**: el carrito lo necesita la barra de arriba (para mostrar el contador), el botón "agregar" de cada producto, y el componente carrito que muestra todo. El carrito parece estar "en todos lados". Propagarlo por props a todos esos componentes sería una pesadilla.

**`useContext` resuelve esto.** Un **contexto** es algo que se puede acceder de **forma global**, compartible entre componentes **sin tener que pasar props por cada nivel del árbol**.

Casos de uso típicos (memorizá un par para el parcial): **datos de sesión** (mail, ID, nombre del usuario), **estilos** (modo claro/oscuro), **idioma**, **carrito de compras**.

### 4.2 Cómo se usa: tres pasos

**Paso 1 — Crear el contexto** (con `createContext`, que es una función de React):

```jsx
import { createContext } from 'react';

export const LanguageContext = createContext();   // creamos un contexto de idioma
```

**Paso 2 — "Envolver" con el Provider** a los componentes que van a consumir ese contexto. Solo acceden al contexto los componentes que están **envueltos** por su `Provider`:

```jsx
function App() {
  return (
    <LanguageContext.Provider value="es">   {/* todo lo de adentro puede leer "es" */}
      <Saludo />
    </LanguageContext.Provider>
  );
}
```

**Paso 3 — Consumir** el contexto con el hook `useContext`:

```jsx
function Saludo() {
  const idioma = useContext(LanguageContext);   // leo el valor del contexto
  return (
    <h1>{idioma === "es" ? "Hola" : "Hello"}</h1>
  );
}
```

`Saludo` lee `"es"` del contexto sin que nadie se lo haya pasado por props. Y como generalmente el contexto envuelve a **toda la aplicación**, cualquier componente de la app puede acceder a ese dato global.

Un matiz de vocabulario que aclaró el profe: el contexto en sí no es el hook. El **hook** es `useContext`; el contexto se **crea** aparte con `createContext`, y se **provee** con el `Provider`.

### 4.3 El "Context Hell"

Acá viene el costo. Como uno no va a crear un solo contexto (vas a querer uno para el idioma, otro para el modo oscuro, otro para la sesión…), y **todos tienen que envolver la aplicación**, terminás con providers anidados uno dentro del otro:

```jsx
<App>
  <Context.Provider>
    <Context.Provider>
      <Context.Provider>
        <Context.Provider>
          ...
            <div>Acá empieza tu app</div>
          ...
        </Context.Provider>
      </Context.Provider>
    </Context.Provider>
  </Context.Provider>
</App>
```

Eso se llama **"Context Hell"**: una pirámide de providers. No está *mal* funcionalmente, pero es feo de ver y carga un poco la memoria.

### 4.4 Cuándo usarlo (y cuándo no)

Importante para no abusar: el contexto es para **casos específicos**, no para ahorrarte propagar una prop dos o tres niveles. Si solo tenés que bajar una prop un par de capas, hacelo con props. El contexto se justifica cuando un dato es **realmente global** o cuando muchos componentes interdependientes lo necesitan (ejemplo que dio: un formulario donde varios campos dependen entre sí y necesitan validarse mutuamente — ahí tiene sentido un contexto para que cada input vea el estado de los demás).

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es `useContext` y qué problema resuelve?**
>
> **R:** `useContext` permite **compartir datos entre componentes sin tener que pasar props por cada nivel del árbol**, resolviendo el problema del **prop drilling**. Un contexto es un dato accesible de forma global. Se usa en tres pasos: se **crea** con `createContext`, se **envuelve** con su `Provider` a los componentes que lo van a consumir (pasándole un `value`), y se **consume** con el hook `useContext`. Solo acceden al contexto los componentes envueltos por el Provider, por lo que generalmente el Provider envuelve toda la aplicación. Casos de uso típicos: datos de sesión, estilos, idioma, carrito de compras. No conviene abusar: es para datos realmente globales, no para evitar pasar una prop dos o tres niveles.

---

## 5. useReducer 🔴

Acá se cierra el hilo de **Flux** y del **`reduce`** funcional que venimos arrastrando desde la Parte 1. Prestale atención porque, además, es el hook que estructura el ejemplo más completo del repo (Parte 4).

### 5.1 El problema: estado complejo con useState

Imaginá un formulario de dirección con 10 campos (calle, número, piso, referencia, código postal, ciudad, barrio…). Si lo manejás con `useState`, cada campo tiene que actualizar **todo el objeto de estado** de la dirección de una sola vez, copiándolo con spread (`...direccion`) y pisando solo el campo que cambió. Encima, necesitás una **función distinta para modificar cada campo**. Con 10 o 20 campos, eso se vuelve inviable: muchas funciones casi iguales, y cada tecleo recalcula todo el objeto.

### 5.2 Qué es un reducer

Un **reducer** es una función que **recibe el estado actual y una acción, y devuelve un nuevo estado**. Literalmente: `(state, action) => nuevoState`.

Si te suena, es porque **es el `reduce` / `fold` del paradigma funcional** que ya manejás: "agarrá algo y reducilo a un estado nuevo". Y es **exactamente la idea de Flux** de la Parte 1: una acción describe qué pasó, y el store (acá el reducer) la traduce en un nuevo estado. El círculo se cierra: Flux → React → `useReducer`.

`useReducer` es **parecido a `useState`, pero está pensado para manejar estados complejos de forma más fácil**. Antes, para estado complejo se usaba una librería externa llamada **Redux**; hoy lo hacés nativo con `useReducer` (combinado con Context).

### 5.3 Anatomía

```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

// El reducer: recibe (estado, acción) y devuelve un NUEVO estado, según action.type
function reducer(state, action) {
  switch (action.type) {
    case 'incrementar':
      return { count: state.count + 1 };
    case 'reset':
      return { count: 0 };
    case 'set':
      return { count: action.payload };   // payload = el dato que mandé con la acción
    default:
      return state;                        // si no reconozco la acción, devuelvo el estado igual
  }
}

// En el componente:
const [state, dispatch] = useReducer(reducer, initialState);
//      │         │                    │           │
//      │         │                    │           └── estado inicial
//      │         │                    └── la función reducer
//      │         └── dispatch: la función que LANZA acciones
//      └── state: el estado actual (state.count)

// Para cambiar el estado, "despachás" una acción:
dispatch({ type: 'incrementar' });        // ejecuta el case 'incrementar'
dispatch({ type: 'set', payload: 42 });   // ejecuta el case 'set' con payload 42
```

Pieza por pieza:

- `useReducer(reducer, initialState)` devuelve `[state, dispatch]` (otra desestructuración de array, como `useState`).
- `state` es el estado actual.
- `dispatch` es la función que **lanza acciones**. No modificás el estado a mano: **despachás una acción** y el reducer decide cómo queda el nuevo estado.
- Una **acción** es un objeto con un **`type`** (qué quiero hacer) y, opcionalmente, un **`payload`** (el dato que mando). `type` y `payload` son la convención.
- El reducer es un **`switch` sobre `action.type`**: cada `case` devuelve un nuevo estado. El `default` devuelve el estado sin cambios.

Buena práctica que mencionó el profe: el reducer debería vivir en **su propio archivo** (una carpeta `reducers/`), separado del código del contexto/provider.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es `useReducer` y en qué se diferencia de `useState`?**
>
> **R:** `useReducer` es un hook para manejar **estados complejos** (por ejemplo, un formulario con muchos campos) de forma más ordenada que con `useState`. Se basa en un **reducer**: una función que recibe el estado actual y una **acción**, y devuelve un **nuevo estado** (es la idea del `reduce`/`fold` funcional). Devuelve un array `[state, dispatch]`: `state` es el estado actual y `dispatch` es la función que lanza acciones. Para cambiar el estado se **despacha una acción** (un objeto con un `type` y opcionalmente un `payload`), y el reducer, con un `switch` sobre el `type`, decide el nuevo estado. La diferencia con `useState`: `useState` es para estados simples; `useReducer` centraliza la lógica de actualización de un estado complejo en un solo lugar (el reducer). Antes, este rol lo cumplía la librería externa **Redux**; hoy se hace nativo con `useReducer`, generalmente combinado con Context.

---

## 6. Los hooks secundarios

Estos el profe los pasó más rápido. *"No los van a usar casi nunca, pero está bueno saber que existen."* No necesitás dominarlos para el TP, pero conocer qué hace cada uno suma para el parcial.

### 6.1 useRef 🟡

`useRef` es **parecido a una variable/constante, pero con dos particularidades**:

1. **Persiste entre renders.** Una constante normal se reinicia en cada re-render; un `ref` mantiene su valor.
2. **Al actualizarlo, NO dispara un re-render.** A diferencia del state (que sí re-renderiza al cambiar), modificar un `ref` no provoca render. Por eso se actualiza "al toque", instantáneamente.

Sus dos usos típicos:

- **Acceder a elementos del DOM.** Le ponés una referencia a un componente y podés, por ejemplo, hacer scroll automático hasta él.
- **Guardar un flag instantáneo**, como "¿ya estoy cargando?", que necesitás actualizar al instante sin esperar al próximo render (justo lo que el state no te da, por el gotcha de la sección 2.3).

### 6.2 useMemo 🟡

`useMemo` **memoriza el resultado de un cálculo "pesado"** para no recalcularlo en cada render si sus dependencias no cambiaron.

Ejemplo: traés 5000 médicos y los ordenás por disponibilidad y los filtrás — un cálculo que tarda. Sin `useMemo`, ese cálculo se rehace en **cada** render. Con `useMemo` y un array de dependencias (igual que `useEffect`), el cálculo solo se rehace si cambió una dependencia (ej: si el usuario cambió un filtro). Es una optimización de **performance**: no es obligatorio, pero te ahorra recalcular cosas caras al pedo.

### 6.3 useCallback 🟢

`useCallback` **memoriza una función** para evitar recrearla en cada render si sus dependencias no cambian. (Las funciones, por defecto, se redefinen en cada re-render.)

El profe fue honesto: casi nunca lo vas a necesitar. El único caso que mencionó como medio obligatorio: cuando querés llamar una función externa desde adentro de un `useEffect`, conviene envolverla en `useCallback`.

---

## 7. Custom hooks 🟡

### 7.1 Qué son

No te quedás solo con los hooks que provee React: **podés definir tus propios hooks**. Un custom hook es una función tuya (con la convención `use` + nombre) que encapsula lógica reutilizable usando otros hooks adentro.

Conecta con la idea de patrones de la Parte 1: "cada vez que hago tal cosa, quiero que se haga de tal forma" → lo encapsulás en un hook propio y lo reutilizás.

### 7.2 Ejemplo: un fetch reutilizable + early return

El caso clásico es encapsular un fetch. En vez de repetir el `useEffect` + `fetch` + manejo de `loading`/`error` en cada pantalla, lo metés en un hook:

```jsx
// useObtenerInformacion.js — mi hook propio
function useObtenerInformacion(url) {
  const [data, setData] = useState(null);      // arranca null: todavía no hay datos
  const [loading, setLoading] = useState(true); // arranca true: al llamar, siempre cargando
  const [error, setError] = useState(null);     // arranca null: todavía no hay error

  useEffect(() => {
    fetch(url)
      .then((response) => response.json())
      .then((data) => {
        setData(data);
        setLoading(false);
      })
      .catch((error) => {
        setError(error);
        setLoading(false);
      });
  }, [url]);   // depende de la url: si cambia, re-fetchea

  return { data, loading, error };   // devuelve los tres estados
}
```

```jsx
// Cómo se usa, con el patrón "early return"
function InfoUsuario({ idUsuario }) {
  const { data, loading, error } =
    useObtenerInformacion('https://api.com/usuario/' + idUsuario);

  if (loading) return <p>Cargando usuarios...</p>;   // si carga, corto acá
  if (error)   return <p>Error al obtener los usuarios</p>; // si hay error, corto acá

  return (                                            // si llegué hasta acá, hay data
    <div>
      <p>Información del usuario:</p>
      <p>{data}</p>
    </div>
  );
}
```

El **early return** (retorno temprano) es el patrón: antes de intentar mostrar los datos, chequeás los casos especiales (cargando, error) y cortás ahí mismo con un `return`. Si pasaste esos dos `if`, es porque hay datos.

> *Detalle de precisión para que no te confunda: en el ejemplo, `<p>{data}</p>` muestra `data` directo. Si `data` es un objeto (lo habitual en una respuesta de API), eso rompería en React — habría que mostrar una propiedad concreta (`data.nombre`) o convertirlo. Es una simplificación del ejemplo de clase, no algo a copiar tal cual.*

### 7.3 Para el TP no hacen falta

El profe lo dijo claro: **en el TP no vas a necesitar custom hooks.** Está bueno saber que existen (y entender el ejemplo), pero no es contenido que tengas que aplicar obligatoriamente. Por eso queda como 🟡.

---

## Checkpoint Parte 3

Antes de pasar a la Parte 4 (los ejemplos del repo en código), verificá que podés responder estas sin volver al apunte:

1. ¿Qué es un hook? ¿Cuáles son las dos reglas básicas (con qué empiezan y dónde se pueden usar)?
2. ¿Cómo se accedía al ciclo de vida antes de los hooks?
3. `useState`: ¿qué recibe y qué devuelve? ¿Cómo se llama el segundo elemento por convención?
4. ¿Cómo se cambia el estado? ¿Por qué no podés hacer `count = 24`?
5. ⚠️ Si hacés `setCount(count + 1)` y en la línea siguiente leés `count`, ¿qué valor tiene? ¿Por qué?
6. `useEffect`: ¿qué dos cosas recibe? ¿Para qué se usa típicamente?
7. Explicá los tres casos del array de dependencias: con deps, vacío `[]`, y sin array. ¿Cuándo corre cada uno?
8. ⚠️ ¿Por qué "sin array de dependencias" corre más seguido de lo que sugiere el material? ¿Cuál es la regla práctica?
9. ¿Qué problema resuelve `useContext`? Nombrá los tres pasos para usarlo.
10. ¿Qué es el "Context Hell"? ¿Cuándo conviene NO usar contexto?
11. ¿Qué es un reducer? ¿Qué recibe y qué devuelve? ¿Con qué concepto del paradigma funcional se conecta?
12. ¿Qué devuelve `useReducer`? ¿Qué es el `dispatch`? ¿Qué son `type` y `payload`?
13. ¿En qué se diferencia `useReducer` de `useState`? ¿Qué librería externa cumplía antes este rol?
14. ¿Qué hace `useRef`? ¿Cuáles son sus dos particularidades frente a una variable normal y frente al state?
15. ¿Qué hacen `useMemo` y `useCallback`? ¿Para qué sirve un custom hook? (Bonus: ¿qué es el early return?)

> Las respuestas en formato examen van a estar en `complemento-semana9-teoria.md`, si después pedís el complemento.

---

## Qué viene en la Parte 4

La Parte 4 es la última y baja toda esta teoría a **código real**, recorriendo los cinco ejemplos del repo de la materia como una progresión:

- **Ejemplo 1** — contador con **callbacks** en un componente de clase (y por qué los callbacks se vuelven tediosos).
- **Ejemplo 2** — el mismo contador, ahora funcional con **useState**.
- **Ejemplo 3** — contador + input + validador con **Context + useReducer**.
- **Ejemplo 4** — el anterior + validación (`BotonAvanzar`).
- **Ejemplo 5** — todo lo anterior + **loading/error** con `useEffect` simulando pegadas al back, `Loader` y `ErrorBanner` componentizados.

Cada ejemplo con su código comentado, mostrando qué concepto nuevo agrega. Cierro con el patrón loading/error, las herramientas de debug (consola, network, React DevTools) y cómo todo esto se conecta con la forma en que se toma el parcial.

---

**FIN DEL APUNTE MAESTRO — SEMANA 9 TEORÍA, PARTE 3**
