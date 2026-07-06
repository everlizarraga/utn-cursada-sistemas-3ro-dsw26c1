# Apunte Maestro — Semana 9 Teoría, Parte 1

## UI, Patrones y Arquitecturas de Front

> **Clase 09 — Teoría (martes noche)**
>
> **Sobre esta parte:** Primera de cuatro partes del apunte de teoría de la clase 09. Esta clase fue densa: el profe metió prácticamente todo el núcleo conceptual de React en una sola sentada, planteándola como *repaso + fundamentos teóricos* de lo que ya habías visto en las dos clases prácticas de los sábados. Esta Parte 1 cubre el bloque más teórico y más evaluable: **componentización, patrones de UI, Client vs Server Side Rendering, y las tres arquitecturas de front (MVC, MVVM, Flux)**. Es, en palabras del propio profe, *"la Biblia del parcial"*.
>
> **Qué hay y qué no hay acá:** acá vive todo el armado conceptual previo a tocar React en sí. El modelo mental de React (componente, props vs state, ciclo de vida, Virtual DOM) vive en la **Parte 2**. Los hooks en la **Parte 3**. El recorrido por los ejemplos del repo en código, en la **Parte 4**. Si ya tocaste React por afuera de la facultad, parte de esto te va a sonar conocido — está bien que sea así; lo que importa es alinearse con el lenguaje y los criterios que la cátedra va a usar para evaluar.

---

## Info operativa

- **Encuadre de la clase:** teoría del martes. Es un repaso conceptual de lo que ya se vio en las dos prácticas de los sábados. El profe lo dijo explícitamente: la idea era dar los *fundamentos de por qué hacemos muchas de las cosas que hacemos* en front, porque las prácticas del sábado fueron directo al código.
- **Clase 08:** fue la **entrega 2 del TP**, no hubo clase. Por eso en la numeración de los apuntes hay un salto (no existe `semana8-teoria`).
- **Desfasaje:** la clase venía corrida por un par de cosas (un feriado y la clase que se cayó por la amenaza de bomba), por eso el profe repite contenido que el sábado ya se había tocado.
- **🔴 Lo que entra al parcial SÍ O SÍ (el profe lo dijo con todas las letras):** las **arquitecturas de front** (MVC / MVVM / Flux) — *"esto tiene que ser la Biblia del parcial, los dos primeros sí o sí"* — y, ya en la Parte 3, **useState** y **useEffect**. Todo esto es teórico, no código.
- **Formato del parcial (confirmado en clase):** es **teórico-práctico, una extensión del TP**. Te dan una consigna práctica — agregar una funcionalidad nueva al estilo del TP (el ejemplo que dio: *"sumá una wishlist / lista de deseos a la página"*) — y tenés que **fundamentarla**: qué componentes agregarías, en qué pantallas, qué hook usarías, si tocás el modelo de la base (colección nueva o existente), qué ruta/controller. Y justificar *por qué esa solución y no otra*. Es exactamente la misma lógica que en Diseño: si aplicás un patrón, tenés que decir por qué ese y no los otros. La idea es que **no haya código** (o mínimo, un bloque solo si hace falta mostrar algo puntual).
- **Parcial:** sábado **27/06/2026** (según planificación de la materia). Esta clase es material directo de parcial.
- **Entrega 3 del TP:** el profe pidió que, además del `_id` (Object ID) que genera Mongo, manejes un **identificador único propio** (un incremental, el mail, lo que quieras que sea único) para referenciar las entidades **desde afuera**. La razón: así se trabaja en empresas. Cuando vas a Mercado Libre, el ID que ves en la URL **no** es el ID interno de la base — es un identificador externo. El `_id` de Mongo lo seguís usando internamente; el ID propio es el que exponés.
- **Sobre la numeración de los archivos:** el material oficial (el PDF resumen y las slides) viene rotulado como *"Clase 10"*, pero el contenido es exactamente esta clase 09 (coincide 1:1 con la transcripción). Es el mismo lío de rótulos por el desfasaje. Lo nombro como **semana 9** para que coincida con cómo llamás vos a la clase.

