# Apunte Resumen — Semana 8 Práctica

## Front básico: HTML, CSS y Layout (Flexbox + Responsive)

> **Propósito:** repaso de repetición espaciada. Condensa **todos** los puntos del apunte maestro (partes 1, 2 y 3) sin omitir ninguno. Marcas: 🔴🟡🟢 = importancia | 🎯 = esencial para aplicar (TP/práctica) | 📘 = contexto para parcial. Código en fragmentos completos y comentados.

---

## Info operativa 📘

- Taller práctico de Front básico (sábado). Lideró Rodrigo (ayudante), coordinó Eze. Código en vivo armando la landing "Car Zero" (concesionaria). El repo se comparte; el que tenés (`Taller-HTML-CSS`) es la versión limpia/terminada.
- Faltan varias imágenes en el repo (`carzero-logo.png`, `auto.jpg`, los `.png` de servicios…); el `alt` deja en evidencia cuáles.
- ⚠️ **Esto NO es el stack del TP de frontend.** La entrega de front va con **React + Next.js + Axios**. HTML/CSS pelado es la **base** que corre por debajo de React. Entender esto hace que React no sea magia.
- Smells del repo (trade-offs, no errores graves): redundancia `nav, nav ul` + `.navigation-menu`; CSS muerto `#financiacion`; `disable` sin `d` en el option-placeholder (lo válido es `disabled`).

---

# PARTE 1 — HTML: la estructura

## 1. Qué es HTML 🔴📘

*HyperText Markup Language*. Lenguaje de **marcado** (no de programación: sin lógica, sin `if`/loops/variables) creado por Tim Berners-Lee para compartir documentos. **Marcado** = etiquetás contenido ("esto es título/párrafo/imagen") y el navegador lo renderiza. **Hipertexto** = texto con enlaces. La *estructura* casi no cambió en 30 años; lo que evolucionó fue CSS (presentación) y JS (comportamiento).

> **🎯 Para el parcial, si te preguntan:** *¿Por qué HTML no es un lenguaje de programación?* Porque no permite lógica: no tiene condicionales, bucles ni variables, no realiza cálculos. Es declarativo: describe *qué* hay (la estructura del contenido), no *qué hacer*. La lógica la aporta JavaScript.

## 2. La etiqueta 🔴

Unidad mínima. Mayoría se **abre y cierra** con el contenido en medio: `<h1>Hola</h1>` (la `/` marca el cierre). **Auto-cerradas** (sin contenido, no llevan cierre): `<img>`, `<br>`, `<link>`, `<input>`. El texto fuera de etiquetas se muestra como **texto plano**.

> **🔴 Trampa clave:** el navegador **ignora tus saltos de línea y espacios extra** del código (los colapsa). Para un salto visible → `<br>`.

## 3. La página como árbol de cajas 🔴🎯

Dos vistas de lo mismo: **cajas anidadas** (una dentro de otra) y **árbol** (tronco `html` → ramas `head`/`body` → ramas más finas). Parentesco: **padre** (contiene), **hijo** (contenido), **hermanos** (mismo nivel). Se **indenta** cada anidamiento para ver la jerarquía. Este árbol es el modelo de datos de toda página; cuando lo mira JS se llama **DOM**. CSS de layout y JS razonan sobre padre-hijo constantemente.

## 4. Esqueleto del documento 🔴🎯

```html
<!DOCTYPE html>        <!-- "esto es HTML moderno" -->
<html lang="es">       <!-- raíz; idioma (accesibilidad + SEO) -->
<head> </head>         <!-- metadatos: NO se ven -->
<body> </body>         <!-- TODO lo visible -->
</html>
```

**Atributos:** info extra en la etiqueta, forma `nombre="valor"` (ej. `lang`, `src`, `href`, `type`). **Comentarios HTML:** `<!-- ... -->` (en CSS son distintos: `/* ... */`).

## 5. El `head`: metadatos 🟡🎯

```html
<meta charset="UTF-8">                                         <!-- acentos/ñ OK -->
<meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- responsive -->
<title>Car Zero</title>                                        <!-- texto de la pestaña -->
<link rel="icon" href="carzero-logo.png">                      <!-- favicon -->
<link rel="stylesheet" href="styles.css">                      <!-- conecta el CSS -->
```

