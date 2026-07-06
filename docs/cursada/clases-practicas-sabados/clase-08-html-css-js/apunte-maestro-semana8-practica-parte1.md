# Apunte Maestro — Semana 8 Práctica, Parte 1

## HTML: la estructura del documento

> **Semana 8 — Taller de Front básico (sábado) — Lideró: Rodrigo (ayudante), coordinó: Eze**
>
> **Sobre esta parte:** primera de tres del apunte de la práctica de la semana 8. La clase fue un taller casi 100% en vivo: se armó de cero una landing page completa para una concesionaria ficticia ("Car Zero") y, en el camino, se recorrió todo HTML y CSS aplicado. Esta Parte 1 cubre **HTML**: qué es, cómo se estructura un documento, y todas las etiquetas que aparecen en la página. La **Parte 2** entra en CSS (selectores, cascada, especificidad, modelo de cajas) y la **Parte 3** en el layout (Flexbox, posicionamiento, responsive con media queries) más el recorrido del CSS final completo.
>
> **Qué hay y qué no hay acá:** todo lo de HTML vive en este archivo, incluyendo el HTML completo de Car Zero comentado al final. Los estilos los vas a ver en las Partes 2 y 3. Como del lado de teoría (semana 7) ya viste la intro conceptual a HTML/CSS, acá no repito definiciones flotantes: esto es la **bajada a las manos**, viendo cómo cada concepto se vuelve código real.

---

## Info operativa 📘

- **Formato de la clase:** taller práctico, código en vivo. Lideró Rodrigo (ayudante); Eze coordinó. La fecha no se mencionó explícitamente en la clase, así que no la fijo acá.
- **El repo se comparte:** Rodrigo dijo que iba a subir todo el código a un repo para que puedan jugar y toquetear. El proyecto que tenés (`Taller-HTML-CSS`) es la **versión limpia y terminada** de la página — un poco más completa que lo que se tipeó en vivo.
- **Faltan imágenes en el repo:** el código referencia varias imágenes que no están en el zip (`carzero-logo.png`, `auto.jpg`, los `.png` de servicios, etc.). Si abrís `index.html` tal cual, esas imágenes no van a cargar. No afecta para nada el aprendizaje: el valor está en el código.
- **Hay un desafío escondido del profe** en el CSS (lo resolvemos en la Parte 3): "encontrar por qué la página se desconfigura cuando se achica el viewport". Tené presente que existe; te lo planteo y lo resuelvo cuando lleguemos a responsive.
- **Dónde encaja esto en el TP:** ⚠️ ojo con esto. Este taller es la **base conceptual** del frontend, pero la **entrega de frontend del TP NO se hace con HTML/CSS pelado** — va con React + Next.js + Axios (lo vas a ver en las clases siguientes). Esto que ves hoy es lo que corre **por debajo** de React: React, al final del día, escupe HTML y CSS. Entender esto bien hace que React después no sea magia.

---

## 0. De dónde venís y dónde te deja esta clase

Venís de varias semanas de **backend**: armaste una API REST en capas (Controller → Service → Repository), con Express, validaciones, manejo de errores y, hace poco, persistencia con MongoDB/Mongoose. Todo eso es lo que pasa del lado del **servidor**: el cliente pide, vos respondés con datos (JSON).

> **Recordá que** (de la teoría de la semana 7 y de backend): en el modelo cliente-servidor, el **frontend** es lo que ve y toca el usuario en su navegador. Hasta ahora vos construiste el lado que *responde*. Esta clase arranca el lado que *se ve y se toca*.

Esta clase te deja con la capacidad de **estructurar una página web con HTML**: pararte frente a un diseño y traducirlo a una jerarquía de etiquetas que el navegador pueda renderizar. No vas a salir haciendo páginas profesionales de una (eso requiere práctica), pero sí vas a entender **el sistema completo**: cómo el navegador interpreta un documento, qué es cada pieza, y cómo se anidan unas dentro de otras.

La idea rectora, que vale la pena fijar desde el inicio:

> **HTML define la estructura (el esqueleto). CSS define la presentación (la piel y la ropa). JavaScript define el comportamiento (los músculos).** Hoy y en las Partes 2-3 nos ocupamos de los dos primeros. El tercero ya lo conocés del lado del lenguaje; del lado del navegador lo vas a ver más adelante.