---

## 0. De dónde venís y dónde te deja esta clase

Venís de varias clases de **backend en capas** en esta misma materia: armaste un Controller → Service → Repository → Domain con Express, Zod y persistencia con Mongoose. Todo eso es **del lado del servidor**. Ahora la materia cruza al otro lado del mostrador: el **frontend**, y puntualmente **React**.

Y traés una ventaja enorme que la cátedra da por sentada: vos ya hiciste **MVC en JavaScript puro** en tus integradores (el Expense Tracker, el Kanban, el Chat App eran todos MVC con Observer). Ya pensaste en componentes, en separar datos de presentación, en estado que cambia y dispara re-renders manuales. También consumiste APIs reales desde el cliente (My Movies DB, API Cat) — eso que hiciste ahí **es Client Side Rendering**, aunque no lo llamaras así. Y del paradigma funcional (que tocaste en async JS y en TypeScript) traés la idea de **inmutabilidad** y de funciones que reciben funciones, que va a ser clave para entender Flux y, más adelante, los hooks.

Así que mucho de esto no es información nueva: es **ponerle el nombre que usa la cátedra** a cosas que ya intuís, y ordenarlas en un mapa. Esa es la función de esta Parte 1: darte el mapa conceptual completo del front antes de que la Parte 2 entre a cómo piensa React puntualmente.

El concepto que atraviesa **toda** la clase es uno solo: **componente**. Arrancamos por ahí.

---

## 1. Componentización 🔴

### 1.1 Qué es un componente

Un **componente** es un bloque de código con una función clara que se puede **reutilizar**. React, particularmente, te *obliga* a pensar en componentes: no construís "una página", construís un árbol de piezas que se ensamblan.

Pensalo como pasar de escribir un párrafo corrido a escribir con LEGO: en vez de una masa de HTML, tenés piezas con forma definida (un botón, un cuadro de búsqueda, un ítem de una lista) que encajás entre sí.

### 1.2 Las tres ventajas de componentizar

Componentizar genera **abstracciones**, y eso te da tres beneficios concretos. Estos tres son nombre y apellido — conviene que los tengas memorizados porque son la respuesta directa a "¿qué ventajas tiene la componentización?":

1. **Legibilidad.** La interfaz se descompone en piezas chicas con responsabilidades claras. Cuando leés el código del componente `Teclado`, ves que adentro hay `Botón`, `Botón`, `Botón`… No necesitás ver *cómo* está hecho un botón para entender que ahí hay un botón. Si querés el detalle, entrás al componente `Botón`. La complejidad queda encapsulada.
2. **Reutilización.** Cada componente se puede usar en distintos escenarios sin reescribirlo. Definís el botón una vez y lo usás 18 veces.
3. **Parametrización.** El componente recibe argumentos que lo adaptan a cada caso. El mismo `Botón` se usa con texto distinto, color distinto, tamaño distinto, o una función distinta a ejecutar.

La parametrización es la que hace que la reutilización valga la pena. Sin parámetros, un componente reutilizable sería siempre idéntico (poco útil). Con parámetros, una sola definición cubre infinitos casos.

### 1.3 El ejemplo de la calculadora

El profe usó una calculadora para ilustrarlo, y conviene que te quede esta imagen porque la va a reusar para explicar la unidireccionalidad (eso está en la Parte 2).

Si tenés que identificar componentes en una calculadora:

```
┌─────────────────────────────────┐
│  Calculadora  (componente raíz) │
│  ┌───────────────────────────┐  │
│  │  Display  ("10 + 25")     │  │  ← un componente
│  ├───────────────────────────┤  │
│  │  Teclado                  │  │  ← un componente que agrupa...
│  │   [7][8][9][DEL]          │  │
│  │   [4][5][6][+]            │  │  ← ...muchos Botón, cada uno
│  │   [1][2][3][-]            │  │     el MISMO componente con
│  │   [.][0][/][x]            │  │     parámetros distintos
│  │   [RESET]    [=]          │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

La pregunta clave que tiró el profe: el botón `=` y el botón `1`, ¿son el mismo botón o componentes distintos? ¿Tenés 18 componentes o **un componente usado 18 veces**?

La respuesta correcta es: **un solo componente `Botón`, invocado 18 veces con parámetros distintos.** A uno le pasás el texto `"1"` y la función "agregar el 1 a la operación"; a otro le pasás el texto `"="` y la función "ejecutar el cálculo completo"; y a cada uno le podés pasar un ancho o un color distinto. Misma definición, comportamiento distinto según los parámetros.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es la componentización y qué ventajas aporta?**
>
> **R:** La componentización es dividir una interfaz en componentes: bloques de código reutilizables con una responsabilidad clara. Aporta tres ventajas: **legibilidad** (la interfaz se descompone en piezas chicas con funciones claras), **reutilización** (cada componente se usa en distintos escenarios sin reescribirlo) y **parametrización** (recibe argumentos que lo adaptan a cada caso, como texto, color, tamaño o la función a ejecutar). Un mismo componente `Botón` se puede invocar muchas veces con parámetros distintos en lugar de definir un botón nuevo cada vez.

---

## 2. Patrones de UI 🟡

### 2.1 Qué es un patrón (y qué NO es)

Un **patrón de UI** es una **solución reutilizable a un problema común** de diseño e interacción en interfaces de usuario.

Acá viene la frase que la cátedra remarcó y que es la trampa de la pregunta:

> **Los patrones NO son código. Son ideas o guías de diseño. Después se *implementan* usando componentes.**

Esa distinción es el corazón del tema. El patrón es el *qué* y el *por qué* ("para mostrar mensajes de éxito o error, usá una notificación que aparece y se va"); el componente es el *cómo* concreto en código (`<Toast type="success" />`). Un patrón puede implementarse con muchos componentes distintos.

La idea de fondo: hay problemas que aparecen una y otra vez en casi todas las interfaces. **No reinventás la rueda cada vez.** Alguien ya pensó cómo resolver "que el usuario inicie sesión" o "que vea una lista larga sin que se le caiga la página", y vos reutilizás esa solución.

Si te suena: es **exactamente la misma idea que los patrones de diseño** que estás viendo en tu entrenamiento de patterns y en Diseño de Sistemas — soluciones probadas a problemas recurrentes. La diferencia es el dominio: allá son problemas de arquitectura de software; acá son problemas de interfaz gráfica.

### 2.2 Ejemplos de patrones

Los que mostró la cátedra (te conviene tener un par en la cabeza para poder dar ejemplos en el parcial):

- **Pantalla de Login.** La cajita con usuario/handle, contraseña, "¿olvidaste tu contraseña?" abajo, y un "registrate" al pie. Entrás a cualquier página y son todas parecidas — porque es un patrón.
- **Formulario de creación de usuario.** Mismo espíritu: una estructura que ya está resuelta.
- **Listado con paginado.** Barra de búsqueda + filtros arriba, y abajo una lista que se reparte en páginas (1, 2, … 8). Muy común. *(Detalle operativo que conecta con tu TP: es buena práctica que la API devuelva en qué página estás y cuántas páginas hay en total, así la UI sabe cuál es la última y no te deja pasar de la página 8 a una página 9 que no existe.)*
- **Toasts / notificaciones.** Esos cartelitos que aparecen arriba cuando algo salió bien (verde, "Success"), algo falló (rojo, "Error"), una advertencia (amarillo, "Warning") o un informativo (azul, "Info"). Algunos se van solos a los 10 segundos; otros el usuario los tiene que cerrar.
- **Modal de confirmación.** La ventanita emergente que aparece encima de todo, pinta el fondo de gris y te pide confirmar algo.
- **Card.** El bloque-tarjeta que agrupa contenido relacionado.
- **Barras de navegación y barras de búsqueda.** Patrones clásicos: la navbar arriba, el buscador en un lugar esperable.

> **Para el parcial, si te preguntan:**
>
> **P: ¿Qué es un patrón de UI? ¿Es lo mismo que un componente?**
>
> **R:** Un patrón de UI es una solución reutilizable a un problema común de diseño e interacción en interfaces de usuario. **No** es lo mismo que un componente: el patrón es una idea o guía de diseño (el *qué* y el *por qué*), no código. El componente es la implementación concreta del patrón en código. Un mismo patrón (por ejemplo, "modal de confirmación" o "listado con paginado") puede implementarse con distintos componentes. Ejemplos de patrones: login, listado con paginado, toasts, modal de confirmación, card.

---

## 3. Client Side Rendering vs Server Side Rendering 🔴

Este tema cae fácil como pregunta de comparación, así que apuntá a tener la tabla y los trade-offs claros.

### 3.1 Primero: ¿qué es "renderizar"?

**Renderizar** es **unir los datos con la vista y mostrárselo al usuario**. Agarrás la estructura visual (el HTML/los componentes) más los datos (la lista de médicos, el nombre del usuario) y producís lo que finalmente aparece en pantalla. La pregunta de CSR vs SSR es: **¿dónde ocurre esa unión, en el servidor o en el navegador del cliente?**

### 3.2 Client Side Rendering (CSR)

En CSR, el servidor te manda inicialmente un sitio **"pelado"**: la estructura básica (HTML, CSS, JavaScript) pero **sin datos**. Una vez que el navegador recibe eso, **el cliente empieza a hacerle pegadas al servidor** para traer los datos a medida que los necesita.

Esto ya lo hiciste: en tu My Movies DB, la página cargaba vacía con un "cargando…", y después tu JavaScript le pegaba a la API de TMDb para traer las películas y recién ahí las dibujaba. Eso es CSR puro.

- **Carga inicial:** más **lenta**. Llegás rápido a una página, pero está vacía; todavía tiene que ir a buscar los datos.
- **Interactividad:** muy **rápida**. Una vez cargado, cuando pasás de la página 1 a la 2 del listado, solo hacés una pegada chica al back y se actualiza **esa partecita**, sin recargar todo.
- **Recursos:** los pone el **dispositivo del usuario** (su navegador hace el trabajo pesado). Eso descarga al servidor, que puede atender más requests.
- **Ideal para:** apps **dinámicas / interactivas**.

### 3.3 Server Side Rendering (SSR)

En SSR, cuando entrás al listado de médicos, el servidor te devuelve la página **ya armada con los médicos adentro**. La unión datos + vista la hizo el servidor.

- **Carga inicial:** más **rápida**. Llega todo de una, ya renderizado.
- **Interactividad:** **requiere recargar**. Si querés ver la página 2 de los médicos, hay que volver a pedir y **recargar la página entera** desde el servidor.
- **Recursos:** los pone la **infraestructura de servidores**.
- **Ideal para:** **contenido SEO / blogs** (sitios donde importa que el contenido llegue ya armado para que los buscadores lo lean, y donde no hay tanta interacción).

### 3.4 Tabla comparativa

|  | **Client-side (CSR)** | **Server-side (SSR)** |
|---|---|---|
| **Dónde se genera la UI** | Navegador | Servidor |
| **Carga inicial** | Más lenta | Más rápida |
| **Interactividad** | Muy rápida | Requiere cargar |
| **Más recursos necesarios** | Dispositivo del usuario | Infraestructura de servidores |
| **Ideal para…** | Apps dinámicas / interactivas | Contenido SEO / blogs |

### 3.5 La realidad: no es uno o el otro

El profe hizo una aclaración honesta que vale oro, porque dijo que cuando él aprendió esto se llevó la idea equivocada de que "ahora todo es del lado del cliente y SSR es viejo". **No es así.** Hoy se trabaja **mixto**: el dato principal de la página se carga del lado del servidor (te viene ya armado y rápido), y las pegadas secundarias se resuelven del lado del cliente (interactividad). Las dos cosas conviven y trabajan en paralelo. No hay un "ganador" — cada estrategia sirve para cosas distintas.

> **Para el parcial, si te preguntan:**
>
> **P: Diferenciá Client Side Rendering de Server Side Rendering.**
>
> **R:** Renderizar es unir los datos con la vista y mostrarlos al usuario. En **CSR** esa unión ocurre en el **navegador**: el servidor manda un sitio básico sin datos y el cliente le pega al servidor para traerlos a medida que los necesita. La carga inicial es más lenta pero la interactividad es muy rápida (solo se actualiza la parte que cambia), y el procesamiento corre en el dispositivo del usuario; es ideal para apps dinámicas. En **SSR** la unión ocurre en el **servidor**: la página llega ya armada con los datos. La carga inicial es más rápida pero cada cambio requiere recargar; consume infraestructura de servidor y es ideal para contenido SEO o blogs. En la práctica hoy se usa un modelo **mixto**: el contenido principal por servidor y las interacciones secundarias por cliente.

---

## 4. Arquitecturas de Front 🔴

Este es **el** bloque del parcial. El profe fue tajante: *"esto tiene que ser la Biblia del parcial, los dos primeros sí o sí"*. Las tres arquitecturas son MVC, MVVM y Flux. Lo que se pide son **definiciones**, no código.

### 4.0 ⚠️ Aclaración crítica antes de arrancar

El profe lo subrayó y conviene que lo tengas clarísimo para no meter la pata: **estas son arquitecturas de FRONT, y no son lo mismo que la arquitectura en capas del backend** que vos ya hiciste (Controller → Service → Repository).

Sí, una de ellas se llama MVC y tiene un "Controller". **No lo mapees** con el controller de tu backend. Son dos cosas distintas que viven en contextos distintos:

- El **Controller del backend** (el de Express que vos hiciste) recibe requests HTTP, valida, y delega en el Service.
- El **Controller de MVC como arquitectura de front** es el intermediario entre la vista y el modelo dentro de la aplicación cliente.

Mismo nombre, otro contexto. Toda esta sección es sobre el segundo.

### 4.1 MVC (Model - View - Controller)

Esto ya lo aplicaste en tus integradores de JavaScript (Expense Tracker, Kanban), así que el concepto te es familiar. Las tres piezas:

- **Model:** contiene los **datos y la lógica de negocio**. Es el que sabe del dominio y (si hace falta) habla con la base de datos.
- **View:** **muestra los datos** al usuario y gestiona la interfaz visual. Renderiza.
- **Controller:** el **intermediario** entre el usuario y el sistema. Recibe las entradas del usuario, actualiza el modelo y decide qué vista mostrar.

El flujo típico (hay autores que lo dibujan distinto — algunos hacen que el usuario le pegue directo al controller, otros a la vista; la cátedra usó esta versión):

```
   ① Request          ② Contacts
