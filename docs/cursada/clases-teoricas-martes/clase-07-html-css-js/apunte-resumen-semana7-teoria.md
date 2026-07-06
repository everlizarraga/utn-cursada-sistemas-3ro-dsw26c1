# Apunte Resumen — Semana 7 Teoría

## Intro a Frontend: UI/UX, HTML, Accesibilidad, CSS, JavaScript y DOM

> **Propósito:** repaso de repetición espaciada. Cubre **todos** los puntos del apunte maestro (partes 1 y 2) en forma condensada. Marcas: 🔴🟡🟢 = importancia | 🎯 = esencial para aplicar (TP/ejercicios) | 📘 = contexto para parcial.

---

## Info operativa 📘

- 19/05: sin clase (mesas de finales). 26/05: **Entrega 2 del TP**. El documento del TP trae las entregas 2, 3 y 4 juntas.
- Esta clase **no** es lo que se usa directo en la entrega frontend (eso va con React/Next) — es la base para entender qué pasa por detrás. Talleres de sábado la repasan.
- Avisar por Discord al terminar de subir correcciones de la Entrega 1.
- Notas: cada entrega = aprobado/desaprobado. Nota final del TP (post entrega 4) = ponderación de entregas + **nota individual** (sale de commits + coherencia con el parcial).
- **Parcial = extensión escrita del TP**: ante un requerimiento nuevo (ej. histórico: agregar wishlist al TP tipo MercadoLibre), justificar por escrito qué services, controllers, rutas (verbo HTTP justificado), validaciones, pantallas y accesibilidad agregarías a TU TP. Sin codear (a lo sumo una mini-función). Corrige tu propia comisión. Recordá: parcial sáb 27/06, recu 11/07.

---

# PARTE 1 — UI/UX, HTML y Accesibilidad

## 1. Qué es el frontend 🟢📘

La interfaz que ve y con la que interactúa el usuario. Para el desarrollador es más: tecnologías, patrones, diseño, comunicación, **accesibilidad**.

## 2. UI vs UX 🟡📘

- **UI (User Interface):** la interfaz visual concreta — botones, íconos, textos, navegación. Tipos: gráfica, voz, línea de comandos, táctil, realidad aumentada.
- **UX (User Experience):** la **percepción** del usuario sobre el producto/sistema/espacio; ligada a emociones y sensaciones. Se estudia y se mide con pruebas de usuarios (→ plata).
- Ejemplos UX: botón cancelar rojo (convención cultural; invertirla = antiintuitivo), notificaciones con color coherente, layout de MercadoLibre, golosinas en la línea de caja del súper, psicólogos en equipos UX (Despegar).
- Relación: conceptos **distintos** pero **complementarios** — la UI condiciona la UX; no diseñar UI sin ojo en UX.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia entre UI y UX?*
> **UI (User Interface)** es la interfaz visual concreta con la que el usuario interactúa: botones, textos, imágenes, navegación. Existen distintos tipos: gráfica, de voz, de línea de comandos, táctil, de realidad aumentada. **UX (User Experience)** es la percepción que el usuario tiene sobre el producto o sistema; está ligada a sus emociones y sensaciones al usarlo. Son conceptos distintos pero complementarios: la UI condiciona la UX, y un buen producto requiere diseñarlas en conjunto — no se debería construir una interfaz sin considerar la experiencia que produce.

## 3. HTML 🔴

### 3.1 Qué es 🔴📘

**HyperText Markup Language.** Componente más básico de la web; **define estructura** (qué hay y dónde), **no apariencia** (eso es CSS). Toda web, hecha con lo que sea, termina bajando a HTML (analogía: como todo termina en Assembler) — verificable con el inspector.

### 3.2 Anatomía del tag 🔴🎯

```html
<h1>Hola mundo</h1>
<!-- start tag | content | end tag -->

<a href="https://google.com">Ir a google</a>
<!-- a = type | href = attribute | "https://..." = attribute data (URL o path)
     "Ir a google" = content (lo único visible) | </a> = end tag con matching type -->
```

### 3.3 Ejemplo 1 🎯