---

## 1. Qué es HTML (y qué no es) 🔴

**HTML** = *HyperText Markup Language* — lenguaje de marcado de hipertexto. Lo creó Tim Berners-Lee a fines de los '80 / principios de los '90, junto con la Web y el HTTP, originalmente para **compartir documentos científicos**. Esa herencia explica mucho de cómo funciona: nació para *estructurar texto*, no para programar.

Dos palabras clave en el nombre:

- **Marcado (markup):** no escribís lógica, *marcás* el texto. Le decís al navegador "esto es un título", "esto es un párrafo", "esto es una imagen". Vos no dibujás nada; etiquetás contenido y el navegador decide cómo mostrarlo.
- **Hipertexto:** texto con enlaces que saltan a otros documentos. Es lo que convierte páginas sueltas en una *web*.

> **🔴 Punto central — HTML no es un lenguaje de programación.** No tiene lógica: no hay `if`, no hay loops, no hay variables. No podés "calcular" nada con HTML. Es declarativo y estático: describís *qué* hay, no *qué hacer*. La lógica la pone JavaScript. Esta distinción es de las que conviene tener clavada.

Un detalle que sorprende: la **estructura** del HTML cambió poquísimo en 30 años. Se agregaron etiquetas, sí, pero el modelo de "abrir etiqueta, poner contenido, cerrar etiqueta" es el mismo desde el día uno. Lo que evolucionó muchísimo fue la *presentación* (CSS) y el *comportamiento* (JS).

---

## 2. La etiqueta: anatomía 🔴

La unidad mínima de HTML es la **etiqueta** (tag). Cada etiqueta representa un **elemento** de la página (un título, un párrafo, una imagen…). La mayoría se **abren y se cierran**, y en el medio va el contenido:

```html
<h1>Hola gente</h1>
<!-- ↑ apertura    ↑ contenido    ↑ cierre (la barra / marca el cierre) -->
```

- **Apertura:** el nombre del elemento entre `<` y `>` → `<h1>`.
- **Cierre:** lo mismo pero con una barra → `</h1>`.
- **Contenido:** lo que va entre apertura y cierre. Eso es lo que se va a reflejar en la página.

### Etiquetas auto-cerradas (auto-closing) 🟡

Algunas etiquetas **no tienen contenido**, entonces no se abren y cierran: se cierran en sí mismas. Son las que representan algo que no "envuelve" texto. Las dos que vas a usar siempre:

```html
<img src="logo.png" alt="logo">     <!-- una imagen: no envuelve nada -->
<br>                                  <!-- un salto de línea -->
```

> **Por qué importa:** si tratás de cerrar un `<img>` con `</img>`, el editor ni te lo va a sugerir, porque no corresponde. Saber qué etiquetas son auto-cerradas te evita pelearte con el editor.

### El texto suelto, fuera de etiquetas

Si escribís texto sin ninguna etiqueta, el navegador lo muestra como **texto plano**, sin ninguna estructura. Y acá hay una trampa clásica:

> **🔴 El navegador ignora tus saltos de línea y espacios extra.** Si en el editor apretás Enter tres veces, el navegador lo colapsa: muestra todo seguido. Para forzar un salto de línea visible, necesitás la etiqueta `<br>`. Esto es porque el navegador trata el "espacio en blanco" del código como insignificante — solo le importa la estructura que vos declarás con etiquetas.

---

## 3. La página como árbol de cajas 🔴

Esta es **la** imagen mental que tenés que internalizar, y para vos (pensador sistémico) es la más natural de todas. Hay dos formas de ver lo mismo:

**Como cajas anidadas:** una página es un montón de cajitas, una adentro de otra. El `header` es una caja; adentro hay otra caja con el menú; adentro del menú, cajitas más chicas por cada ítem. Todo es cajas dentro de cajas.

**Como árbol:** hay un tronco (la etiqueta `<html>`, que contiene todo), que se ramifica en ramas grandes (`<head>`, `<body>`), que a su vez se dividen en ramas más chicas y específicas.

