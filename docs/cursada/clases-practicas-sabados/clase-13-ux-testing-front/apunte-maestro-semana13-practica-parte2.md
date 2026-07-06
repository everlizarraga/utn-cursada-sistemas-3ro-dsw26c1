# Apunte Maestro — Semana 13 Práctica, Parte 2

## Taller de Experiencia de Usuario (UX)

> **Semana 13 — Material asincrónico — Taller de sábado — Profe invitada (licenciada en diseño gráfico, especializada en UX/UI y accesibilidad)**
>
> **Sobre esta parte:** Segunda y última parte del apunte de la semana. Cubre el **taller de UX** "Clicka. — Cuando el diseño y el desarrollo se encuentran en el usuario": qué es la experiencia de usuario, por qué le importa a quien programa, el proceso de **Diseño Centrado en el Usuario (DCU)**, **accesibilidad** en serio (incluido el contraste y los niveles WCAG), un catálogo de **patrones de diseño** leídos sobre apps reales, y el proceso práctico (User Persona → POV → prototipo → testeo).
>
> **Sobre el formato de la clase:** Taller virtual de ~2 horas, un sábado a la mañana. Mezcla teoría, una actividad de "interfaz horrible", lectura de patrones sobre apps reales, y trabajo en equipos. **No se vio una sola línea de código** — y eso es parte del punto. El apunte integra la grabación y las slides en un solo hilo.
>
> **Sobre lo que asumo:** Nada técnico previo. Esto es conceptual y se para solo. Lo único que conviene tener en mente es que estos conceptos **alimentan la parte de UI/frontend del TP**: los tres flujos del taller (registro, notificaciones, perfil) y todo lo de accesibilidad son insumo directo de las pantallas que tenés que diseñar.

---

## Info operativa

- **El taller giró alrededor de un e-commerce ficticio: "Clicka."** — una tienda de productos tecnológicos (notebooks, monitores, tablets, proyectores).
- **Tres flujos de trabajo** para elegir en grupo: (1) Registro y creación de cuenta, (2) Visualización y gestión de notificaciones, (3) Vista de Perfil.
- **Herramienta sugerida para bocetar:** **FigJam** (la pizarra colaborativa gratuita de Figma). No es obligatoria; se puede usar cualquier cosa.
- **Conexión con el TP:** los flujos se eligieron pensando en el TP. Lo que practiques acá (claridad, accesibilidad, consistencia) es lo que se evalúa en la UI.
- **Actividad de apertura:** entrar a `userinyerface.com` y completar el formulario (3 minutos). Es un sitio diseñado adrede para ser **horrible de usar**.

---

## 1. 🔴 La idea que ordena todo el taller

> **Diseñar una interfaz no se trata solo de que "funcione", sino de cómo se siente usarla.**

Esa frase es el corazón de todo. Un sistema puede ser **técnicamente correcto** —sin un solo bug— y aun así ser **muy difícil de usar**. La experiencia de usuario (UX) es justamente lo que se ocupa de esa otra dimensión: que las personas puedan **comprender, usar y disfrutar** el producto.

### 1.1 La actividad de apertura: User Inyerface 🟡

El taller arranca mandándote a `userinyerface.com`: un formulario diseñado **a propósito** para ser confuso, hostil y frustrante (botones que engañan, colores ilegibles, textos que apuran y maltratan). La consigna no es "completalo bien", es **autoobservarte**: ¿qué emociones te genera? Las respuestas de la clase fueron elocuentes — "ansiedad", "es una herramienta de tortura", "no puedo ni entrar".

El punto pedagógico: esas emociones negativas **no aparecen porque el sitio esté roto** (técnicamente funciona). Aparecen por **decisiones de diseño**. Y si una mala decisión de diseño puede generar tortura, una buena puede generar lo contrario. Como desarrollador, vas a tomar esas decisiones quieras o no — mejor tomarlas con criterio.

### 1.2 Por qué a quien programa le conviene pensar en UX 🔴

Aplicar UX en el desarrollo no es un lujo de diseñadores. Tiene retorno concreto:

- **Reduce errores y costos.** Si la gente entiende tu interfaz, genera menos errores y menos soporte.
- **Mejora la adopción y la retención.** Hoy hay mil alternativas: si tu app frustra, el usuario se va a la competencia. Una buena experiencia hace que se quede.
- **Crea soluciones más accesibles e inclusivas.** Que más gente pueda usar tu producto.