```html
<html>                                  <!-- raíz de todo archivo HTML -->
  <head>
    <title>Nuestra web</title>          <!-- se ve en la PESTAÑA, no en la página -->
  </head>
  <body>
    <h1>Un titulito</h1>                <!-- h1 = heading MÁS grande -->
    <h6>Un titulazo</h6>                <!-- h6 = el más chico. Jerarquía: h1 a h6 -->
    <div id="boton1">Botonazo</div>     <!-- anti-patrón a propósito: div haciendo de botón -->
    <p>Loremipsun saracatunga</p>
    <ol>                                <!-- ordered list: numera SOLA (1, 2, 3) -->
        <li id="primero">Primer elemento</li>
        <li id="segundo">Segundo</li>
        <li id="tercero">Tercero</li>
    </ol>
    <div id="tabla">Tabla</div>         <!-- anti-patrón: div haciendo de tabla -->
  </body>
</html>
```

### 3.4 El atributo `id` 🔴🎯

Cualquier elemento puede tenerlo; debe ser **único en la página**. Usos: (1) testing — encontrar el elemento puntual; (2) estilos CSS por `#id`; (3) manipulación desde JS — `getElementById`.

### 3.5 head vs body 🟡📘

`head` = **metadatos** ("los datos de los datos"): title, links a CSS, scripts. `body` = contenido renderizado. El navegador **lee primero el head** — mismo patrón que los headers de un request HTTP (Content-Type antes que el body). Cada cosa en su lugar: semántica + carga correcta.

### 3.6 HTML semántico 🔴📘

`<div>` y `<span>` = contenedores genéricos **sin significado**; abusar de ellos le quita significado al documento. Usar el tag que corresponde:

| Cosa | Tag 🎯 |
|---|---|
| Encabezado / navegación / pie | `<header>` `<nav>` `<footer>` |
| Contenido principal / artículo / sección / lateral | `<main>` `<article>` `<section>` `<aside>` |
| Imagen con contexto / botón / tabla | `<figure>` `<button>` `<table>` |

**Por qué importa (las 3 razones evaluables):** (1) **accesibilidad** — lectores de pantalla interpretan la estructura; (2) **SEO** — los buscadores entienden y rankean mejor (aparte existe la publicidad paga); (3) **autocompletado** — con los tags/atributos correctos de formularios (HTML5) el browser llena cada campo donde va.

Advertencias: los divs **ocupan espacio** (tienen sus borders/paddings — envolver cosas mueve el layout); divs se van a usar igual — minimizar y compensar con ARIA. 🟢 Mencionados de pasada: grid de 12 columnas (se ve con React), `<hr>`, `<section>`.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué es importante usar HTML semántico en lugar de contenedores genéricos como `<div>` y `<span>`?*
> Porque los contenedores genéricos no tienen significado, y el significado del documento es lo que permite: (1) **accesibilidad** — que lectores de pantalla y tecnologías de asistencia interpreten y comuniquen la estructura de la página a personas con discapacidad; (2) **SEO** — los motores de búsqueda entienden mejor el contenido y posicionan mejor la página; (3) **funcionalidad del browser** — por ejemplo, el autocompletado correcto de formularios. `<div>` y `<span>` deben reservarse para los casos donde no existe un tag con la semántica adecuada, y en ese caso compensarse con etiquetas ARIA.

### 3.7 Inspector del browser 🟡🎯

Click derecho → Inspeccionar, o **F12**. Pestaña elementos: el HTML vivo (incluido lo generado por JS) + límites visuales de cada elemento al hacer hover. Pestaña **consola**: "la manera de debuggear en front" — ahí aparecen los errores.

## 4. Accesibilidad y ARIA 🔴

**Señal de examen máxima de la clase: la primera regla de ARIA ya cayó en un parcial; accesibilidad se revisa en el TP y se toma en finales.**

### 4.1 Definición y marco 🟡📘

Accesibilidad = percepción, entendimiento y navegación de sitios web **para personas con y sin discapacidad**. En Argentina: **Ley 26.653** (mínimo: sitios estatales accesibles; no toman el número de ley) → **Observatorio de Accesibilidad Web** (criterios basados en **W3C**, guías, herramientas). **WAVE (wave.webaim.org)** 🎯: evalúa accesibilidad de cualquier URL — errores de contraste, alertas, conteo de etiquetas ARIA. Usarla contra el TP.