- `charset="UTF-8"` 🟡: sin esto, acentos rotos (caracteres raros). Siempre va.
- `viewport` 🔴: imprescindible para que las **media queries** funcionen en mobile.
- `title` 🟢: rótulo de la pestaña (≠ `h1`). `link rel="icon"` 🟢: favicon.
- **Rutas relativas:** mismo nivel → `styles.css`; en carpeta → `img/logo.png`.

## 6. Elementos semánticos 🔴📘

`<header>` (encabezado), `<nav>` (menú), `<main>` (contenido principal), `<section>` (sección temática), `<footer>` (pie), `<div>` (caja **genérica sin significado**). Técnicamente nada impide usarlas mal, pero la etiqueta correcta importa por: **(1) mantenibilidad** (se lee de un vistazo), **(2) SEO** (Google premia la semántica), **(3) accesibilidad** (lectores de pantalla navegan por estas etiquetas).

> **🎯 Para el parcial, si te preguntan:** *¿Por qué conviene usar etiquetas semánticas en vez de `div` para todo?* Por tres razones: mantenibilidad (el código se entiende de un vistazo, como las capas en backend), SEO (los buscadores le dan peso a la semántica correcta y penalizan el mal uso), y accesibilidad (los lectores de pantalla usan `header`, `nav`, `main`, etc. para que una persona con discapacidad visual navegue la página). El `div` es el comodín para cuando ninguna semántica encaja.

## 7. Texto 🟡

`h1`-`h6` (títulos, niveles **semánticos** no solo de tamaño; el tamaño se ajusta con CSS), `p` (párrafo), `br` (salto, auto-cerrada), `b` (negrita visual; `strong` = negrita semántica/"importante", preferible). Todas traen estilos **por defecto** del navegador que después se pisan con CSS.

## 8. Links: `a` 🟡🎯

```html
<a href="https://otro.com">Externo</a>   <!-- a otro sitio -->
<a href="#servicios">Interno</a>         <!-- scroll al elemento id="servicios" -->
```

`href` define el destino. Interno (`#id`) hace scroll en la misma página, sin recargar.

## 9. Imágenes: `img` 🟡🎯

```html
<img src="logo.png" alt="logo">   <!-- auto-cerrada -->
```

`src` = ruta. `alt` = **doble función**: (1) fallback si la imagen no carga, (2) accesibilidad (lo leen los lectores de pantalla).

> **🎯 Para el parcial, si te preguntan:** *¿Qué dos funciones cumple el `alt` de una imagen?* Fallback (texto que se muestra si la imagen no carga por ruta rota o falta de conexión) y accesibilidad (los lectores de pantalla lo leen para describir la imagen a quien no puede verla). Por eso poner `alt` descriptivo es una práctica de accesibilidad citable.

## 10. Listas: `ol` / `ul` / `li` 🟡

`<ol>` ordenada (numerada), `<ul>` desordenada (bullets), `<li>` ítem (hijo de la lista). Uso real más común: **menús de navegación** (un `ul` con un `li` por opción; con CSS se le sacan los bullets y se pone horizontal con flex).

## 11. Formularios 🔴🎯

```html
<form action="your-url" method="post">     <!-- action = endpoint backend; method = verbo HTTP -->
    <input type="text" placeholder="Nombre">
    <input type="email" placeholder="Email" required>   <!-- valida formato + obligatorio -->
    <select name="servicio" required>
        <option value="" selected hidden>Elija…</option>  <!-- placeholder -->
        <option value="usados">Usados</option>            <!-- value = lo que se ENVÍA -->
    </select>
    <textarea name="message"></textarea>     <!-- texto largo; NO auto-cerrada -->
    <button type="submit">Enviar</button>    <!-- dispara el envío -->
</form>
```

