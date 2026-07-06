# Apunte Maestro — Semana 7 Teoría, Parte 1

## Intro a Frontend: UI/UX, HTML y Accesibilidad

> **Semana 7 — Martes 12/05 — Clase dada por un profe invitado de la comisión de miércoles noche (por eso las slides dicen "DDSW miércoles noche"), con Orne llevando la demo y el equipo habitual de soporte.**
>
> **Sobre esta parte:** Primera de dos partes del apunte de teoría de la semana 7. La clase marca un **cambio de chip total**: después de seis semanas de backend, arranca el mundo frontend. Esta parte cubre la mitad conceptual y estructural: qué es el frontend, UI vs UX, HTML (anatomía, semántica, head/body) y accesibilidad con etiquetas ARIA. La **Parte 2** cubre CSS, JavaScript del lado del cliente y la manipulación del DOM, con todo el código de la clase comentado.
>
> **Qué hay y qué no hay acá:** vos ya venís con HTML/CSS/JS de entrenamientos previos, así que este apunte no te va a re-enseñar qué es un tag — va compacto en lo que ya dominás y se detiene donde la cátedra pone el énfasis evaluable: **HTML semántico, accesibilidad y ARIA**. Esa sección es la más importante del archivo y tiene señal directa de parcial.

---

## Info operativa

- **Próximo martes (19/05): no hay clase** — mesas de finales.
- **Martes siguiente (26/05): Entrega 2 del TP.** Coincide con lo planificado en el calendario.
- **El documento del TP liberado trae las entregas 2, 3 y 4 juntas**, en el mismo PDF. Ya podés ver todo el alcance que viene.
- **Esta clase NO es lo que vas a usar directamente en la entrega de frontend del TP.** El TP va con React/Next.js (se ve en las próximas clases). Esta clase es la base: entender qué pasa por detrás cuando el browser renderiza, porque React al final del día genera HTML y toca el DOM.
- **Talleres de sábado:** van a repasar estos temas con más profundidad.
- **Correcciones de la Entrega 1 (PDRs):** cuando el grupo termine de subir las correcciones, **avisar por Discord** para que la cátedra cierre la revisión (si no, no saben si los commits que ven son los finales).
- **Cómo se arma la nota del TP:** cada entrega individualmente es **aprobado/desaprobado**, sin nota numérica. Después de la entrega 4, la nota final del TP es una ponderación entre el promedio de las entregas y una **nota individual** de cada integrante. La nota individual sale de lo que ven en los **commits del repo** y de la coherencia con tu parcial: si no tocaste el TP, se nota en el parcial aunque un compañero te lo explique.
- **Formato del parcial (lo explicaron en detalle):** es una **extensión escrita del TP**. Ejemplo del cuatrimestre pasado: el TP era tipo MercadoLibre/Tiendanube, y el parcial pidió "agregar una wishlist/carrito de favoritos". Tenés que responder, **sobre tu propio TP**: qué services agregás, qué controllers, qué rutas (con el verbo HTTP correcto y justificado), qué validaciones, cómo sería la pantalla (dibujada/maquetada), accesibilidad, y la justificación de cada decisión. Todo escrito, con lenguaje técnico. **No vas a codear**: a lo sumo una mini-función, pero no van a leer hojas de código. Lo corrigen los profes de tu propia comisión.
- Recordá que (de la semana 6): el parcial es el **sábado 27/06**, único para todas las comisiones, y el recuperatorio el 11/07.

---

## 0. De dónde venís y dónde te deja esta clase

Hasta acá construiste un backend completo: Express, capas (Controller → Service → Repository → Domain), validación con Zod, testing con Jest, y persistencia con Mongo/Mongoose. Todo eso vive del lado del **servidor**. Esta clase cruza al otro lado del request: qué pasa en el **browser** del usuario.

La buena noticia para vos: gran parte de esta clase la tenés dominada de tus entrenamientos previos (manipulaste el DOM con cosas más avanzadas que lo que se vio acá — event delegation, custom events). Lo que esta clase te aporta no es tanto contenido nuevo sino **el lenguaje y los criterios con los que la cátedra va a evaluar**: cómo definen UI vs UX, qué entienden por HTML semántico, y sobre todo el tema accesibilidad/ARIA, que es donde pusieron la señal de examen más fuerte de la clase.

