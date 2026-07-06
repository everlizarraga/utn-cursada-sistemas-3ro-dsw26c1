# Apunte Maestro — Semana 8 Práctica, Parte 3

## Flexbox, posicionamiento y responsive

> **Semana 8 — Taller de Front básico (sábado) — Lideró: Rodrigo (ayudante), coordinó: Eze**
>
> **Sobre esta parte:** la última de tres, y la más importante para *armar* layouts. En la Parte 2 viste cómo estilar un elemento; acá ves cómo **acomodar elementos entre sí**. Cubre **Flexbox** (que Rodrigo insistió varias veces en que es lo central de la clase), **posicionamiento** (`position` y el eje Z), **fondos** e **imágenes de fondo**, **fuentes** con Google Fonts, **pseudo-clases** (`:hover` y compañía), y el plato fuerte del final: **responsive con media queries**. Cierra con la **resolución del desafío** que el profe dejó escondido, el **recorrido completo del `styles.css`** de Car Zero comentado, y un panorama de **frameworks** (Bootstrap/Tailwind) y `reset.css`.
>
> **Autocontención:** todo lo necesario está acá; el código sale extraído del repo y comentado. Lo de las Partes 1 y 2 lo recuerdo en una línea cuando hace falta.

---

## 0. El gran salto: del flujo natural al layout controlado

Hasta acá, los elementos se ubicaban solos según su `display` (Parte 2): los `block` se apilaban, los `inline` se ponían al lado. Eso es el **flujo natural** del documento, y alcanza para un texto, pero no para una página moderna donde querés un logo a la izquierda, un menú a la derecha, tarjetas en fila que se vuelven columna en el celular…

Para eso necesitás **tomar el control del layout**. Y la herramienta para eso es **Flexbox**.

---

## 1. Flexbox: el corazón del layout 🔴

> **El profe insistió con esto más que con nada.** Su frase: el resto (anchos, colores, bordes) es bastante intuitivo o se va sacando probando; **Flexbox es lo que conviene entender bien y practicar**. Así que tomátelo como el 80% del valor de esta clase.

### La idea

`flex` (de *flexible*) es un modo de `display` que convierte a un elemento en un **contenedor flexible**. La palabra clave es **contenedor**: vos no le ponés `flex` a los hijos, se lo ponés al **padre**, y el padre pasa a controlar cómo se acomodan sus hijos.

```css
.contenedor {
    display: flex;   /* este elemento ahora es un contenedor flex */
}
```

Apenas hacés esto, los hijos directos del contenedor se vuelven "ítems flex" y empiezan a obedecer a las propiedades flex del padre. Todo lo que sigue son propiedades que van **en el contenedor**.

### `flex-direction`: el eje 🔴

Define si los hijos se acomodan en **fila** o en **columna**:

```css
.contenedor {
    display: flex;
    flex-direction: row;     /* FILA: hijos uno al lado del otro (horizontal) → default */
    /* flex-direction: column;   COLUMNA: hijos uno debajo del otro (vertical) */
}
```

> **🔴 Por qué `flex-direction` es la llave del responsive (anticipo):** si definís algo como `row` para escritorio y, cuando la pantalla se achica, lo cambiás a `column`, **automáticamente** los elementos pasan de estar al lado a estar apilados. Esa sola línea convierte un layout de desktop en uno de mobile. Es la magia que vas a ver en la sección 6. Por eso conviene pensar todo con flex desde el inicio.

### `justify-content`: alineación en el eje principal 🔴

Distribuye los hijos **a lo largo del eje** (si es `row`, horizontalmente). Los valores que aparecen en Car Zero:

```css
.contenedor {
    display: flex;
    justify-content: space-between;  /* extremos pegados a los bordes, espacio EN MEDIO */
}
```

| Valor | Qué hace |
|---|---|
| `flex-start` | Todos al **principio** (izquierda en row). |
| `flex-end` | Todos al **final** (derecha en row). |
| `center` | Todos al **centro**. |
| `space-between` | Primero y último **pegados a los bordes**; el espacio sobrante se reparte **entre** ellos. |
| `space-around` | Espacio **alrededor** de cada ítem (queda aire también en los extremos). |

