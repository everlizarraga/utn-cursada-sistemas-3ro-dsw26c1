# Apunte Resumen — Semana 13 Práctica

## Testing E2E (Cypress) y Taller de Experiencia de Usuario (UX)

> **Propósito:** repaso de repetición espaciada. Condensa **todos** los puntos de los apuntes maestros (parte 1 — Testing y parte 2 — UX) sin omitir ninguno; la compresión es *dentro* de cada punto. Marcas: 🔴🟡🟢 = importancia | 🎯 = esencial para aplicar (TP/práctica) | 📘 = contexto para parcial. Código en fragmentos completos y comentados.

---

# PARTE 1 — Testing E2E con Cypress

## Info operativa 🎯

- Cypress = framework de testing **E2E para frontend**. Se instala en el `client/`, no en el backend.
- Navegador del video: Chrome.
- **TP: el E2E con Cypress es requisito para cerrar el TP.** No es opcional.
- Tests en `client/cypress/e2e/`, un archivo `.cy.js` por spec.
- Correr: GUI (`npx cypress open`) o headless (`npx cypress run`).

## 0. Por qué E2E ahora — la pirámide 🔴📘

```
        ╱╲
       ╱E2E╲       pocos · caros · lentos · flujo completo
      ╱──────╲
     ╱ Integr.╲    varios componentes (Supertest + repo mockeado)
    ╱──────────╲
   ╱ Unitarios  ╲  muchos · baratos · rápidos · aislados
  ╱──────────────╲
```

- Semana 6: unitarios + integración (Jest). E2E quedó afuera porque no había frontend. Ahora sí lo hay.
- **E2E = "punta a punta" / test de sistema** = flujo completo con todo el sistema real junto (front + back + base), simulando al usuario.
- Normalmente los hace **QA / QC** (analista de calidad), manual o automatizado. Nosotros: automatizado.

> **🎯 Para el parcial, si te preguntan:** *¿Qué prueba un test end-to-end y en qué se diferencia de un unitario y de uno de integración?* El E2E prueba un flujo completo de la aplicación de punta a punta, con todo el sistema real funcionando junto (frontend + backend + base), simulando lo que hace un usuario. El unitario prueba una unidad aislada (una clase/método) sin levantar nada alrededor. El de integración prueba que varios componentes se integren (por ejemplo controller + service + rutas), mockeando lo externo. Por eso el E2E es el más costoso de escribir, mantener y ejecutar, y está en la punta de la pirámide.

## 1. El dolor de los E2E: los datos 🟡📘

- E2E depende de que la base tenga **los datos exactos** que el test espera. Si cambian, el test falla aunque la app ande.
- En apps grandes con muchos tocando → bloqueante real, hay que mantener los tests todo el tiempo. Por eso E2E = los más caros (de **mantener**, no de escribir).
- 🟢 Solución pro: **seeding** — sembrar la base con datos fijos (fixture) antes de la suite y resetear al terminar.

## 2. Setup 🔴🎯

```bash
npm install cypress --save-dev   # devDependency, parado en el client/
npx cypress open                 # abre la GUI
```

Primera vez: **E2E Testing** → sí a crear config (`cypress.config.js` + carpeta `cypress/`) → navegador **Chrome** → crear spec. Quedan en `client/cypress/e2e/*.cy.js`.

- 🟡 Tip: definir `baseUrl` → usás `cy.visit("/")` en vez de la URL completa en cada test:

```js
module.exports = { e2e: { baseUrl: "http://localhost:5173" } }
```

## 3. Anatomía de un test 🔴🎯

```js
describe("Test del paginado", () => {        // agrupa tests relacionados
  it("cambia de página al clickear", () => {  // un caso concreto
    cy.visit("http://localhost:5173")         // cy.<comando> = acciones / verificaciones
    cy.get(".paginacion").click()
  })
})
```

- `describe` agrupa · `it`/`test` = caso individual · `cy` = objeto global de Cypress.
- **3.1 Selectores = los mismos que CSS.** Clase, descendientes, `:nth-child(n)`. Descubrir clases: clic derecho → Inspeccionar.
- **3.2 Aserciones con `.should(...)`:**