```
html  (tronco / raíz)
├── head        (metadatos: no se ve)
└── body        (todo el contenido visible)
    ├── header
    │   ├── img
    │   └── nav
    │       └── ul
    │           ├── li
    │           ├── li
    │           └── li
    ├── main
    │   └── section
    └── footer
```

### Vocabulario de parentesco 🔴

Como es un árbol, se habla en términos de familia, y vas a usar esto **constantemente** (en CSS para apuntar a elementos, y más adelante en JavaScript para recorrer el DOM):

- **Padre:** la etiqueta que contiene a otra. El `ul` es padre de los `li`.
- **Hijo:** la etiqueta contenida. Cada `li` es hijo del `ul`.
- **Hermanos:** etiquetas al mismo nivel, dentro del mismo padre. Los `li` entre sí son hermanos.

> **Para que se note la jerarquía**, cada vez que metés un elemento dentro de otro lo **indentás** (lo tabulás hacia la derecha). El navegador no necesita la indentación, pero vos sí: de un vistazo ves quién contiene a quién. Es la misma higiene que ya aplicás en tu código de backend.

> **🎯 Por qué esto te va a importar después:** todo CSS de layout (Flexbox, que ves en la Parte 3) razona sobre la relación padre-hijo: un contenedor padre dicta cómo se acomodan sus hijos. Y en JavaScript, "acceder al padre / a los hijos" es pan de cada día. Esta estructura de árbol no es un detalle estético: es el modelo de datos de toda página web. Se llama **DOM** (Document Object Model) cuando lo mira JavaScript — lo viste nombrado en la teoría de la semana 7.

---

## 4. El esqueleto de un documento HTML 🔴

Todo documento "bien armado" arranca con la misma estructura mínima. Vamos pieza por pieza:

```html
<!DOCTYPE html>            <!-- "che navegador, esto es HTML (versión moderna)" -->
<html lang="es">           <!-- el tronco. lang="es" = el contenido está en español -->
<head>
    <!-- metadatos: info de la página que NO se ve en pantalla -->
</head>
<body>
    <!-- TODO el contenido visible va acá -->
</body>
</html>
```

- **`<!DOCTYPE html>`:** le avisa al navegador que interprete el documento como HTML moderno. Hoy los navegadores ya lo deducen solos, pero se sigue poniendo por convención y compatibilidad.
- **`<html lang="es">`:** la raíz que engloba todo. El atributo `lang="es"` declara el idioma — sirve para accesibilidad (lectores de pantalla) y para buscadores.
- **`<head>`:** los **metadatos**. Información que la página necesita para funcionar, pero que el usuario no ve directamente (el título de la pestaña, la codificación, el link a los estilos…). Lo vemos en detalle en la sección 5.
- **`<body>`:** **todo lo que se ve**. Acá adentro va el header, el contenido, el footer — toda la página renderizada.

> **Atributos:** fijate que `lang="es"` es un **atributo**: información extra que le agregás a una etiqueta, con la forma `nombre="valor"` adentro de la apertura. Ya viste varios sin nombrarlos así (`src`, `href`, `type`…). Todos siguen el mismo patrón: `nombre="valor"`, entre comillas.

### Comentarios en HTML 🟢

Igual que en cualquier lenguaje, podés dejar notas que no se renderizan:

```html
<!-- Esto es un comentario. No se ve en la página ni afecta la estructura. -->
```

(En CSS los comentarios son distintos: `/* así */`. Importante no mezclarlos — lo vas a ver en la Parte 2.)

---

## 5. El `head`: metadatos 🟡

Dentro del `head` va todo lo que la página necesita "saber" sobre sí misma. Estos son los que aparecen en Car Zero, ya integrados como en el repo real:

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Car Zero</title>
    <link rel="icon" href="carzero-logo.png">

    <!-- Importar fuentes desde Google Fonts (lo detallamos en la Parte 3) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Barlow:..." rel="stylesheet">

    <!-- Conectar nuestra hoja de estilos -->
    <link rel="stylesheet" href="styles.css">