El arco completo de la clase es: el frontend es lo que el usuario ve y toca → eso se construye con tres tecnologías que forman la "Santísima Trinidad Web" → **HTML** define la estructura (esta parte) → **CSS** define cómo luce y **JavaScript** le da comportamiento (Parte 2).

---

## 1. ¿Qué es el frontend? 🟢

Es la **interfaz que ve y con la que interactúa un usuario**. Pero para un desarrollador es mucho más que "lo que se ve": son tecnologías, son patrones, es diseño, es comunicación, es **accesibilidad**.

Esa última palabra no está de adorno: la cátedra la subrayó desde la primera slide y le dedicó una sección entera (sección 4 de este apunte).

---

## 2. UI vs UX 🟡

Dos conceptos que suelen confundirse porque van de la mano, pero **no son lo mismo**. La distinción huele a pregunta comparativa de parcial.

### 2.1 UI — User Interface

La **interfaz visual con la que el usuario interactúa**: botones, íconos, textos, imágenes, barra de navegación. Es lo concreto, lo tangible de la pantalla.

Hay muchos **tipos de interfaces de usuario**, no solo la gráfica:

- **Gráfica** (lo habitual en compus y celulares)
- **Línea de comandos** (sí, la terminal es una UI)
- **De voz**
- **Táctil**
- **De realidad aumentada**

### 2.2 UX — User Experience

La **percepción que tiene un usuario sobre un producto, un sistema, o incluso un espacio físico**. Está conectada a las **emociones y sentimientos** del usuario: no es *qué* está viendo, sino *qué le pasa* cuando lo ve y lo usa.

Ejemplos que dio la cátedra (sirven para ilustrar en un parcial):

- **El botón "Cancelar" rojo.** El rojo está culturalmente asociado a cancelar/borrar/anular. Si invertís los colores (cancelar blanco, aceptar rojo) la interfaz se vuelve antiintuitiva y el usuario se pierde. Mismo principio que el semáforo de los tests (verde/amarillo/rojo).
- **Notificaciones con colores coherentes.** Un cartel rojo que dice "¡Compraste!" hace pensar que algo salió mal; uno verde que dice "Usuario eliminado" descoloca igual.
- **La disposición de MercadoLibre** (barra de búsqueda arriba, layout de productos): si una página de compras pusiera la barra de búsqueda al costado, se sentiría raro porque va contra lo que hacen todas las demás.
- **Las góndolas del supermercado.** Las golosinas aparecen cerca de la caja porque está estudiado que eso vende. Las cajas largas de las tiendas de cosmética con cositas chicas para agarrar mientras hacés la fila: mismo principio. La UX existe fuera de las pantallas.
- En empresas grandes (mencionaron Despegar) **trabajan psicólogos** en los equipos de UX, ajustando en qué momento del proceso te muestran qué cosa para que compres más.

La UX **se estudia y se mide**: se hacen pruebas con usuarios reales y se evalúa qué tan fácil les resulta navegar, encontrar información, completar tareas. Al final del día, todo esto se traduce en plata.

### 2.3 La relación entre ambos

- Son **conceptos distintos** que **se pueden estudiar por separado**.
- Pero son **complementarios**: la interfaz (UI) condiciona directamente la experiencia (UX).
- Podés hacer UI sin pensar en UX — técnicamente es posible — pero el resultado es una página "funcional" que produce ansiedad o frustración. Lo correcto es **nunca diseñar UI sin un ojo puesto en la UX**.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia entre UI y UX?*
> **UI (User Interface)** es la interfaz visual concreta con la que el usuario interactúa: botones, textos, imágenes, navegación. Existen distintos tipos: gráfica, de voz, de línea de comandos, táctil, de realidad aumentada. **UX (User Experience)** es la percepción que el usuario tiene sobre el producto o sistema; está ligada a sus emociones y sensaciones al usarlo. Son conceptos distintos pero complementarios: la UI condiciona la UX, y un buen producto requiere diseñarlas en conjunto — no se debería construir una interfaz sin considerar la experiencia que produce.

---

## 3. HTML 🔴

### 3.1 Qué es

**HTML = HyperText Markup Language**, lenguaje de etiquetas (o de marcado) de hipertexto.

