# Apunte Maestro — Semana 7 Teoría, Parte 2

## Intro a Frontend: CSS, JavaScript y el DOM

> **Semana 7 — Martes 12/05 — Segunda de dos partes.**
>
> **Sobre esta parte:** cubre la mitad práctica de la clase: **CSS** (sintaxis, selectores, especificidad), **JavaScript en el browser** y la estrella de la noche: **el DOM y su API**, con los tres ejemplos y los dos ejercicios de la clase comentados línea por línea. Cierra con la comparativa entre la versión del ejercicio escrita en vivo y la versión "resuelta" del material — dos formas válidas del mismo código con diferencias jugosas.
>
> **De dónde venís:** la Parte 1 dejó el HTML estructurado y semántico. Esta parte le pone estilo (CSS) y comportamiento (JS). Vos ya manipulaste el DOM en tus entrenamientos previos con técnicas más avanzadas que las de esta clase, así que el foco acá está en la terminología exacta de la cátedra y en los detalles del código que mostraron — que es de donde salen las preguntas.

---

## 1. CSS 🔴

### 1.1 Qué es

**CSS = Cascading Style Sheets**, hojas de estilo en cascada.

- **Describe cómo serán representados visualmente** los elementos definidos en el documento HTML. HTML dice *qué hay*; CSS dice *cómo se ve*.
- **"En cascada"** porque los estilos **se pueden aplicar en simultáneo a varios elementos** del HTML, y **se pueden anidar/heredar**: un estilo declarado una vez puede afectar a todos los botones de la página, estén donde estén — incluso en distintas URLs que compartan la hoja de estilo. Declarás "todos los botones rojos" una vez, y no importa si un botón está arriba, abajo o en otra página: todos lucen igual. Esto es **reutilización**.

### 1.2 Dónde vive el CSS

Se *puede* escribir estilo directamente dentro de las etiquetas HTML (estilos inline), pero **la idea es no embarrarse**: mantener las cosas separadas "por el bien de nuestras mentes y de la humanidad que va a leer la página". El estándar es un **archivo aparte con extensión `.css`**, vinculado desde el `head`:

```html
<head>
  <link href="styleEjemplo2.css" rel="stylesheet" type="text/css" />
  <title>Ejemplo2</title>
</head>
```

- `href` → la ubicación del archivo CSS (lo principal).
- `rel="stylesheet"` → la *relación*: le dice al browser que esto es una hoja de estilo.
- `type="text/css"` → el tipo de contenido. (La cátedra mencionó que alguno de estos atributos no es estrictamente obligatorio en los browsers modernos, pero es la forma completa y correcta de escribirlo.)

Fijate el patrón: es la **misma separación de responsabilidades** que venís aplicando en backend (controller no hace lo del service). HTML = estructura, CSS = presentación, JS = comportamiento. Cada cosa en su archivo.

### 1.3 Sintaxis: anatomía de una regla CSS

```css
p {
  color: red;
}
```

- `p` → el **selector**: a qué elementos aplica la regla.
- `color` → la **property** (propiedad a tocar).
- `red` → el **property value** (el valor).
- `color: red;` completo → la **declaration**.

En lugar de `color` puede ir cualquier propiedad: `padding`, `border`, `font-family`, `background-color`, `margin`, `text-align`, etc.

### 1.4 Los cuatro tipos de selectores 🔴

Tal cual la slide, con la sintaxis exacta:

```css
/* 1. DE ELEMENTO (o etiqueta): aplica a TODOS los <p> de la página */
p {
  color: red;
}

/* 2. POR ID: aplica al ÚNICO elemento con id="op1". Se escribe con # */
#op1 {
  color: red;
}

/* 3. DE CLASE: aplica a TODOS los elementos con class="list-element". Se escribe con . (punto) */
.list-element {
  color: red;
}

/* 4. DE PSEUDOCLASE: aplica a los <p> SOLO cuando están en cierto estado.
      :hover = cuando el mouse está encima */
p:hover {
  color: red;
}
```

Notas de cada uno:

- **Elemento:** el selector es el nombre del tag a secas. Cuidado con el alcance: si seleccionás `li`, aplica a **todas las listas de toda la página**, no solo a la que tenías en mente (esto lo remarcaron en vivo).
- **ID:** prefijo `#`. Como el id es único, apuntás a un elemento puntual.
- **Clase:** prefijo `.`. La `class` es otro atributo que puede ir en cualquier tag, y a diferencia del id **se repite a propósito**: es la forma de *agrupar* elementos distintos para estilarlos juntos. Incluso elementos de tipo distinto: un `<li>` y un `<h1>` con la misma clase reciben el mismo estilo.
- **Pseudoclase:** estado del elemento. `:hover` es la de la clase (mouse encima), y la vas a ver en acción en el CSS del ejercicio final (sección 6.4).