</head>
```

Qué hace cada uno:

- **`<meta charset="UTF-8">`** 🟡: define la **codificación de caracteres**. UTF-8 cubre acentos, ñ, símbolos, etc. Si alguna vez entraste a una página donde en lugar de "configuración" aparecía "configuraci�n", era esto mal definido. **Regla práctica: siempre poné `UTF-8`.**
- **`<meta name="viewport" ...>`** 🔴: clave para **responsive**. Le dice al navegador que ajuste el ancho de la página al ancho real del dispositivo. Sin esto, en un celular la página se ve como una versión mini de la de escritorio. Se escribe siempre igual; lo retomamos en la Parte 3 con media queries.
- **`<title>Car Zero</title>`** 🟢: el texto que aparece en la **pestaña** del navegador. No es un `<h1>` (eso va en el body y se ve en la página); este es el rótulo de la tab. Curiosidad: no es estrictamente un "metadato", pero por convención vive en el `head`.
- **`<link rel="icon" href="...">`** 🟢: el **favicon**, el iconito de la pestaña.
- **Los `<link>` a Google Fonts y a `styles.css`** 🟡: conectan la página con recursos externos. Fijate que `<link>` es **auto-cerrada** (no lleva `</link>`). El atributo `rel` declara el **tipo de relación**: `"stylesheet"` para una hoja de estilos, `"icon"` para el favicon. Cómo conectar el CSS lo vemos a fondo en la Parte 2.

> **Rutas relativas:** en `href="styles.css"` la ruta es simple porque el archivo está al mismo nivel que el `index.html`. Si estuviera en una carpeta, navegás con `/`: por ejemplo `href="img/logo.png"` entra a la carpeta `img` y busca `logo.png`. Es la misma lógica de paths que ya usás en la terminal.

---

## 6. Elementos semánticos 🔴

Acá viene un concepto que **sí** te puede aparecer conceptualmente más adelante (y que conecta directo con accesibilidad y SEO, temas que tocaste en la teoría de la semana 7).

HTML tiene etiquetas con **nombre que describe su rol** en la página. No cambian *cómo se ve* algo (de eso se encarga el CSS); cambian *qué significa* ese pedazo de página:

| Etiqueta | Para qué |
|---|---|
| `<header>` | Encabezado de la página (lo de arriba: logo, menú). |
| `<nav>` | Barra/menú de navegación. |
| `<main>` | El contenido principal de la página. |
| `<section>` | Una sección temática (la sección de autos, la de servicios…). |
| `<footer>` | El pie de página (datos de contacto, legales). |
| `<div>` | Un contenedor **genérico, sin significado**. Una caja para lo que quieras. |

> **🔴 Por qué usar la etiqueta correcta importa (y no da lo mismo).** Técnicamente nada te impide usar un `<footer>` como si fuera el header — el navegador no te lo prohíbe. Pero:
> 1. **Mantenibilidad:** otra persona (o vos en seis meses) lee el código y entiende la página de un vistazo. Es la misma razón por la que en backend separás en capas en vez de tirar todo en un archivo.
> 2. **SEO:** Google y los buscadores le dan peso a la semántica correcta. Un header usado como footer puede bajarte la visibilidad.
> 3. **Accesibilidad:** los lectores de pantalla usan estas etiquetas para que una persona con discapacidad visual navegue la página ("saltar al `<main>`", "leer el `<nav>`"). Sin semántica, la página es una sopa de cajas indistinguibles.

> **🎯 Para el parcial / la justificación del TP:** cuando te pidan justificar accesibilidad o estructura de pantallas, "usé etiquetas semánticas (`header`, `nav`, `main`, `section`, `footer`) para favorecer accesibilidad y SEO" es exactamente el tipo de decisión que esperan que sepas argumentar. No es relleno: es una buena práctica con tres razones concretas atrás.

> **Sobre `<div>`:** es el comodín. No tiene significado propio: es una caja vacía de sentido que usás para **agrupar** cosas y poder estilarlas/posicionarlas en bloque. Cuando ninguna etiqueta semántica encaja, va un `div`. En Car Zero vas a ver `divs` envolviendo grupos justamente para después ponerles un fondo o un layout en conjunto.

---

## 7. Texto: títulos, párrafos, saltos y negrita 🟡

### Títulos: `h1` a `h6`

Seis niveles de título, de más importante (`h1`) a menos (`h6`). Por defecto el navegador les da tamaños decrecientes:

```html
<h1>Título principal</h1>   <!-- el más grande / importante -->
<h2>Subtítulo</h2>
<!-- ... hasta ... -->
<h6>El más chico</h6>
```

> **Ojo con la jerarquía:** los niveles son **semánticos**, no solo de tamaño. Un `h1` es "el título principal de la página"; lo ideal es uno por página. No elijas `h3` "porque me gusta más chico" — para el tamaño está el CSS. Elegí el nivel por importancia y después lo ajustás con estilos.

### Párrafos: `p`

```html
<p>Esto es un párrafo de texto.</p>
```

### Salto de línea: `br`

Auto-cerrada. Fuerza un salto donde el navegador, si no, mostraría todo seguido:

```html
Your new car <br> and everything you need
```

### Negrita: `b`

```html
<b>texto en negrita</b>
```

> **Estilos por defecto del navegador:** todas estas etiquetas vienen con un look "de fábrica" (tamaños, negritas, márgenes). Ese look básico hace páginas feas — pero es solo el punto de partida. **Todo eso lo vas a pisar con CSS** en las Partes 2 y 3. La etiqueta dice *qué es*; el CSS dice *cómo se ve*.

> **Nota honesta sobre `<b>`:** existe también `<strong>`, que significa "importante" (semántico) y se ve igual de negrita. `<b>` es puramente visual. En general se prefiere `<strong>` por semántica, pero en clase se usó `<b>` para ilustrar; tenelo en el radar como un matiz, no como un error.

---

## 8. Links: la etiqueta `a` 🟡

La etiqueta `<a>` (de *anchor*, ancla) crea un **enlace**. Su atributo estrella es `href` (*hypertext reference*), que define **a dónde** navega:

```html
<a href="https://otra-pagina.com">Ir a otra página</a>   <!-- link externo -->
<a href="#servicios">Servicios</a>                        <!-- link interno -->
```

Dos sabores:

- **Externo:** `href` apunta a una URL completa → te lleva a otro sitio.
- **Interno (ancla):** `href="#servicios"` apunta al `id` de un elemento **de la misma página** → te hace *scroll* hasta ahí, sin recargar.

> **Cómo funciona el ancla interna:** ponés `href="#servicios"` en el link, y en algún lado de la página tenés un elemento con `id="servicios"`. Al hacer clic, el navegador se desliza hasta ese elemento. En Car Zero, el ítem "Servicios" del menú hace exactamente esto. (Los `id` los vemos a fondo en la Parte 2.)

> Si ponés un `href` a una URL que no existe, el link "rompe" (te lleva a una página vacía/error). Y si no ponés `href`, el link no te lleva a ningún lado.

---

## 9. Imágenes: `img` 🟡

Las imágenes **no se pegan** dentro del HTML: se **referencian**. La etiqueta `<img>` es auto-cerrada y tiene dos atributos centrales:

```html
<img src="carzero-logo.png" alt="logo">
```

- **`src`** (*source*): la **ruta** a la imagen. Le decís dónde está el archivo.
- **`alt`** (*alternative*): un texto descriptivo con **doble función**:
  1. **Fallback:** si la imagen no carga (ruta rota, archivo movido, sin conexión), el navegador muestra este texto en su lugar.
  2. **Accesibilidad:** los lectores de pantalla **leen el `alt`** para describirle la imagen a quien no puede verla.

> **🎯 Para el parcial / accesibilidad:** poner `alt` descriptivo en las imágenes es una de las prácticas de accesibilidad más citables. "Agregué `alt` a todas las imágenes para soporte de lectores de pantalla" es justo el nivel de justificación que se espera. (Dicho sea de paso: en el repo de Car Zero faltan varias de las imágenes referenciadas — y gracias al `alt`, si la abrieras, verías el texto alternativo en lugar de la imagen rota. Buen ejemplo en vivo de para qué sirve.)

---

## 10. Listas: `ol`, `ul`, `li` 🟡

Dos tipos de lista, y un mismo ítem:

```html
<ol>                    <!-- ordered list: lista ORDENADA (numerada) -->
    <li>Primero</li>    <!-- li = list item -->
    <li>Segundo</li>