### 4.2 Etiquetas ARIA 🔴🎯

Atributos que dan a elementos HTML una **semántica interpretable por tecnologías de asistencia, *cuando no exista otro mecanismo***.

```html
<div id="percent-loaded"
     role="progressbar"      <!-- el ROL dice QUÉ ES -->
     aria-valuenow="75" aria-valuemin="0" aria-valuemax="100"></div>
<!-- lector de pantalla anuncia: "barra de progreso, 75%" -->
```

- `aria-label` en botones/links/búsquedas (ej. "Ingresar a Mi Argentina"). Un `<button>` ya semántico puede llevarlo igual: **diferencia entre muchos botones**.
- `alt` de imágenes **no es ARIA** — atributo HTML complementario para lectores de pantalla; pueden convivir.
- Roles/atributos ARIA **están predefinidos** (glosario oficial): no inventar — los lee un robot que solo entiende el estándar.
- **Para el TP tienen que estar** (lo revisan; la entrega frontend lista accesibilidad entre los requerimientos no funcionales).

### 4.3 Primera regla de ARIA 🔴📘

> **"Si puede usar un elemento o atributo HTML nativo con la semántica y el comportamiento que necesita ya integrado, en lugar de reutilizar un elemento y agregar un rol, estado o propiedad de ARIA para hacerlo accesible, hágalo."**

HTML nativo primero, ARIA último recurso: `<button>` antes que `<div role="button">`. El "div Botonazo" del Ejemplo 1 es el anti-patrón exacto.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué son las etiquetas ARIA y cuándo deben usarse?*
> Son atributos que se agregan a elementos HTML para darles una semántica que pueda ser interpretada por tecnologías de asistencia (como lectores de pantalla), **cuando no exista otro mecanismo nativo**. Incluyen roles (`role="progressbar"`), estados y propiedades (`aria-valuenow`, `aria-label`). Su uso está regido por la **primera regla de ARIA**: si existe un elemento o atributo HTML nativo con la semántica y el comportamiento necesarios ya integrados, debe usarse ese elemento en lugar de reutilizar uno genérico y agregarle ARIA. Es decir: HTML semántico nativo primero; ARIA solo como complemento o último recurso.

---

# PARTE 2 — CSS, JavaScript y DOM

## 1. CSS 🔴

### 1.1 Qué es 🔴📘

**Cascading Style Sheets** — describe **cómo se representan visualmente** los elementos del HTML. **"En cascada"**: los estilos se aplican en simultáneo a varios elementos y se anidan/heredan → reutilización (declarás "botones rojos" una vez, aplica a todos).

### 1.2 Vinculación 🟡🎯

```html
<link href="styleEjemplo2.css" rel="stylesheet" type="text/css" />
<!-- en el head. href = ubicación | rel = relación (hoja de estilo) | type = tipo de contenido -->
```

Inline en las etiquetas se puede, pero el estándar es archivo `.css` aparte — misma **separación de responsabilidades** del backend.

### 1.3 Sintaxis y los 4 selectores 🔴🎯

```css
p           { color: red; }   /* DE ELEMENTO: todos los <p>. selector { property: value; } = declaration */
#op1        { color: red; }   /* POR ID (#): el elemento único con ese id */
.list-element { color: red; } /* DE CLASE (.): todos los que compartan la clase (agrupa, incluso tags distintos) */
p:hover     { color: red; }   /* PSEUDOCLASE (:): según ESTADO — hover = mouse encima */
```

Criterio de elección: ¿todos los de este tipo / este grupo / este puntual / según estado? Ojo con elemento: `li { }` alcanza **todas** las listas de la página.

### 1.4 Ejemplo 2 🎯

```css
/* styleEjemplo2.css — los tres accesos */
div {
    color: red;                 /* color = pinta el TEXTO; la caja se pinta con background-color */
}
#banner2 {
    color: blue;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;  /* fallbacks en orden */
    border: 3px;                /* ⚠️ solo grosor: sin estilo de línea NO se dibuja (falta: solid black) */
}
.list-element {
    color: red;
    text-align: center;
    background-color: yellow;
    padding: 3rem;              /* espacio INTERNO contenido↔borde — "todo se expandió" */
}
```

