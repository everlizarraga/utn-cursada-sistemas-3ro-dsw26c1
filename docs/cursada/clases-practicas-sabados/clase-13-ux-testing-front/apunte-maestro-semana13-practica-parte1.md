# Apunte Maestro — Semana 13 Práctica, Parte 1

## Testing End-to-End del frontend con Cypress

> **Semana 13 — Material asincrónico — Profe de práctica**
>
> **Sobre esta parte:** Primera de dos partes del apunte de la semana. Acá cubrimos **testing end-to-end (E2E)** del frontend con **Cypress**: qué es, por qué recién aparece ahora, cómo se instala y se corre, cómo se seleccionan elementos, el mecanismo de espera automática que lo distingue, y los tres tests que se construyen en el video sobre la app de hoteles (paginado, carrito y popup). La Parte 2 cubre el taller de **Experiencia de Usuario (UX)**.
>
> **Sobre el formato de la clase:** Clase asincrónica, dos grabaciones. Esta primera es un screencast corto y práctico: el profe arma los tests en vivo sobre la app del frontend. No hubo slides; el apunte reconstruye el código mostrado y lo completa con las piezas que el video dio por sabidas.
>
> **Sobre lo que asumo que ya sabés:** La pirámide del testing y los tests unitarios y de integración (Jest, Supertest, mocking) de la **semana 6**. La app de frontend que venís armando en las últimas semanas (el carrusel de hoteles, el paginado, la vista de detalle, el carrito, el popup). Los selectores de CSS (clases, `nth-child`, descendientes). No re-explico nada de eso; lo retomo solo donde haga falta para anclar lo nuevo.

---

## Info operativa

- **Herramienta nueva:** Cypress (framework de testing E2E para frontend). Se instala dentro de la carpeta del **front** (el `client/`), no en el backend.
- **Navegador usado en el video:** Chrome.
- **Para el TP:** el profe lo dijo explícito — **el E2E con Cypress es uno de los requerimientos para cerrar el TP**. Es input directo de la entrega de UI/integración. No es opcional.
- **Dónde quedan los tests:** dentro de `client/cypress/e2e/`, un archivo `.cy.js` por cada test (spec).
- **Dos formas de correrlos:** con interfaz visual (`npx cypress open`) mientras los escribís, y *headless* desde la terminal (`npx cypress run`) para correrlos rápido todos juntos, como en un CI.

---

## 0. 🔴 Por qué E2E recién ahora — recordá la pirámide

En la **semana 6** viste la pirámide del testing y armaste tests unitarios y de integración con Jest. En ese momento los E2E quedaron explícitamente afuera, con una razón: **no existía todavía el frontend**. Ahora que la app tiene pantallas reales, llegó el momento.

Recordá la pirámide, ahora completa:

```
            ╱╲
           ╱E2E╲          ← punta: pocos, caros, lentos. Flujos completos.
          ╱──────╲
         ╱ Integr. ╲      ← medio: varios componentes juntos (Supertest + repo mockeado)
        ╱──────────╲
       ╱  Unitarios  ╲    ← base: muchos, baratos, rápidos. Una clase/método aislado.
      ╱──────────────╲
```

Los **E2E** (end-to-end, "de punta a punta", también llamados **tests de sistema**) prueban **flujos completos de la aplicación tal como los vive un usuario**: abrir el navegador, navegar, hacer clics, escribir, y verificar que la pantalla responda como tiene que responder. No prueban una función aislada — prueban *todo el sistema funcionando junto* (frontend + backend + base de datos).

Dos cosas importantes que dijo el profe sobre quién y cómo:

- En el día a día, **no son tests que el desarrollador escriba todo el tiempo**. Suelen ser terreno de gente especializada en testing — un **QA** (Quality Assurance) o **QC** (Quality Control), también llamado analista de calidad.
- Esa gente puede correr estos tests **de forma manual** (una persona haciendo clic) o **automatizada** (un script que hace los clics). Nosotros vamos a **automatizarlos**, que es lo que ahorra tiempo cuando hay que repetir la prueba mil veces.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué prueba un test end-to-end y en qué se diferencia de un unitario y de uno de integración?*
> El E2E prueba un **flujo completo de la aplicación de punta a punta**, con todo el sistema real funcionando junto (frontend + backend + base), simulando lo que hace un usuario. El unitario prueba **una unidad aislada** (una clase/método) sin levantar nada alrededor. El de integración prueba que **varios componentes se integren** (por ejemplo controller + service + rutas), mockeando lo externo. Por eso el E2E es el más costoso de escribir, mantener y ejecutar, y está en la punta de la pirámide.

---

## 1. 🟡 El gran dolor de cabeza de los E2E: los datos

Antes de tocar código, el concepto que el profe remarcó porque es el que más te va a morder en la práctica.

Un E2E **depende de que la base de datos tenga los datos exactos que tu test espera**. Si vas a probar "al hacer clic en la página 2, el primer hotel que aparece es el *Hotel Ejemplo 6*", necesitás que en la base **realmente** exista ese hotel en esa posición. Si mañana alguien cambia los datos de prueba, tu test empieza a fallar aunque la aplicación funcione perfecto.

En una app grande, con muchas personas tocando y muchos microservicios cambiando datos constantemente, esto se vuelve un bloqueante real: hay que estar manteniendo los tests todo el tiempo. **Por eso los E2E son los tests más caros.** No por escribirlos — por *mantenerlos*.

> **🟢 Vuelta de tuerca (no se vio en clase, pero te va a servir):**
> La solución profesional a esto se llama **seeding**: antes de correr la suite E2E, un script "siembra" la base con un set de datos fijo y conocido (la *fixture*), y la resetea al terminar. Así el test siempre corre contra el mismo estado. En tu TP, mientras la base sea chica, alcanza con tener datos estables; pero tené presente que en un proyecto serio el setup del ambiente es la mitad del trabajo de un E2E.

---

## 2. 🔴 Setup: instalar y abrir Cypress

Cypress se instala **parado en la carpeta del frontend** (donde está el `package.json` del `client`):

```bash
# 1. Instalar Cypress como dependencia de desarrollo
npm install cypress --save-dev

# 2. Abrir la interfaz visual de Cypress
npx cypress open
```

Cuando corrés `npx cypress open` por primera vez:

1. Se abre la **GUI de Cypress**. Elegís **E2E Testing**.
2. Le decís que **sí** a crear los archivos de configuración (te genera `cypress.config.js` y la carpeta `cypress/`).
3. Elegís el navegador: en el video, **Chrome**.
4. Creás un **nuevo spec** (un archivo de test). Cypress te crea un código de ejemplo para arrancar.

Esto te deja una estructura así dentro del `client`:

```
client/
├── cypress/
│   └── e2e/
│       └── paginado.cy.js      ← acá van tus tests
├── cypress.config.js
└── package.json
```

> **🟡 Tip de configuración (mejora sobre lo que se vio):**
> En `cypress.config.js` podés definir una `baseUrl` con la dirección de tu front:
> ```js
> // cypress.config.js
> module.exports = {
>   e2e: {
>     baseUrl: "http://localhost:5173", // el puerto donde corre TU front
>   },
> }
> ```
> Con eso, en los tests escribís `cy.visit("/")` en vez de repetir la URL completa en cada uno. Si el día de mañana cambia el puerto, lo tocás en un solo lugar.

---

## 3. 🔴 Anatomía de un test Cypress

Un test de Cypress se lee casi como una receta en inglés. Tres piezas:

```js
describe("Test del paginado", () => {        // 1. describe: agrupa tests relacionados
  it("cambia de página al clickear", () => {  // 2. it: un caso de prueba concreto

    cy.visit("http://localhost:5173")         // 3. cy.<comando>: las acciones y verificaciones
    cy.get(".paginacion").click()

  })
})
```

