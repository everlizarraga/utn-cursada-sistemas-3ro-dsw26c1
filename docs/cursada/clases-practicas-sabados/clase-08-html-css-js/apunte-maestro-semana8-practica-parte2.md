# Apunte Maestro — Semana 8 Práctica, Parte 2

## CSS: del estilo inline a la cascada, y el modelo de cajas

> **Semana 8 — Taller de Front básico (sábado) — Lideró: Rodrigo (ayudante), coordinó: Eze**
>
> **Sobre esta parte:** segunda de tres. En la Parte 1 armaste el **esqueleto** (HTML). Acá le ponés la **piel**: qué es CSS, las tres formas de aplicar estilos y por qué se llegó a la actual, cómo se conecta una hoja de estilos, los tres tipos de selector (tag, clase, id), las dos reglas que deciden qué estilo gana (**cascada** y **especificidad**), las propiedades de texto/color, y el concepto que organiza todo el espaciado de una página: el **modelo de cajas** (`margin`, `padding`, `border`) más la propiedad `display`. La **Parte 3** cierra con el layout pesado: Flexbox, posicionamiento y responsive.
>
> **Autocontención:** todo lo que necesitás está acá; el código sale extraído y comentado. Donde aparezca algo de la Parte 1 lo recuerdo en una línea.

---

## 0. De dónde venís y qué problema resuelve CSS

En la Parte 1 viste que el navegador le aplica a cada etiqueta un **estilo por defecto** (los `h1` grandes, los `p` con su margen, los links azules subrayados). Ese look "de fábrica" alcanza para un documento científico de 1991, pero hace páginas feas e inservibles para algo moderno.

**CSS** es la herramienta para pisar esos defaults y darle a la página el aspecto que vos quieras. La división mental que ya fijamos:

> **HTML = estructura (qué hay). CSS = presentación (cómo se ve). JS = comportamiento (qué hace).** Mantener esto separado no es capricho: es el mismo principio de **separación de responsabilidades** que aplicás en backend cuando partís en capas. Cada cosa en su lugar = código mantenible.

---

## 1. Qué es CSS 🔴

**CSS** = *Cascading Style Sheets* — hojas de estilo en cascada. Es un lenguaje (tampoco de programación: no tiene lógica) para describir **cómo se ve** cada elemento HTML: colores, tamaños, posiciones, espaciados, fuentes.

El nombre tiene dos partes que importan:

- **Style Sheets (hojas de estilo):** un conjunto de reglas de presentación, idealmente en su propio archivo.
- **Cascading (en cascada):** la forma particular en que el navegador **resuelve conflictos** cuando varias reglas quieren estilar lo mismo. Esto lo desmenuzamos en las secciones 6 y 7 — es de los conceptos que más confunden y más vale entender bien.

---

## 2. Las tres formas de aplicar estilos (y por qué evolucionó) 🔴

Esto es historia con moraleja: entender **por qué** se llegó al modelo actual te hace entenderlo de verdad, no memorizarlo.

### Forma 1 — Estilo inline (atributo `style`)

El estilo va pegado a la etiqueta, en el atributo `style`:

```html
<h1 style="color: red;">Hola gente</h1>
```

Funciona, pero **no escala**. Si querés que los 30 `h1` de tu página sean rojos, tenés que escribir `style="color: red;"` 30 veces. Redundancia pura. Y si un día querés cambiar el rojo por azul, son 30 ediciones.

### Forma 2 — Etiqueta `<style>` en el `head`

Primer paso de mejora: sacar los estilos de las etiquetas y juntarlos en un solo lugar, dentro de una etiqueta `<style>` en el `head`:

```html
<head>
    <style>
        h1 { color: red; }   <!-- TODOS los h1 de la página, de una -->
    </style>
</head>
```

Ahora una sola regla afecta a todos los `h1`. Ganaste muchísimo. Pero a medida que la página crece, el `head` se llena de cientos de líneas de estilos y el HTML pierde claridad: cuesta ver dónde termina la estructura y dónde empiezan los estilos.