> **`space-between` en acción (el header de Car Zero):** el logo queda pegado a la izquierda, el menú a la derecha, y todo el espacio sobrante va al medio. Sin esto, logo y menú quedarían pegados a la izquierda. Es la forma "correcta" de separarlos — mucho mejor que meterle un `margin` enorme a mano, que dependería del tamaño de pantalla.

### `align-items`: alineación en el eje cruzado 🔴

Alinea los hijos en el **eje perpendicular** al principal. En un `row`, esto controla la alineación **vertical**:

```css
.contenedor {
    display: flex;
    flex-direction: row;
    align-items: center;   /* centra verticalmente: todos a la misma altura */
}
```

> En el menú de autos de Car Zero, cada botón tiene un ícono + un texto. `align-items: center` los nivela: el ícono y la palabra quedan a la misma altura, centrados. Sin esto, quedarían desparejos (uno más arriba, otro más abajo).

### Recapitulando flex 🔴

```css
.contenedor {
    display: flex;                    /* 1. lo volvés contenedor flex */
    flex-direction: row;             /* 2. eje: fila o columna */
    justify-content: space-between;  /* 3. distribución en el eje principal */
    align-items: center;             /* 4. alineación en el eje cruzado */
}
```

> **🎯 Para la práctica / lo que más vas a usar:** estas cuatro líneas resuelven el 90% de los layouts. Memorizalas como un combo. `display: flex` + `flex-direction` para el eje + `justify-content` para repartir a lo largo + `align-items` para alinear a lo ancho.

---

## 2. Posicionamiento: `position` 🟡

Por defecto, los elementos se posicionan **automáticamente** según el flujo (uno abajo del otro o al lado). Pero a veces querés sacarlos de ese flujo y ubicarlos a mano. Para eso está `position`:

| Valor | Qué hace |
|---|---|
| `static` | El default. Flujo normal, sin posicionamiento especial. |
| `relative` | Se mueve **respecto de su propia posición original** (con `top`/`left`/etc.). |
| `absolute` | Se posiciona **respecto de la página/contenedor**, fuera del flujo. |
| `fixed` | Queda **fijo en la pantalla**: no se mueve aunque hagas scroll. |

### `fixed` — el header que sigue arriba

```css
header {
    position: fixed;   /* el header queda clavado arriba aunque scrollees */
}
```

En Car Zero el header es `fixed`: cuando bajás por la página, el menú se queda pegado arriba. Patrón clásico de navegación.

### El eje Z y `z-index` 🟡

Acá viene un concepto que sorprende. Además de los ejes X (horizontal) e Y (vertical), hay un **eje Z**: la "altura" o **profundidad** de los elementos, cuál está por **delante** de cuál (como capas apiladas hacia vos).

> **La anécdota de la imagen que "sube":** cuando Rodrigo le puso `position: fixed` al header, la imagen de abajo pareció **subir** y meterse detrás del header. ¿Por qué? Porque al volverse `fixed`, el header cambió de capa en el eje Z y se puso **por delante**; el contenedor de la imagen quedó **detrás** y subió a ocupar el espacio que el header "liberó" del flujo. Moraleja: **cuando cambiás el `position` de algo, puede descolocar a sus vecinos**, porque alteraste el orden de capas. Si ubicás todo perfecto y después tocás un `position`, revisá que no se haya movido lo de al lado. `z-index` es la propiedad que controla explícitamente ese orden de capas (mayor número = más al frente).

---

## 3. Fondos e imágenes de fondo 🟡

Hay **dos formas** de poner una imagen, y elegir bien importa:

### Forma 1 — `<img>` en el HTML (Parte 1)

```html
<img src="logo.png" alt="logo">
```

La imagen **es** un elemento del contenido. Va cuando la imagen *es* información (un logo, una foto de producto).

### Forma 2 — `background-image` en el CSS