</ol>

<ul>                    <!-- unordered list: lista DESORDENADA (con bullets) -->
    <li>Un ítem</li>
    <li>Otro ítem</li>
</ul>
```

- **`<ol>`** (ordered list): numerada (1, 2, 3…).
- **`<ul>`** (unordered list): con viñetas/bullets. "Desordenada" no quiere decir caótica, solo que no está **enumerada**.
- **`<li>`** (list item): cada elemento de la lista. Siempre va **dentro** de un `ol` o `ul` (relación padre-hijo: la lista es el padre, los `li` los hijos).

> **El uso que no esperás:** las listas no son solo para "listas de supermercado". El uso más común en web real es el **menú de navegación**. Cuando ves un header con "Inicio · Servicios · Contacto", por debajo casi siempre es un `<ul>` con un `<li>` por opción. Son varios ítems que pertenecen a lo mismo → lista. En la Parte 2/3 vas a ver cómo a ese `ul` se le saca el estilo de bullets y se lo pone horizontal con Flexbox para que parezca un menú y no una lista.

---

## 11. Formularios 🔴

Acá es donde el frontend se conecta con **tu backend**, así que prestá atención: mucho de esto te va a sonar.

Un formulario junta inputs y los **envía** a algún lado. La etiqueta contenedora es `<form>`:

```html
<form action="your-url" method="post">
    <input type="text" placeholder="Nombre">
    <input type="email" placeholder="Email" required>
    <button type="submit">Enviar</button>
