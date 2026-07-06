# Apunte Maestro — Semana 9 Teoría, Parte 4

## Los ejemplos del repo, en código

> **Clase 09 — Teoría (martes noche)**
>
> **Sobre esta parte:** Cuarta y última parte del apunte de teoría de la clase 09. Las Partes 1, 2 y 3 fueron teoría. Esta baja **todo** eso a código, recorriendo los **cinco ejemplos del repo de la materia** como una progresión: cada uno agrega un concepto nuevo sobre el anterior. Cierra con las **herramientas de debugging** y con **cómo todo esto se conecta con el parcial**.
>
> **Qué hay y qué no hay acá:** acá está el código real de los ejemplos (extraído del repo, comentado, para que no tengas que abrir nada). No repito la teoría de cada hook —eso está en la Parte 3—; acá mostrás *cómo se ve en acción*. Son **React 19**; si querés levantarlos vos, es `npm install && npm start` en cada carpeta.

---

## 0. Cómo leer esta parte: la progresión

Los cinco ejemplos no son cinco cosas distintas. Son **el mismo problema (un contador) resuelto de formas cada vez más completas**, y después un salto a un caso realista (loading/error). Cada uno agrega exactamente una cosa nueva:

```
Ejemplo 1  →  contador con CALLBACKS (componente de CLASE)        [el "antes"]
Ejemplo 2  →  el mismo, pero FUNCIONAL con useState               [+ hooks]
Ejemplo 3  →  contador + input + validador con CONTEXT + useReducer [+ estado compartido]
Ejemplo 4  →  lo anterior + VALIDACIÓN (puedeAvanzar)              [+ lógica en el reducer]
Ejemplo 5  →  lo anterior + LOADING/ERROR con useEffect + Promise.all [+ caso realista]
```

La gracia de verlos así es que **ves crecer la complejidad paso a paso**, que es justo cómo conviene estudiarlos. Vamos.

*(Nota: hay un sexto archivo, `clase-react-main`, que es solo el cascarón vacío de Create React App. No tiene contenido de clase; lo ignorás.)*

---

## 1. Ejemplo 1 — Callbacks en un componente de clase 🟡

### Qué demuestra

El "antes" de los hooks. Es un componente de **clase** (no funcional), y por lo tanto **no puede usar hooks**. El estado se maneja a la vieja usanza y la comunicación hijo → padre se hace con un **callback**.

### El código

```jsx
// App.js — componente de CLASE
import React from 'react';
import Counter from './components/Counter';

class App extends React.Component {
  state = { count: 0 };   // en clase, el estado es una propiedad 'state' (un objeto)

  handleIncrement = () => {
    this.setState({ count: this.state.count + 1 });   // se actualiza con this.setState
  };

  render() {
    return (
      <div>
        <h1 align="center">Ejemplo con callbacks</h1>
        <Counter
          valor={this.state.count}            // le bajo el valor como prop
          onIncrementar={this.handleIncrement} // le bajo una FUNCIÓN como prop (callback)
        />
      </div>
    );
  }
}

export default App;
```

```jsx
// Counter.js — el hijo (funcional)
export default function Counter(props) {
  // props.onIncrementar es la función que me pasó el padre; la guardo en una variable
  const incrementar = () => props.onIncrementar();

  return (
    <div className="card">
      <p className="contador-text">Contador actual: {props.valor}</p>
      <button className="boton" onClick={incrementar}>Sumar</button>
    </div>
  );
}
```

### La lección

Mirá el patrón: el estado (`count`) vive en el padre. El hijo `Counter` recibe **dos props**: `valor` (el dato) y `onIncrementar` (una **función sin aplicar** — un callback). Cuando hacés click, el hijo llama a `props.onIncrementar()`, que ejecuta el `handleIncrement` del padre, que actualiza el estado. Esto conecta directo con la Parte 2: **la única forma de que el hijo "modifique" algo del padre es que el padre le pase una función.**

*(Conexión con paradigmas: pasar `this.handleIncrement` sin los paréntesis es pasar la función **sin ejecutarla** todavía — se ejecuta más adelante, cuando hacen click. `this.handleIncrement !== this.handleIncrement()`. Eso lo manejás de tu entrenamiento de JS.)*