### 1.5 Ejemplo 2 completo de la clase

El HTML:

```html
<html>
  <head>
    <link href="styleEjemplo2.css" rel="stylesheet" type="text/css" />  <!-- vincula la hoja de estilo -->
    <title>Ejemplo2</title>
  </head>
  <body>
    <h1>Título grandote</h1>
    <div id="banner1">Inicio</div>                                <!-- div con id: estilable por #banner1 -->
    <p>loremipsum explicando qué es todo esto wtf</p>
    <ol>
      <li class="list-element" id="op1">Primer elemento</li>      <!-- cada li tiene CLASE compartida + ID propio -->
      <li class="list-element" id="op2">Segundo</li>
      <li class="list-element" id="op3">Tercero</li>
    </ol>
    <div id="banner2">Fin</div>
  </body>
</html>
```

El CSS (`styleEjemplo2.css`), que ejercita los tres accesos:

```css
/* ACCESO POR ELEMENTO: todos los <div> de la página */
div {
    color: red;              /* OJO: 'color' pinta el TEXTO (el contenido), no la caja.
                                Para pintar la caja entera se usa background-color
                                — distinción que se descubrió en vivo en la demo */
}

/* ACCESO POR ID: solo el div de id banner2 */
#banner2 {
    color: blue;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
                             /* lista de fuentes: el browser usa la primera que tenga
                                disponible; las siguientes son fallbacks */
    border: 3px;             /* ⚠️ detalle honesto: esto declara solo el GROSOR.
                                Sin estilo de línea (solid, dashed...) el border
                                no se dibuja. La forma completa sería:
                                border: 3px solid black; */
}

/* ACCESO POR CLASE: los tres <li> que comparten class="list-element" */
.list-element {
    color: red;
    text-align: center;
    background-color: yellow;
    padding: 3rem;           /* espacio INTERNO entre el contenido y el borde de la caja.
                                Al agregarlo en vivo, "todo se expandió" —
                                los li pasaron a ocupar mucho más espacio */
}
```

Lo que pasó en la demo en vivo y conviene retener:

- Pusieron `color` esperando pintar la caja del div y solo cambió el texto → ahí apareció `background-color`.
- Al estilar por clase, **todo lo que compartía `list-element` cambió junto** — y notaron que estilando por elemento (`li`) hubiera afectado cualquier otra lista de la página. Ese es exactamente el criterio para elegir selector: ¿quiero *todos los de este tipo*, *este grupo*, o *este puntual*?
- En el inspector se ve qué reglas aplican a cada elemento, incluidos los estilos compartidos por clase.

### 1.6 Precedencia y especificidad 🔴

Pregunta que surgió en clase: *si un mismo elemento es alcanzado por varias reglas (por elemento Y por id, por ejemplo), ¿cuál gana?* Hay un **orden de precedencia**:

1. **`!important`** — un valor marcado con `!important` pisa todo lo demás. (Justamente por eso, usarlo es mala práctica salvo casos extremos: rompe el sistema de especificidad.)
2. **Especificidad** — gana el selector más específico: **ID > clase > elemento**. Si un `<li>` tiene una regla por elemento (`li { color: red }`) y otra por id (`#op1 { color: blue }`), el id gana porque es más específico.
3. **Orden de aparición** — a igual especificidad, gana la regla que aparece **última** en el archivo.

Tip de la demo: en el inspector, al ver los estilos de un elemento, el browser te muestra qué reglas están aplicando y cuáles quedaron pisadas (aparecen tachadas), e incluso te informa la especificidad del selector.