</form>
```

### El `<form>` y sus dos atributos clave 🔴

- **`action`:** la **URL a la que se envían los datos** cuando se manda el formulario. Es decir: **el endpoint de tu backend**.
- **`method`:** el **verbo HTTP** con el que se envía: `post`, `get`, etc.

> **🔴 ¡Esto es tu API!** Cuando el usuario aprieta "Enviar", el navegador arma un **request HTTP** hacia `action`, con el `method` que definiste, llevando todos los datos del formulario. Recordá que del lado del backend vos tenés definidos endpoints que responden a un verbo y una ruta. El formulario es, literalmente, un cliente que le pega a esa ruta. Acá se cierra el círculo cliente-servidor que venís construyendo: vos hiciste el que responde; el `<form>` es uno de los que pide.

### Inputs y sus tipos 🟡

El `<input>` es auto-cerrado, y su atributo `type` define **qué clase de campo** es:

```html
<input type="text" placeholder="Nombre">              <!-- texto libre -->
<input type="email" placeholder="Email" required>     <!-- email (valida formato) -->
<input type="tel" placeholder="Teléfono">             <!-- teléfono -->
<input type="password">                               <!-- oculta lo tipeado (puntitos) -->
<input type="checkbox">                                <!-- tilde: varias a la vez -->
<input type="radio">                                   <!-- opción única entre varias -->
```

Atributos útiles que aparecen en Car Zero:

- **`placeholder`:** el texto gris de guía que ves dentro del campo y desaparece al escribir. No es el valor; es una ayuda visual.
- **`required`:** obliga a completar el campo antes de poder enviar. Si está vacío, el navegador frena el envío y avisa "completá este campo".
- **`name`:** el nombre con el que viaja el dato (y por el que lo levantás del otro lado). En el form de Car Zero algunos inputs no tienen `name` — Rodrigo lo señaló como algo que **debería** estar para poder leer el dato en el backend o en JS.

### `type="email"` y la validación del lado del cliente 🔴

Si ponés `type="email"`, el navegador hace una **primera validación**: al enviar, exige que lo escrito tenga forma de email (que incluya `@`). Pero acá viene lo importante:

> **🔴 La validación del cliente NO es seguridad. Punto.** Todo el HTML/CSS lo puede ver y **modificar** cualquiera desde el navegador (botón derecho → Inspeccionar → tocás lo que quieras). Entonces, basar la seguridad en validaciones del frontend es inútil: el atacante simplemente las saca. La validación del cliente sirve para **mejorar la experiencia** (evitar que alguien mande un email mal tipeado por error), no para proteger nada.
>
> **La validación de verdad va SIEMPRE del lado del servidor** — y eso ya lo sabés hacer: es justo lo que armaste en backend con Zod y las validaciones en el Controller/Service. Regla de oro: **validá en el cliente para UX, validá en el servidor para seguridad.** Las dos cosas, nunca una sola.

> **🎯 Para el parcial:** "validación cliente vs servidor" es un concepto redondo y muy preguntable. Cliente = UX, rápida, insegura (modificable). Servidor = la real, la que no se puede saltear. Ambas conviven.

### `select` y `option`: listas desplegables 🟡

Para un menú desplegable (elegir una opción de varias):

```html
<select name="servicio" required>
    <option value="" selected hidden>Elija una opción</option>  <!-- placeholder -->
    <option value="autos0km">Autos 0km</option>
    <option value="usados">Usados</option>