### Forma 3 — Archivo externo `.css` (la actual) 🔴

La solución definitiva: separar en **dos archivos**. El HTML por un lado, los estilos por otro, en un archivo con extensión `.css`:

```css
/* styles.css — solo estilos, sin etiqueta <style> */
h1 { color: red; }
```

Y conectás los dos archivos (sección 4). Resultado: el HTML queda limpio (solo estructura), el CSS queda aparte (solo presentación), y podés reutilizar la misma hoja en muchas páginas.

> **🔴 Moraleja del recorrido:** cada paso resolvió la redundancia del anterior. Inline → repetís todo. `<style>` → centralizás pero ensuciás el HTML. Archivo externo → separás responsabilidades del todo. Es la misma lógica de "no te repitas" (DRY) y "cada cosa en su archivo" que ya aplicás programando.

---

## 3. Anatomía de una regla CSS 🔴

Toda regla CSS tiene la misma forma:

```css
selector {
    propiedad: valor;
    propiedad: valor;
}
```

```css
h1 {                  /* SELECTOR: a qué elementos les aplica */
    color: red;       /* PROPIEDAD: color  →  VALOR: red */
    font-size: 45px;  /* otra propiedad: valor */
}
```

- **Selector:** *a quién* le aplicás los estilos (todos los `h1`, los de cierta clase, etc.). Las tres formas de seleccionar van en la sección 5.
- **Llaves `{ }`:** encierran el bloque de declaraciones.
- **Declaración:** un par `propiedad: valor;`. **Siempre termina en `;`** (punto y coma).

> Notá que dentro de un atributo `style=""` (inline) escribís lo mismo pero sin selector ni llaves — porque el "a quién" ya es la propia etiqueta. En un archivo `.css` necesitás el selector para decir a quién.

---

## 4. Conectar el CSS al HTML 🟡

Dos archivos separados no se conocen entre sí. Hay que presentarlos. En el `head` del HTML ponés un `<link>`:

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

- **`rel="stylesheet"`** declara el **tipo de relación**: "lo que te estoy conectando es una hoja de estilos".
- **`href="styles.css"`** es la **ruta** al archivo (acá, mismo nivel que el `index.html`; si estuviera en una carpeta, sería `href="css/styles.css"`).
- `<link>` es **auto-cerrada** (no lleva cierre) — recordá de la Parte 1.

> **Truco para verificar que quedó linkeado:** ponele al `body` un `background-color` bien evidente desde el CSS y refrescá. Si la página se pinta, el link funciona. Si no pasa nada, está mal la ruta o el `rel`. Es el "hola mundo" del CSS.

---

## 5. Los tres selectores: tag, clase, id 🔴

Esta es la pieza central de CSS: cómo apuntás a los elementos que querés estilar. Hay tres maneras, de la más general a la más específica.

### 5.1 Por etiqueta (tag) — la más general

Apuntás a **todos** los elementos de ese tipo, por su nombre, sin nada adelante:

```css
h1 {           /* TODOS los h1 de la página */
    color: red;
}
```

- ✅ **Lo bueno:** ahorra código. Una regla, todos los `h1`.
- ⚠️ **Lo malo:** afecta a **todos** sin distinción. Si querés que *algunos* `h1` sean distintos, este selector no te sirve — necesitás algo más fino.

### 5.2 Por clase (`.`) — reutilizable

Una **clase** es una etiqueta que vos le ponés a uno o varios elementos para agruparlos. En el HTML, con el atributo `class`; en el CSS, con un **punto** adelante:

```html
<h1 class="fuente-roja">Título</h1>
<p class="fuente-roja">Párrafo</p>      <!-- la MISMA clase en otro elemento -->
```

```css
.fuente-roja {        /* el punto = "esto es una clase" */
    color: red;
}
```

- ✅ **Reutilizable:** definís el estilo **una vez** y se lo aplicás a **cuantos elementos quieras** (un `h1`, un `p`, lo que sea). Es la forma más usada en la práctica.
- ✅ **Múltiples clases:** un mismo elemento puede tener **varias clases** a la vez, separadas por espacio. Se combinan:

```html
<h1 class="font-family-prata color-azul">Título</h1>
```

> **El patrón pro (que Rodrigo mostró):** en vez de repetir `display: flex;` en veinte reglas distintas, definís **una clase genérica** y se la pegás a cada elemento que la necesite. En Car Zero está esto exacto:
> ```css
> .flex-row {        /* la idea: generalizar, no hacer una clase por elemento */
>     display: flex;
>     flex-direction: row;
> }
> ```
> Y se la aplicás a cualquier cosa que tenga que ser una fila. Reutilización pura. (Flexbox lo ves en la Parte 3; lo que importa acá es el *patrón* de la clase genérica.)

### 5.3 Por id (`#`) — único

Un **id** identifica a **un solo elemento**. La regla: los id son **únicos** — no debería haber dos elementos con el mismo id en la página (igual que un id en una base de datos). En el HTML con `id`; en el CSS con **numeral** (`#`):

```html
<h2 id="titulo-clase">Esta es la clase de HTML</h2>
```

```css
#titulo-clase {       /* el # = "esto es un id" */
    background-color: blueviolet;
}
```

> **🔴 Clase vs id — la diferencia que te van a preguntar:**
> - **Clase:** reutilizable. La aplicás a **muchos** elementos. Para estilos que se repiten ("todos los botones azules").
> - **Id:** único. Identifica a **un** elemento. Para referenciar algo puntual.
>
> Además del CSS, los id se usan muchísimo desde **JavaScript** (para agarrar *ese* input específico y leer su valor) y como **destino de anclas** (`href="#servicios"` → el elemento con `id="servicios"`, que viste en la Parte 1).

> **🎯 Para el parcial / la práctica:** "¿cuándo clase y cuándo id?" → clase para lo que se repite, id para lo único. Es una pregunta de definición clásica.

---

## 6. La cascada 🔴

Acá empieza la parte que le da el nombre a CSS y que más confunde. La **cascada** es la regla de cómo el navegador **lee** la hoja de estilos: **de arriba hacia abajo, línea por línea**, aplicando todo lo que va encontrando.

¿Qué pasa si dos reglas estilan lo mismo? **Gana la última leída.**

```css
h1 { color: red; }     /* el navegador aplica rojo... */
h1 { color: blue; }    /* ...pero después lee esto y lo pisa: queda AZUL */
```

El usuario ve **azul**, porque el navegador leyó el rojo, lo aplicó, siguió bajando, encontró el azul y lo pisó.

> **"¿Y quién va a definir lo mismo dos veces a propósito?"** Pasa más de lo que creés, por dos motivos: (1) en una hoja de 500 líneas te olvidás de que ya estilaste algo y lo volvés a estilar; (2) cuando combinás **varias hojas de estilo** (la tuya + una importada de otro lado), una puede pisar a la otra. La cascada explica por qué a veces "el estilo no me toma": probablemente algo más abajo lo está pisando.

---

## 7. La especificidad 🔴

La cascada (orden) no es la única regla. Hay una segunda, más fuerte, que puede ganarle al orden: la **especificidad**. La idea: **cuanto más específico es un selector, más peso tiene**, sin importar el orden.

El ranking de peso, de menor a mayor:

| Selector | Peso | Ejemplo |
|---|---|---|
| Etiqueta (tag) | 🟢 bajo | `h1 { }` |
| Clase (`.`) | 🟡 medio | `.azul { }` |
| Id (`#`) | 🔴 alto | `#titulo { }` |

```css
.azul { color: blue; }   /* clase: peso medio */
h1    { color: green; }   /* tag: peso bajo — ¡y viene DESPUÉS! */
```

```html
<h1 class="azul">Título</h1>
```

> **¿De qué color queda el `h1`?** **Azul.** Aunque la regla `h1 { color: green }` viene **después** (y por cascada debería pisar), la clase `.azul` es **más específica**, entonces gana. La especificidad le gana al orden.