Usuario ──────► Controller ──────► Model ──► Database
   ▲                  │              │
   │                  │ ④ Delivers   │ ③ Returns
   │ ⑤ Shows          ▼              │
   └────────────── View ◄────────────┘
```

1. El usuario hace una **request** (vía la vista) que llega al **Controller**.
2. El Controller contacta al **Model**.
3. El Model procesa todo (lógica, base de datos) y **devuelve** los datos al Controller.
4. El Controller decide **qué vista** mostrar, le prepara los datos y se la **entrega** a la View.
5. La View **renderiza** y se lo muestra al usuario.

**Problema en el frontend moderno:** MVC se vuelve **difícil de escalar** en interfaces muy dinámicas, con muchos eventos y estados complejos. Por eso aparecieron las otras dos arquitecturas.

### 4.2 MVVM (Model - View - ViewModel)

Es como MVC, pero se reemplaza el **Controller** por un **ViewModel**. Model y View cumplen el mismo rol que antes. La novedad está en el ViewModel:

- **ViewModel:** una capa intermedia que **"expone" los datos listos para que los use la vista**, mediante **binding** (vinculación automática entre datos y vista).

La palabra clave es **binding bidireccional**. Mientras que en MVC el controller estaba desacoplado (vos le pedías y él respondía), el ViewModel está **constantemente sincronizando** los datos de la vista con los del modelo, **en las dos direcciones**:

```
   View  ◄──── Data binding ────►  ViewModel  ◄────►  Model
  (lo que                         (sincroniza        (datos +
   ves)                            las dos vías)       lógica)