- **`form`** 🔴: `action` = la **URL/endpoint de tu backend**; `method` = el **verbo HTTP** (`post`/`get`…). Al enviar, el navegador arma un **request HTTP** → es un cliente pegándole a tu API.
- **`input` types** 🟡: `text`, `email`, `tel`, `password`, `checkbox` (varias), `radio` (única). Atributos: `placeholder` (guía visual), `required` (obliga a completar), `name` (con el que viaja/levantás el dato — algunos inputs de Car Zero lo omiten, debería estar).
- **`type="email"`**: primera validación de formato (exige `@`) **en el cliente**.
- **`option`** 🔴: el **texto entre etiquetas** = lo que ve el usuario; el **`value`** = lo que se envía. Sin `value`, viaja vacío (bug clásico).

> **🔴🎯 Para el parcial, si te preguntan:** *¿Por qué la validación del lado del cliente no sirve como seguridad y dónde va la que sí?* Porque todo el HTML/CSS se puede ver y modificar desde el navegador (Inspeccionar), así que un atacante simplemente saltea las validaciones del frontend. La validación del cliente sirve para **UX** (evitar errores de tipeo), no para proteger. La validación **real va siempre del lado del servidor** — lo que ya hacés en backend con Zod en Controller/Service. Regla: cliente para UX, servidor para seguridad; ambas conviven.

---

# PARTE 2 — CSS y el modelo de cajas

## 1. Qué es CSS 🔴

*Cascading Style Sheets*. Lenguaje (sin lógica) para la **presentación**: pisa los estilos por defecto del navegador. **Cascading** = cómo resuelve conflictos entre reglas. Separar HTML/CSS/JS = separación de responsabilidades (como las capas en backend).

## 2. Tres formas de estilar (evolución) 🔴🎯

1. **Inline** (`<h1 style="color:red">`): no escala, redundante.
2. **`<style>` en el `head`**: centraliza pero ensucia el HTML.
3. **Archivo `.css` externo** (actual): separa del todo, reutilizable.

Cada paso resolvió la redundancia del anterior (lógica DRY).

## 3. Anatomía de una regla 🔴

```css
selector {              /* a QUIÉN aplica */
    propiedad: valor;   /* SIEMPRE termina en ; */
}
```

## 4. Conectar el CSS 🟡🎯

`<link rel="stylesheet" href="styles.css">` en el `head`. `rel` = tipo de relación; `href` = ruta. Verificar: ponele un `background-color` evidente al `body` y refrescá.

## 5. Tres selectores 🔴🎯

```css
h1        { }   /* TAG: todos los h1 (general) */
.fuente-roja { }/* CLASE (.): reutilizable, muchos elementos */
#titulo   { }   /* ID (#): único, un solo elemento */
```

Un elemento puede tener **varias clases** (`class="a b"`). Patrón clave: definir una **clase genérica** (ej. `.flex-row { display:flex; flex-direction:row; }`) y aplicarla a todo lo que la necesite, en vez de repetir.

> **🎯 Para el parcial, si te preguntan:** *¿Diferencia entre clase e id?* La **clase** (`.`) es reutilizable: se aplica a muchos elementos; se usa para estilos que se repiten. El **id** (`#`) es único: identifica un solo elemento; se usa para referenciar algo puntual (también desde JS y como destino de anclas `#id`).

## 6. Cascada 🔴

El navegador lee **de arriba a abajo**; ante reglas de **igual especificidad**, **gana la última**. Relevante con hojas largas o varias hojas combinadas: si "un estilo no toma", algo más abajo lo pisa.

## 7. Especificidad 🔴

Más específico = más peso, **sin importar el orden**:

| Selector | Peso |
|---|---|
| tag `h1` | 🟢 bajo |
| clase `.x` | 🟡 medio |
| id `#x` | 🔴 alto |

Si una clase y un tag chocan y el tag viene **después**, igual gana la **clase** (más específica). Solo ante **empate** de especificidad desempata la cascada (orden). Se combinan id + clase + tag sin problema.

> **🎯 Para el parcial, si te preguntan:** *Si un `<h1 class="azul">` recibe `.azul {color:blue}` y, más abajo, `h1 {color:green}`, ¿de qué color queda?* Azul. Aunque `h1` viene después (cascada), la clase `.azul` es más específica y la especificidad gana sobre el orden. La cascada solo desempata cuando la especificidad es igual.

## 8. Descendente y agrupado 🟡🎯