| Aserción | Verifica |
|---|---|
| `.should("have.length", 5)` | 5 elementos |
| `.should("contain", "6")` | texto **contiene** "6" |
| `.should("have.text", "...")` | texto **exacto** |
| `.should("be.visible")` | visible en pantalla |
| `.should("not.exist")` | **no** está en el DOM |

Interactuar: `.click()`.

## 4. Espera automática (retry-ability) 🔴📘

- Cypress **reintenta comando + aserción** hasta que pase o expire el timeout (default 4s). No hace falta `sleep`.
- Por qué: el front es dinámico, depende del backend que puede tardar; la espera absorbe el delay.
- Por eso, con un valor imposible (`have.length`, 6 cuando hay 5), Cypress **no falla al instante**: espera y recién después falla.

> **🎯 Para el parcial, si te preguntan:** *¿Por qué en un test E2E no hace falta poner `sleep` o esperas manuales antes de verificar algo?* Porque Cypress tiene retry-ability: reintenta automáticamente cada comando y su aserción hasta que se cumplan o expire un timeout. Como el contenido del frontend depende de respuestas asincrónicas del backend que pueden demorar, esta espera automática evita los falsos negativos sin necesidad de pausas fijas codeadas a mano.

## 5. Test 1 — Paginado del carrusel 🔴🎯

> Clases del ejemplo; en tu TP usá las de tu HTML.

```js
describe("Test del paginado", () => {
  it("al pasar a la página 2, muestra el hotel 6 como primero", () => {

    // 1. Visitar la home de nuestra app
    cy.visit("http://localhost:5173")

    // 2. Verificar que el carrusel arranca con 5 hoteles
    cy.get(".carrusel-track")
      .children()                      // hijos directos = las cards de hotel
      .should("have.length", 5)

    // 3. Clickear el segundo botón del paginado
    cy.get(".paginacion button:nth-child(2)").click()

    // 4. Verificar que el primer hotel ahora es el "ejemplo 6"
    cy.get(".carrusel-track .hotel-card:nth-child(1) .hotel-info .hotel-name")
      .should("contain", "6")
  })
})
```

- `.children()` = hijos directos · `:nth-child(2)` botón 2 · `:nth-child(1)` primera card.
- Guardás → Cypress recorre el test solo.
- 🟡 **5.1 Headless:** `npx cypress run` corre todos los specs sin abrir Chrome (CI / pre-commit).

## 6. Test 2 — Carrito 🔴🎯

```js
describe("Test del carrito", () => {
  it("agrega un hotel con la cantidad de noches correcta", () => {

    cy.visit("http://localhost:5173")

    // 1. Entrar al detalle del primer hotel
    cy.get(".hotel-card .ver-detalles a").click()

    // 2. Aumentar 2 noches (3er botón del contenedor de reservar, clickeado 2 veces → 3 noches)
    cy.get(".reservar-container div button:nth-child(3)").click()
    cy.get(".reservar-container div button:nth-child(3)").click()

    // 3. Reservar (manda al carrito)
    cy.get(".reservar-container .reservar").click()

    // 4. Abrir el carrito
    cy.get(".cart").click()

    // 5. Verificar nombre del hotel en el carrito
    cy.get(".card-list .card-item:nth-child(1) .info .card-item-title")
      .should("have.text", "Hotel Ejemplo 1")

    // 6. Verificar cantidad de noches = 3
    cy.get(".card-list .card-item:nth-child(1) .info .card-item-quantity")
      .should("have.text", "3")
  })
})
```

- **Un test es efectivo cuando falla.** El objetivo es encontrar errores.
- ⚠️ **6.1 `data-cy`:** las clases de la librería de componentes ensucian los selectores. Pro: usar un atributo dedicado al test.

```html
<button data-cy="aumentar-noches">+</button>
```
```js
cy.get('[data-cy="aumentar-noches"]').click()
```

No depende del estilo ni de la posición. Recomendado para el TP.

## 7. Test 3 — Popup a los 30s 🟡🎯

```js
describe("Test del popup", () => {
  it("muestra el popup después de 30 segundos y lo cierra", () => {

    cy.visit("http://localhost:5173")

    // 1. Esperar 30s y verificar que el popup es visible
    cy.wait(30001)
    cy.get(".popup-contenido").should("be.visible")

    // 2. Cerrar (único botón) y verificar que ya no existe
    cy.get(".popup-contenido button").click()
    cy.get(".popup-contenido").should("not.exist")
  })
})
```