```

Imaginá un formulario: escribís tu nombre en un input (eso es la View). Ese dato **automáticamente** se sincroniza con una variable en el ViewModel. Y al revés: si por atrás cambiás la variable nombre en el ViewModel, **la vista se actualiza sola**. Las dos están atadas: lo que ves siempre refleja la variable de atrás, y viceversa, sin que vos escribas el código de sincronización.

**Quién la usa:** **Angular** (y Knockout). Es la marca registrada de Angular: el two-way data binding. Angular por atrás chequea n veces si cambió alguno de los dos lados y, cuando detecta un cambio, propaga la actualización al otro lado.

### 4.3 Flux

Flux fue **propuesto por Facebook para React** (de hecho, React nace sobre las ideas de Flux). Lo que la define, y lo opuesto a MVVM, es el **flujo unidireccional**: los datos circulan en **una sola dirección**, evitando ciclos y dependencias ocultas.

Se piensa en cuatro capas:

```
        ┌──────────────────────────────────────┐
        │                                       │
        ▼                                       │
   ┌─────────┐    ┌────────────┐   ┌─────────┐   ┌──────────────┐
   │ Action  │──► │ Dispatcher │──►│  Store  │──►│ View (React) │
   └─────────┘    └────────────┘   └─────────┘   └──────────────┘
   describe       recibe y         guarda y       muestra y
   qué ocurrió    distribuye       actualiza      re-renderiza
                  la acción        el estado
        ▲                                          │
        └──────────────────────────────────────────┘
         (desde la vista se generan nuevas Actions)