</select>
```

> **🔴 La trampa del `<option>`: texto visible ≠ valor enviado.** Cada `option` tiene DOS cosas:
> - Lo que está **entre las etiquetas** (`Autos 0km`) → es lo que **ve** el usuario.
> - El atributo **`value`** (`autos0km`) → es lo que se **envía** al backend.
>
> Si te olvidás el `value`, esa opción viaja vacía. El usuario ve "Autos 0km" pero tu servidor recibe nada. Es un bug clásico. Pensá en `value` como el "código interno" y el texto como la "etiqueta para humanos".

> **Heads-up (smell del repo):** en Car Zero, ese `<option>` placeholder dice `disable` en vez de `disabled`. `disable` no es un atributo válido — no hace nada. La intención era deshabilitar la opción guía para que no se pueda seleccionar; con el typo, no se cumple. Es un detalle menor, pero del tipo que tu ojo caza: lo correcto sería `disabled`.

### `textarea` y `button` 🟡

```html
<textarea name="message" placeholder="Escribanos su consulta"></textarea>
<button type="submit">Enviar</button>
```

- **`<textarea>`:** como un `input` de texto, pero para **textos largos** (varias líneas). Ojo: **no** es auto-cerrada, se abre y se cierra.
- **`<button type="submit">`:** el botón que **dispara el envío** del formulario hacia el `action`/`method` que definiste arriba.

---

## El HTML completo de Car Zero (comentado)

Acá está toda la estructura de la página, integrada y comentada. Estudiala como el "todo funcionando": vas a reconocer cada pieza de las secciones anteriores en su lugar real.

```html
<!DOCTYPE html>
<html lang="es">                              <!-- raíz, idioma español -->
<head>
  <meta charset="UTF-8">                     <!-- codificación: acentos y ñ OK -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  <!-- responsive -->
  <title>Car Zero</title>                    <!-- texto de la pestaña -->
  <link rel="icon" href="carzero-logo.png">  <!-- favicon -->

  <!-- Importación de fuentes de Google Fonts (detalle en Parte 3) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Barlow:...&family=Prata&..." rel="stylesheet">

  <link rel="stylesheet" href="styles.css">  <!-- conexión con la hoja de estilos -->
</head>