Y si metés un id, gana sobre todo:

```css
#rojo { color: red; }     /* id: peso alto → gana sobre clase y tag */
.azul { color: blue; }
h1    { color: green; }
```

```html
<h1 id="rojo" class="azul">Título</h1>   <!-- queda ROJO -->
```

> **🔴 Regla mental:** primero manda la **especificidad** (id > clase > tag). **Solo cuando hay empate** de especificidad, desempata la **cascada** (gana el último). Tener esto claro te ahorra horas de "no entiendo por qué no me toma el estilo".

> **Se pueden combinar:** un elemento puede tener id **y** clases **y** ser estilado por su tag, todo a la vez. No hay problema; el navegador resuelve cuál gana propiedad por propiedad según especificidad y orden.

---

## 8. Selectores descendentes y agrupados 🟡

Dos formas más de seleccionar que aparecen por todos lados en Car Zero:

### Descendente (con espacio): "los X que están dentro de Y"

```css
header img {        /* TODAS las img que estén DENTRO de un header */
    width: 100px;
}

.cars h4 {          /* los h4 que estén dentro de un elemento con clase "cars" */
    text-align: center;
}
```

El **espacio** entre selectores significa "descendiente de". `header img` no es "header y también img"; es "las img adentro de header". Aprovecha la estructura de árbol de la Parte 1.

### Agrupado (con coma): "aplicá esto a todos estos a la vez"

```css
.cars h4, .services h4 {   /* a los h4 de .cars Y a los de .services, lo mismo */
    text-align: center;
    font-size: 45px;
}
```

La **coma** agrupa selectores para no repetir el bloque de estilos. Es puro ahorro de código.

> **Heads-up (el smell que cazaste y el profe admitió):** en Car Zero hay una regla `nav, nav ul { display: flex; ... }` **y además** una clase `.navigation-menu { display: flex; ... }` aplicada a ese mismo `ul`. Hay redundancia: el `ul` recibe la instrucción de ser flex por dos caminos. Rodrigo lo reconoció en vivo ("estoy siendo redundante, podría borrar uno"). No rompe nada — y por especificidad gana la clase — pero es código que sobra. Buen ejemplo de que "funciona" no es lo mismo que "está limpio".

---

## 9. Propiedades de texto y color 🟡

Las que aparecen en la página, para que las reconozcas:

```css
selector {
    color: red;                 /* color de la FUENTE (no del fondo) */
    background-color: black;    /* color de FONDO */
    font-size: 45px;            /* tamaño de fuente, acá en píxeles */
    text-align: center;         /* alineación del texto: left / center / right */
}
```

> **`color` vs `background-color`:** trampa de principiante. `color` es el color de la **letra**; `background-color` es el del **fondo**. No se llaman parecido por casualidad, pero son cosas distintas.

### Formas de definir un color 🟡

El mismo color se puede escribir de varias maneras:

| Forma | Ejemplo | Cuándo |
|---|---|---|
| Por nombre | `red`, `aliceblue`, `blueviolet` | Rápido, para prototipar. Limitado. |
| RGB | `rgb(56, 127, 181)` | Control total: rojo, verde, azul (0-255 cada uno). |
| RGBA | `rgba(56, 127, 181, 0.573)` | Igual que RGB **+ opacidad** (el 4º valor, de 0 a 1). |
| Hexadecimal | `#387fb5` | Lo más usado en diseño. Misma info que RGB en otra notación. |

> **El parámetro `A` de RGBA = opacidad / transparencia.** `0` = invisible, `1` = opaco total. En Car Zero se usa para el efecto hover: al pasar el mouse, el color de fondo se vuelve un poco transparente (`rgba(56, 127, 181, 0.573)`) y da sensación de "se aclaró". Truco visual barato y efectivo.
>
> Para elegir colores: el editor (Cursor/VS Code) suele darte un *color picker* al lado del valor, o podés googlear "color picker".

---

## 10. El modelo de cajas (box model) 🔴