> **🎯 Para el parcial, si te preguntan:**
> *Un sistema puede ser "técnicamente correcto" y aun así fallar. ¿Por qué, y qué aporta la UX?*
> Porque "técnicamente correcto" (sin bugs) no garantiza que sea **comprensible, usable y agradable**. Un sistema puede funcionar perfecto y ser un infierno de usar. La UX se ocupa de esa dimensión —cómo se siente usar el producto— y al hacerlo reduce errores y costos, mejora la adopción y retención, y hace el producto más accesible e inclusivo.

---

## 2. 🔴 Accesibilidad: parte de la usabilidad, no un agregado

La accesibilidad es **parte de la usabilidad**, no una capa extra que se pega al final. El dato que la profe trajo para dimensionarlo: según la Organización Mundial de la Salud, **más del 15% de la población mundial tiene algún tipo de discapacidad** —visual, motriz, cognitiva—. Diseñar sin accesibilidad es dejar afuera a esa porción enorme de gente.

La regla de oro, repetida varias veces:

> **La accesibilidad no se agrega al final: se diseña desde el inicio.** No es "ahora le ponemos accesibilidad" — es *pensar desde la accesibilidad* desde el minuto cero.

### 2.1 Contraste de color y los niveles WCAG 🔴

El aspecto más concreto y medible de la accesibilidad es el **contraste de color**: la diferencia entre el color del **texto (frente)** y el color del **fondo**. Si el contraste es bajo, mucha gente —no solo con discapacidad visual— no puede leer.

El contraste se mide con un **ratio** (una razón entre dos números, tipo `4.5:1`), y según ese ratio se cumplen distintos **niveles de accesibilidad** definidos por las pautas **WCAG**:

| Nivel | Qué significa |
|---|---|
| **A** | El mínimo. Requisitos básicos. |
| **AA** | El estándar que se exige normalmente. Más requisitos. |
| **AAA** | El más exigente. Suma todavía más requisitos. |

Para el **contraste**, los umbrales del nivel **AA** son:

- **Texto normal:** ratio mínimo **4.5 : 1**
- **Texto grande:** ratio mínimo **3 : 1**

> **⚠️ Precisión importante (la profe lo dijo un poco cruzado en la grabación):** "texto grande", según WCAG, es el de **18pt o más** (o **14pt en negrita** o más). El `4.5:1` aplica al **texto normal** (más chico que eso) y el `3:1` al **texto grande**. La lógica es intuitiva: las letras grandes se leen bien aun con menos contraste, así que se les permite un ratio más bajo. Para el examen, quedate con: **AA = 4.5:1 normal, 3:1 grande; "grande" = ≥18pt (o ≥14pt bold)**.

Cada nivel además suma requisitos más allá del contraste. Ejemplo que dio la profe: para discapacidad **auditiva**, AA pide subtítulos, mientras que AAA exige también audiodescripciones.

Para medir el contraste se usan **herramientas de chequeo** (hay muchísimas online y de escritorio): le indicás color de frente y color de fondo, y te dice qué niveles pasa. *(Para profundizar, una muy usada es el WebAIM Contrast Checker, pero cualquiera sirve.)*

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué mide el contraste y cuáles son los umbrales del nivel AA de WCAG?*
> El contraste mide la **relación (ratio) entre el color del texto y el del fondo**. Para cumplir el nivel **AA** se necesita un ratio mínimo de **4.5:1 para texto normal** y **3:1 para texto grande** (≥18pt, o ≥14pt en negrita). Los niveles van de A (mínimo) a AAA (más exigente), sumando requisitos en cada escalón.

### 2.2 No transmitir información solo por color 🔴

Una de las reglas más prácticas y fáciles de violar: **nunca comuniques algo importante usando únicamente el color.**

Ejemplo concreto: si el usuario se equivoca al crear la contraseña y vos solo pintás el borde del input de **rojo**, alguien con daltonismo no se entera de que hay un error. La solución: **el color va siempre acompañado de otra señal** — un icono de alerta, un texto que explique el error, etc. El color refuerza el mensaje; no puede ser el único portador del mensaje.

### 2.3 Otros frentes de accesibilidad que se nombraron 🟡

