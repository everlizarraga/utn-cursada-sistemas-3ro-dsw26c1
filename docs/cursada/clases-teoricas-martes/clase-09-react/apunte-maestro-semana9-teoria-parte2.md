# Apunte Maestro — Semana 9 Teoría, Parte 2

## React: el modelo mental

> **Clase 09 — Teoría (martes noche)**
>
> **Sobre esta parte:** Segunda de cuatro partes del apunte de teoría de la clase 09. La Parte 1 te dio el panorama de front (componentización, patrones, CSR/SSR y las tres arquitecturas) y cerró con que de **Flux** nace **React**. Esta Parte 2 entra a **cómo piensa React puntualmente**: qué es un componente en React, props vs state, unidireccionalidad y prop drilling, ciclo de vida, reactividad, y DOM vs Virtual DOM. Es el "modelo mental" — el mapa de cómo razona React — que necesitás tener antes de tocar un hook.
>
> **Qué hay y qué no hay acá:** acá vive todo el armado conceptual de React. Los **hooks** uno por uno (useState, useEffect, useContext, useReducer, etc.) van en la **Parte 3**. El recorrido en código por los ejemplos del repo va en la **Parte 4**. En esta parte aparecen fragmentos chicos de código, pero son ilustrativos del concepto, no la implementación completa.

---

## 0. Dónde estamos

En la Parte 1 cerramos con Flux: el flujo unidireccional que Facebook propuso y sobre el cual construyó React. Ahora bajamos eso a tierra. La idea central que vas a ver repetirse en toda esta parte es la consecuencia directa de Flux: **en React, la única forma de cambiar lo que se ve es cambiando el estado**, y los datos viajan en una sola dirección, de arriba hacia abajo.

Todo lo que sigue (props, state, unidireccionalidad, ciclo de vida, reactividad, Virtual DOM) son las piezas de ese modelo. Cuando las tengas las seis, vas a tener el mapa completo de cómo React decide qué dibujar y cuándo.

Una aclaración de método: en esta clase el profe introdujo el **estado** (`useState`) usando ejemplos, antes de formalizar los hooks. Acá hago lo mismo. En esta parte te alcanza con entender **qué es** el estado conceptualmente; el **cómo** de `useState` (que es un hook) lo formalizamos en la Parte 3.

---

## 1. Componente en React 🔴

### 1.1 Una función que devuelve JSX

En la Parte 1 dijimos que un componente es un bloque reutilizable. Ahora la definición precisa, la que cae en el parcial:

> **Un componente en React es una función de JavaScript que recibe datos y devuelve UI en formato JSX.**

No es una función que devuelve un número o un string. Es una función que **devuelve JSX**. Esa es la particularidad. Resumido:

- **Entrada:** props (los datos que recibe).
- **Salida:** JSX renderizado (la UI).
- **Estado interno:** `useState`, etc. (lo veremos enseguida y en la Parte 3).

### 1.2 Qué es JSX

**JSX** es la sintaxis que usa React para escribir la UI: es código que *parece* HTML pero vive dentro de JavaScript. Cuando escribís `<div>` o `<h2>` en un componente, eso es JSX.

Detalle importante que cierra una duda típica: **en React no tenés archivos `.html`**. Todo lo que vos llamarías HTML se escribe como JSX dentro de archivos `.jsx`/`.js`. Pero en el fondo, **todo termina siendo HTML**: cualquier componente que definas, por más que lo armes con otros componentes, en el fondo se resuelve a elementos nativos de HTML (`div`, `h1`, etc.). JSX es la capa con la que vos trabajás; el HTML es lo que el navegador termina viendo.

### 1.3 Ejemplo: un componente que usa otro

```jsx
// App.js — el componente principal
import Saludo from './Saludo';   // importo otro componente

function App() {
  return (
    <div>
      <Saludo />                              {/* uso el componente Saludo */}
      <p>Espero que les guste react :)</p>
    </div>
  );
}

export default App;
```

```jsx
// Saludo.js — otro componente, en su propio archivo
function Saludo() {
  return <h2>¡Hola DDSW!</h2>;   // una función que devuelve JSX
}

export default Saludo;
```