```css
header img { }          /* DESCENDENTE (espacio): las img DENTRO de header */
.cars h4, .services h4 { }  /* AGRUPADO (coma): mismo estilo a varios */
```

## 9. Texto y color 🟡

`color` = color de **letra**; `background-color` = **fondo**. `font-size` (px), `text-align` (left/center/right). Formas de color: **nombre** (`red`), **rgb** (`rgb(56,127,181)`), **rgba** (+ 4º valor = **opacidad** 0-1), **hex** (`#387fb5`). RGBA se usa para el efecto hover (color semitransparente).

## 10. Modelo de cajas 🔴🎯

De afuera hacia adentro: **margin** (externo) → **border** → **padding** (interno) → **content**.

```
[ margin  [ border  [ padding  [ CONTENT ] ] ] ]
```

- **`margin`** = espacio **externo**, separa la caja de las vecinas.
- **`padding`** = espacio **interno**, separa el contenido del borde.
- Analogía: cuadro en la pared → padding = passe-partout (entre foto y marco); margin = distancia al cuadro de al lado.
- **Shorthand reloj** (sentido horario desde las 12): `padding: 15px 10px 15px 10px;` = arriba, derecha, abajo, izquierda. Un solo valor = los cuatro lados.
- **`border`**: `1px solid color` (ancho, estilo, color); `border-bottom` = solo abajo.
- En DevTools: contenido **azul**, padding **verde**, margin **naranja**.

> **🎯 Para el parcial, si te preguntan:** *¿Diferencia entre `margin` y `padding`?* `margin` es el espacio **externo** de la caja (la separa de los elementos vecinos, desde el borde hacia afuera). `padding` es el espacio **interno** (separa el contenido del borde, desde el borde hacia adentro). En `padding: 10px 20px 30px 40px` el orden es arriba/derecha/abajo/izquierda (como un reloj).

## 11. `display` 🔴🎯

| `display` | Ancho | ¿Al lado? | ¿width/height? |
|---|---|---|---|
| `block` | 100% | No (apila) | Sí |
| `inline` | lo del contenido | Sí | **No** |
| `inline-block` | lo del contenido | Sí | Sí |
| `none` | no se muestra (ni ocupa lugar) | — | — |

Por defecto: `div`/`p`/`h1`-`h6`/`header` = block; `b`/`a`/`span` = inline. `display: none` es clave para responsive (mostrar/ocultar). Falta `flex` → Parte 3.

---

# PARTE 3 — Flexbox, posicionamiento y responsive

## 1. Flexbox 🔴🎯 (lo más importante de la clase)

`display: flex` se le pone al **contenedor padre**, que pasa a controlar a sus hijos.

```css
.contenedor {
    display: flex;                    /* 1. vuelve flex al contenedor */
    flex-direction: row;             /* 2. eje: row (fila, default) o column (columna) */
    justify-content: space-between;  /* 3. reparto en el eje principal */
    align-items: center;             /* 4. alineación en el eje cruzado (vertical en row) */
}
```

`justify-content`: `flex-start` (inicio), `flex-end` (final), `center`, `space-between` (extremos a los bordes, espacio en medio), `space-around` (espacio alrededor de cada ítem). `align-items: center` nivela a la misma altura.

> **🔴 La llave del responsive:** cambiar `flex-direction` de `row` a `column` apila los elementos automáticamente. Por eso conviene pensar todo con flex.

## 2. Posicionamiento 🟡

`position`: `static` (default, flujo normal), `relative` (respecto de su posición original, con `top`/`left`), `absolute` (respecto de la página, fuera del flujo), `fixed` (clavado en pantalla, no se mueve al scrollear — el header de Car Zero).

**Eje Z / `z-index`** 🟡: profundidad (qué está delante de qué). Cambiar el `position` de un elemento puede moverlo de capa y **descolocar a los vecinos** (anécdota: al poner el header `fixed`, la imagen "subió" detrás de él). `z-index` mayor = más al frente.

## 3. Fondos e imágenes de fondo 🟡🎯

Dos formas de poner imagen: **`<img>`** (la imagen es contenido) vs **`background-image`** (fondo, permite poner contenido encima — el banner con título sobre la foto).