- **Texto alternativo (alt) en imágenes:** una etiqueta que describe la imagen para quien no puede verla (lectores de pantalla la leen en voz alta).
- **Navegación por teclado:** que se pueda usar todo sin mouse, moviéndose con `Tab` — y que ese orden de tabulación sea **lógico**, no saltando por todos lados.
- **Estructura semántica:** un HTML bien estructurado para que los lectores de pantalla lo interpreten bien.
- **Mensajes del sistema claros y visibles.**
- **UX writing:** *cómo* le hablás al usuario. El tono del texto también es diseño (no es lo mismo "Error 403" que "No pudimos guardar tus cambios, reintentá").
- **Psicología del color:** los colores cargan significado cultural. El rojo dispara "frená / peligro" (como el semáforo); arrancar una pantalla con un cartel rojo gigante genera miedo de tocar cualquier cosa.

---

## 3. 🔴 Diseño Centrado en el Usuario (DCU)

El marco que organiza cómo se diseña pensando en las personas. Es un proceso **circular e iterativo** (no una línea recta que termina): se recorre, se aprende, y se vuelve a empezar mejorando.

```
        ┌──────────────────────────────────┐
        ▼                                  │
   1. EMPATIZAR  →  2. DEFINIR  →  3. IDEAR  →  4. PROTOTIPAR  →  5. TESTEAR
   (entender al     (identificar   (generar    (representar la    (evaluar con
    usuario y su     el problema    soluciones  idea de forma      usuarios
    contexto)        real)          posibles)   tangible)          reales) ─┘
```

| Etapa | Qué se hace |
|---|---|
| **1. Empatizar** | Entender quién es el usuario y cuál es su contexto de uso. **Siempre se arranca acá.** |
| **2. Definir** | Identificar el problema real que tiene esa persona. |
| **3. Idear** | Generar varias soluciones posibles (después se elige una). |
| **4. Prototipar** | Representar la idea elegida de forma visual y tangible para poder validarla. |
| **5. Testear** | Evaluar con usuarios reales y recoger feedback. |

Dos ideas que la profe remarcó:

- **Se arranca siempre empatizando.** Diseñar sin conocer a las personas usuarias es como programar sin entender el impacto real del código.
- **El testeo no es solo el último paso.** Se puede testear en *cualquier* etapa anterior — hasta podés validar una idea suelta antes de tener un prototipo terminado. Por eso el ciclo es circular: el feedback retroalimenta todo.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cuáles son las etapas del Diseño Centrado en el Usuario y por qué se dice que es iterativo?*
> Las cinco etapas son **Empatizar → Definir → Idear → Prototipar → Testear**. Es iterativo y circular porque el feedback del testeo (que puede hacerse en cualquier etapa, no solo al final) retroalimenta el proceso: se vuelve a empezar refinando, en vez de seguir una línea recta que termina. Se arranca siempre empatizando, porque diseñar sin conocer al usuario es no entender el impacto real de lo que se construye.

---

## 4. 🔴 Catálogo de patrones de diseño (la parte más densa y útil)

La profe leyó **apps reales** para mostrar patrones que ya están probados y que conviene reusar. Un **patrón** es una solución conocida que los usuarios ya saben interpretar: como ya la vieron mil veces, **no tienen que aprenderla de nuevo** en cada app. Esa es su gran ventaja.

Los agrupo por el flujo donde aparecieron, pero los patrones sirven para cualquier pantalla.

### 4.1 Flujo de Registro (ejemplo leído: Ualá) 🔴

- **Flujo paso a paso.** En vez de un formulario gigante, se pide **un dato por pantalla**. Hay estudios que muestran que menos campos a la vez resulta más ameno y fácil; baja el abandono.
- **Navegación histórica.** El *chevron* (`‹`) hacia atrás arriba a la izquierda: le dice al usuario "venís desde otro lado, podés volver".
- **Barra de progreso.** La "rayita" arriba que **crece** a medida que avanzás. No es decorativa: te comunica cuánto del proceso completaste y cuánto falta ("vas por un cuarto").
- **Label fijo (no solo placeholder).** El rótulo del campo se queda **siempre visible** arriba del input, no solo como texto gris adentro que desaparece al escribir. **Clave para accesibilidad:** si solo hay placeholder, el usuario pierde la referencia de qué iba ahí apenas empieza a tipear.
- **Botón en estado disabled.** Mientras el campo está incompleto, el botón "Siguiente" se ve **deshabilitado**: le comunica "todavía no podés avanzar". Se habilita al completar.
- **Feedback del sistema con loaders / skeletons.** Cuando algo carga, en vez de dejar la pantalla en blanco (que el usuario interpreta como "se rompió"), se muestra un **loader** o un **skeleton** (el esqueleto gris de la pantalla que viene). Le dice "esperá, esto está procesando, no se colgó".
- **Requisitos mostrados antes y validados en vivo.** En la pantalla de contraseña, los requisitos (mínimo 6 caracteres, una mayúscula, una minúscula, un número) se muestran **de entrada**, y se van marcando en verde **a medida que los cumplís**. Lo contrario —dejarte escribir y recién al final retarte porque faltaba un número— es el anti-patrón clásico.
- **UX writing según la audiencia.** Ualá le habla a un público joven con un tono canchero y ameno. El tono del texto es una decisión de diseño que depende de para quién es el producto.