(HTML asociado: los tres `<li>` comparten `class="list-element"` y cada uno tiene su id `op1/op2/op3`; divs `banner1`/`banner2`.)

### 1.5 Precedencia y especificidad 🔴🎯

1. **`!important`** pisa todo (por eso es mala práctica salvo extremos).
2. **Especificidad: ID > clase > elemento.**
3. A igual especificidad, gana la **última** declarada.

El inspector muestra qué regla aplica y cuáles quedaron pisadas (tachadas).

### 1.6 Herencia 🟡📘

Propiedades **tipográficas** (`color`, `font-family`, `text-align`) **se heredan** del contenedor a los descendientes (salvo que las pisen). Propiedades de **caja** (`border`, `padding`, `margin`, `background-color`) **no se heredan**. Por eso "estilar el div de afuera" a veces se propaga y a veces no.

🟢📘 De pasada: con CSS solo se hacen **animaciones** (spinners, loaders, hasta jueguitos). No se ve en la materia; investigarlo es opcional.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué tipos de selectores CSS existen y cómo se resuelve el conflicto cuando varias reglas aplican al mismo elemento?*
> Hay cuatro tipos de selectores básicos: **de elemento** (`p { }`, aplica a todos los tags de ese tipo), **por ID** (`#miId { }`, aplica al elemento único con ese id), **de clase** (`.miClase { }`, aplica a todos los elementos que compartan esa clase) y **de pseudoclase** (`p:hover { }`, aplica según el estado del elemento). Cuando varias reglas alcanzan al mismo elemento, la precedencia es: (1) `!important` pisa todo; (2) a igualdad, gana la mayor **especificidad**: ID > clase > elemento; (3) a igual especificidad, gana la regla declarada última.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué CSS se llama "en cascada"?*
> Porque los estilos se pueden aplicar en simultáneo a varios elementos del HTML y se pueden anidar: una regla declarada una vez (por elemento o por clase) "cae en cascada" sobre todos los elementos que coincidan con el selector, e incluso ciertas propiedades se heredan de un contenedor a sus descendientes. Esto permite reutilizar estilos en lugar de declararlos elemento por elemento.

## 2. JavaScript en el frontend 🟡

### 2.1 Rol 🟡📘

**Agrega comportamiento dinámico al HTML estático.** Metáfora Lego: HTML = capa estructural, CSS = capa de presentación, JS = capa interactiva. **"Lenguaje hippie"** (textual de la slide): **no tipado** — una variable puede ser string, número o función, y los errores aparecen en runtime (vs TypeScript, "el hermano que sí es tipado"). El `;` no es obligatorio pero no hace mal.

### 2.2 Dónde vive 🟡🎯

Inline entre `<script>...</script>` (etiqueta HTML más), o archivo `.js` externo: `<script src="./archivo.js"></script>`. Mismo criterio de separación que el CSS.

## 3. El DOM 🔴

### 3.1 Definición 🔴📘

**Document Object Model:** lo **genera el browser a partir del HTML**; representa el documento como **árbol de nodos y objetos estructurados con propiedades y métodos**. Raíz `<html>` → `head`/`body` hermanos → elementos/textos/atributos colgando. El browser lo expone a JS como el objeto global **`document`** → consultarlo y modificarlo actualiza la página **al instante, sin recargar**.

**Imagen mental clave:** árbol **vivo**. `append` = entra una rama (y se ve); `remove` = se va (y desaparece). Crear un elemento **no lo muestra**: hasta colgarlo de algo que ya esté en el árbol, existe suelto e invisible.

### 3.2 ¿Por qué aprenderlo si React lo abstrae? 🟡📘