- Es el **componente más básico de la web**: todo lo que se renderiza en un browser, sin importar la tecnología con que se haya construido, **termina siendo HTML**. Podés abrir el inspector en cualquier página (hecha en React, Angular, lo que sea) y lo que vas a ver es HTML. La analogía de la clase: así como todo programa termina siendo celdas de memoria en Assembler, toda web termina bajando a HTML.
- **Define estructura**: si la página tiene un título, botones, un párrafo, una barra de navegación, una lista, y su ubicación. **No se fija en cómo luce** — eso es trabajo de CSS.

### 3.2 Anatomía de un tag

Caso simple:

```html
<h1>Hola mundo</h1>
```

- `<h1>` → **start tag** (tag de apertura)
- `Hola mundo` → **content** (el contenido que se renderiza)
- `</h1>` → **end tag** (tag de cierre)

Caso con atributos:

```html
<a href="https://google.com">Ir a google</a>
```

- `a` → el **type** de la etiqueta (en este caso, un link/hipervínculo)
- `href` → un **attribute** (propiedad de la etiqueta)
- `"https://google.com"` → el **attribute data** (el valor del atributo). En `href` puede ir una URL o la ubicación de un archivo (un path).
- `Ir a google` → el content: es **lo único que el usuario ve** (en azulcito, clickeable). La URL real no se muestra; al hacer click te lleva ahí.
- `</a>` → end tag, con **matching type**: cierra con el mismo nombre que abre.

### 3.3 El primer HTML completo (Ejemplo 1 de la clase)

Este es el archivo exacto que mostraron, comentado:

```html
<html>                                          <!-- raíz: todo archivo HTML arranca y cierra con este tag -->
  <head>                                        <!-- metadatos de la página (ver 3.5) -->
    <title>Nuestra web</title>                  <!-- lo que se ve en la PESTAÑA del browser, no en la página -->
  </head>

  <body>                                        <!-- todo lo que se renderiza visualmente -->
    <h1>Un titulito</h1>                        <!-- heading nivel 1: el MÁS grande -->
    <h6>Un titulazo</h6>                        <!-- heading nivel 6: el más chico (el chiste es justamente ese) -->

    <div id="boton1">Botonazo</div>             <!-- div genérico que "podría ser un botón" si le doy forma con CSS
                                                     (o podría usar el tag <button> que corresponde — ver sección 3.6) -->

    <p>Loremipsun saracatunga</p>               <!-- párrafo -->

    <ol>                                        <!-- ordered list: lista ORDENADA -->
        <li id="primero">Primer elemento</li>   <!-- list item; cada uno con su id único -->
        <li id="segundo">Segundo</li>
        <li id="tercero">Tercero</li>
    </ol>                                       <!-- la numeración 1, 2, 3 la pone el browser solo,
                                                     por el solo hecho de usar <ol> -->

    <div id="tabla">Tabla</div>                 <!-- otro div genérico que "quiere ser" una tabla
                                                     (existe el tag <table> — ver sección 3.6) -->
  </body>
</html>
```

Detalles que remarcaron sobre este ejemplo:

- **Los headings van de `h1` a `h6`**, donde `h1` es el más grande y `h6` el más chico. Hay una jerarquía intrínseca de tamaños/importancia que el browser aplica solo. ⚠️ En el audio de la clase se deslizó un "de h1 hasta h3" — es **h1 a h6** (de hecho el propio ejemplo usa un `h6`).
- **La `<ol>` numera automáticamente**: nunca escribiste "1.", "2.", "3." — el tag lo resuelve. Eso es estructura con significado.

### 3.4 El atributo `id` 🔴

**Todos los elementos HTML pueden recibir un `id`**, y ese id debe ser **único dentro de la página**. ¿Para qué querés ids?

1. **Testing:** si querés testear que "el usuario hace click en *tal* botón y pasa *tal* cosa", necesitás encontrar ese botón puntual entre cinco botones genéricos. Con id lo accedés unívocamente.
2. **Estilos:** CSS puede seleccionar por id (lo ves en la Parte 2).
3. **Manipulación desde JavaScript:** `document.getElementById(...)` — la base de todo lo que se hace en la Parte 2.

Los ids los definís vos, o puede haber un sistema que los genere. Lo no negociable es la **unicidad**.

### 3.5 `head` vs `body`: la metadata 🟡

El archivo HTML tiene dos grandes zonas:

- **`<head>`** → los **metadatos**: "los datos de los datos", la información sobre la información. Acá van el `<title>` (que se ve en la pestaña), los `<link>` a hojas de estilo, referencias a scripts, etc.
- **`<body>`** → el contenido que se renderiza.