El problema que el ejemplo deja ver: con **un** callback está bien. Pero si el componente necesita hacer varias cosas, le pasás varios callbacks, y se vuelve tedioso y confuso ("¿cómo se llamaba este callback? ¿qué hacía?"). Eso es lo que vienen a mejorar los hooks y, más adelante, el contexto.

---

## 2. Ejemplo 2 — El mismo contador, funcional con useState 🔴

### Qué cambia

Exactamente el mismo contador, pero ahora `App` y `Counter` son **componentes funcionales**, y el estado se maneja con **useState**. Como ahora son funcionales, **sí pueden usar hooks**.

### El código

```jsx
// App.js — ahora FUNCIONAL
import Counter from './components/Counter';

function App() {
  return (
    <div>
      <h1 align="center">Ejemplo con useState</h1>
      <Counter />   {/* ahora Counter no recibe nada: maneja su propio estado */}
    </div>
  );
}

export default App;
```

```jsx
// Counter.js — funcional, con su propio estado
import React, { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);   // estado propio del Counter

  return (
    <div className="card">
      <p className="contador-text">Contador actual: {count}</p>
      <button onClick={() => setCount(count + 1)}>Sumar</button>
    </div>
  );
}
```

### La lección

Compará con el Ejemplo 1. Acá el contador es **responsabilidad del propio `Counter`**: el estado vive adentro, con `useState`, y el botón lo actualiza directo con `setCount`. No hace falta subir el estado al padre ni pasar callbacks. Tiene más sentido: el contador es asunto del `Counter`. Es más corto, más directo, y no hay callbacks dando vueltas.

*(Dato práctico que mostró el profe: si cambiás el código y guardás, la app se recarga sola — no hace falta matar el server. No es como Java que tenés que recompilar y reiniciar.)*

---

## 3. Ejemplo 3 — Context + useReducer 🔴

### Qué cambia

Acá pega el salto grande. Ahora no hay un solo contador aislado: hay **tres componentes que comparten el mismo estado** — un `Counter`, un `InputPersonalizado` (para setear el valor a mano) y un `ValidadorEstado` (que muestra un mensaje según el número). Para que los tres compartan estado sin prop drilling, se usa **Context + useReducer**.

### El contexto (el corazón del ejemplo)

```jsx
// context/ContadorContext.js
import React, { createContext, useReducer } from 'react';

export const ContadorContext = createContext();   // 1) creo el contexto

const initialState = { count: 0 };

// El reducer: (estado, acción) → nuevo estado, según action.type
function reducer(state, action) {
  switch (action.type) {
    case 'incrementar': return { count: state.count + 1 };
    case 'reset':       return { count: 0 };
    case 'set':         return { count: action.payload };  // payload = el número que mandé
    default:            return state;
  }
}

// El Provider: envuelve a los hijos y les da acceso a { state, dispatch }
export function ContadorProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <ContadorContext.Provider value={{ state, dispatch }}>
      {children}   {/* los componentes que envuelva van acá adentro */}
    </ContadorContext.Provider>
  );
}
```

```jsx
// App.js — el Provider envuelve a los tres componentes
import { ContadorProvider } from './context/ContadorContext';
import Counter from './components/Counter';
import InputPersonalizado from './components/InputPersonalizado';
import ValidadorEstado from './components/ValidadorEstado';

function App() {
  return (
    <ContadorProvider>   {/* todo lo de adentro comparte el mismo estado */}
      <div>
        <h1 align="center">Ejemplo con Context</h1>
        <Counter />
        <InputPersonalizado />
        <ValidadorEstado />
      </div>
    </ContadorProvider>
  );
}
```

### Los tres componentes consumidores

```jsx
// Counter.js — lee state y dispatch del contexto
import React, { useContext } from 'react';
import { ContadorContext } from '../context/ContadorContext';

export default function Counter() {
  const { state, dispatch } = useContext(ContadorContext);  // desestructuro el contexto

  return (
    <div className="card">
      <h2>Contador: {state.count}</h2>
      {/* en vez de un setter, DESPACHO una acción */}
      <button onClick={() => dispatch({ type: 'incrementar' })}>Sumar</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Resetear</button>
    </div>
  );
}
```