```css
.car-banner {
    background-image: url('auto.jpg');   /* imagen como FONDO del elemento */
    background-repeat: no-repeat;        /* que no se repita en mosaico */
    background-size: cover;              /* que cubra todo el contenedor */
    background-position: 0px -150px;     /* recortar/posicionar la imagen */
}
```

La imagen es el **fondo** de una caja. La ventaja: podés poner **contenido encima** (un título sobre la foto del auto). Por eso el banner de Car Zero usa `background-image`: la foto va de fondo y el `<h1>` "Your new car…" va por arriba.

Propiedades de fondo que aparecen:

- **`background-repeat: no-repeat`**: por defecto una imagen de fondo chica se **repite** en mosaico para cubrir. `no-repeat` lo evita.
- **`background-size: cover`**: estira/recorta la imagen para que **cubra** todo el contenedor (puede recortar bordes). La alternativa `contain` la mete entera (puede dejar espacio).
- **`background-position`**: corre la imagen dentro del contenedor (para encuadrar la parte que querés mostrar).

> **🎯 Regla práctica:** ¿la imagen es contenido en sí? → `<img>`. ¿La imagen es decoración/fondo y va a tener cosas encima? → `background-image`.

---

## 4. Fuentes: Google Fonts 🟡

El navegador trae unas pocas fuentes de fábrica (Times New Roman, Courier, etc.). Para usar otras, las importás. La fuente activa se controla con:

```css
.titulo {
    font-family: "Prata", serif;   /* la fuente; "serif" es el fallback si falla */
    font-size: 45px;               /* tamaño */
    font-weight: 400;              /* grosor (400 normal, 700 negrita) */
    font-style: normal;            /* normal / italic */
}
```

### Importar de Google Fonts (gratis)