- **`describe(nombre, callback)`** agrupa tests, igual que en Jest. El nombre describe *qué* estás probando.
- **`it(nombre, callback)`** (o `test`, son sinónimos) define **un caso individual**. El nombre tiene que leerse como una afirmación de comportamiento: "cambia de página al clickear".
- **`cy`** es el objeto global de Cypress. Todo lo que hacés sobre la página sale de ahí: `cy.visit()`, `cy.get()`, etc.

### 3.1 Seleccionar elementos: los mismos selectores que CSS 🔴

La gran comodidad de Cypress: **para agarrar un elemento de la página, usás exactamente los mismos selectores que usás en CSS**. No hay que aprender una sintaxis nueva.

```js
cy.get(".carrusel-track")                       // por clase
cy.get(".paginacion button:nth-child(2)")       // descendiente + pseudo-selector
cy.get(".hotel-card .hotel-info .hotel-name")   // cadena de descendientes
```

Para descubrir qué clases tiene un elemento, en el video el profe hace lo de siempre: **clic derecho → Inspeccionar** sobre el elemento en el navegador, y mira las clases que tiene en el HTML.

### 3.2 Verificar: `.should(...)` 🔴

Después de seleccionar, encadenás una **aserción** con `.should()`. Las más usadas en el video:

| Aserción | Qué verifica |
|---|---|
| `.should("have.length", 5)` | Que haya exactamente 5 elementos |
| `.should("contain", "6")` | Que el texto **contenga** "6" |
| `.should("have.text", "Hotel Ejemplo 1")` | Que el texto sea **exactamente** ese |
| `.should("be.visible")` | Que el elemento sea visible en pantalla |
| `.should("not.exist")` | Que el elemento **no esté** en el DOM |

Y para **interactuar**, el comando estrella es `.click()`.

---

## 4. 🔴 El superpoder de Cypress: la espera automática (retry-ability)

Este es el concepto que más te conviene entender bien, porque explica comportamientos que si no, te van a confundir.

Cuando hacés `cy.get(".carrusel-track").children().should("have.length", 5)`, Cypress **no chequea una sola vez y se rinde**. Reintenta el comando + la aserción una y otra vez, durante un tiempo prudencial (por defecto **4 segundos**), hasta que se cumpla o se agote ese tiempo.

¿Por qué importa? Porque tu frontend es **dinámico**: los hoteles que muestra el carrusel **dependen de lo que devuelva el backend**, y el backend a veces tarda. Si Cypress chequeara instantáneamente, fallaría siempre que el backend demore un milisegundo de más. La espera automática absorbe ese delay.

Esto se ve clarísimo en el video: cuando el profe pone a propósito `have.length`, **6** (un valor que nunca se va a cumplir, porque hay 5 elementos), Cypress **no falla al instante** — se queda esperando un rato a ver si aparece el sexto elemento, y recién cuando se vence el tiempo, declara el fallo.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué en un test E2E no hace falta poner `sleep` o esperas manuales antes de verificar algo?*
> Porque Cypress tiene **retry-ability**: reintenta automáticamente cada comando y su aserción hasta que se cumplan o expire un timeout. Como el contenido del frontend depende de respuestas asincrónicas del backend que pueden demorar, esta espera automática evita los falsos negativos sin necesidad de pausas fijas codeadas a mano.

---

## 5. 🔴 Test 1 — El paginado del carrusel

Objetivo: verificar que **al hacer clic en la página 2, el carrusel cambia y muestra el sexto hotel como primer elemento**.

> **Nota sobre las clases:** todos los selectores de abajo (`.carrusel-track`, `.paginacion`, etc.) son los del ejemplo del video. En tu TP vas a usar **las clases reales de tu propio HTML** — inspeccioná tu app y reemplazá.