Por **debugging** — mismo argumento que promises/async: React lo toca por detrás; cuando algo no se renderiza, entender la base te deja ir al inspector y diagnosticar.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es el DOM?*
> El **Document Object Model** es la representación que el browser genera a partir del HTML: un árbol de nodos y objetos estructurados que tienen propiedades y métodos. El browser lo expone a JavaScript como el objeto global `document`, lo que permite consultar y modificar dinámicamente la estructura, contenido y atributos de la página sin recargarla. Frameworks como React lo manipulan por detrás; entenderlo es la base para poder debuggear lo que se renderiza.

## 4. API del DOM 🔴🎯

```js
// === document: consultar y crear ===
document.createElement('div')            // crea elemento SUELTO (invisible hasta append)
document.getElementById('root')          // EL elemento con ese id (únicos en la página)
document.getElementsByClassName('clase') // TODOS los de esa clase (colección) — slide tiene typo ('id')
document.querySelector('#add')           // el primero que matchee un SELECTOR CSS (#id, .clase, tag)
document.body                            // acceso directo a tags estructurales (document.htmlTag)

// === elementos: modificar ===
elemento.append(a, b, c)                 // cuelga ADENTRO, al final; acepta varios
elemento.setAttribute('id', valor)       // setea cualquier atributo
elemento.textContent                     // texto interno (lectura/escritura)
elemento.value                           // LO QUE TIPEÓ EL USUARIO en un input
elemento.className                       // el atributo class
elemento.focus()                         // cursor al elemento (UX en inputs)
elemento.remove()                        // saca del árbol → desaparece ya
elemento.addEventListener('click', () => {})  // comportamiento ante eventos
```

Distinciones de la clase: obtener el elemento (`getElementById`) ≠ obtener lo tipeado (`.value`) — primero el objeto, después su propiedad. Submit de formulario ≠ leer values sueltos: en el TP, el evento HTML se **mapea a JSON** y viaja al backend en un request.

## 5. Ejemplos de DOM 🔴🎯

### 5.1 Ejemplo 3 — crear e inyectar

```html
<body>
  <div id="root"></div>                           <!-- único HTML estático -->
  <script>
    setTimeout(() => {                            // a los 4 seg (demuestra DOM dinámico, sin recargar)
      const div = document.createElement('div')   // 1. crear (suelto)
      div.textContent = 'Buenas!!!'               // 2. texto
      div.className = 'container'                 // 3. clase
      const root = document.getElementById('root')// 4. buscar el destino en el árbol
      root.append(div)                            // 5. colgar → recién acá se ve
    }, 4000)
  </script>
</body>
```

### 5.2 Ejercicio DOM — todo dinámico

```html
<body>
  <script>
    const divRoot = document.createElement('div');  // root suelto
    divRoot.setAttribute('id', 'root');
    const divBuenas = document.createElement('div')
    divBuenas.textContent = 'Buenas!!!'
    divBuenas.setAttribute('id', 'buenas');
    divRoot.append(divBuenas)                       // anidado... pero TODO sigue suelto (mini-árbol en el aire)
    document.body.append(divRoot)                   // entra al documento → se ve
  </script>
</body>
```

Moraleja: armás estructuras enteras en memoria; nada se ve hasta el append final contra algo del documento. `document.body` te da el body directo.

## 6. Ejercicio final: tabla de precios 🔴🎯

HTML estático: `<table id="tabla">` con una fila `<tr>` de `<th>` (Id/Producto/Precio); 3 inputs con id (`inputId` con `type="number" min="0"` — ayuda de UI, **no** validación real; `placeholder` = texto gris de ayuda); botones `add` y `remove`. Pieza clave: **`<td>` (table data)** — fila nueva = `<tr>` con varios `<td>`.

### 6.1 JS versión de clase