1. Vas a Google Fonts, elegís una fuente, tocás "Get font" → te da un `<link>`.
2. Pegás ese `<link>` en el **`head`** (recordá: los recursos externos van en el head, Parte 1):

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow:...&family=Prata&display=swap" rel="stylesheet">
```

3. Ya podés usar `font-family: 'Barlow'` en tu CSS.

> Los `preconnect` son una optimización: le avisan al navegador "voy a pedir cosas a este servidor, andá preparando la conexión". No es obligatorio, pero Google los incluye porque hace que la fuente cargue un toque más rápido.

### El patrón de "clase de fuente" reutilizable 🟡

En vez de repetir `font-family: 'Barlow'` en veinte reglas, Car Zero define **clases de fuente** y se las aplica a lo que sea:

```css
.font-family-prata {
    font-family: "Prata", serif;
    font-weight: 400;
    font-size: 45px;
}
```

```html
<h1 class="font-family-prata">Your new car…</h1>
```

Es el mismo patrón de **clase genérica** de la Parte 2: definís una vez, aplicás muchas veces. Y como un elemento puede tener varias clases, combinás `font-family-prata` con otras sin problema.

---

## 5. Pseudo-clases y detalles finos 🟡

### `:hover` — estilos al pasar el mouse

Una **pseudo-clase** aplica estilos solo en cierto **estado**. `:hover` = "cuando el mouse está encima":

```css
.car-options-nav li:hover {
    background-color: rgba(56, 127, 181, 0.573);  /* se aclara (opacidad, Parte 2) */
    cursor: pointer;                               /* el cursor se vuelve "manito" */
}
```

> `:hover` le da **interacción** a la página: el usuario pasa el mouse y algo cambia (color, cursor), entonces siente que ese elemento "responde". Sin hover, la página se siente muerta. El `cursor: pointer` (la manito) es la señal universal de "esto es clickeable".

### Otras pseudo-clases que aparecen

```css
input::placeholder { color: rgb(56,127,181); opacity: 0.5; }  /* estilar el texto guía */
option:first-child { color: rgba(56,127,181,0.5); }           /* el primer option (el placeholder) */
```

### Detalles de estilo que cierran el look

```css
.tarjeta {
    border-radius: 10px;    /* esquinas redondeadas (px o %) */
    box-shadow: 0px 0px 18px 0px rgba(0,0,0,0.75);   /* sombra */
}
.contact textarea {
    resize: none;           /* que el usuario no pueda agrandar el textarea */
}
```

### El reset de los links 🟡

Recordá (Parte 1) que el navegador estila los `<a>` por defecto: azules y subrayados. Para sacar eso:

```css
a {
    text-decoration: none;   /* saca el subrayado */
    color: inherit;          /* hereda el color del texto padre, en vez del azul default */
    font: inherit;
}
```

> **`inherit`** = "tomá el valor del elemento padre". Es una forma de decir "no quiero el default del navegador, quiero lo mismo que tiene el contenedor". Estos *overrides* de estilos default son pan de cada día: muchas veces "ese color/subrayado que no entiendo de dónde sale" es un estilo del navegador que tenés que pisar.

---

## 6. Responsive: media queries 🔴

Acá está el plato fuerte del final, y donde Flexbox paga todo lo invertido.

**El problema:** la misma página se ve en un monitor de escritorio y en un celular. Las proporciones son completamente distintas. Necesitás que la página **se adapte** al tamaño de pantalla.

**La herramienta:** las **media queries**. Son bloques de CSS que solo se aplican **cuando la pantalla cumple cierta condición** de tamaño:

```css
@media (max-width: 768px) {
    /* TODO lo de acá adentro se aplica SOLO cuando la pantalla mide 768px o MENOS */
    /* (es decir: celulares y tablets chicas) */
}
```

> **Cómo razona:** los estilos de "arriba" (fuera del media query) se aplican **siempre**. Cuando la pantalla baja de 768px, el navegador **además** aplica lo del media query, **pisando** lo que haga falta (cascada + especificidad, Parte 2). No reescribís todo: solo declarás **qué cambia** en pantalla chica.
>
> Recordá que para que esto funcione tenés que tener el `<meta name="viewport">` en el head (Parte 1). Sin él, el celular finge ser un escritorio y las media queries no entran.

### La magia de flex: `row` → `column` 🔴

Acá se ve por qué pensar todo con flex desde el inicio. Lo que en escritorio era una **fila**, en mobile lo volvés **columna** con una sola línea:

```css
/* Escritorio (siempre): las opciones de auto en fila */
.car-options-nav {
    display: flex;
    flex-direction: row;
}

/* Mobile: las mismas opciones, ahora apiladas */
@media (max-width: 768px) {
    .car-options-nav {
        flex-direction: column;   /* ¡una línea y pasan de fila a columna! */
    }
}
```

> Eso es todo. No reposicionás nada a mano: cambiás el eje y flex reacomoda solo. Por eso Rodrigo machacó con flex: hace que convertir una página de desktop a mobile sea rapidísimo.

### Mostrar/ocultar según pantalla: `display: none` ↔ `block` 🔴

Recordá `display: none` (Parte 2): el elemento desaparece. Combinado con media queries, te deja tener **dos versiones** de algo y mostrar la que corresponde:

```css
/* Escritorio: se ve el menú completo, se oculta el ícono de hamburguesa */
.menu-button { display: none; }     /* el iconito NO se ve en desktop */