**Por qué importa el orden:** el `head` es **lo primero que lee y consume el navegador**, antes de procesar el body. La analogía que hizo la cátedra es directa con lo que ya viste en backend — recordá que cuando trabajaste con requests HTTP, lo primero que se leía eran los headers (`Content-Type`, `Content-Length`, qué acepta el cliente) y recién después el body del request. Acá es el mismo patrón: metadata primero, contenido después.

Técnicamente *podrías* poner scripts dentro del body, pero lo ideal es que cada cosa esté en su lugar: por semántica, y porque desordenarlo puede hacer que cosas no carguen cuando deberían.

### 3.6 HTML semántico 🔴

Acá empieza la parte con peso de examen.

**`<div>` y `<span>` son etiquetas SIN significado**: contenedores genéricos. Existen para cuando no sabés bien qué es lo que estás modelando. El problema de llenar la página de divs es que **le quita significado** al documento.

Lo correcto es usar **los tags que corresponden a lo que cada cosa realmente es**:

| Si tenés... | Usá... |
|---|---|
| Un encabezado de página | `<header>` |
| Una barra de navegación | `<nav>` |
| El contenido principal | `<main>` |
| Un artículo/contenido autocontenido | `<article>` |
| Una sección temática | `<section>` |
| Contenido lateral | `<aside>` |
| Una imagen con su contexto | `<figure>` |
| Un pie de página | `<footer>` |
| Un botón | `<button>` |
| Una tabla | `<table>` |

El contraste visual que mostraron: la misma página puede ser una pila de `<div>` y `<span>` anidados (versión no semántica) o un `<header>` + `<nav>` + `<main>` con `<article>` y `<section>` adentro + `<aside>` + `<footer>` (versión semántica). La estructura visual renderizada puede ser idéntica — **la diferencia es el significado**.

**¿Por qué queremos que la página tenga significado?** Tres razones, todas evaluables:

1. **Accesibilidad.** Hay robots y lectores de pantalla que leen las páginas para personas con dificultades de acceso. Para ese lector no es lo mismo intentar explicar una página que es "todo divs" que leer una estructura con header, nav y secciones con significado. (Esto conecta directo con la sección 4.)
2. **SEO — Search Engine Optimization.** Son herramientas/procesos que le pegan a tu página, la leen, y según cuánto la *entienden* te posicionan en las búsquedas. Una página bien estructurada y con significado rankea mejor que una sopa de divs. (Aparte de eso existe la publicidad paga para figurar primero, pero eso es otro canal.)
3. **Autocompletado de formularios.** HTML5 agrega tags y atributos específicos para formularios (nombre, dirección, código postal, tarjeta...). Si los usás bien, cuando el usuario apreta "autocompletar" el browser llena cada campo correctamente. ¿Viste páginas donde el autocompletar te pone el código postal en el campo del nombre? Es porque no usaron los atributos correctos. El browser lee el HTML para decidir qué va dónde.

Dos advertencias prácticas que dieron sobre los divs:

- **Los divs ocupan espacio.** No son envoltorios "invisibles": tienen sus propios límites, borders y paddings. Si envolvés un bloque de cosas en un div, todo lo de adentro puede cambiar de ubicación. Con el inspector lo ves clarísimo: al pasar el mouse sobre cada tag, el browser te pinta sus límites reales — un `<p>` ocupa de punta a punta de la pantalla, no solo el ancho de su texto.
- **Vas a terminar usando divs igual** — pasa y va a pasar seguido. La consigna es *minimizarlo*, y cuando no puedas evitarlo, compensar la falta de semántica con etiquetas ARIA (sección 4.3).

🟢 *Mencionado de pasada:* existe el concepto de **grid** (dividir la pantalla en una grilla de 12 columnas y decidir cuánto ocupa cada cosa) para seccionar layouts. Lo van a ver cuando llegue React — no lo desarrollaron y no hace falta saberlo todavía. También mencionaron que existe un tag para líneas divisorias (`<hr>`) y el tag `<section>` para seccionar.

### 3.7 El inspector del browser 🟡

Herramienta de cabecera para todo lo que viene:

- Se abre con **click derecho → Inspeccionar**, o **F12** (puede variar según el navegador).
- En la pestaña de **elementos** ves el HTML real que se está renderizando — incluso el que fue generado dinámicamente por JavaScript (clave en la Parte 2).
- Al pasar el mouse por los tags, te **marca los límites de cada elemento** en la página: sus bordes, su espacio ocupado, su relación con los demás. Fundamental para posicionar cosas.
- La pestaña de **consola** es, en palabras de la cátedra, *"la manera de debuggear en front"*: ahí ves los errores cuando levantás tu página en local. La vas a usar muchísimo en el TP.