```

- **Action:** describe un evento. Por ejemplo: "agregar producto al carrito".
- **Dispatcher:** recibe y **distribuye** la acción.
- **Store:** **guarda y actualiza el estado** (por ejemplo, el carrito actualizado).
- **View (React):** se actualiza al recibir los datos del Store, **re-renderiza** (ej: "Notebook Lenovo: 1") y, desde la interacción del usuario, genera **nuevas Actions** — cerrando el círculo.

La clave conceptual: **la única forma de actualizar la vista es cambiando el estado de un componente.** No hay un atajo bidireccional como en MVVM. El dato fluye Action → Dispatcher → Store → View, siempre en esa dirección. Eso hace el sistema más predecible: si la vista cambió, sabés que fue porque cambió el estado, y punto.

*(Conexión con lo que ya sabés: este flujo unidireccional se apoya en la inmutabilidad del paradigma funcional que viste en async JS y TypeScript. Y "Store que recibe una acción y produce un nuevo estado" es, literalmente, la idea del `reduce`/`fold` funcional. Cuando lleguemos a `useReducer` en la Parte 3, vas a ver que es esto mismo en código. Anotalo, porque cierra solo.)*

### 4.4 Tabla comparativa de las tres

| Arquitectura | Capa intermedia | Dirección del flujo | Marca registrada |
|---|---|---|---|
| **MVC** | Controller (intermediario vista↔modelo) | Cíclico/bidireccional según implementación | Clásico; cuesta escalar en UIs muy dinámicas |
| **MVVM** | ViewModel (binding automático) | **Bidireccional** (two-way binding) | **Angular**, Knockout |
| **Flux** | Dispatcher + Store | **Unidireccional** (una sola dirección) | **React** (Facebook) |

> **Para el parcial, si te preguntan:**
>
> **P: Explicá las arquitecturas MVC, MVVM y Flux. ¿Qué las diferencia?**
>
> **R:** Las tres son arquitecturas de frontend que separan responsabilidades de distinta forma.
> **MVC (Model-View-Controller):** el **Model** contiene los datos y la lógica de negocio, la **View** muestra los datos y gestiona la interfaz, y el **Controller** es el intermediario que recibe las entradas del usuario, actualiza el modelo y decide qué vista mostrar. Se vuelve difícil de escalar en interfaces muy dinámicas.
> **MVVM (Model-View-ViewModel):** reemplaza el Controller por un **ViewModel**, una capa intermedia que expone los datos listos para la vista mediante **binding bidireccional** (sincronización automática entre datos y vista en ambas direcciones). Lo usan Angular y Knockout.
> **Flux:** propuesto por Facebook para React. Define un **flujo unidireccional** de datos a través de cuatro capas: **Action** (describe el evento), **Dispatcher** (distribuye la acción), **Store** (guarda y actualiza el estado) y **View** (se actualiza al recibir datos del Store). La diferencia central es la **direccionalidad**: MVVM es bidireccional, Flux es unidireccional, y en Flux la única forma de actualizar la vista es cambiando el estado de un componente.

---

## Checkpoint Parte 1

Antes de pasar a la Parte 2 (que entra al modelo mental de React), verificá que podés responder estas sin volver al apunte:

1. ¿Qué es un componente? ¿Por qué se dice que React te "obliga" a pensar en componentes?
2. Nombrá las tres ventajas de la componentización y explicá cada una en una oración.
3. En la calculadora, ¿el botón `=` y el botón `1` son componentes distintos o el mismo componente? Justificá.
4. ¿Qué es un patrón de UI? ¿Cuál es la diferencia entre un patrón y un componente?
5. Dá tres ejemplos de patrones de UI.
6. ¿Qué significa "renderizar"?
7. En CSR, ¿qué te manda el servidor inicialmente y quién hace el trabajo de traer los datos? ¿Cómo es la carga inicial y cómo es la interactividad?
8. En SSR, ¿dónde se arma la página? ¿Qué pasa cuando querés ver la página 2 de un listado?
9. ¿Para qué tipo de aplicación es ideal cada uno (CSR y SSR)? ¿Cómo se trabaja en la realidad hoy?
10. ⚠️ ¿Por qué el "Controller" de MVC (arquitectura de front) NO es lo mismo que el Controller de tu backend en Express?
11. Definí Model, View y Controller en MVC.
12. ¿Qué reemplaza MVVM respecto de MVC? ¿Qué es el binding bidireccional? ¿Qué framework la usa?
13. ¿Qué define a Flux? Nombrá sus cuatro capas en orden y qué hace cada una.
14. ¿Cuál es la diferencia central entre MVVM y Flux en cuanto a la dirección del flujo de datos?
15. ¿Qué relación hay entre Flux y React?

> Las respuestas en formato examen van a estar en `complemento-semana9-teoria.md`, si después pedís el complemento.

---

## Qué viene en la Parte 2

La Parte 2 baja del panorama de arquitecturas al **modelo mental concreto de React**. Cubre:

- Qué es un componente *en React* (una función que devuelve JSX) y qué es JSX.
- **Props vs State**: datos externos inmutables (padre → hijo) vs estado interno mutable. Es el tema que el profe dijo que "se pone más picante".
- **Unidireccionalidad** y el problema del *prop drilling* (que es justo lo que después resuelve Context).
- **Ciclo de vida** del componente: mount / update / unmount.
- **Reactividad**: por qué cambiar el estado vuelve a renderizar.
- **DOM vs Virtual DOM**: el diffing y por qué React solo actualiza los nodos que cambiaron.

---

**FIN DEL APUNTE MAESTRO — SEMANA 9 TEORÍA, PARTE 1**