@media (max-width: 768px) {
    header nav   { display: none; }   /* en mobile: ocultá el menú largo */
    .menu-button { display: block; }  /* y mostrá el ícono de hamburguesa */
}
```

> Este es el patrón del **menú hamburguesa**: en pantalla grande mostrás el menú horizontal completo; en chica lo escondés y mostrás el iconito de tres rayas (que con JavaScript después desplegaría el menú — en esta clase quedó solo visual, sin la lógica de despliegue).

### Pisar fondos y demás

Dentro del media query podés pisar **cualquier** propiedad, incluso cambiar la imagen de fondo por una mejor para mobile:

```css
@media (max-width: 768px) {
    .car-banner {
        background-image: url('car-mobile-background.jpg');  /* otra imagen para celular */
    }
}
```

Útil porque las proporciones de una foto pensada para un monitor ancho no funcionan en la pantalla vertical de un celular.

---

## 7. El desafío del profe: por qué se desconfigura al achicar 🔴

En el CSS de Car Zero, Rodrigo dejó este comentario escondido (lo marqué cuando revisé el repo):

```css
.car-banner {
   width: 100vw;
   /* Pedirles a los chicos que encuentren por qué la página
      se desconfigura cuando achicamos el viewport size. */
}
```

**La respuesta:** el culpable es `width: 100vw`.

- Recordá (Parte 2, valores de medida): `vw` = *viewport width*, el ancho **total** de la ventana. `100vw` = "el 100% del ancho de la ventana".
- **El detalle clave:** `100vw` **incluye el ancho de la barra de scroll vertical**. Cuando la página es lo bastante alta como para necesitar scroll vertical (siempre, en una landing larga), esa barra ocupa ~15-17px a la derecha. Entonces `100vw` es un poquito **más ancho** que el espacio realmente visible.
- **Consecuencia:** ese elemento sobresale unos píxeles hacia la derecha → aparece una **barra de scroll horizontal** y la página se "desconfigura" (se puede mover de costado, queda un margen raro).

**Las dos soluciones:**

1. **La que usó el repo (parche):** `overflow-x: hidden;` en `body, html` — esconde el desborde horizontal. Funciona, pero es tapar el síntoma.
   ```css
   body, html { overflow-x: hidden; }   /* oculta el scroll horizontal sobrante */
   ```
2. **La más limpia (la causa raíz):** usar `width: 100%` en vez de `100vw`. El `100%` se refiere al **ancho del contenedor padre** (que ya excluye la barra de scroll), así que no se produce el desborde.

> **🔴 Moraleja (muy de tu estilo, detector de inconsistencias):** `100vw` y `100%` parecen lo mismo pero no lo son. `100vw` = ventana completa **incluyendo scrollbar**; `100%` = ancho del contenedor **sin** el scrollbar. Para anchos de bloques a página completa, `100%` suele ser lo correcto; `100vw` te muerde con el scroll horizontal. El `overflow-x: hidden` del repo es el parche que el profe puso para que no se note — y el desafío era que ustedes descubrieran por qué hacía falta.

---

## 8. El `styles.css` completo, recorrido por bloques

Acá está toda la hoja de estilos de Car Zero, agrupada y comentada para que veas cada concepto en su lugar real. Leelo como el sistema completo funcionando.

```css
/* ===== 1. CLASES DE FUENTE REUTILIZABLES (Parte 3, §4) ===== */
.font-family-prata {
    font-family: "Prata", serif;
    font-weight: 400;
    font-size: 45px;
    font-style: normal;
}
.font-family-barlow { font-family: 'Barlow', sans-serif; }
.font-family-barlow-blue {
    font-family: 'Barlow', sans-serif;
    color: rgb(56, 127, 181);   /* el celeste corporativo, en RGB */
}

/* ===== 2. BASE: body y html como contenedor flex en columna ===== */
body, html {
    display: flex;
    flex-direction: column;     /* las secciones se apilan verticalmente */
    margin: 0px;                /* sacar el margen default del navegador (reset manual) */
    padding: 0px;
    background-color: aliceblue;
    width: 100vw;
    overflow-x: hidden;         /* ← el parche del desafío del viewport (§7) */
    font-family: 'Barlow', sans-serif;
}

/* ===== 3. HEADER: fijo arriba, logo y menú separados ===== */
header {
    position: fixed;                 /* queda clavado al hacer scroll (§2) */
    background-color: aliceblue;
    display: flex;
    flex-direction: row;             /* logo y menú en fila */
    justify-content: space-between;  /* logo a la izq, menú a la der (§1) */
    align-items: center;             /* alineados verticalmente al centro */
    padding: 15px;                   /* aire interno (box model, Parte 2) */
    width: 98%;
    border-bottom: 1px solid rgb(56, 127, 181);   /* la línea celeste de abajo */
    height: 35px;
}
header img { width: 100px; height: auto; }   /* "las img DENTRO de header" (selector descendente) */