```jsx
// InputPersonalizado.js — solo necesita dispatch (no el state)
import React, { useContext, useState } from 'react';
import { ContadorContext } from '../context/ContadorContext';

export default function InputPersonalizado() {
  const { dispatch } = useContext(ContadorContext);  // solo me quedo con dispatch
  const [valorInput, setValorInput] = useState('');  // estado LOCAL del input

  const enviarValor = () => {
    const numero = Number(valorInput);                  // casteo a número
    dispatch({ type: 'set', payload: numero });         // despacho 'set' con el número
    setValorInput('');                                  // limpio el input
  };

  return (
    <div className="input-card">
      <input
        type="number"
        value={valorInput}
        onChange={(e) => setValorInput(e.target.value)}  // e.target.value = lo que escribís
        placeholder="Ingresá un número"
      />
      <button onClick={enviarValor}>Establecer</button>
    </div>
  );
}
```

```jsx
// ValidadorEstado.js — solo necesita leer state
import React, { useContext } from 'react';
import { ContadorContext } from '../context/ContadorContext';

export default function ValidadorEstado() {
  const { state } = useContext(ContadorContext);  // solo me quedo con state
  const mensaje =
    state.count > 100      ? "El número es muy alto!" :
    state.count % 2 === 0  ? "El número es par" :
                             "El número es impar";

  return <p>{mensaje}</p>;
}
```

### La lección

Tres cosas que cierran la teoría de la Parte 3:

1. **Estado compartido sin prop drilling.** Los tres componentes acceden al mismo `state`/`dispatch` vía `useContext`, sin que `App` les pase props uno por uno. Cada uno toma **solo lo que necesita** del contexto: `Counter` toma `state` y `dispatch`, `InputPersonalizado` solo `dispatch`, `ValidadorEstado` solo `state`. Eso lo hacés con desestructuración.
2. **No se setea, se despacha.** En vez de un `setCount`, los componentes hacen `dispatch({ type: '...' })`. El reducer decide el nuevo estado. Es el flujo unidireccional de Flux en código: acción → reducer → nuevo estado → re-render.
3. **`onChange` con `e.target.value`.** El input tiene la prop `onChange`, que se dispara con cada carácter que escribís. El `e` es el evento; `e.target.value` es el valor actual del input. Esto es igual para todos los `<input>` de HTML.

*(Detalle de buenas prácticas: acá el reducer está dentro de `ContadorContext.js`. Lo ideal —dijo el profe— sería que viviera en su propio archivo, en una carpeta `reducers/`.)*

---

## 4. Ejemplo 4 — Lo anterior + validación 🟡

### Qué agrega

Suma un cuarto componente, `BotonAvanzar`, que solo se habilita si el estado cumple una condición. Para eso, el estado deja de ser solo `{ count }` y pasa a tener también `puedeAvanzar`. Y acá aparece algo importante: como el estado ahora tiene **varios campos**, el reducer tiene que usar **spread (`...state`)** para no pisar los otros campos al actualizar uno.

```jsx
// La función de validación: par y menor que 100
function validar(count) {
  return count % 2 === 0 && count < 100;
}

// El reducer ahora copia el estado anterior (...state) y pisa solo lo que cambia
function reducer(state, action) {
  switch (action.type) {
    case 'incrementar':
      return {
        ...state,                              // copio todo lo anterior
        count: state.count + 1,                // piso count
        puedeAvanzar: validar(state.count + 1),// recalculo puedeAvanzar
      };
    // reset y set hacen lo mismo con su valor...
    default:
      return state;
  }
}
```

```jsx
// BotonAvanzar.js — se deshabilita si no se puede avanzar
export default function BotonAvanzar() {
  const { state } = useContext(ContadorContext);
  return (
    <button
      disabled={!state.puedeAvanzar}          // deshabilitado si puedeAvanzar es false
      onClick={() => alert('Avanzando...')}
    >
      Avanzar
    </button>
  );
}
```