```css
.car-banner {
    background-image: url('auto.jpg');
    background-repeat: no-repeat;     /* sin mosaico */
    background-size: cover;           /* cubre todo el contenedor (cover) / entero (contain) */
    background-position: 0px -150px;  /* encuadre */
}
```

Regla: imagen-contenido → `<img>`; imagen-fondo/decoración con cosas encima → `background-image`.

## 4. Fuentes 🟡🎯

```css
.titulo { font-family: "Prata", serif; font-size: 45px; font-weight: 400; font-style: normal; }
```

`font-weight` 400 normal / 700 negrita. **Google Fonts:** elegís fuente → pegás el `<link>` en el `head` (los `preconnect` aceleran la carga) → usás `font-family`. Patrón: definir **clases de fuente** reutilizables (`.font-family-prata { … }`) y aplicarlas con `class`.

## 5. Pseudo-clases y detalles 🟡

```css
li:hover { background-color: rgba(56,127,181,0.573); cursor: pointer; }  /* estado mouse encima + manito */
input::placeholder { color: rgb(56,127,181); opacity: 0.5; }
option:first-child { color: rgba(56,127,181,0.5); }
.tarjeta { border-radius: 10px; box-shadow: 0px 0px 18px 0px rgba(0,0,0,0.75); }
a { text-decoration: none; color: inherit; }  /* reset: saca subrayado/azul default; inherit = toma del padre */
```

`:hover` da interacción (color/cursor cambian). `inherit` = hereda el valor del padre, para pisar defaults del navegador.

## 6. Responsive: media queries 🔴🎯

```css
@media (max-width: 768px) {     /* se aplica SOLO en pantallas ≤ 768px */
    .car-options-nav { flex-direction: column; }   /* fila → columna (la magia de flex) */
    header nav   { display: none; }                 /* oculta menú largo */
    .menu-button { display: block; }                /* muestra hamburguesa */
    .car-banner  { background-image: url('car-mobile-background.jpg'); }  /* otra imagen */
}
```

Los estilos de afuera se aplican siempre; el `@media` **pisa** lo que cambia en pantalla chica (cascada/especificidad). Requiere el `<meta viewport>`. Patrón **hamburguesa**: en desktop menú visible + ícono `none`; en mobile menú `none` + ícono `block`.

## 7. El desafío del viewport 🔴

`width: 100vw` desconfigura al achicar porque **`100vw` incluye el ancho de la scrollbar vertical** → el elemento sobresale unos px → aparece scroll horizontal. **`100%`** se refiere al contenedor padre (sin scrollbar) y no desborda.

- Parche del repo: `body, html { overflow-x: hidden; }` (tapa el síntoma).
- Solución limpia: usar `width: 100%` en vez de `100vw`.

> **🔴 Clave:** `100vw` = ventana **con** scrollbar; `100%` = contenedor **sin** scrollbar. Para bloques a ancho completo, `100%` suele ser lo correcto.

## 8. Anatomía del `styles.css` 🟡🎯

Orden típico de la hoja: (1) clases reutilizables (fuentes, flex genéricos) → (2) `body/html` base → (3) sección por sección de arriba a abajo (header → banner → autos → servicios → contacto → footer), cada una con flex + box model + fondos → (4) **un** bloque `@media` que junta los cambios de mobile (casi todos `flex-direction: column` o `display: none/block`) → (5) reset de `a` al final. *(El recorrido completo y comentado del CSS está en el apunte maestro Parte 3.)*

## 9. Frameworks y reset 🟢📘

- **`reset.css`**: hoja que limpia los estilos por defecto del navegador; va **antes** de tu hoja (`<link>` reset, después styles). Car Zero hace reset manual (`margin:0; padding:0` + bloque `a`).
- **Bootstrap / Tailwind** 🟢: librerías que dan estilos pre-armados (Bootstrap = componentes/grillas; Tailwind = clases utilitarias en el HTML). **Por debajo son CSS aplicado a etiquetas HTML** — no son magia. El TP usa React/Next (no estos), pero React también produce HTML/CSS por debajo; todo esto es el sustrato.

---

**FIN DEL APUNTE RESUMEN — SEMANA 8 PRÁCTICA**