- `be.visible` = está y se ve · `not.exist` = ya no está en el DOM.
- 🟡 `cy.wait(30001)` fijo = mala práctica (*hard-coded wait*, lento/frágil). Alternativas: evento + retry, o `cy.clock()`/`cy.tick()`.
- Moraleja: E2E ya no son rápidos como unitarios — dependen de la interacción total del sistema.

## 8. Cierre / TP 📘

- Último escalón del testing de la materia: unitarios + integración (sem 6, Jest) → E2E del front (sem 13, Cypress). Pirámide completa.
- TP mínimo: Cypress en el `client/`, specs E2E de **flujos clave** (pocos y estratégicos), correr con `open` y `run`.
- Doc oficial de Cypress: muchos más selectores/aserciones (`.type()`, `have.value`, `.contains()`…). Todo se apoya en CSS.

> **🎯 Para el parcial, si te preguntan:** *¿Por qué conviene tener pocos tests E2E y muchos unitarios?* Porque los unitarios son baratos, rápidos y aislados (cubrís muchos casos sin costo), mientras que los E2E son lentos, caros de mantener (dependen del estado real de la base y del ambiente completo) y abarcan flujos enteros. La pirámide pone muchos unitarios en la base y pocos E2E en la punta para maximizar la cobertura minimizando el costo de mantener la suite.

---

# PARTE 2 — Taller de Experiencia de Usuario (UX)

## Info operativa 📘

- Taller **"Clicka."** — e-commerce de tecnología ficticio (notebooks, monitores, tablets, proyectores).
- 3 flujos a elegir: **Registro / Notificaciones / Perfil**.
- Bocetado: **FigJam** (pizarra gratis de Figma).
- Apertura: `userinyerface.com` (3 min) — interfaz horrible adrede.
- Conexión TP: alimenta la UI/frontend.

## 1. La idea central 🔴📘

- Diseñar no es solo que **"funcione"**, sino **cómo se siente usarla**.
- **1.1 User Inyerface** 🟡: sitio horrible a propósito. Las emociones negativas (ansiedad, "tortura") vienen de **decisiones de diseño**, no de bugs.
- **1.2 Por qué UX a quien programa** 🔴: técnicamente correcto ≠ usable. UX = comprender, usar, disfrutar. Beneficios: ↓ errores y costos · ↑ adopción/retención · + accesible e inclusivo.

> **🎯 Para el parcial, si te preguntan:** *Un sistema puede ser "técnicamente correcto" y aun así fallar. ¿Por qué, y qué aporta la UX?* Porque "técnicamente correcto" (sin bugs) no garantiza que sea comprensible, usable y agradable. Un sistema puede funcionar perfecto y ser un infierno de usar. La UX se ocupa de esa dimensión —cómo se siente usar el producto— y al hacerlo reduce errores y costos, mejora la adopción y retención, y hace el producto más accesible e inclusivo.

## 2. Accesibilidad = parte de usabilidad 🔴

- No es un agregado al final. OMS: **+15% de la población** con alguna discapacidad (visual, motriz, cognitiva).
- Regla: **se diseña desde el inicio, no se agrega al final.**
- **2.1 Contraste + WCAG** 🔴📘: contraste = ratio texto/fondo. Niveles **A < AA < AAA** (suman requisitos). **AA: 4.5:1 texto normal, 3:1 texto grande.** "Grande" = ≥18pt (o ≥14pt bold). ⚠️ El video lo dijo cruzado: el 4.5:1 es para texto **normal**, no para 18pt. Herramientas de chequeo: indicás frente + fondo y te dicen qué nivel pasa.
- **2.2 No info solo por color** 🔴🎯: nunca comunicar algo crítico solo con color (daltonismo). Color **+ icono/texto** siempre.
- **2.3 Otros frentes** 🟡🎯: alt text en imágenes · navegación por teclado con orden de tab lógico · estructura semántica · mensajes del sistema claros · UX writing (cómo le hablás) · psicología del color (rojo = peligro/frená).

> **🎯 Para el parcial, si te preguntan:** *¿Qué mide el contraste y cuáles son los umbrales del nivel AA de WCAG?* El contraste mide la relación (ratio) entre el color del texto y el del fondo. Para cumplir el nivel AA se necesita un ratio mínimo de 4.5:1 para texto normal y 3:1 para texto grande (≥18pt, o ≥14pt en negrita). Los niveles van de A (mínimo) a AAA (más exigente), sumando requisitos en cada escalón.