<body>
  <!-- ===== HEADER: logo + menú de navegación ===== -->
  <header>
    <img src="carzero-logo.png" alt="logo">   <!-- alt = fallback + accesibilidad -->
    <nav>                                      <!-- semántica: barra de navegación -->
        <ul class="navigation-menu">           <!-- el menú ES una lista -->
            <li>Comprar</li>
            <li>Vendé tu auto</li>
            <li>Alquilá</li>
            <li><a href="#servicios">Servicios</a></li>  <!-- ancla interna a id="servicios" -->
            <li>Nosotros</li>
        </ul>
    </nav>
    <img src="menu-icon.png" alt="menu" class="menu-button">  <!-- ícono de menú (se ve solo en mobile) -->
  </header>

  <!-- ===== MAIN: contenido principal ===== -->
  <main>
    <!-- Banner con título sobre imagen de fondo -->
    <div class="car-banner">
        <div class="landing-page-title">
            <h1 class="font-family-prata">Your new car <br>
            and everything you need <br><br>
            In one place.</h1>                 <!-- <br> para los saltos de línea visuales -->
        </div>
    </div>

    <!-- Sección AUTOS: lista de opciones (usados / 0km / plan) -->
    <section class="cars">
        <h4>AUTOS</h4>
        <ul class="car-options-nav">
            <li>
                <img src="used-car.png" alt="used-cars">
                Usados
            </li>
            <li>
                <img src="new-car.png" alt="new car">
                0 Km
            </li>
            <li>
                <img src="car-plan.png" alt="plan de ahorro">
                Plan de Ahorro
            </li>
        </ul>
    </section>

    <!-- Sección SERVICIOS: id="servicios" → destino del ancla del menú -->
    <section class="services" id="servicios">
        <h4>SERVICIOS</h4>
        <ul>
            <li id="seguros" class="font-family-barlow"><p>SEGUROS</p></li>
            <li id="carroceria" class="font-family-barlow"><p>CARROCERIA</p></li>
            <li id="taller" class="font-family-barlow"><p>TALLER <br>Y <br>REPUESTOS</p></li>
            <li id="neumaticos" class="font-family-barlow"><p>NEUMATICOS</p></li>
        </ul>
    </section>

    <!-- Bloque CONTACTO: título + formulario -->
    <div class="flex-row center-flex-row" id="contact-div">
        <h4 class="font-family-barlow-blue">CONTACTO</h4>

        <!-- El form le pega al endpoint "your-url" con POST -->
        <form action="your-url" method="post" id="contact-form" class="flex-column">
            <h5 class="font-family-barlow-blue">Envíenos su consulta</h5>
            <input type="text" placeholder="Nombre">
            <input type="email" placeholder="Email" required>     <!-- valida formato + obligatorio -->
            <input type="tel" placeholder="Teléfono de contacto">

            <select name="servicio" id="servicio" required>
                <option value="" selected hidden>Elija el servicio de su interés</option>
                <option value="autos0km">Autos 0km</option>
                <option value="usados">Usados</option>
                <option value="planAhorro">Plan de Ahorro</option>
                <option value="seguros">Seguros</option>
                <!-- ... resto de opciones, cada una con su value ... -->
            </select>

            <textarea name="message" id="message" placeholder="Escribanos su consulta"></textarea>
            <button type="submit" class="btn">Enviar</button>     <!-- dispara el envío -->
        </form>
    </div>
  </main>

  <!-- ===== FOOTER: legales ===== -->
  <footer>
    <p>Todos los derechos reservados.</p>
    <p>CarZero S.R.L.</p>
  </footer>
</body>
</html>
```

> **Leélo como un árbol:** `body` → `header` / `main` / `footer`. Dentro de `main` → tres bloques (banner, autos, servicios) más el div de contacto. Cada `class` e `id` que ves (`car-banner`, `navigation-menu`, `servicios`…) son **ganchos** que el CSS va a usar para estilar y posicionar. De eso se trata toda la Parte 2: cómo esos ganchos conectan la estructura con los estilos.

---

## Checkpoint

Si podés responder esto sin volver al apunte, la Parte 1 está digerida:

1. ¿Por qué se dice que HTML no es un lenguaje de programación? Dá dos razones.
2. ¿Qué diferencia hay entre una etiqueta normal y una auto-cerrada? Dá un ejemplo de cada una.
3. Explicá la metáfora del árbol: ¿qué es padre, hijo y hermano? ¿Por qué te va a servir esa relación en CSS y en JS?
4. ¿Cuál es la diferencia entre `<head>` y `<body>`? ¿Qué tipo de cosas va en cada uno?
5. ¿Para qué sirve `<meta charset="UTF-8">` y qué pasa si no está?
6. Nombrá cuatro etiquetas semánticas y explicá por qué conviene usarlas en vez de `div` para todo (tres razones).
7. ¿Qué dos funciones cumple el atributo `alt` de una imagen?
8. En la etiqueta `<a>`, ¿qué diferencia hay entre un link interno (`href="#algo"`) y uno externo?
9. En un `<form>`, ¿qué definen `action` y `method`? ¿Cómo se conecta esto con el backend que ya sabés hacer?
10. ¿Por qué la validación del lado del cliente no sirve como medida de seguridad? ¿Dónde va la validación que sí protege?
11. En un `<option>`, ¿qué diferencia hay entre el texto visible y el atributo `value`? ¿Qué pasa si te olvidás el `value`?

---

**FIN DEL APUNTE MAESTRO — SEMANA 8 PRÁCTICA, PARTE 1**

*La Parte 2 arranca con CSS: cómo se conecta a la página, los tres tipos de selector (tag, clase, id), la cascada y la especificidad, y el modelo de cajas (`margin`/`padding`, `display`).*