`App` es una función que devuelve JSX. Adentro de ese JSX usa `<Saludo />`, que es otra función que devuelve `<h2>¡Hola DDSW!</h2>`. Es como si en el lugar de `<Saludo />` hubieras escrito directamente ese `<h2>` — porque en el fondo todo termina envolviendo elementos nativos de HTML. El resultado en pantalla: el "¡Hola DDSW!" del `Saludo` y abajo el "Espero que les guste react :)" del `App`.

### 1.4 Convención: los componentes propios van con mayúscula

`<Saludo />` (mayúscula) es un componente que definiste vos. `<div>` (minúscula) es un elemento nativo de HTML. Esa diferencia de mayúscula/minúscula es la que le dice a React "esto es un componente mío" vs "esto es HTML nativo". No es estrictamente obligatorio por sintaxis, pero **se hace siempre así** y es la convención que la cátedra espera.

---

## 2. Props vs State 🔴

Este es el tema que el profe dijo que "se pone más picante", y cae seguro en el parcial. La distinción es la columna vertebral de todo React.

### 2.1 Props (properties)

Las **props** son **datos externos e inmutables que un componente recibe de su componente padre**.

Desmenucemos las tres palabras clave:

- **Externos:** no nacen adentro del componente. Le **llegan desde afuera**, puntualmente desde el **componente padre** (el que lo invoca). En el ejemplo de antes, `App` es el padre de `Saludo`.
- **Inmutables:** el componente hijo **no debe modificar** sus props. En teoría uno *podría* mutarlas, pero es mala práctica — de hecho un linter te lo va a marcar y no te deja commitear. La única forma legítima de que un hijo "modifique" algo del padre es que **el padre le pase una función** como prop, para que el hijo la ejecute (esto lo vas a ver en código en la Parte 4, con los callbacks).
- Las props pueden ser cualquier cosa: un valor (un string, un número), una **función**, o incluso **otro componente entero**.

### 2.2 State (estado)

El **state** es el **estado interno y mutable que pertenece al componente** y puede cambiar durante su ciclo de vida.

- **Interno:** es del componente, no le llega de afuera. El componente lo define y lo maneja.
- **Mutable:** sí se modifica (con su función setter, que veremos con `useState`).
- La particularidad clave: **cada vez que cambia el state, el componente se vuelve a renderizar** para reflejar el nuevo valor. (Esto es la reactividad, sección 5.)

### 2.3 Ejemplo que combina las dos cosas

Este ejemplo es el que usó el profe y deja clarísima la diferencia. Un componente `Saludo` que recibe una prop (`materia`) **y** maneja su propio estado interno (`despedir`):

```jsx
// App.js — el PADRE le pasa la prop "materia"
import Saludo from './Saludo';

function App() {
  return (
    <div>
      <Saludo materia="DDSW" />   {/* materia es una PROP: viene del padre */}
    </div>
  );
}
export default App;
```

```jsx
// Saludo.js — el HIJO
import { useState } from 'react';

function Saludo({ materia }) {                        // recibe la prop materia (inmutable, de afuera)
  const [despedir, setDespedir] = useState(false);   // STATE interno (mutable, propio)

  return (
    <div>
      {/* si despedir es true muestra "Chau DDSW", si no "Hola DDSW" */}
      <h2>{despedir ? `Chau ${materia}` : `Hola ${materia}`}</h2>

      <p>Espero que les guste react :)</p>

      <Checkbox
        checked={despedir}
        onChange={() => setDespedir(!despedir)}   {/* al tildar, cambia el state */}
        text="Despedir"
      />
    </div>
  );
}
```

Leelo así:
- `materia` **llega de afuera** (el padre la fijó en `"DDSW"`). El hijo la usa pero no la cambia → **prop**.
- `despedir` **nace adentro** del `Saludo`, arranca en `false`, y el checkbox lo va alternando con `setDespedir` → **state**.
- Cuando tildás el checkbox, `despedir` cambia, el componente **se re-renderiza**, y el `<h2>` pasa de "Hola DDSW" a "Chau DDSW". Ese re-render automático al cambiar el estado es la esencia de React.