### La lección

Acá se ve **por qué** `useReducer` brilla con estado complejo (lo que dijimos en la Parte 3): cuando el estado tiene varios campos, cada acción tiene que devolver un **nuevo objeto completo**, copiando lo anterior con `...state` y pisando solo lo que cambia. El reducer centraliza toda esa lógica en un solo lugar, en vez de tener funciones sueltas por todos lados.

*(Detalle honesto que marcó el profe: ese `onClick={() => alert('Avanzando...')}` está feo —un `alert` le saca el foco a todo y es horrible para el usuario—. Lo dejó así solo para el ejemplo; lo ideal es una notificación componentizada, no un alert.)*

---

## 5. Ejemplo 5 — Lo anterior + loading/error 🔴

### Qué agrega

Este es el ejemplo más completo y el más cercano a un caso real. Suma el manejo de **carga y error** simulando que la página, al abrirse, tiene que hacer **dos pegadas al backend** antes de mostrarse. Mientras carga, muestra un `Loader`; si algo falla, un `ErrorBanner`; si todo va bien, muestra los componentes.

### El estado ahora tiene un "status"

El reducer suma un campo `status` (con tres valores posibles) y un `errorMessage`:

```jsx
// Los tres estados posibles de la página
export const PageStatus = Object.freeze({
  LOADING: 'LOADING',
  IN_PROGRESS: 'IN_PROGRESS',
  ERROR: 'ERROR',
});

const initialState = {
  count: 0,
  puedeAvanzar: false,
  status: PageStatus.LOADING,   // arranca cargando
  errorMessage: null,
};

// nuevas acciones en el reducer:
//   'setFormStatus' → cambia el status (a LOADING o IN_PROGRESS)
//   'status:error'  → pone status ERROR + guarda el mensaje de error
```

### El componente que orquesta: AppContent

Acá está lo nuevo de verdad. Fijate que `App` se parte en dos: `App` solo provee el contexto, y `AppContent` (que vive **adentro** del Provider) es el que lo consume y hace el `useEffect`:

```jsx
// App.js
export default function App() {
  return (
    <ContadorProvider>
      <AppContent />   {/* AppContent va ADENTRO para poder usar el contexto */}
    </ContadorProvider>
  );
}
```

> ⚠️ **Por qué se parte en dos:** un componente no puede consumir (`useContext`) un contexto que él mismo está proveyendo en el mismo nivel. El consumidor tiene que estar **adentro** del Provider. Por eso `App` solo monta el Provider, y `AppContent` —que sí está adentro— es el que usa `useContext` y `useEffect`. Es un patrón que vas a repetir.

```jsx
// AppContent — hace el fetch inicial y decide qué mostrar
function AppContent() {
  const { state, dispatch } = useContext(ContadorContext);

  useEffect(() => {
    dispatch({ type: 'setFormStatus', payload: PageStatus.LOADING });  // pongo "cargando"

    // simulo DOS pegadas al back en paralelo
    Promise.all([fetchPegada1(), fetchPegada2()])
      .then(([r1, r2]) => {
        if (!r1.ok || !r2.ok) throw new Error('Alguna pegada no respondió OK');
        dispatch({ type: 'setFormStatus', payload: PageStatus.IN_PROGRESS }); // listo
      })
      .catch((e) => {
        dispatch({ type: 'status:error', payload: e.message });  // hubo error
      });
  }, [dispatch]);   // corre al montar el componente

  // según el status, muestro una cosa u otra (early return / switch)
  switch (state.status) {
    case PageStatus.LOADING:
      return <Loader />;
    case PageStatus.ERROR:
      return <ErrorBanner message={state.errorMessage} onRetry={retry} />;
    case PageStatus.IN_PROGRESS:
      return (
        <>
          <Counter />
          <InputPersonalizado />
          <ValidadorEstado />
          <BotonAvanzar />
        </>
      );
    default:
      return null;
  }
}
```

### La lección

Esto es la síntesis de toda la clase trabajando junta:

- **`useEffect` con `[dispatch]`** dispara el fetch inicial cuando el componente se monta (Parte 3).
- **`Promise.all`** hace las dos pegadas en paralelo (esto ya lo manejás de async JS).
- Según cómo salga, **se despacha** una acción que cambia el `status`, y eso **re-renderiza** mostrando el `Loader`, el `ErrorBanner` o los componentes (reactividad, Parte 2).
- El `Loader` y el `ErrorBanner` son **componentes propios** (componentizados) — ver sección 6.

*(Detalle que el profe mostró en vivo: en el código real hay un `//throw new Error('Fallo la API 1')` comentado dentro de `fetchPegada1`. Si lo descomentás, la pegada "falla" y aparece el `ErrorBanner` con el botón "Reintentar". Era para demostrar el camino de error.)*

---

## 6. El patrón loading/error 🔴

Esto el profe lo subrayó como algo que **vas a aplicar**, no solo teoría. La idea: cuando una pantalla hace una pegada al back, hay tres estados posibles (cargando / error / ok), y conviene tener **componentes dedicados** para los dos primeros:

- **`Loader`** — el "cosito que gira" (spinner) con un "Cargando…". Se reutiliza entre pantallas.
- **`ErrorBanner`** — un banner con el mensaje de error y, opcionalmente, un botón "Reintentar".

**Por qué componentizarlos:** porque el loading y el error **se repiten en casi todas las pantallas** que hacen pegadas. Si los tenés como componentes, los reutilizás en lugar de reescribir el spinner y el banner en cada lado. (Conecta directo con la componentización de la Parte 1: legibilidad + reutilización.)

**Convención de UX importante:** cuando cargás una página, **mostrá el loading aunque la pegada tarde poco.** ¿Por qué? Porque si el usuario tiene mala conexión y la pegada tarda, sin loader ve una **pantalla en blanco** y no sabe si la lista está vacía, si no vino nada, o si se rompió algo. El loader le dice "esperá, está cargando". Mejor un spinner de medio segundo que un blanco confuso.

---

## 7. Herramientas de debugging 🟡

El profe cerró con tres herramientas que te van a servir en el front (y para el TP):

### 7.1 La consola

Se abre con **F12** (o clic derecho → Inspeccionar → Console). Ahí aparecen los mensajes, los errores, si algo no se pudo cargar, si hay un `undefined` donde esperabas un valor. También podés **acceder al DOM** desde ahí. Es tu primer lugar para mirar cuando algo no anda.

### 7.2 La pestaña Network

Cuando hacés una pegada al back (en un `useEffect`, por ejemplo), aparece en **Network**. Ahí ves: si el back **falló** o devolvió **200**, y podés meterte en la **respuesta** para ver el JSON que te devolvió. Sirve un montón para cuando renderizás un componente y aparece vacío: comparás el `response` que vino con cómo lo estás mapeando en el código, y descubrís si estás mapeando mal.

### 7.3 React DevTools

Es una **extensión de Chrome** (la buscás como "React Developer Tools" y la instalás). Te suma un par de pestañas; la importante es **Components**: te muestra el árbol de componentes y, para cada uno, **qué valor tiene su estado en ese momento**. Es la forma de "ver por dentro" tu app en desarrollo.

---

## 8. Cómo se conecta todo esto con el parcial 🔴

Cerramos volviendo al principio. Recordá el formato del parcial (de la info operativa de la Parte 1): es **teórico-práctico, una extensión del TP**. Te van a dar una funcionalidad nueva para agregar (el ejemplo del profe: *"agregá una wishlist / lista de deseos"*) y vas a tener que **fundamentarla**.

Ahora ya tenés las herramientas para responder ese tipo de pregunta. Si te dicen "agregá una lista de favoritos", vas a poder argumentar:

- **Qué componentes** agregarías y en qué pantallas (componentización, Parte 1).
- **Cómo manejarías el estado** de los favoritos: ¿un `useState` local? ¿un `useContext` porque el corazoncito aparece en varias pantallas a la vez (la barra, la card, el detalle)? Justificar por qué. (Partes 2 y 3.)
- **Qué hook** usarías para traer/guardar los favoritos del back (`useEffect` con su pegada).
- Si tocás el **modelo de la base** (¿colección nueva o campo en una existente?), qué **ruta/controller** del back.
- Y, como en Diseño: **por qué esa solución y no otra** (por qué Context y no prop drilling, por qué `useReducer` y no `useState`, etc.).

Esa capacidad de **justificar decisiones** es lo que se evalúa. La teoría de las Partes 1-3 te da el vocabulario; estos ejemplos te dan la intuición de cómo se ve en código. La idea es que en el parcial **no escribas código** (o mínimo), sino que expliques **dónde** y **por qué** meterías cada cosa.

---

## Checkpoint Parte 4

Verificá que podés responder estas sin volver al apunte:

1. En el Ejemplo 1, ¿dónde vive el estado? ¿Qué dos props recibe el `Counter` y qué tipo es cada una?
2. ¿Por qué el componente de clase del Ejemplo 1 no puede usar `useState`?
3. ¿Qué cambia entre el Ejemplo 1 y el 2 respecto de *dónde* vive el estado del contador? ¿Cuál es más limpio y por qué?
4. En el Ejemplo 3, ¿cómo hacen los tres componentes para compartir el mismo estado sin prop drilling?
5. En el Ejemplo 3, en vez de un `setCount`, ¿qué hacen los componentes para cambiar el estado?
6. ¿Por qué `InputPersonalizado` toma solo `dispatch` del contexto y `ValidadorEstado` solo `state`?
7. ¿Qué es `e.target.value` en el `onChange` del input?
8. En el Ejemplo 4, ¿por qué el reducer usa `...state`? ¿Qué pasaría si no lo usara?
9. En el Ejemplo 5, ¿por qué `App` se parte en `App` + `AppContent`? ¿Por qué `AppContent` tiene que estar adentro del Provider?
10. En el Ejemplo 5, ¿qué dispara el fetch inicial? ¿Qué se despacha si las pegadas salen bien y qué si fallan?
11. ¿Por qué conviene componentizar el `Loader` y el `ErrorBanner`?
12. ¿Por qué mostrás un loader aunque la pegada tarde poco?
13. ¿Para qué sirven la consola, la pestaña Network y React DevTools?
14. Si en el parcial te piden agregar una "lista de favoritos", ¿qué cosas tendrías que fundamentar?
15. ¿Por qué la consigna del parcial pide justificar "por qué esta solución y no otra"?

> Las respuestas en formato examen van a estar en `complemento-semana9-teoria.md`, si después pedís el complemento.

---

## Cierre de la clase 09

Con esto cerrás toda la clase 09. El mapa completo, de punta a punta:

- **Parte 1** — el panorama de front: componentización, patrones, CSR/SSR y las tres arquitecturas (MVC/MVVM/Flux). El "por qué" conceptual.
- **Parte 2** — el modelo mental de React: componente/JSX, props vs state, unidireccionalidad, ciclo de vida, reactividad, Virtual DOM.
- **Parte 3** — los hooks: useState, useEffect, useContext, useReducer (+ los secundarios y custom hooks). La herramienta.
- **Parte 4** — todo junto en código, los cinco ejemplos progresivos, debugging y la conexión con el parcial.

Lo que el profe marcó como **sí o sí para el parcial**: las **arquitecturas de front** (Parte 1) y **useState / useEffect** (Parte 3). Si tenés que priorizar el estudio, arrancá por ahí.

**Próximos pasos sugeridos** (cuando quieras, con su comando):
- **Complemento** (`Generar complemento`): junta todas las respuestas de los cuatro checkpoints en formato examen — ideal para autoevaluarte tapando las respuestas.
- **Resumen** (`Generar resumen`): versión condensada de las cuatro partes para repetición espaciada de acá al sábado.
- **Autoevaluación** (`Generar autoevaluación`): preguntas nuevas (no las del checkpoint) para simular el parcial.

---

**FIN DEL APUNTE MAESTRO — SEMANA 9 TEORÍA, PARTE 4**