**Sobre la herencia** (la pregunta del compañero sobre "ponerle estilo a un div y que lo hereden los de adentro): la respuesta precisa, que en clase quedó a medio camino, es que **algunas propiedades se heredan a los descendientes y otras no**. Las tipográficas (como `color`, `font-family`, `text-align`) sí se heredan: las declarás en el contenedor y los hijos las toman, salvo que las pisen con una regla propia. Las del modelo de caja (`border`, `padding`, `margin`, `background-color`) **no se heredan**: cada elemento define las suyas. Por eso "ponerle estilo al div" a veces parece propagarse y a veces no — depende de qué propiedad sea.

🟢 *Mencionado de pasada:* CSS por sí solo es un mundo — con él se hacen **animaciones**: los spinners y loaders que ves girar en las webs suelen ser CSS puro, y hasta se pueden hacer jueguitos sin JavaScript. La cátedra no lo va a ver; lo dejó como invitación a investigar (opcional, hay mucho material en internet).

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué tipos de selectores CSS existen y cómo se resuelve el conflicto cuando varias reglas aplican al mismo elemento?*
> Hay cuatro tipos de selectores básicos: **de elemento** (`p { }`, aplica a todos los tags de ese tipo), **por ID** (`#miId { }`, aplica al elemento único con ese id), **de clase** (`.miClase { }`, aplica a todos los elementos que compartan esa clase) y **de pseudoclase** (`p:hover { }`, aplica según el estado del elemento). Cuando varias reglas alcanzan al mismo elemento, la precedencia es: (1) `!important` pisa todo; (2) a igualdad, gana la mayor **especificidad**: ID > clase > elemento; (3) a igual especificidad, gana la regla declarada última.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué CSS se llama "en cascada"?*
> Porque los estilos se pueden aplicar en simultáneo a varios elementos del HTML y se pueden anidar: una regla declarada una vez (por elemento o por clase) "cae en cascada" sobre todos los elementos que coincidan con el selector, e incluso ciertas propiedades se heredan de un contenedor a sus descendientes. Esto permite reutilizar estilos en lugar de declararlos elemento por elemento.

---

## 2. JavaScript en el frontend 🟡

### 2.1 El rol de JS en la trinidad

La metáfora de la slide (los muñequitos de Lego): **HTML es la capa estructural** (el muñequito en plano, el blueprint), **CSS es la capa de presentación** (el muñequito ya pintado y con flores) y **JavaScript es la capa interactiva** (el muñequito que saluda). JS **agrega comportamiento dinámico a nuestro HTML estático**: hasta acá la página estaba quieta; ahora se empieza a mover.

### 2.2 "Lenguaje hippie de programación"

Así lo define la slide, textual. ¿Por qué hippie? Porque **no es tipado**: podés declarar una variable y que sea un string, después un número, después una función — JS no te dice nada... hasta que explota en runtime. ("A diferencia de su hermano malévolo que sí es tipado" — chiste de la cátedra sobre TypeScript, que vos ya conocés bien de tus entrenamientos. La ironía es que el tipado es justamente lo que te salva de esos errores.)

Detalle de estilo mencionado en vivo: el punto y coma en JS **no es obligatorio**, pero si lo ponés no hace mal y ayuda a delimitar renglones.

### 2.3 Dónde vive el JS

Igual que con CSS, dos opciones:

**Inline**, con la etiqueta `<script>` (que es una etiqueta HTML más):

```html
<body>
  <div id="root"></div>
  <script>
    // acá adentro va código JavaScript directamente
  </script>
</body>
```

**Archivo aparte** con extensión `.js`, referenciado con el atributo `src`:

```html
<script src="./ejercicioCompletoResuelto.js"></script>
```

El criterio es el mismo de siempre: separar responsabilidades. En la clase arrancaron inline (más rápido para demos) y el material "resuelto" muestra la versión con archivo (sección 6.3).

---

## 3. El DOM 🔴

### 3.1 Qué es

**DOM = Document Object Model.**

- Es un documento/objeto que **generan los browsers a partir del HTML**.
- Da una **representación del documento como un árbol de nodos y objetos estructurados que tienen propiedades y métodos**.

El árbol refleja la jerarquía del HTML: el nodo raíz es `<html>`, de ahí cuelgan `<head>` y `<body>` (hermanos, al mismo nivel), del head cuelga el `<title>` con su texto, del body cuelgan los elementos con sus textos y atributos, y así se va abriendo.

La parte linda: **como el DOM es un objeto, le podés mandar mensajes**. El browser se lo expone a JavaScript, y a través de sus métodos podés consultarlo y modificarlo — y la página **reacciona al instante**, sin recargar. Esa es la mecánica detrás de todo comportamiento dinámico.

Una imagen mental que la clase machacó y que ordena todo el código que viene: **el DOM es un árbol vivo**. Cada vez que hacés `append` de algo, aparece una entrada nueva en el árbol (y en pantalla). Cada vez que hacés `remove`, esa rama se va (y desaparece de pantalla). Crear un elemento **no** lo muestra: hasta que no lo colgás de algo que ya está en el árbol, el elemento existe "suelto", invisible.

### 3.2 ¿Por qué aprender el DOM si React lo abstrae? 🟡

Pregunta legítima que la cátedra se auto-respondió: en el día a día (y en el TP) **no vas a tocar el DOM a mano** — React se encarga muy bien de eso. Pero entenderlo importa por el mismo motivo por el que vieron promises y asincronismo antes de usar las abstracciones: **debugging**. Cuando algo no se renderiza o se comporta raro, entender qué pasa por detrás te permite ir al inspector, ver el árbol real, y diagnosticar. React no te hace tocar el DOM, pero **lo toca por detrás**. Si no entendés la base, no podés debuggear la abstracción.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es el DOM?*
> El **Document Object Model** es la representación que el browser genera a partir del HTML: un árbol de nodos y objetos estructurados que tienen propiedades y métodos. El browser lo expone a JavaScript como el objeto global `document`, lo que permite consultar y modificar dinámicamente la estructura, contenido y atributos de la página sin recargarla. Frameworks como React lo manipulan por detrás; entenderlo es la base para poder debuggear lo que se renderiza.

---

## 4. La API del DOM 🔴

El DOM aparece "mágicamente" disponible dentro de cualquier `<script>` como el objeto **`document`**. Esta es la API que mostró la clase (slide 22), método por método:

### 4.1 Métodos de `document` (consultar y crear)

```js
document.createElement('div')
// Crea un elemento nuevo del tag indicado. Nace SUELTO: existe en memoria
// pero no está en el árbol → no se ve hasta que lo appendees a algo.

document.getElementById('root')
// Devuelve EL elemento cuyo id es 'root'. Como los ids son únicos,
// devuelve uno solo. Se lo pedís a document porque el documento
// conoce a TODOS los elementos del árbol, estén donde estén.

document.getElementsByClassName('list-element')
// Devuelve TODOS los elementos que tengan esa clase (una colección).
// ⚠️ La slide tiene un typo: muestra ('id') como argumento, pero
// lo que recibe es un NOMBRE DE CLASE — el método lo dice: ...ByClassName.

document.querySelector('#add')
// Devuelve el primer elemento que matchee un SELECTOR CSS.
// Acepta la misma sintaxis de la sección 1.4: '#add' (id),
// '.child' (clase), 'p' (elemento). Un método, todos los criterios.

document.body
// Acceso directo a etiquetas estructurales como propiedad de document
// (la slide lo anota como document.htmlTag). Te ahorra buscar el body.
```

### 4.2 Métodos y propiedades de los elementos (modificar)

```js
elemento.append(otroElemento)
// "Cuelga" otroElemento ADENTRO de elemento, al final.
// Acepta VARIOS a la vez: fila.append(td1, td2, td3).
// Es el momento en que algo creado con createElement pasa a existir
// en el árbol (si elemento ya estaba en el árbol).

elemento.setAttribute('id', valor)
// Setea un atributo HTML: id, class, href, lo que sea.

elemento.textContent
elemento.value
elemento.className
// Acceso directo a propiedades del elemento (lectura y escritura).
// textContent = el texto interno del elemento.
// value = LO QUE EL USUARIO ESCRIBIÓ en un input ("para la sorpresa
//         de absolutamente nadie, se llama value").
// className = el atributo class.

elemento.focus()
// Pone el cursor/foco en el elemento. Útil en textboxes: después de
// agregar un producto, devolvés el foco al primer input para seguir cargando.

elemento.remove()
// Saca el elemento del árbol → desaparece de la página al instante.

elemento.addEventListener('click', () => { ... })
// Registra una función (acá, una arrow function) que se ejecuta
// cada vez que ocurre el evento sobre el elemento. Es como le das
// comportamiento a un botón.
```

Recordá que ya conocés `addEventListener` y las arrow functions de tus entrenamientos de JS — acá no hay nada nuevo en mecánica, solo el contexto: el "evento" viene del usuario interactuando con el HTML.

**Distinción conceptual que preguntaron en vivo:** obtener el elemento (`getElementById('inputId')`) te da **el objeto entero**, con todas sus propiedades. Eso no es lo mismo que obtener **lo que el usuario tipeó adentro**: para eso accedés a su propiedad **`.value`**. Primero agarrás el objeto, después le pedís el valor.

**Otra pregunta de clase que vale para el TP:** *¿esto reemplaza al formulario con submit?* Son cosas distintas que conviven: el `submit` envía un formulario entero (un conjunto de inputs); acá se leyó el `value` de inputs sueltos, uno por uno. En el TP, cuando crees un turno: el frontend recibe el evento HTML (el click/submit), **mapea esos valores a un JSON**, y se lo manda al backend con un request — y el backend lo recibe como el JSON que ya sabés manejar. La diferencia con esta clase es solo el destino: acá los valores fueron a una tabla del DOM; en el TP van a viajar en un request.

---

## 5. Los ejemplos de DOM comentados

### 5.1 Ejemplo 3 — Crear un elemento e inyectarlo 🔴

El HTML de partida es mínimo: un div vacío con id `root` y nada más. Todo lo demás lo hace JS:

```html
<html>
  <body>
    <div id="root"></div>                          <!-- ÚNICO contenido estático: un div vacío -->

    <script>
      setTimeout(() => {                           // ejecuta lo de adentro DESPUÉS de 4 segundos
        const div = document.createElement('div')  // 1. crea un div NUEVO (suelto, invisible)
        div.textContent = 'Buenas!!!'              // 2. le setea el texto interno
        div.className = 'container'                // 3. le setea la clase (útil para estilarlo después)
        const root = document.getElementById('root') // 4. busca en el árbol el div root existente
        root.append(div)                           // 5. cuelga el div nuevo ADENTRO de root
                                                   //    → recién acá aparece en pantalla
      }, 4000)
    </script>
  </body>
</html>
```

¿Para qué el `setTimeout`? Es la prueba en vivo de que **el DOM es dinámico**: abrís la página, no hay nada, y a los 4 segundos aparece el "Buenas!!!" — sin recargar. El DOM se puede modificar en cualquier momento de la vida de la página, y el browser refleja el cambio al instante. (En la demo dijeron 5 segundos; el archivo dice 4000ms — irrelevante, es solo el delay de la demostración.)

Si abrís el inspector después de los 4 segundos, ves el HTML "final": el div root **con el div container adentro**, aunque el archivo HTML original no lo tenga. El inspector muestra el árbol vivo, no el archivo fuente.

### 5.2 Ejercicio DOM — Crear TODO dinámicamente 🔴

El ejercicio que armaron entre todos en clase: ahora ni siquiera existe el div root en el HTML — el body arranca vacío y JS crea ambos divs y los anida:

```html
<html>
  <body>
    <script>
      const divRoot = document.createElement('div');   // 1. crea el div root (suelto)
      divRoot.setAttribute('id', 'root');              // 2. le setea el id por setAttribute
                                                       //    (forma alternativa a divRoot.id = 'root')

      const divBuenas = document.createElement('div')  // 3. crea el div del mensaje (también suelto)
      divBuenas.textContent = 'Buenas!!!'              // 4. su texto
      divBuenas.setAttribute('id', 'buenas');          // 5. su id

      divRoot.append(divBuenas)                        // 6. anida: buenas vive ADENTRO de root...
                                                       //    pero OJO: root todavía está suelto.
                                                       //    Tenés un mini-árbol flotando en memoria.

      document.body.append(divRoot)                    // 7. cuelga root del body → AHORA todo el
                                                       //    mini-árbol entra al documento y se ve
    </script>
  </body>
</html>
```

El razonamiento que se construyó en vivo (y que es la moraleja del ejercicio): podés armar estructuras enteras "en el aire" — crear, anidar, configurar — y nada se ve hasta el `append` final contra algo que ya esté en el documento. Para colgar del body no hizo falta buscarlo con `querySelector`: **`document.body` ya te lo da directo**.

---

## 6. El ejercicio final: tabla de precios con agregar/borrar 🔴

El ejercicio integrador de la clase. Punto de partida: un HTML con una tabla (solo encabezados), tres inputs y dos botones **que no hacen nada**. Objetivo: que "Agregar" cree una fila con los valores de los inputs, y que "Borrar" elimine la fila cuyo id coincida con el input de id.

### 6.1 El HTML estático comentado

```html
<html>
  <head>
    <link href="styleEjemploCompleto.css" rel="stylesheet" type="text/css" />  <!-- estilo de yapa, ver 6.4 -->
    <title>Ejemplo</title>
  </head>
  <body>
    <h2>Lista de precios</h2>

    <table id="tabla">                          <!-- el tag CORRECTO para una tabla (no un div "tabla") -->
      <tr>                                      <!-- tr = table row: una FILA -->
        <th>Id</th>                             <!-- th = table header: celda de ENCABEZADO -->
        <th>Producto</th>
        <th>Precio</th>
      </tr>
    </table>                                    <!-- la tabla nace solo con la fila de encabezados -->

    <div class="input-container">               <!-- contenedor genérico para los tres inputs -->
      <input type="number" min="0"              
             placeholder="id prod" id="inputId"/>
        <!-- type="number": el input se comporta como numérico (flechitas, teclado numérico).
             min="0": valor mínimo. OJO con lo que avisaron en clase: esto NO garantiza
             que no entren letras u otros valores — es ayuda de UI, no validación real. -->
      <input type="text" placeholder="descripcion" id="inputDescrip"/>
        <!-- placeholder: el texto gris de ayuda que se ve cuando el campo está vacío -->
      <input type="text" placeholder="precio" id="inputPrecio"/>
        <!-- cada input con su ID para poder encontrarlo unívocamente desde JS -->
    </div>

    <div id="button-container">
      <button id="add" type="button">Agregar</button>     <!-- el tag correcto: button, no div -->
      <button id="remove" type="button">Borrar</button>
    </div>

    <script> /* ... el código de 6.2 ... */ </script>
  </body>
</html>
```

Machetito que dio el profe antes de arrancar: la pieza que falta conocer es **`<td>` (table data)**: la celda con valores. **Una fila nueva = un `<tr>` que contiene varios `<td>`**, uno por columna.

### 6.2 El JavaScript escrito en vivo, paso a paso

#### Botón Agregar

```js
// 1. Obtener el botón (afuera del listener: se busca UNA vez, al cargar la página)
const botonAgregar = document.getElementById('add');

// 2. Registrar qué pasa al hacerle click
botonAgregar.addEventListener('click', () => {

  // 3. Crear la fila nueva (suelta, por ahora)
  const fila = document.createElement('tr');

  // 4. COLUMNA ID — el bloque con la jugada clave del ejercicio:
  const idProd = document.getElementById('inputId');  // agarro el INPUT (el objeto entero)
  const idData = document.createElement('td');        // creo su CELDA
  idData.textContent = idProd.value;                  // el texto de la celda = lo que tipeó el usuario
  fila.setAttribute('id', idProd.value);              // ⭐ LA FILA toma como id del DOM el id del
                                                      //    producto. Esto es lo que después permite
                                                      //    ENCONTRARLA para borrarla.
  idProd.value = '';                                  // limpio el input para la próxima carga.
                                                      // ⚠️ ORDEN CRÍTICO: limpiar DESPUÉS de usar el
                                                      //    value dos veces (celda + id de fila).
                                                      //    Si limpiás antes, seteás un id vacío —
                                                      //    bug que casi pasa en vivo.

  // 5. COLUMNA DESCRIPCIÓN — mismo patrón, sin la parte del id
  const descrip = document.getElementById('inputDescrip');
  const descripData = document.createElement('td');
  descripData.textContent = descrip.value;
  descrip.value = '';

  // 6. COLUMNA PRECIO — ídem
  const precio = document.getElementById('inputPrecio');
  const precioData = document.createElement('td');
  precioData.textContent = precio.value;
  precio.value = '';

  // 7. Anidar: las tres celdas adentro de la fila (append acepta varios argumentos)
  fila.append(idData, descripData, precioData);

  // 8. Detalle de UX: devolver el foco al primer input, para encadenar cargas sin usar el mouse
  idProd.focus();

  // 9. Colgar la fila de la tabla → recién acá aparece en pantalla
  const tabla = document.getElementById('tabla');
  tabla.append(fila);
})
```

**Por qué los elementos van a variables en vez de crearse "al vuelo"** (pregunta de la clase, respuesta del profe): podés crearlos inline, pero al tenerlos en una variable podés asignarles el `value`, el `textContent`, una clase de CSS... y cuando vuelvas a leer ese código en dos meses vas a decir "qué grosa que soy" porque se entiende. Legibilidad.

**Por qué `botonAgregar` se busca afuera del listener pero los inputs adentro:** el botón existe desde que carga la página y no cambia — una búsqueda alcanza. Los valores de los inputs cambian con cada carga, así que leerlos tiene que pasar **adentro** del click (en realidad lo que debe estar adentro es la *lectura del `.value`*; la búsqueda del elemento podría estar afuera también — la versión resuelta de 6.3 hace exactamente eso con la tabla).

#### Botón Borrar

```js
const botonBorrar = document.getElementById('remove');

botonBorrar.addEventListener('click', () => {
  const idABorrar = document.getElementById('inputId');   // 1. agarro el input de id
  const filaABorrar = document.getElementById(idABorrar.value)
  // 2. ⭐ acá cierra la jugada del setAttribute: le pido a DOCUMENT el elemento
  //    cuyo id es lo que tipeó el usuario. Como cada fila tomó el id del producto,
  //    esto devuelve LA FILA entera.
  //    Detalle conceptual discutido en vivo: no hace falta buscar "adentro de la
  //    tabla" — el document conoce a TODOS los elementos del árbol, y los ids son
  //    únicos en toda la página. Se lo pedís al documento directamente.

  filaABorrar.remove()                                    // 3. la saco del árbol → desaparece ya
  idABorrar.value = ''                                    // 4. limpio el input
  idABorrar.focus()                                       // 5. foco de vuelta para seguir operando
})
```

La imagen mental del cierre: el DOM es un árbol; `append` agrega una entrada, `remove` la saca, y la página refleja cada cambio al instante.

### 6.3 Comparativa: versión de clase vs versión "resuelta" 🟡

El material incluye una segunda versión del mismo ejercicio (`ejercicioCompletoResuelto.html` + `.js`), que es la que la slide anticipaba: el JS movido a un archivo externo. **No es un copy-paste de lo escrito en vivo** — tiene diferencias deliberadas que valen el análisis. Primero el código:

```js
// ejercicioCompletoResuelto.js — referenciado desde el HTML con:
// <script src="./ejercicioCompletoResuelto.js"></script>

// La tabla se busca UNA sola vez, como constante de módulo (no en cada click)
const tabla = document.getElementById("tabla");

const botonAgregar = document.querySelector("#add");   // querySelector con selector CSS '#add'
                                                       // (en clase: getElementById('add') — mismo resultado)
botonAgregar.addEventListener("click", () => {

    // ORDEN DISTINTO: primero arma TODA la estructura vacía...
    const nuevaTr = document.createElement('tr');
    nuevaTr.classList.add("child");                    // ⭐ le agrega la clase "child" a la fila
                                                       //    → activa el .child:hover del CSS (6.4):
                                                       //    las filas se resaltan al pasar el mouse

    const columnaId = document.createElement('td');
    const columnaProd = document.createElement('td');
    const columnaPrecio = document.createElement('td');

    nuevaTr.append(columnaId, columnaProd, columnaPrecio);
    tabla.append(nuevaTr);                             // ...y la cuelga de la tabla YA, vacía.

    // ...y DESPUÉS llena los valores, con la fila ya montada en el árbol.
    // Funciona porque el DOM es mutable en caliente: modificar un nodo
    // ya visible actualiza la pantalla igual.
    const inputId = document.getElementById('inputId');
    columnaId.textContent = inputId.value;
    nuevaTr.setAttribute("id", inputId.value);         // misma jugada del id para poder borrar
    inputId.value = "";

    const inputProd = document.getElementById('inputDescrip');
    columnaProd.textContent = inputProd.value;
    inputProd.value = "";

    const inputPrecio = document.getElementById('inputPrecio');
    columnaPrecio.textContent = inputPrecio.value;
    inputPrecio.value = "";
});

const botonBorrar = document.getElementById('remove');
botonBorrar.addEventListener('click', () => {
    const inputId = document.getElementById('inputId');
    const idValue = inputId.value;                     // guarda el value en variable intermedia
    const fila = document.getElementById(idValue);
    inputId.value = "";
    inputId.focus();
    fila.remove();
})
```

Las diferencias en limpio:

| Aspecto | Versión de clase (inline) | Versión resuelta (archivo) | Lectura |
|---|---|---|---|
| Ubicación del JS | `<script>` inline en el HTML | Archivo `.js` + `<script src>` | Separación de responsabilidades — mismo argumento que el CSS aparte |
| Búsqueda de la tabla | Adentro del listener (en cada click) | Constante global, una sola vez | La resuelta es más eficiente; la tabla no cambia, no hay por qué re-buscarla |
| Selección del botón agregar | `getElementById('add')` | `querySelector('#add')` | Equivalentes acá. `getElementById` es directo y solo para ids; `querySelector` acepta cualquier selector CSS |
| Orden de armado | Crea cada celda, la llena con el value, y al final arma la fila y la cuelga | Arma la estructura entera vacía, la cuelga, y la llena después | Ambos válidos: el DOM permite modificar nodos ya montados. La de clase nunca muestra estados intermedios; la resuelta prueba que el árbol es editable en vivo |
| Clase CSS en la fila | No agrega clase | `classList.add("child")` | Conecta JS con CSS: las filas nuevas reciben el `:hover`. Nota: `classList.add` *suma* una clase sin pisar las existentes (a diferencia de `setAttribute('class', ...)` o `className = ...`, que reemplazan todo) |
| `focus()` | En agregar (vuelve a `inputId`) | Solo en borrar | Detalle de UX menor |
| Inputs en el HTML | `inputId` con `type="number" min="0"` | Los tres `type="text"` con `value=""` | Snapshot distinto del HTML; conceptualmente irrelevante |

La moraleja sistémica: **no hay un único orden correcto para manipular el DOM**. Lo invariante es el modelo: crear nodos sueltos → configurarlos (antes o después de montarlos) → colgarlos del árbol para que existan → poder encontrarlos después (ids) para modificarlos o sacarlos.

### 6.4 El CSS de yapa (`styleEjemploCompleto.css`) 🟢

La slide lo dice textual: "viene de yapa armado, chusmearlo". Chusmeado y comentado:

```css
html {
    font-family: Arial, Helvetica, sans-serif;   /* fuente para toda la página: declarada en el
                                                    nodo raíz, los descendientes la HEREDAN
                                                    (propiedad tipográfica → se hereda, ver 1.6) */
}

h2 {
    text-align: center;                          /* título centrado */
}

table, td, th {                                  /* selector MÚLTIPLE: la misma regla para
                                                    los tres elementos, separados por coma */
    border: 1px solid black;                     /* border completo: grosor + estilo + color
                                                    (lo que le faltaba al border del Ejemplo 2) */
}

table {
    border-collapse: collapse;                   /* colapsa los bordes dobles (el de la tabla y
                                                    el de cada celda) en una sola línea */
    width: 100%;                                 /* la tabla ocupa todo el ancho disponible */
    margin-bottom: 10px;                         /* espacio EXTERNO debajo de la tabla */
}

td {
    text-align: center;                          /* valores centrados en sus celdas */
}

th {
    background-color: rgb(247, 190, 117);        /* encabezados con fondo naranja claro;
                                                    rgb(rojo, verde, azul) de 0 a 255 */
}

th, td {
    padding: 7px;                                /* espacio INTERNO en todas las celdas */
}

.child:hover {                                   /* CLASE + PSEUDOCLASE combinadas: aplica a los
                                                    elementos con class="child" SOLO con el mouse
                                                    encima. Por eso la versión resuelta agrega
                                                    "child" a cada fila nueva: sin esa clase,
                                                    esta regla no alcanza a nadie */
    background-color: rgba(255, 127, 80, 0.465); /* rgba = rgb + Alpha (opacidad 0-1):
                                                    coral semitransparente */
}

#button-container {
    margin: 10px 0 6px 0;                        /* márgenes del contenedor de botones:
                                                    arriba, derecha, abajo, izquierda */
}
```

### 6.5 Limitaciones conocidas del ejercicio 🟡

La cátedra fue explícita: **"acá no vamos a ver nada de chequeo de errores — investíguenlo"**. Las dejo identificadas (sin la solución, porque no se vio en clase):

- **Sin validación de campos vacíos:** podés agregar filas vacías.
- **Sin chequeo de ids duplicados:** podés cargar dos productos con id `1`; al borrar, `getElementById` devuelve el primero que encuentra.
- **Borrar un id inexistente rompe:** `getElementById` devuelve `null`, y `null.remove()` explota con error en la consola (que es justamente donde la cátedra dijo que se debuggea el front).

**La mención de seguridad que disparó una pregunta de la clase 🟢:** un alumno preguntó por inyectar código en los inputs. Respuesta de la cátedra: sí — si los inputs no se validan ni sanitizan, podés sufrir **XSS** (cross-site scripting) o inyecciones en general. Por eso es importante **validar tanto en el frontend como en el backend**, y sanitizar las entradas; los frameworks modernos sanitizan bastante en automático. Recordá que del lado del backend esto ya lo venís haciendo con Zod — la moraleja nueva es que validar solo de un lado no alcanza. No se desarrolló más que esto.

---

## 7. Para cerrar: no subestimes la trinidad 🟢

Último mensaje de la clase: con solo estos tres archivos (HTML + CSS + JS) se puede hacer muchísimo. Mostraron un repo con **50 proyectos hechos únicamente con esas tres tecnologías** — sin React, sin Angular, sin nada más — con el código a libre disposición:

- Repo: `github.com/bradtraversy/50projects50days`
- Demos online: `50projects-50-days.netlify.app`

Invitación explícita de la cátedra: inspirarse en esos proyectos para el TP. (Opcional, obviamente — el TP del frontend va con React, pero el ojo para UI se entrena mirando.)

---

## Checkpoint — Parte 2

Respondé sin mirar el apunte. Si dudás en alguna, volvé a esa sección.

1. ¿Qué significa CSS y por qué "en cascada"?
2. Escribí de memoria la sintaxis de los cuatro tipos de selectores (elemento, id, clase, pseudoclase) y explicá cuándo usarías cada uno.
3. Un `<li>` es alcanzado por tres reglas: `li { color: red }`, `.item { color: green }` y `#primero { color: blue }`. ¿De qué color queda y por qué? ¿Qué pisaría a las tres?
4. ¿Qué diferencia hay entre `color` y `background-color`? ¿Y entre `padding` y `margin`?
5. ¿Qué propiedades CSS se heredan de un contenedor a sus hijos y cuáles no? Dá un ejemplo de cada grupo.
6. ¿Cómo se vincula una hoja de estilo externa al HTML? ¿Y un archivo JS externo? ¿En qué se parece el motivo de ambas separaciones a lo que hacés en backend?
7. ¿Por qué la slide define a JavaScript como "lenguaje hippie"? ¿Qué consecuencia práctica tiene eso?
8. Definí el DOM con precisión de examen. ¿Cómo se llama el objeto con el que JS accede a él?
9. ¿Por qué la cátedra enseña el DOM si en el TP vas a usar React?
10. ¿Qué diferencia hay entre `document.getElementById('x')` y `document.querySelector('#x')`? ¿Y entre obtener un input y obtener lo que el usuario escribió en él?
11. Creás un elemento con `createElement` y le seteás `textContent`. ¿Se ve en la página? ¿Qué falta y por qué?
12. En el ejercicio de la tabla: ¿qué truco permite que el botón Borrar encuentre la fila correcta? ¿Por qué el orden entre `setAttribute('id', ...)` y `input.value = ''` es crítico?
13. ¿Qué hace `classList.add("child")` en la versión resuelta y qué regla del CSS activa? ¿Qué ventaja tiene `classList.add` sobre pisar `className`?
14. Nombrá las tres limitaciones del ejercicio de la tabla que la cátedra dejó sin resolver, y qué riesgo de seguridad mencionaron respecto de inputs sin validar.

---

**FIN DE LA PARTE 2 — FIN DEL APUNTE MAESTRO DE LA SEMANA 7 TEORÍA**