### 2.4 Tabla props vs state

| | **Props** | **State** |
|---|---|---|
| **Origen** | Externo (del componente padre) | Interno (del propio componente) |
| **Mutabilidad** | Inmutables (mala práctica mutarlas) | Mutables (con su setter) |
| **Quién las controla** | El padre | El propio componente |
| **Al cambiar** | Re-renderiza el hijo que las recibe | Re-renderiza el componente que lo tiene |

> **Para el parcial, si te preguntan:**
>
> **P: Diferenciá props de state.**
>
> **R:** Las **props** (properties) son datos externos e inmutables que un componente recibe de su componente padre; el hijo las usa pero no debe modificarlas (la única forma de "modificarlas" es que el padre le pase una función). Pueden ser valores, funciones u otros componentes. El **state** es el estado interno y mutable que pertenece al propio componente y puede cambiar durante su ciclo de vida mediante su función de actualización. La diferencia central: las props vienen de afuera y son inmutables; el state es propio y mutable. En ambos casos, cuando cambian, React re-renderiza el componente para reflejar el nuevo valor.

---

## 3. Unidireccionalidad y prop drilling 🔴

### 3.1 Los datos viajan de padre a hijo

En React, **los datos siempre se pasan desde componentes superiores a componentes inferiores** — de padre a hijo, de arriba hacia abajo. Nunca al revés. Esto es la unidireccionalidad de Flux hecha regla concreta.

Cuando los datos de un componente cambian, se redibuja ese componente y, si es necesario, también sus hijos (porque les bajan props nuevas).

```
        ┌───────────┐
        │ Component │ ◄── State propio
        └─────┬─────┘
         Props│  (los datos bajan)
        ┌─────┴─────┐
        ▼           ▼
  ┌───────────┐ ┌───────────┐
  │ Component │ │ Component │ ◄── cada uno con su State
  └───────────┘ └─────┬─────┘
                 Props│
                      ▼
                ┌───────────┐
                │ Component │
                └───────────┘
```

### 3.2 El problema: el ejemplo de la calculadora

La unidireccionalidad es prolija, pero genera un problema concreto. Volvamos a la calculadora de la Parte 1. Imaginá que la operación en curso (ej: `"10 + 25"`) es un estado: `[operacion, setOperacion]`.

¿Quién necesita ese estado? **Dos componentes**: el `Display` (para mostrar "10 + 25") y los `Botón` del `Teclado` (para ir armando la operación). Pero `Display` y `Teclado` son **hermanos**: están al mismo nivel. Y los datos solo viajan de arriba hacia abajo, nunca de costado entre hermanos.

```
        ┌─────────────┐
        │ Calculadora │ ◄── State: [operacion, setOperacion]
        └──────┬──────┘
         Props │  (la operación baja a los dos)
        ┌──────┴──────┐
        ▼             ▼
   ┌─────────┐   ┌─────────┐
   │ Display │   │ Teclado │
   └─────────┘   └────┬────┘
                 Props│
                      ▼
                 ┌─────────┐
                 │  Botón  │
                 └─────────┘
```

### 3.3 La solución: subir el estado (lifting state up)

Si dos componentes necesitan el mismo dato, ese dato tiene que vivir en un **ancestro común** que se lo pueda bajar a ambos. En la calculadora, ese ancestro es la propia `Calculadora`: ahí vive `operacion`, y desde ahí baja como prop al `Display` y al `Teclado` (y el `Teclado` se la sigue bajando al `Botón`).

### 3.4 El costo: prop drilling

Acá está el dolor. Fijate que el `Teclado` recibe `operacion` **pero no la usa** — solo la recibe para pasársela al `Botón`. Es un mensajero. Con una capa intermedia no es grave, pero imaginá 5 o 10 niveles: tenés que ir **propagando props a través de capas que ni siquiera las necesitan**, solo para que lleguen hasta abajo. Eso se llama **prop drilling** (perforar props hacia abajo) y es engorroso.