## 3. DCU — Diseño Centrado en el Usuario 🔴📘

Proceso **circular e iterativo**:

```
EMPATIZAR → DEFINIR → IDEAR → PROTOTIPAR → TESTEAR ─┐
    ▲                                                │
    └────────────────────────────────────────────────┘
```

| Etapa | Qué se hace |
|---|---|
| **Empatizar** | Entender al usuario y su contexto. Siempre se arranca acá. |
| **Definir** | Identificar el problema real. |
| **Idear** | Generar soluciones posibles (después se elige una). |
| **Prototipar** | Representar la idea de forma tangible para validarla. |
| **Testear** | Evaluar con usuarios reales. |

- El testeo se hace en **cualquier etapa**, no solo al final → por eso es iterativo.

> **🎯 Para el parcial, si te preguntan:** *¿Cuáles son las etapas del Diseño Centrado en el Usuario y por qué se dice que es iterativo?* Las cinco etapas son Empatizar → Definir → Idear → Prototipar → Testear. Es iterativo y circular porque el feedback del testeo (que puede hacerse en cualquier etapa, no solo al final) retroalimenta el proceso: se vuelve a empezar refinando, en vez de seguir una línea recta que termina. Se arranca siempre empatizando, porque diseñar sin conocer al usuario es no entender el impacto real de lo que se construye.

## 4. Catálogo de patrones 🔴🎯

**Patrón** = solución conocida que el usuario ya sabe interpretar (no la reaprende). Reduce carga cognitiva.

- **4.1 Registro (Ualá):** paso a paso (1 dato/pantalla) · navegación histórica (chevron atrás) · barra de progreso (la rayita que crece, **no** decorativa) · **label fijo** (no solo placeholder) · botón **disabled** hasta completar · **loader/skeleton** = feedback del sistema · requisitos de contraseña **upfront** + validación en vivo (verde) · UX writing según audiencia.
- **4.2 Notificaciones (Mercado Pago):** **empty state** (texto + icono, no pantalla en blanco) · iconos por tipo · título de sección · **accesos directos** (swipe / long-press = patrones conocidos) · feedback + **deshacer** (heurística: recuperarse de errores) · **engranaje** config (modelo mental) · **toggle** activar/desactivar.
- **4.3 Perfil (Woki):** patrón **listado** (segmentar/jerarquizar, evitar scroll infinito) · navbar **resalta la sección actual** ("estás acá") · labels visibles · empty states · **divulgación progresiva** (overlay/modal en vez de pantalla nueva).

> **🎯 Para el parcial, si te preguntan:** *¿Por qué se usan patrones de diseño conocidos en vez de inventar interacciones nuevas?* Porque los patrones ya están probados y los usuarios ya saben interpretarlos (los vieron en otras apps): no tienen que aprender de cero en cada producto. Reusar patrones conocidos (engranaje para configurar, swipe para acciones, navegación histórica con el chevron, etc.) reduce la carga cognitiva y hace la interfaz predecible y accesible.

## 5. Proceso práctico: Persona → POV → Prototipo 🔴🎯

- **5.1 User Persona:** personaje semi-ficticio del usuario típico (nombre, contexto, objetivos, frustraciones).
  - **Lucía Torres**, 26, diseñadora UX/UI freelance, CABA, nivel tec alto, compra desde el celu.
  - Objetivos: registrarse rápido · notificaciones fáciles · encontrar productos sin perder tiempo.
  - Frustraciones: formularios largos · errores poco claros · baja consistencia visual y bajo contraste.
  - Frase: *"Si tengo que detenerme a entender cómo registrarme, probablemente cierre la pestaña."*
- **5.2 POV (punto de vista):** problema en 1 frase = **quién + qué necesita + por qué (insight)**. *"Lucía… necesita registrarse y comprar de forma rápida y accesible porque gestiona todo desde el celular y valora experiencias claras sin fricciones."* Ancla en el problema, no en la tecnología.
- **5.3 Prototipo:** bocetar en FigJam con formas básicas. No tiene que ser lindo, tiene que **validar**. ~45 min.