---

## 4. Accesibilidad y ARIA 🔴

**Esta es la sección con la señal de examen más explícita de toda la clase.** La cátedra dijo, textual: la primera regla de ARIA ya cayó en un parcial, la accesibilidad **se exige y se revisa en el TP**, y **se toma en los finales**. "No piensen que porque se llama accesibilidad no importa."

### 4.1 Qué es accesibilidad

**Percepción, entendimiento y navegación de sitios web para personas con y sin discapacidad.** Nota el "y sin": un sitio accesible es mejor para todos (el ejemplo del autocompletado de la sección 3.6 es accesibilidad beneficiando a cualquiera).

### 4.2 El marco en Argentina 🟡

- Existe la **Ley 26.653** de accesibilidad web. Lo que plantea, como mínimo, es que las páginas del Estado deben cumplir las normas de accesibilidad. (La cátedra aclaró explícitamente que **no te van a preguntar el número de la ley** — lo que importa es el concepto.)
- En el marco de esa ley se creó el **Observatorio de Accesibilidad Web** (argentina.gob.ar/observatorio-de-accesibilidad-web), que tiene:
  - **Criterios de accesibilidad web**, basados en la **W3C** (el consorcio que define los estándares web — "si no la conocen, conózcanla").
  - **Recomendaciones y guías** — documentación legible.
  - **Herramientas de evaluación**.
- **WAVE (wave.webaim.org):** herramienta que evalúa qué tan accesible es un sitio. Le pasás una URL y te devuelve métricas: errores de contraste, alertas, cosas bien hechas, y **cuántas etiquetas ARIA tiene** la página. En la demo la corrieron contra el sitio de Argentina. **Recomendación explícita de la cátedra: jugá con WAVE contra la web de tu propio TP** para ver qué tan accesible es lo que estás entregando.

### 4.3 Etiquetas ARIA 🔴

**Qué son:** atributos que se agregan a elementos HTML para **darles una semántica acorde, que pueda ser interpretada por las tecnologías de asistencia, *cuando no exista otro mecanismo***. Esa última cláusula en cursiva es importante y conecta con la primera regla (4.4).

Ejemplo de la slide — un div haciendo de barra de progreso:

```html
<div
  id="percent-loaded"
  role="progressbar"        <!-- ROL: le dice a la tecnología de asistencia QUÉ ES esto -->
  aria-valuenow="75"        <!-- estado actual: 75% -->
  aria-valuemin="0"         <!-- valor mínimo posible -->
  aria-valuemax="100">      <!-- valor máximo posible -->
</div>
```

Un `div` no significa nada; con `role="progressbar"` y los `aria-value*`, un lector de pantalla puede anunciar "barra de progreso, 75%". Le devolviste el significado que el div no tenía.

Ejemplos reales que mostraron inspeccionando el sitio de Argentina:

- Un botón con `aria-label="Ingresar a Mi Argentina"`.
- Un link cuyo `aria-label` refleja el destino.
- La barra de búsqueda con `aria-label="Buscar trámites, servicios o áreas"`.

**Pregunta que surgió en clase y vale oro:** *si el botón ya es semántico por sí mismo (`<button>`), ¿por qué también lleva aria-label?* Porque una página puede tener **muchos botones**: todos son semánticamente "botón", pero necesitás diferenciarlos entre sí. El label agrega la capa extra de semántica que los distingue.

**Otra pregunta de clase:** *¿el texto alternativo de las imágenes (`alt`) es una etiqueta ARIA?* No — `alt` es un atributo propio de HTML que también ayuda a los lectores de pantalla cuando la imagen no carga o no puede verse. Una misma imagen puede tener `alt` **y además** etiquetas ARIA. Son mecanismos complementarios.

**Reglas prácticas para usar ARIA:**

- Los roles y atributos ARIA **están predefinidos**: hay un glosario oficial. **No te pongas creativo inventando roles** — quien los lee es un robot que solo entiende los estándares. Buscá en el glosario el que más se asemeje a lo que querés modelar.
- Con más razón los `div` y `span` (que no tienen semántica propia) deben llevar etiquetas ARIA si los estás usando para algo con significado.
- **Para el TP: las etiquetas ARIA tienen que estar.** Lo van a revisar. (Y de hecho la Entrega del frontend lista accesibilidad — contrastes, etiquetas ARIA, navegación por teclado — entre los requerimientos no funcionales.)