Anotá esto, porque es el gancho de la Parte 3: **este es exactamente el problema que viene a resolver `useContext`** — un mecanismo para compartir datos de forma global sin tener que pasarlos prop por prop por cada nivel.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es la unidireccionalidad en React y qué problema genera?**
>
> **R:** La unidireccionalidad significa que los datos siempre viajan desde componentes superiores hacia componentes inferiores (de padre a hijo), nunca al revés ni entre hermanos. Cuando dos componentes hermanos necesitan el mismo dato, hay que **subir el estado** (lifting state up) a un ancestro común que se lo baje a ambos como props. El problema que esto genera es el **prop drilling**: cuando el dato tiene que llegar a un componente profundo, hay que propagarlo como prop a través de capas intermedias que no lo usan, solo para que llegue al fondo. Esto se vuelve engorroso en árboles grandes, y es lo que resuelve `useContext`.

---

## 4. Ciclo de vida del componente 🔴

### 4.1 Los tres momentos: Mount, Update, Unmount

Todo componente —desde un botoncito hasta una pantalla entera— atraviesa **tres momentos** en su vida:

```
   Mount  ──────►  Update  ──────►  Unmount
  (montaje)     (actualización)   (desmontaje)
```

1. **Mount (montaje):** el componente se **renderiza por primera vez**, aparece en pantalla.
2. **Update (actualización):** el componente se **re-renderiza**. Pasa muchas veces. Se dispara cuando **cambia su state o cambian las props** que recibe.
3. **Unmount (desmontaje):** el componente se **elimina del DOM**, desaparece.

Esto importa para más adelante: los **hooks** (Parte 3) son justamente la forma de "engancharse" a estos momentos sin tener que controlarlos a mano. `useEffect`, por ejemplo, te deja ejecutar código cuando el componente se monta.

### 4.2 🟡 Un matiz que confunde: que no lo veas no significa que se desmontó

El profe insistió con esto porque genera bugs reales. **Que un componente no esté visible NO significa que se haya desmontado.**

El caso clásico es un **modal** (esa ventanita emergente). Si el modal tiene un estado interno tipo "mostrarse: sí/no" y, cuando está en "no", el componente devuelve un `div` vacío (que no dibuja nada), **el componente sigue montado** — simplemente no muestra nada. Sus states siguen vivos.

Consecuencia práctica: imaginá un modal con 3 pasos. Avanzás hasta el paso 3, lo cerrás ("uy, me arrepentí"), y lo volvés a abrir… y aparece directo en el **paso 3**, no en el 1. ¿Por qué? Porque el modal nunca se desmontó: no volvió a montarse desde cero, así que sus states quedaron guardados con el valor que tenían (paso 3). Sépanlo —dijo el profe— porque pasa seguido y te hace pensar que algo está roto cuando en realidad es esperable.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Cuáles son las fases del ciclo de vida de un componente?**
>
> **R:** Son tres: **Mount** (montaje, el componente se renderiza por primera vez), **Update** (actualización, el componente se re-renderiza cuando cambia su state o sus props) y **Unmount** (desmontaje, el componente se elimina del DOM). Un detalle importante: que un componente no esté visible no implica que se haya desmontado; puede estar montado pero sin renderizar nada, conservando su estado interno.

---

## 5. Reactividad 🔴

### 5.1 Qué es

**Reactividad:** *cuando los datos cambian, la interfaz (o la lógica) reacciona automáticamente.* Los cambios en los datos se reflejan solos en los lugares donde esos datos se usan.

La idea pura: si tenés una variable `x` y una función que la usa, en un modelo reactivo, cuando cambia el valor de `x`, la función que lo usaba se vuelve a ejecutar **sola**, sin que vos la llames a mano.

### 5.2 Cómo funciona en React

En React, la reactividad se apoya en **state y props**:

- Si **cambia el state** (con `useState`, `useReducer`, etc.) **o cambian las props** que recibe un componente, React **vuelve a renderizar** ese componente para reflejar el nuevo estado en la UI.

Ejemplo mínimo:

```jsx
const [count, setCount] = useState(0);

return (
  <div>
    <p>Contador: {count}</p>
    <button onClick={() => setCount(count + 1)}>Incrementar</button>
  </div>
);
```

Al hacer click: `setCount` cambia el `count`. React **detecta** que `count` cambió → **vuelve a renderizar** el componente → en pantalla se ve el nuevo valor. Vos no tocaste el DOM en ningún momento.

### 5.3 La clave: declarativo, no imperativo

Esto es lo que diferencia a React de tu forma anterior de trabajar (JS puro), y es buen material de parcial:

- En **JavaScript puro** (no reactivo), trabajás **imperativo**: vos tenés que **actualizar el DOM manualmente** (`document.getElementById(...).textContent = ...`). Le decís al navegador, paso a paso, *cómo* cambiar la pantalla. Esto lo hiciste un montón en tus integradores.
- En **React** trabajás **declarativo**: vos **declarás cómo debe verse la UI en función del estado** (`<p>Contador: {count}</p>`), y React se encarga del resto. No te preocupás por tocar el DOM; describís el resultado y React calcula los cambios.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es la reactividad en React? ¿En qué se diferencia de JavaScript puro?**
>
> **R:** La reactividad es el mecanismo por el cual, cuando cambian los datos, la interfaz reacciona automáticamente. En React, si cambia el state o las props de un componente, React vuelve a renderizarlo para reflejar el nuevo estado en la UI. La diferencia con JavaScript puro es que en JS puro el modelo es **imperativo**: el programador actualiza el DOM manualmente, indicando paso a paso cómo cambiar la pantalla. En React el modelo es **declarativo**: el programador declara cómo debe verse la UI en función del estado, y React decide cómo aplicar los cambios eficientemente (usando el Virtual DOM).

---

## 6. DOM vs Virtual DOM 🔴

El profe dijo que esta es **la característica distintiva de React**. Cae como pregunta directa.

### 6.1 Qué es el DOM

El **DOM (Document Object Model)** es **toda la estructura del documento HTML** que se muestra en pantalla: el árbol completo de elementos (header, divs, párrafos, botones…). Es lo que el navegador lee y dibuja. En JS puro, cuando hacías `document.getElementById(...)`, estabas tocando el DOM directamente.

El problema histórico: cada vez que cambiabas algo del DOM, tenías que tocar esa estructura a mano, y si lo hacías mal o de más, era costoso.

### 6.2 Qué es el Virtual DOM

React le dio una vuelta de tuerca. Mantiene **dos cosas**:

- El **DOM real:** la estructura que el navegador muestra.
- El **Virtual DOM:** una **copia ligera del DOM**, guardada en memoria.

### 6.3 El diffing (la magia)

Cuando ocurre un cambio (por ejemplo, cambia un state), ese cambio **se aplica primero sobre el Virtual DOM**, no sobre el DOM real. Entonces React hace lo siguiente:

```
   Virtual DOM (con el cambio)        DOM real (viejo)
          ●                                  ●
         / \                                / \
        ●   ●          ── compara ──►       ●   ●
       /|   |\                             /|   |\
      ● ●   ● ●                           ● 🔴  ● ●
        │                                   │
        └──────── detecta qué nodo ─────────┘
                  cambió (🔴)
                       │
                       ▼
              actualiza (patch) en el DOM real
              SOLO ese nodo, no toda la página
```

React **compara** el Virtual DOM (con el cambio) contra el DOM real, **detecta qué nodos son distintos**, y **actualiza (patch) en el DOM real únicamente los nodos que cambiaron**. No vuelve a renderizar toda la página — solo lo que efectivamente cambió.

Por eso es eficiente para sitios que cambian constantemente (es decir, la gran mayoría): en vez de redibujar todo, redibuja la mínima porción necesaria.

### 6.4 Por qué puede hacer esto: inmutabilidad funcional

Acá se cierra el hilo que dejamos en la Parte 1. React apoya muchos conceptos en el **paradigma funcional**, puntualmente en la **inmutabilidad**. La idea: si una función la llamás N veces con el **mismo parámetro**, y es inmutable/pura, va a devolver **siempre lo mismo**.