```js
describe("Test del paginado", () => {
  it("al pasar a la página 2, muestra el hotel 6 como primero", () => {

    // 1. Visitar la home de nuestra app (no la página de ejemplo de Cypress)
    cy.visit("http://localhost:5173")

    // 2. Verificar que el carrusel arranca con 5 hoteles
    cy.get(".carrusel-track")
      .children()                      // los hijos directos = las cards de hotel
      .should("have.length", 5)        // tienen que ser exactamente 5

    // 3. Clickear el segundo botón del paginado
    //    nth-child(2) = el 2do botón dentro del contenedor .paginacion
    cy.get(".paginacion button:nth-child(2)").click()

    // 4. Verificar que el primer hotel ahora es el "ejemplo 6"
    //    Bajamos: primera card → su info → el nombre
    cy.get(".carrusel-track .hotel-card:nth-child(1) .hotel-info .hotel-name")
      .should("contain", "6")
  })
})
```

Tres detalles que vale la pena fijar:

- **`.children()`** agarra los hijos directos del elemento. Sobre el `.carrusel-track`, sus hijos son las 5 cards de hotel — por eso `have.length` da 5.
- **`:nth-child(2)`** selecciona el segundo botón dentro del paginado. Para el primer hotel después del cambio de página, usamos **`:nth-child(1)`** sobre las cards. (En el video el profe primero se equivoca y pone `nth-child(2)`, agarra el hotel 7 en vez del 6, y lo corrige — buena muestra de que el test te avisa cuando seleccionás mal.)
- Apenas guardás el archivo, **Cypress vuelve a correr el test solo**. No hace falta nada más: editás, guardás, mirás el resultado.

### 5.1 🟡 Correr sin interfaz: modo headless

Cuando ya tenés los tests escritos y solo querés correrlos todos rápido (por ejemplo, antes de un commit o en un CI de GitHub), usás el modo **headless** — sin abrir la ventana de Chrome:

```bash
npx cypress run
```

Corre todos los specs de corrido, como si fueran tests unitarios, y te tira el resultado en la terminal.

---

## 6. 🔴 Test 2 — El carrito (flujo con más interacción)

Objetivo: entrar al detalle de un hotel, sumar noches, reservar, y verificar que en el carrito aparezca **ese hotel con la cantidad de noches correcta**. Es un flujo más largo: encadena varios clics.

```js
describe("Test del carrito", () => {
  it("agrega un hotel con la cantidad de noches correcta", () => {

    cy.visit("http://localhost:5173")

    // 1. Entrar al detalle del primer hotel (botón "ver detalles")
    cy.get(".hotel-card .ver-detalles a").click()

    // 2. Ya en el detalle: aumentar 2 noches
    //    El botón de aumentar es el 3er botón dentro del contenedor de reservar
    cy.get(".reservar-container div button:nth-child(3)").click()
    cy.get(".reservar-container div button:nth-child(3)").click()
    //    (se clickea 2 veces → quedan 3 noches en total)

    // 3. Reservar (manda al carrito)
    cy.get(".reservar-container .reservar").click()

    // 4. Abrir el carrito
    cy.get(".cart").click()

    // 5. Verificar el nombre del hotel en el carrito
    cy.get(".card-list .card-item:nth-child(1) .info .card-item-title")
      .should("have.text", "Hotel Ejemplo 1")

    // 6. Verificar que la cantidad de noches sea 3
    cy.get(".card-list .card-item:nth-child(1) .info .card-item-quantity")
      .should("have.text", "3")
  })
})
```

Un punto que el profe remarcó al pasar y que conviene grabarse:

> **Un test es efectivo cuando falla.** El objetivo del testing es **encontrar errores**. Si en el paso 6 sumás un clic de más y el test que esperaba "3" pasa a fallar porque hay "4", eso es el test haciendo su trabajo: te está avisando que la cantidad no coincide. Un test que nunca falla no te está protegiendo de nada.

### 6.1 ⚠️ Nota práctica: cuando la librería de componentes "ensucia" los selectores

En el video se complica seleccionar el botón de sumar noches porque **las clases que mete la librería de componentes** estropean los selectores. La salida ahí fue bajar por estructura (`div > tercer botón`), pero eso es frágil: si cambia el orden de los botones, el test se rompe.