### 4.2 Flujo de Notificaciones (ejemplo leído: Mercado Pago) 🔴

- **Empty state (estado vacío).** Si no hay notificaciones, **no se muestra una pantalla en blanco**: se muestra un icono + un texto que dice "no tenés notificaciones". Así el usuario sabe que la app funciona bien, no que está rota.
- **Iconos por tipo de notificación.** Diferenciar visualmente los tipos con iconitos representativos.
- **Indicar siempre dónde estás.** Un título arriba ("Notificaciones") que ancla al usuario en la sección.
- **Accesos directos (gestos).** Swipe hacia el costado, mantener presionado → acciones extra. Funcionan porque son **patrones** que el usuario ya conoce de otras apps; no hay que enseñárselos.
- **Feedback + deshacer (recuperación de errores).** Al eliminar una notificación con swipe, la app avisa "eliminaste la notificación" y ofrece **deshacer**. Esto es una **heurística** de usabilidad clásica: ayudar al usuario a **recuperarse de sus propios errores** (tocó sin querer, puede revertir).
- **Configuración con el engranaje.** El icono de engranaje ⚙️ para configurar es un **modelo mental** ya instalado: nadie busca un destornillador para configurar. Reusar esos modelos mentales es accesibilidad.
- **Toggle para activar/desactivar.** Darle al usuario **libertad** de elegir qué notificaciones recibir, con un control simple (un *toggle* / interruptor).

### 4.3 Flujo de Perfil (ejemplo leído: Woki) 🔴

- **Patrón "listado".** Cuando hay mucha información, se **segmenta y agrupa** en una lista de secciones (información personal, métodos de pago, etc.) en vez de meter todo en una pantalla con scroll infinito. Jerarquiza y ordena.
- **Navbar que resalta la sección actual.** En la barra inferior de iconos, el icono de la sección donde estás aparece **destacado**: "estás acá". Le confirma al usuario su ubicación dentro de la app.
- **Labels siempre visibles** (igual que en registro).
- **Empty states también acá.** Si no cargaste métodos de pago, no es pantalla en blanco: te avisa que no hay nada cargado.
- **Divulgación progresiva (progressive disclosure).** El "+" para agregar un método de pago no abre una pantalla nueva, abre un **overlay** que se monta encima (como un *modal* o *popup* en desktop). Se muestra la información de a poco, cuando hace falta, sin abrumar.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué se usan patrones de diseño conocidos en vez de inventar interacciones nuevas?*
> Porque los patrones ya están **probados** y los usuarios **ya saben interpretarlos** (los vieron en otras apps): no tienen que aprender de cero en cada producto. Reusar patrones conocidos (engranaje para configurar, swipe para acciones, navegación histórica con el chevron, etc.) reduce la carga cognitiva y hace la interfaz predecible y accesible.

---

## 5. 🔴 El proceso práctico: User Persona → POV → Prototipo

Esta es la secuencia que los grupos siguieron, y es **lo más aplicable al TP**. Tres etapas.

### 5.1 Etapa 1 — Definir el usuario (User Persona)

Una **User Persona** es un personaje semi-ficticio que representa a tu usuario típico. No es "un usuario genérico": tiene nombre, edad, contexto, objetivos y frustraciones concretas. Sirve para **diseñar para alguien**, no para un promedio abstracto. La del taller:

> **Lucía Torres**, 26 años. Diseñadora UX/UI freelance y estudiante de posgrado. Vive en CABA. Nivel tecnológico alto. Compra frecuentemente online, sobre todo desde el celular. Busca experiencias simples y sin fricciones.
>
> - **Objetivos:** registrarse rápido; acceder fácil a las notificaciones; encontrar productos sin perder tiempo.
> - **Frustraciones:** formularios largos; mensajes de error poco claros; falta de consistencia visual y bajo contraste.
> - **Su frase:** *"Si tengo que detenerme a entender cómo registrarme, probablemente cierre la pestaña."*

Esa última frase es la que más informa el diseño: si dudás un segundo de más, te perdés a Lucía.

### 5.2 Etapa 2 — Redactar el POV (punto de vista)

El **POV** enmarca el problema del usuario en **una sola frase**, para enfocarte en su experiencia real y no en la tecnología. Se compone de tres partes: **quién + qué necesita + por qué (el insight)**. El del taller:

> *"Lucía, una diseñadora freelance de 26 años, **necesita** registrarse y comprar de forma rápida y accesible **porque** gestiona todo desde su celular y valora las experiencias digitales claras y sin fricciones."*

- **Quién:** Lucía, diseñadora de 26.
- **Qué necesita:** registrarse y comprar fácil.
- **Insight (el por qué):** hace todo desde el celular, entonces valora lo rápido y sin fricción.

El POV te ancla en el problema **antes** de empezar a pensar en cómo lo vas a resolver con tecnología.

### 5.3 Etapa 3 — Bocetar la solución (prototipo)

Recién acá se dibuja. Con formas básicas (cuadrados, círculos, texto) en **FigJam**, se arma un boceto del flujo elegido: pantallas, inputs, labels fijos, botones. No tiene que ser bonito — tiene que **representar la idea para poder validarla**. Tiempo estimado en el taller: 45 minutos.

> **⚠️ Una inconsistencia en el material que conviene que sepas:** El taller ofrece **tres flujos para elegir**: Registro, Notificaciones y **Perfil**. Pero la slide de "escenarios de trabajo y foco de accesibilidad" lista como tercer escenario **Búsqueda y filtrado de productos** (no Perfil). O sea, el tercer flujo a elegir y el tercer escenario de accesibilidad **no coinciden** entre sí en el material original. No es un error tuyo si te confundió: es un desprolijo del deck. Abajo te dejo los tres escenarios de accesibilidad tal como figuran, aclarado esto.

**Foco de accesibilidad por escenario** (como aparecen en la slide):

| # | Escenario | Problema de Lucía | Foco de accesibilidad |
|---|---|---|---|
| 01 | **Registro y creación de cuenta** | El formulario no muestra errores visibles ni indica qué campos son obligatorios | Etiquetas claras y fijas, validaciones comprensibles, lectura con teclado / lector de pantalla |
| 02 | **Visualización y gestión de notificaciones** | Recibe alertas pero no distingue qué mensajes ya leyó | Jerarquía visual, contraste suficiente, comunicación de estados |
| 03 | **Búsqueda y filtrado de productos** | Busca un monitor 4K, pero los filtros no son accesibles por teclado y la descripción tiene bajo contraste | Estructura semántica, orden lógico de navegación, color legible |

---

## 6. 🔴 Checklist de accesibilidad (para revisar antes de presentar)

La lista concreta que la profe dejó para auto-revisar cualquier diseño:

- [ ] Los textos y botones son **legibles** y tienen **contraste adecuado**.
- [ ] Los formularios **indican errores** y marcan los **campos obligatorios**.
- [ ] Se puede **navegar con teclado**, sin depender del mouse.
- [ ] Las imágenes tienen **texto alternativo** (cuando corresponde).
- [ ] Los **mensajes del sistema** son claros y visibles.
- [ ] La **jerarquía visual** orienta la atención del usuario.
- [ ] **No hay información transmitida solo por color.**

Y arriba de toda la lista, la regla marco: **la accesibilidad se diseña desde el inicio, no se agrega al final.**

---

## 7. 🟡 Testeo entre equipos (validación cruzada)

Cerrando el ciclo del DCU, los grupos **intercambian** sus diseños con otro equipo y hacen una mini prueba de usabilidad, para tener una **mirada fresca** (uno está demasiado metido en su propio diseño para verle los problemas). La guía de observación que se usa:

- ¿Se comprende el flujo **sin explicaciones**?
- ¿El sistema da **feedback** ante las acciones?
- ¿Se pueden **corregir errores** fácilmente?
- ¿Los textos son **legibles y accesibles**?
- ¿Hay problemas de **contraste** o de **navegación por teclado**?