Este es **el** concepto que organiza todo el espaciado de una página. Recordá de la Parte 1: cada elemento es una **caja**. Pues bien, esa caja tiene capas, de adentro hacia afuera:

```
┌─────────────────── margin (espacio EXTERNO) ──────────────────┐
│   ┌─────────────── border (el borde) ────────────────────┐   │
│   │   ┌─────────── padding (espacio INTERNO) ─────────┐   │   │
│   │   │                                                │   │   │
│   │   │            CONTENT (el contenido)              │   │   │
│   │   │                                                │   │   │
│   │   └────────────────────────────────────────────────┘   │   │
│   └────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

- **Content:** el contenido en sí (el texto, la imagen).
- **Padding:** espacio **interno** — entre el contenido y el borde. "Aire por dentro de la caja".
- **Border:** el borde de la caja.
- **Margin:** espacio **externo** — entre esta caja y las de al lado. "Aire por fuera de la caja".

> **🔴 Margin vs padding — la distinción que tenés que tener clavada:**
> - **`margin` = margen EXTERNO.** Empuja a la caja **separándola de las demás**. Desde el borde hacia **afuera**.
> - **`padding` = margen INTERNO.** Separa el **contenido del borde**, dentro de la misma caja. Desde el borde hacia **adentro**.
>
> Analogía: la caja es un cuadro colgado en la pared. El `padding` es el *passe-partout* (el margen blanco entre la foto y el marco). El `margin` es la distancia entre este cuadro y el cuadro de al lado.

> **Para verlo en vivo:** en las DevTools (botón derecho → Inspeccionar), el navegador colorea las capas: el contenido en **azul**, el padding en **verde**, el margin en **naranja**. Inspeccionar un elemento y ver esos colores es la mejor forma de entender el box model de una.

### El shorthand y el truco del reloj 🟡

Podés definir cada lado por separado:

```css
padding-top: 15px;
padding-right: 10px;
padding-bottom: 15px;
padding-left: 10px;
```

…o usar el **shorthand** con cuatro valores. ¿En qué orden? **Como un reloj**: empezás arriba (las 12) y girás en el sentido de las agujas:

```css
padding: 15px 10px 15px 10px;
/*       ↑     ↑    ↑     ↑
       arriba derecha abajo izquierda
        (12)   (3)   (6)    (9)        */