/* nav y su ul: en fila, sin bullets. OJO: redundante con .navigation-menu (smell, Parte 2 §8) */
nav, nav ul {
    display: flex;
    flex-direction: row;
    list-style: none;                /* saca los bullets de la lista → parece menú, no lista */
    color: rgb(56, 127, 181);
}
.navigation-menu { display: flex; flex-direction: row; }
.menu-button { display: none; }      /* el ícono hamburguesa: oculto en desktop (§6) */
.navigation-menu li { margin: 5px 10px 5px 10px; }   /* shorthand reloj: T R B L */
.navigation-menu li:hover,
.navigation-menu li a:hover { color: rgba(56, 127, 181, 0.573); }  /* hover: se aclara */

/* ===== 4. BANNER: imagen de fondo con el título encima ===== */
.car-banner {
    background-image: url('auto.jpg');    /* fondo, no <img>, para poner texto encima (§3) */
    background-repeat: no-repeat;
    background-size: cover;
    background-position: 0px -150px;
    width: 100vw;                          /* ← causa del desafío (§7) */
    height: 80vh;                          /* 80% del alto de la pantalla */
    padding-top: 50px;
    color: aliceblue;
    background-color: rgb(233, 237, 248);
}
.landing-page-title {
    position: relative;   /* movido respecto de su posición original */
    top: 80px;
    left: 7%;
    color: #e3e3e3;
}

/* ===== 5. SECCIÓN AUTOS: tarjetas en fila (→ columna en mobile) ===== */
.cars { width: 100vw; padding-bottom: 80px; background-color: rgb(233, 237, 248); }
.cars h4, .services h4 {   /* selector agrupado: mismo estilo a ambos h4 (Parte 2 §8) */
    width: 100%;
    text-align: center;
    font-size: 45px;
    font-weight: 500;
    color: rgb(56, 127, 181);
    padding-top: 60px;
}
.car-options-nav {
    display: flex;
    flex-direction: row;             /* en fila (en mobile pasa a column, §6) */
    justify-content: space-around;
    align-items: center;
    list-style: none;
}
.car-options-nav li {
    display: flex;                   /* cada botón TAMBIÉN es flex (ícono + texto) */
    flex-direction: row;
    align-items: center;             /* ícono y texto a la misma altura */
    justify-content: center;
    background-color: rgb(56, 127, 181);
    min-width: 25%;
    padding: 15px;
    color: #e3e3e3;
    border-radius: 5px;              /* esquinas redondeadas */
    height: 40px;
}
.car-options-nav li:hover { background-color: rgba(56,127,181,0.573); cursor: pointer; }
.car-options-nav li img { margin-right: 10px; }   /* separar el ícono del texto */

/* ===== 6. SECCIÓN SERVICIOS: tarjetas con imagen de fondo e id por tarjeta ===== */
.services { width: 100vw; padding-bottom: 50px; padding-top: 20px; }
.services ul {
    list-style: none;
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    align-items: center;
}
.services ul li { border-radius: 10px; box-shadow: 0px 0px 18px 0px rgba(0,0,0,0.75); }
.services ul li:hover { cursor: pointer; }

/* estilo común a las 4 tarjetas, vía selector agrupado por id */
#seguros, #carroceria, #taller, #neumaticos {
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    height: 200px;
    width: 300px;
}
/* imagen de fondo distinta por id (id = único, Parte 2 §5.3) */
#seguros    { background-image: url('seguros.png'); }
#carroceria { background-image: url('carroceria.png'); }
#taller     { background-image: url('taller.png'); }
#neumaticos { background-image: url('neumaticos.png'); }
#financiacion { background-image: url('financiacion.png'); }   /* ← CSS muerto: no existe ese elemento (smell) */
/* texto centrado sobre la imagen de cada tarjeta */
#seguros p, #carroceria p, #taller p, #neumaticos p {
    height: 100%;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    color: aliceblue;
    margin: 0px;
    font-size: 30px;
}