> **🟡 La forma profesional (recomendación de la propia doc de Cypress):**
> En vez de depender de clases de CSS (que existen para *estilar*, no para testear, y cambian seguido), agregá en tu HTML un atributo dedicado al test, `data-cy`:
> ```html
> <button data-cy="aumentar-noches">+</button>
> ```
> ```js
> cy.get('[data-cy="aumentar-noches"]').click()
> ```
> Así el selector no depende de cómo se ve el elemento ni de su posición, solo de una etiqueta que pusiste a propósito para testear. Para el TP, si podés, usá `data-cy` en los elementos que vayas a testear: te ahorra mantenimiento.

---

## 7. 🟡 Test 3 — El popup después de 30 segundos

Objetivo: verificar que un popup aparece tras cierta condición (en este caso, que pasen **30 segundos**) y que al cerrarlo, desaparece del DOM.

```js
describe("Test del popup", () => {
  it("muestra el popup después de 30 segundos y lo cierra", () => {

    cy.visit("http://localhost:5173")

    // 1. Esperar 30 segundos (30001 ms) y verificar que el popup es visible
    cy.wait(30001)
    cy.get(".popup-contenido").should("be.visible")

    // 2. Cerrar el popup (su único botón) y verificar que ya no existe
    cy.get(".popup-contenido button").click()
    cy.get(".popup-contenido").should("not.exist")
  })
})
```

Diferencia clave entre `be.visible` y `not.exist`:

- **`be.visible`** = el elemento **está en el DOM y se ve** en pantalla.
- **`not.exist`** = el elemento **ya no está en el DOM** en absoluto (no es que esté oculto, es que desapareció).

> **🟡 Sobre `cy.wait(30001)` con un tiempo fijo:**
> El profe mismo aclaró que lo de los 30 segundos es "medio forzado". Esperar un tiempo fijo y exacto es, en general, una **mala práctica** en testing (se llama *hard-coded wait*): es lento y frágil. Sirve acá para ilustrar, pero en un caso real preferirías que el popup se dispare por un evento y dejar que la retry-ability de Cypress lo espere sola, o controlar el tiempo del navegador con `cy.clock()`/`cy.tick()`. Para el TP, si tenés algo basado en tiempo, sabé que esto existe.

La moraleja que cierra el video con este test: **los E2E ya no son rápidos como los unitarios**. Dependen de la interacción total del sistema, y esas interacciones llevan su tiempo. Es el costo de probar la cosa real funcionando entera.

---

## 8. Cierre y conexión con el TP

Lo de esta clase es **el último escalón del testing de la materia**: arrancaste con unitarios y de integración en la semana 6 (backend, con Jest), y ahora cerrás con los E2E del frontend (con Cypress). Con esto tenés la pirámide completa.

Para el TP, lo mínimo que tenés que poder mostrar:

- Cypress instalado en el `client/`.
- Algunos specs E2E que cubran **flujos clave** de tu app (no hace falta cubrir todo: pocos y estratégicos, como manda la punta de la pirámide).
- Saber correrlos con interfaz (`npx cypress open`) y headless (`npx cypress run`).

Y dos cosas que el profe dejó como referencia: en la **documentación oficial de Cypress** hay un millón de selectores y aserciones más allá de los que se vieron acá (`.type()` para escribir en inputs, `.should("have.value", ...)`, `.contains()`, etc.); y todo lo de selección se apoya en lo que ya sabés de CSS, así que no hay sintaxis nueva que memorizar — solo el vocabulario de comandos de `cy`.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué conviene tener pocos tests E2E y muchos unitarios?*
> Porque los unitarios son baratos, rápidos y aislados (cubrís muchos casos sin costo), mientras que los E2E son lentos, caros de mantener (dependen del estado real de la base y del ambiente completo) y abarcan flujos enteros. La pirámide pone muchos unitarios en la base y pocos E2E en la punta para maximizar la cobertura minimizando el costo de mantener la suite.

---

**FIN DEL APUNTE MAESTRO — SEMANA 13 PRÁCTICA, PARTE 1**

*La Parte 2 cubre el taller de Experiencia de Usuario (UX).*