⚠️ **Inconsistencia del deck:** los 3 flujos a elegir son Registro / Notificaciones / **Perfil**, pero el 3er escenario de accesibilidad es **Búsqueda y filtrado** (no Perfil). No coinciden — desprolijo del material original.

**Escenarios de accesibilidad** (como figuran en la slide):

| # | Escenario | Foco de accesibilidad |
|---|---|---|
| 01 | Registro y creación de cuenta | Etiquetas claras y fijas, validaciones comprensibles, lectura con teclado / lector de pantalla |
| 02 | Notificaciones | Jerarquía visual, contraste, comunicación de estados |
| 03 | Búsqueda y filtrado de productos | Estructura semántica, orden lógico de navegación, color legible |

## 6. Checklist de accesibilidad 🔴🎯

- Textos/botones legibles + contraste adecuado.
- Formularios indican errores y campos obligatorios.
- Navegación con teclado (sin mouse).
- Imágenes con alt text.
- Mensajes del sistema claros y visibles.
- Jerarquía visual orienta la atención.
- No hay información transmitida solo por color.
- Marco: **se diseña desde el inicio.**

## 7. Testeo entre equipos 🟡🎯

- **Validación cruzada:** intercambiar diseños con otro grupo (mirada fresca). Guía: ¿se entiende sin explicar? · ¿hay feedback? · ¿se corrigen errores fácil? · ¿textos legibles/accesibles? · ¿contraste/teclado?
- Idea: **validar temprano, antes de codear.** En el taller: teoría + prototipo + feedback en 2h, sin una línea de código.

## 8. Conclusiones: 5 principios 🔴📘

1. **Comunicación clara / lenguaje simple** → ↓ carga cognitiva.
2. **Feedback visible** ante cada acción.
3. **Navegación coherente y predecible** (no mezclar patrones; drawer consistente).
4. **Diseño inclusivo y accesible.**
5. **Validación temprana** antes de implementar.

Cierre: *"Diseñar pensando en las personas es desarrollar con calidad."* → UX = **claridad + consistencia + accesibilidad**.

> **🎯 Para el parcial, si te preguntan:** *Nombrá principios de UX que se puedan incorporar al desarrollo de software.* Comunicación clara con lenguaje simple (reduce la carga cognitiva); feedback visible ante cada acción del usuario; navegación coherente y predecible (no mezclar patrones); diseño inclusivo y accesible; y validación temprana antes de implementar. La síntesis: una buena experiencia combina claridad, consistencia y accesibilidad.

## 9. Glosario 📘

| Término | Qué es |
|---|---|
| **UX** | Cómo se siente usar el producto, más allá de que funcione. |
| **Usabilidad** | Facilidad de uso. La accesibilidad es parte de ella. |
| **Accesibilidad** | Que lo pueda usar la mayor cantidad de personas posible, incluidas las que tienen discapacidad. |
| **WCAG (A/AA/AAA)** | Pautas de accesibilidad; niveles de exigencia creciente. AA = estándar usual. |
| **DCU** | Diseño Centrado en el Usuario: Empatizar→Definir→Idear→Prototipar→Testear (iterativo). |
| **User Persona** | Personaje semi-ficticio del usuario típico. |
| **POV** | Problema enmarcado en una frase: quién + qué necesita + por qué. |
| **Carga cognitiva** | Esfuerzo mental que le exigís al usuario. Buscás bajarla. |
| **Label fijo** | Rótulo siempre visible (vs. placeholder que desaparece). |
| **Placeholder** | Texto gris de ejemplo dentro del input; desaparece al escribir. |
| **Skeleton / loader** | Feedback visual de que algo carga. |
| **Empty state** | Pantalla sin datos resuelta con texto + icono. |
| **Navegación histórica** | Chevron "atrás" que indica que venís de otra pantalla. |
| **Divulgación progresiva** | Mostrar info de a poco (overlay/modal) sin saturar. |
| **Jerarquía de botones** | Primario (acción esperada) vs. secundario. |
| **Heurística** | Principio práctico de usabilidad (ej.: recuperarse de errores). |
| **UX writing** | Cómo se le habla al usuario con los textos. |
| **Alt text** | Texto alternativo que describe una imagen para lectores de pantalla. |

---

**FIN DEL APUNTE RESUMEN — SEMANA 13 PRÁCTICA**