/* ===== 7. CLASES GENÉRICAS: el patrón de "no hacer una clase por elemento" (Parte 2 §5.2) ===== */
.flex-row { display: flex; flex-direction: row; }
.center-flex-row { justify-content: center; }
.flex-column { display: flex; flex-direction: column; }

/* ===== 8. BLOQUE CONTACTO: título + formulario, sobre imagen de fondo ===== */
#contact-div {
    justify-content: space-around;
    align-items: center;
    margin-top: 50px;
    background-image: url('contact-background.svg');
    background-size: cover;
    padding: 80px;
}
#contact-div h4 { font-size: 40px; font-weight: 500; }
#contact-form {
    border-radius: 10px;
    padding: 15px;
    width: 500px;
    background-color: aliceblue;
    box-shadow: 0px 0px 18px 0px rgba(0,0,0,0.75);
}
/* selector agrupado: mismo estilo a inputs, select y textarea del form */
#contact-form input,
#contact-form select,
#contact-form textarea {
    margin: 15px;
    border: 0px;
    font-size: 18px;
    padding: 3px;
    border-radius: 5px;
    color: rgb(56, 127, 181);
}
#contact-form textarea { resize: none; height: 70px; }   /* que no se pueda agrandar */
input::placeholder, textarea::placeholder { color: rgb(56,127,181); opacity: 0.5; }
option:first-child { color: rgba(56,127,181,0.5); }       /* el option-placeholder más tenue */
#contact-form h5 { text-align: center; font-size: 18px; }
.btn {
    background-color: #387fb5;   /* mismo celeste, en hexadecimal */
    border: 0px;
    border-radius: 5px;
    padding: 10px;
    color: aliceblue;
    width: 80px;
}

/* ===== 9. FOOTER ===== */
footer { width: 100%; background-color: rgb(56,127,181); color: aliceblue; text-align: right; }
footer p { margin-right: 35px; }

/* ===== 10. RESPONSIVE: qué cambia en pantallas ≤ 768px (§6) ===== */
@media (max-width: 768px) {
    .car-options-nav { flex-direction: column; }   /* autos: fila → columna */
    .car-options-nav li { width: 80%; margin-bottom: 20px; align-items: center; }
    .car-banner {
        background-image: url('car-mobile-background.jpg');  /* otra imagen para celular */
        margin-top: 50px;
        padding-top: 0px;
    }
    header nav   { display: none; }    /* ocultar menú largo */
    .menu-button { display: block; width: 35px; padding: 10px; }  /* mostrar hamburguesa */
    .services ul { flex-direction: column; }       /* servicios: fila → columna */
    .services ul li { margin-bottom: 30px; }
    .cars h4 { padding-top: 35px; }
    #contact-div { flex-direction: column; padding-top: 0px; }   /* contacto: fila → columna */
    #contact-form { width: 70vw; }
}