```

Y si querés el **mismo valor para los cuatro lados**, un solo número:

```css
padding: 15px;   /* 15px arriba, derecha, abajo e izquierda */
```

> Esta lógica de "reloj" (top → right → bottom → left) no es solo para `padding`: vale para `margin` y varias propiedades más. Memorizá el sentido horario y te sirve para todo.

### El borde: `border` 🟡

```css
border: 1px solid red;        /* los 4 bordes: 1px de ancho, sólido, rojo */
border-bottom: 1px solid rgb(56, 127, 181);   /* SOLO el borde de abajo */
```

`border` afecta los cuatro lados; `border-bottom` (o `-top`, `-left`, `-right`) afecta uno solo. El valor lleva tres cosas: **ancho** (`1px`), **estilo** (`solid`, `dashed`…) y **color**. En Car Zero el header tiene solo un `border-bottom` celeste, que es esa línea que lo separa del resto.

---

## 11. La propiedad `display` 🔴

`display` define **cómo se comporta un elemento dentro del flujo de la página** — si ocupa todo el ancho, si convive con otros al lado, si directamente no se muestra. Es la base de todo lo que viene en la Parte 3.

Por defecto, cada etiqueta ya viene con un `display`. Los cuatro valores que tenés que conocer:

### `block` — apila, ocupa todo el ancho

```css
display: block;
```

Un elemento `block` ocupa **el 100% del ancho disponible**, aunque su contenido sea chiquito. Por eso el siguiente elemento se va **abajo** (no le queda lugar al costado). Son `block` por defecto: `div`, `p`, `h1`-`h6`, `header`, `section`…

> **Cómo lo comprobás:** si a un `<p>` con poco texto le ponés un `background-color`, vas a ver que el color ocupa **toda la línea** de lado a lado, aunque el texto sea corto. Eso prueba que la caja (block) ocupa todo el ancho.

### `inline` — en línea, solo lo que necesita

```css
display: inline;
```

Un elemento `inline` ocupa **solo el espacio de su contenido**, ni un píxel más, y **convive con otros al lado** (no salta de línea). Son `inline` por defecto: `b`, `a`, `span`…

> Por eso dos `<b>` seguidos ("Hola" y "cómo estás") aparecen **uno al lado del otro**, mientras que dos `<p>` aparecen **uno debajo del otro**. La diferencia es su `display` por defecto.

### `inline-block` — lo mejor de los dos mundos

```css
display: inline-block;
```

Se comporta **en línea** (convive al lado de otros) **pero** acepta propiedades que el `inline` puro ignora, como `width`, `padding` o `height`. Útil cuando querés algo que esté al lado de otra cosa pero al que igual puedas darle dimensiones.

> **Detalle fino:** un `inline` puro **ignora** el `width` que le pongas. Si necesitás que algo esté en línea **y** tenga ancho propio, ahí va `inline-block`.

### `none` — no se muestra

```css
display: none;
```

El elemento **desaparece**: no se ve y no ocupa lugar (es como si no existiera en la página). Esto es **clave para responsive**: en Car Zero, el menú de hamburguesa está en `display: none` en escritorio y "aparece" (`display: block`) solo cuando la pantalla se achica. Lo vas a ver en acción en la Parte 3.

### Resumen 🔴

| `display` | Ancho | ¿Convive al lado? | ¿Acepta width/height? |
|---|---|---|---|
| `block` | 100% | No (apila) | Sí |
| `inline` | lo del contenido | Sí | No |
| `inline-block` | lo del contenido | Sí | Sí |
| `none` | — (no se muestra) | — | — |

> Falta el más importante de todos para layout: **`display: flex`**. Ese tiene Parte 3 propia, porque es lo que el profe marcó como lo central de la clase.

---

## Checkpoint

Si podés responder esto sin volver al apunte, la Parte 2 está digerida:

1. Nombrá las tres formas de aplicar estilos en orden histórico. ¿Qué problema resolvió cada paso respecto del anterior?
2. ¿Cuál es la estructura de una regla CSS? Nombrá selector, propiedad y valor en un ejemplo.
3. ¿Cómo conectás un archivo `.css` con tu HTML? ¿Qué hacen `rel` y `href`?
4. Explicá los tres selectores (tag, clase, id): cómo se escriben en CSS y cuándo usar cada uno.
5. ¿Cuál es la diferencia entre clase e id? Dá un caso de uso para cada una.
6. ¿Qué es la cascada? Si dos reglas iguales en especificidad estilan lo mismo, ¿cuál gana?
7. ¿Qué es la especificidad? Ordená tag, clase e id por peso. Si una clase y un tag chocan y el tag viene después, ¿cuál gana y por qué?
8. ¿Qué hace el espacio entre dos selectores (`header img`)? ¿Y la coma (`.cars h4, .services h4`)?
9. ¿Qué significa el 4º valor en `rgba(...)`? ¿Para qué se suele usar?
10. Dibujá (o describí) el modelo de cajas de afuera hacia adentro. ¿Cuál es la diferencia entre `margin` y `padding`?
11. En `padding: 10px 20px 30px 40px`, ¿a qué lado corresponde cada valor?
12. Explicá `block`, `inline`, `inline-block` y `none`. ¿Por qué dos `<p>` se apilan y dos `<b>` van al lado?

---

**FIN DEL APUNTE MAESTRO — SEMANA 8 PRÁCTICA, PARTE 2**

*La Parte 3 entra en el layout pesado: Flexbox a fondo (lo que el profe marcó como lo más importante), posicionamiento y eje Z, fondos y fuentes, pseudo-clases, y responsive con media queries — más el recorrido completo del `styles.css` y la resolución del desafío del viewport.*