### 4.4 La primera regla de ARIA 🔴🔴

Textual de la slide (y de la documentación oficial):

> **"Si puede usar un elemento o atributo HTML nativo con la semántica y el comportamiento que necesita ya integrado, en lugar de reutilizar un elemento y agregar un rol, estado o propiedad de ARIA para hacerlo accesible, hágalo."**

Traducido: **HTML nativo primero, ARIA como último recurso.** Si necesitás un botón, usá `<button>` — no un `<div>` con `role="button"`. Si necesitás una tabla, usá `<table>` — no un div disfrazado con roles. ARIA existe para *cuando no hay otro mecanismo*, no para parchear HTML mal elegido.

Volviendo al Ejemplo 1 de la clase: el `<div id="boton1">Botonazo</div>` y el `<div id="tabla">Tabla</div>` son exactamente el anti-patrón. Lo semánticamente correcto no es agregarles ARIA — es usar `<button>` y `<table>` de entrada.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué son las etiquetas ARIA y cuándo deben usarse?*
> Son atributos que se agregan a elementos HTML para darles una semántica que pueda ser interpretada por tecnologías de asistencia (como lectores de pantalla), **cuando no exista otro mecanismo nativo**. Incluyen roles (`role="progressbar"`), estados y propiedades (`aria-valuenow`, `aria-label`). Su uso está regido por la **primera regla de ARIA**: si existe un elemento o atributo HTML nativo con la semántica y el comportamiento necesarios ya integrados, debe usarse ese elemento en lugar de reutilizar uno genérico y agregarle ARIA. Es decir: HTML semántico nativo primero; ARIA solo como complemento o último recurso.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué es importante usar HTML semántico en lugar de contenedores genéricos como `<div>` y `<span>`?*
> Porque los contenedores genéricos no tienen significado, y el significado del documento es lo que permite: (1) **accesibilidad** — que lectores de pantalla y tecnologías de asistencia interpreten y comuniquen la estructura de la página a personas con discapacidad; (2) **SEO** — los motores de búsqueda entienden mejor el contenido y posicionan mejor la página; (3) **funcionalidad del browser** — por ejemplo, el autocompletado correcto de formularios. `<div>` y `<span>` deben reservarse para los casos donde no existe un tag con la semántica adecuada, y en ese caso compensarse con etiquetas ARIA.

---

## Checkpoint — Parte 1

Respondé sin mirar el apunte. Si dudás en alguna, volvé a esa sección.

1. ¿Qué es UI y qué es UX? ¿En qué se diferencian y cómo se relacionan? Dá un ejemplo de cada una.
2. Nombrá tres tipos de interfaces de usuario además de la gráfica.
3. ¿Qué define HTML y qué NO define? ¿Qué tecnología se encarga de lo que HTML no define?
4. Dibujá la anatomía de `<a href="https://google.com">Ir a google</a>` nombrando cada parte (type, attribute, attribute data, content, end tag).
5. ¿Qué va en el `<head>` y qué va en el `<body>`? ¿Cuál lee primero el navegador y con qué patrón del backend se relaciona esto?
6. ¿Qué características debe cumplir el atributo `id` y para qué tres cosas sirve?
7. ¿Qué son `<div>` y `<span>` y cuál es el problema de abusar de ellos? Nombrá las tres razones por las que importa la semántica.
8. Nombrá cinco tags semánticos de HTML5 y qué representa cada uno.
9. ¿Qué es la Ley 26.653 y qué herramienta online permite evaluar la accesibilidad de un sitio?
10. ¿Qué son las etiquetas ARIA? ¿Qué es un `role`? ¿Por qué un `<button>` (ya semántico) puede necesitar igualmente un `aria-label`?
11. Enunciá la primera regla de ARIA y explicala con el ejemplo del "div botonazo".

---

**Qué viene en la Parte 2:** CSS (selectores, especificidad, cascada), JavaScript en el browser, el DOM y su API, y todo el código de la clase comentado línea por línea — incluida la comparativa entre la versión que se escribió en vivo y la versión "resuelta" del material.

**FIN DE LA PARTE 1**