/* ===== 11. RESET de los links (§5) — pisa el azul/subrayado default del navegador ===== */
a {
    text-decoration: none;   /* saca el subrayado */
    color: inherit;          /* hereda el color del texto padre */
    background: none;
    font: inherit;
}
```

> **Cómo leer esto como sistema:** primero las clases reutilizables (fuentes, flex genéricos). Después, sección por sección de arriba a abajo de la página (header → banner → autos → servicios → contacto → footer), cada una resuelta con el mismo combo de flex + box model + fondos. Al final, **un solo** bloque `@media` junta todos los cambios para mobile — y casi todos son `flex-direction: column` o `display: none/block`. Ese es el corazón de la clase resumido en una hoja.

---

## 9. Cierre: frameworks y `reset.css` 🟢

### `reset.css`

Viste varias veces que el navegador aplica estilos por defecto que después tenés que pisar (el azul de los links, márgenes en el `body`, etc.). Una práctica común es agregar, **antes** de tu hoja de estilos, un archivo `reset.css` que **limpia todos esos defaults** y te deja un lienzo en blanco:

```html
<link rel="stylesheet" href="reset.css">    <!-- primero: limpia defaults -->
<link rel="stylesheet" href="styles.css">    <!-- después: tus estilos -->
```

(En Car Zero no se usó un reset formal, pero sí hay reset manual: `margin: 0; padding: 0` en `body, html` y el bloque de `a` al final. Misma idea, hecho a mano.)

### Frameworks de CSS: Bootstrap y Tailwind 🟢

Existen librerías que te dan estilos "medio cocinados": en vez de definir cada propiedad de un botón, usás clases ya hechas. Las dos más conocidas:

- **Bootstrap:** trae componentes y clases pre-armadas (botones, grillas, formularios listos).
- **Tailwind:** te da clases utilitarias chiquitas (una clase por propiedad) que combinás en el HTML.

> **La opinión de Rodrigo (con su fundamento, para que tengas las dos caras):** él prefiere hacerlo "de cero" porque ya conoce las propiedades y las controla a gusto; y de Tailwind no le gusta que terminás con un HTML lleno de clases, lo cual choca con la idea de tener los estilos **separados** en su hoja (justo lo que ganaste en la Parte 2). El contrapunto: muchos equipos eligen Tailwind justamente por velocidad y consistencia, asumiendo ese ruido en el HTML. No hay respuesta única; es un trade-off.
>
> **🔴 Lo importante:** por detrás, **Tailwind y Bootstrap son esto mismo que viste** — clases de CSS aplicadas a etiquetas HTML. No son magia. Entender HTML/CSS "a mano" es lo que hace que después un framework sea una comodidad y no un misterio. Y esto conecta con lo que ya sabés: **el TP usa React + Next.js**, no estos frameworks de CSS; pero React también termina produciendo HTML y CSS por debajo. Todo lo de estas tres partes es el sustrato de lo que viene.

---

## Checkpoint final de la semana

Si podés responder esto, las tres partes están digeridas:

**Flexbox**
1. ¿A quién le ponés `display: flex`, al contenedor o a los hijos? ¿Qué pasa cuando lo hacés?
2. ¿Qué controla `flex-direction`? ¿Por qué es la llave del responsive?
3. Diferenciá `justify-content` de `align-items`. ¿Qué hacen `space-between` y `center`?

**Posicionamiento y fondos**
4. ¿Qué hace `position: fixed`? ¿Qué es el eje Z y por qué cambiar un `position` puede descolocar a los vecinos?
5. ¿Cuándo conviene `<img>` y cuándo `background-image`? ¿Qué hacen `background-size: cover` y `no-repeat`?

**Fuentes y detalles**
6. ¿Cómo importás una fuente de Google Fonts y dónde va el `<link>`? ¿Qué ventaja tiene definir una "clase de fuente"?
7. ¿Qué es una pseudo-clase? ¿Qué hace `:hover` y por qué se le suele sumar `cursor: pointer`?

**Responsive**
8. ¿Qué es una media query? Explicá `@media (max-width: 768px)`. ¿Por qué necesitás el `<meta viewport>` para que funcione?
9. ¿Cómo convertís un layout de fila a uno apilado para mobile con una sola línea? ¿Cómo se arma el menú hamburguesa con `display`?

**El desafío y el panorama**
10. ¿Por qué `width: 100vw` desconfigura la página al achicar? ¿Cuál es la diferencia con `100%` y cuáles son las dos soluciones?
11. ¿Qué hace un `reset.css` y por qué va **antes** de tu hoja? ¿Qué son Bootstrap y Tailwind "por debajo"?

---

**FIN DEL APUNTE MAESTRO — SEMANA 8 PRÁCTICA, PARTE 3**
**FIN DEL APUNTE MAESTRO COMPLETO DE LA SEMANA 8 PRÁCTICA**

*Con esto cerrás el bloque de frontend básico: estructura (HTML), presentación (CSS) y layout (Flexbox + responsive). Es la base sobre la que se monta lo que viene — React y Next.js — donde estos mismos conceptos reaparecen con otra sintaxis, pero el modelo mental (árbol de elementos, cajas, flex, responsive) es exactamente este.*