```js
const botonAgregar = document.getElementById('add');     // el botón se busca UNA vez

botonAgregar.addEventListener('click', () => {
  const fila = document.createElement('tr');             // fila nueva (suelta)

  const idProd = document.getElementById('inputId');     // input (objeto entero)
  const idData = document.createElement('td');           // su celda
  idData.textContent = idProd.value;                     // celda = lo tipeado
  fila.setAttribute('id', idProd.value);                 // ⭐ la fila toma como id el id del producto
                                                         //    (es lo que permite borrarla después)
  idProd.value = '';                                     // ⚠️ limpiar DESPUÉS de usar el value 2 veces
                                                         //    (si limpiás antes → id vacío)
  const descrip = document.getElementById('inputDescrip');
  const descripData = document.createElement('td');
  descripData.textContent = descrip.value;
  descrip.value = '';

  const precio = document.getElementById('inputPrecio');
  const precioData = document.createElement('td');
  precioData.textContent = precio.value;
  precio.value = '';

  fila.append(idData, descripData, precioData);          // celdas adentro de la fila (varios args)
  idProd.focus();                                        // UX: foco al primer input
  const tabla = document.getElementById('tabla');
  tabla.append(fila);                                    // → recién acá aparece
})

const botonBorrar = document.getElementById('remove');
botonBorrar.addEventListener('click', () => {
  const idABorrar = document.getElementById('inputId');
  const filaABorrar = document.getElementById(idABorrar.value)  // ⭐ se lo pido a DOCUMENT (conoce todo
                                                                //    el árbol; ids únicos en la página)
  filaABorrar.remove()                                          // fuera del árbol → desaparece
  idABorrar.value = ''
  idABorrar.focus()
})
```

Por qué variables en vez de crear al vuelo: legibilidad — podés asignar value/textContent/clase y el código se entiende en 2 meses. Por qué el botón afuera del listener y los values adentro: el botón no cambia; los values cambian en cada carga.

### 6.2 Comparativa: versión clase vs versión resuelta 🟡🎯

La "resuelta" (`<script src="./ejercicioCompletoResuelto.js">`) difiere a propósito:

| Aspecto | Clase (inline) | Resuelta (archivo) |
|---|---|---|
| JS | `<script>` inline | archivo externo + `src` (separación de responsabilidades) |
| Tabla | buscada en cada click | constante global, una vez (más eficiente) |
| Botón add | `getElementById('add')` | `querySelector('#add')` (equivalente; acepta selector CSS) |
| Orden | crea y llena celda por celda → arma fila → append final | arma estructura vacía → **append ya** → llena después (el DOM es mutable en caliente) |
| Clase CSS | no agrega | `nuevaTr.classList.add("child")` → activa `.child:hover` (`classList.add` SUMA sin pisar; `className =` reemplaza) |
| `focus()` | en agregar | solo en borrar |

Moraleja: no hay un único orden correcto. Invariante: crear suelto → configurar (antes o después de montar) → colgar para que exista → encontrar por id para modificar/borrar.

### 6.3 CSS de yapa 🟢🎯

```css
html { font-family: Arial, Helvetica, sans-serif; }  /* en la raíz → se HEREDA (tipográfica) */
h2 { text-align: center; }
table, td, th { border: 1px solid black; }           /* selector MÚLTIPLE (coma); border completo */
table { border-collapse: collapse;                   /* bordes dobles → una línea */
        width: 100%; margin-bottom: 10px; }
td { text-align: center; }
th { background-color: rgb(247, 190, 117); }         /* rgb(0-255 cada canal) */
th, td { padding: 7px; }
.child:hover { background-color: rgba(255,127,80,0.465); }  /* clase+pseudoclase; rgba = rgb + alpha */
#button-container { margin: 10px 0 6px 0; }          /* arriba derecha abajo izquierda */
```

### 6.4 Limitaciones del ejercicio 🟡📘

Explícitamente sin resolver ("investíguenlo"): (1) sin validación de vacíos → filas vacías; (2) sin chequeo de ids duplicados → `getElementById` devuelve el primero; (3) borrar id inexistente → `getElementById` da `null` → `null.remove()` explota en consola. 🟢📘 Seguridad: inputs sin validar/sanitizar → **XSS**/inyección. Validar en **frontend Y backend** (recordá: en back ya lo hacés con Zod); los frameworks sanitizan bastante en automático.

## 7. No subestimar la trinidad 🟢📘

50 proyectos hechos solo con HTML+CSS+JS: `github.com/bradtraversy/50projects50days` (demos: `50projects-50-days.netlify.app`). Código libre; inspiración opcional para el TP.

---

**FIN DEL APUNTE RESUMEN — SEMANA 7 TEORÍA**