React aprovecha eso: cuando detecta un cambio, dice "estas funciones (componentes) las llamo con los mismos parámetros que antes, así que van a dar lo mismo — no las vuelvo a calcular". Solo recalcula los componentes cuyos datos efectivamente cambiaron. Esa es la base de que el diffing sea barato.

*(Si te suena de async JS y TypeScript: es la misma inmutabilidad que ya manejás. React la usa como motor de optimización.)*

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es el Virtual DOM y por qué es la característica distintiva de React?**
>
> **R:** El **DOM** es toda la estructura del documento HTML que se muestra en pantalla; es lo que el navegador lee y dibuja. El **Virtual DOM** es una copia ligera del DOM que React mantiene en memoria. Cuando ocurre un cambio (por ejemplo, cambia un state), React lo aplica primero sobre el Virtual DOM, luego **compara** el Virtual DOM con el DOM real (*diffing*), detecta qué nodos del árbol cambiaron, y **actualiza (patch) en el DOM real únicamente esos nodos**, sin re-renderizar toda la página. Esto lo hace muy eficiente para sitios que cambian constantemente, y se apoya en la inmutabilidad del paradigma funcional: como una función pura llamada con los mismos parámetros da siempre el mismo resultado, React no recalcula los componentes cuyos datos no cambiaron.

---

## Checkpoint Parte 2

Antes de pasar a la Parte 3 (los hooks), verificá que podés responder estas sin volver al apunte:

1. ¿Qué es un componente en React? ¿Qué tiene de particular lo que devuelve?
2. ¿Qué es JSX? ¿Tenés archivos `.html` en un proyecto React? ¿En qué termina convirtiéndose todo en el fondo?
3. ¿Por qué los componentes propios se escriben con mayúscula inicial?
4. Definí props. ¿De dónde vienen? ¿Por qué se dice que son inmutables? ¿Cómo puede un hijo "modificar" algo del padre?
5. Definí state. ¿Qué pasa cada vez que cambia?
6. En el ejemplo de `Saludo`, ¿cuál es la prop y cuál es el state? Justificá.
7. ¿En qué dirección viajan los datos en React?
8. Con la calculadora: si `Display` y `Teclado` (hermanos) necesitan la misma `operacion`, ¿dónde tiene que vivir ese estado y por qué?
9. ¿Qué es el prop drilling? ¿Qué hook lo viene a resolver?
10. Nombrá las tres fases del ciclo de vida y qué dispara cada una.
11. ⚠️ ¿Por qué que un componente no esté visible no significa que se haya desmontado? Dá el ejemplo del modal de 3 pasos.
12. ¿Qué es la reactividad? ¿En qué se basa en React?
13. Diferenciá el enfoque **declarativo** de React del **imperativo** de JS puro.
14. ¿Qué es el DOM? ¿Qué es el Virtual DOM?
15. Explicá el diffing: ¿qué compara React y qué actualiza? ¿Por qué la inmutabilidad funcional le permite optimizar?

> Las respuestas en formato examen van a estar en `complemento-semana9-teoria.md`, si después pedís el complemento.

---

## Qué viene en la Parte 3

La Parte 3 entra a los **hooks**, el bloque más grande de la clase y el que el profe más enfatizó (useState y useEffect entran al parcial sí o sí). Cubre:

- Qué es un hook, por qué todos arrancan con `use`, y por qué solo funcionan en componentes funcionales.
- **useState** y **useEffect** (con el array de dependencias) en detalle, incluyendo los dos matices de precisión que ya te marqué (el `set` que no actualiza al instante, y el `useEffect` sin array).
- **useContext** (la solución al prop drilling) y el "Context Hell".
- **useReducer** para estados complejos — donde se va a cerrar el hilo de Flux/`reduce` que venimos arrastrando.
- Los secundarios: **useRef, useCallback, useMemo**.
- **Custom hooks**: armar tu propio hook reutilizable.

---

**FIN DEL APUNTE MAESTRO — SEMANA 9 TEORÍA, PARTE 2**