La idea de fondo: **validar temprano, antes de invertir horas de desarrollo**. En el taller, en poco más de 2 horas se hizo teoría + prototipo + feedback de usuarios reales, **sin escribir una línea de código**. Ese es el ahorro: descubrís los problemas de usabilidad *antes* de construir, no después.

---

## 8. 🔴 Conclusiones: los 5 principios para llevarte al desarrollo

Una buena experiencia combina **claridad, consistencia y accesibilidad**. Traducido a principios accionables para cuando programes:

1. **Comunicación clara y lenguaje simple.** Reducí la **carga cognitiva**: que el usuario no tenga que estar descifrando qué le quiere decir tu sistema.
2. **Feedback visible ante cada acción.** Confirmá que la acción se registró: ¿se hizo? ¿hubo un error? ¿cuál? ¿cómo me recupero? El usuario nunca debería quedar adivinando.
3. **Navegación coherente y predecible.** No mezcles patrones: si navegás con un *drawer* (el menú hamburguesa que se despliega), usá drawer en todos lados, no drawer en una pantalla y otra cosa en la siguiente. La consistencia permite **anticipar** cómo se va a comportar el sistema.
4. **Diseño inclusivo y accesible.** Que lo pueda usar la mayor cantidad de personas posible.
5. **Validación temprana antes de la implementación final.** Detectá y corregí problemas de usabilidad a tiempo, cuando arreglarlos es barato.

> **La frase de cierre del taller:** *Diseñar pensando en las personas es desarrollar con calidad.*

> **🎯 Para el parcial, si te preguntan:**
> *Nombrá principios de UX que se puedan incorporar al desarrollo de software.*
> Comunicación clara con lenguaje simple (reduce la carga cognitiva); feedback visible ante cada acción del usuario; navegación coherente y predecible (no mezclar patrones); diseño inclusivo y accesible; y validación temprana antes de implementar. La síntesis: una buena experiencia combina **claridad, consistencia y accesibilidad**.

---

## 9. Glosario de términos del taller

Para tenerlos todos juntos (varios son nombre propio de un patrón que ya conocías de uso):

| Término | Qué es |
|---|---|
| **UX** | Experiencia de usuario: cómo se siente usar el producto, más allá de que funcione. |
| **Usabilidad** | Facilidad de uso de un sistema. La accesibilidad es parte de ella. |
| **Accesibilidad** | Que el producto pueda ser usado por la mayor cantidad de personas posible, incluidas las que tienen alguna discapacidad. |
| **WCAG (A / AA / AAA)** | Pautas de accesibilidad; niveles de exigencia creciente. AA es el estándar usual. |
| **DCU** | Diseño Centrado en el Usuario: proceso iterativo Empatizar→Definir→Idear→Prototipar→Testear. |
| **User Persona** | Personaje semi-ficticio que representa a tu usuario típico (nombre, contexto, objetivos, frustraciones). |
| **POV** | Punto de vista: el problema del usuario enmarcado en una frase (quién + qué necesita + por qué). |
| **Carga cognitiva** | El esfuerzo mental que le exigís al usuario para entender tu interfaz. Buscás bajarla. |
| **Label fijo** | Rótulo de un campo que queda siempre visible (vs. placeholder que desaparece). |
| **Placeholder** | Texto gris de ejemplo dentro de un input; desaparece al escribir. |
| **Skeleton / loader** | Feedback visual de que algo está cargando (esqueleto gris / spinner). |
| **Empty state** | Estado de una pantalla sin datos, resuelto con texto+icono en vez de pantalla en blanco. |
| **Navegación histórica** | El chevron "atrás" que indica que venís desde otra pantalla. |
| **Divulgación progresiva** | Mostrar info de a poco, cuando hace falta (un overlay/modal en vez de saturar todo). |
| **Jerarquía de botones** | Botón primario (la acción esperada) vs. secundario, diferenciados visualmente. |
| **Heurística** | Principio práctico de usabilidad (ej.: ayudar al usuario a recuperarse de sus errores). |
| **UX writing** | Cómo se le habla al usuario con los textos de la interfaz. |
| **Alt text** | Texto alternativo que describe una imagen para lectores de pantalla. |

---

**FIN DEL APUNTE MAESTRO — SEMANA 13 PRÁCTICA, PARTE 2**

*Con esta Parte 2 queda cerrado el apunte maestro completo de la semana 13 práctica.*
