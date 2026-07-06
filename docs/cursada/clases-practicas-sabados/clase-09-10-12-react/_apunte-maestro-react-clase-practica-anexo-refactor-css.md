# 📎 ANEXO ADICIONAL — Refactor de CSS a CSS-in-JS (emotion)

## Qué se hizo en la branch `chore-emotion-css-refactor` y por qué

---

> ⚠️ **Contenido ADICIONAL, no evaluable.** Esto documenta un **refactor de estilado** que se le hizo al repo en una branch aparte. Es un *chore* (mantenimiento): **cambia cómo está estilada la app, no qué hace.** La lógica de React (estado, hooks, routing, contexto) **queda igual**. Lo dejo documentado para que no se te escape qué se cambió ni —sobre todo— **el porqué**.

---

## 1. ¿De dónde sale? La linealidad

Lo primero, porque era tu duda: **esta branch NO quedó suelta.** Es la continuación más nueva, construida encima de la branch del Context:

```
   ┌─────────────────────┐     ┌─────────────────────┐     ┌──────────────────────────┐
   │  clase 10            │ ──► │  context (carrito)  │ ──► │  emotion-css-refactor    │
   │  (front + carrito    │     │  refactor del       │     │  refactor del ESTILADO   │
   │   por props)         │     │  carrito a Context  │     │  a CSS-in-JS (emotion)   │
   └─────────────────────┘     └─────────────────────┘     └──────────────────────────┘
        funcionalidad              estado global                  estética / mantenimiento
```

La prueba de que parte del Context: esta branch **tiene** la carpeta `context/` con el provider del carrito (lo veremos en la sección 5). Así que el orden de lectura es: primero el Context (Parte 4), después esto.

---

## 2. El cambio central: de archivos `.css` a CSS-in-JS

### Qué problema venía arrastrando

Hasta esta branch, cada componente tenía **su propio archivo `.css` separado**. Eso funciona, pero recordá del Módulo 10 los dos dolores del CSS común: los estilos son **globales** (las clases pueden chocar entre archivos) y están **separados** del componente (tenés que saltar entre el `.jsx` y el `.css`).

El refactor migra **todo** a **CSS-in-JS con emotion**: los estilos se escriben con JavaScript, dentro del mismo archivo del componente, usando `styled` de `@emotion/styled`.

### Antes / después (el Header, como ejemplo real)

**ANTES** — dos archivos:

```javascript
// Header.jsx (context branch)
import './Header.css';                        // ← importa un archivo aparte

const Header = (props) => {
  return (
    <header className="header">               // ← se estila por className
      ¡Hola {props.username}, ...!
    </header>
  );
};
```
```css
/* Header.css (archivo separado) */
.header {
  text-align: center;
  color: var(--primary-white);               // ← color por variable CSS
  background-color: var(--secondary-green);
}
```

**DESPUÉS** — un solo archivo, sin `.css`:

```javascript
// Header.jsx (emotion branch)
import styled from "@emotion/styled";
import { theme } from "../../theme.js";

// styled.header crea un componente <header> con estos estilos ya puestos
const StyledHeader = styled.header`
  text-align: center;
  color: ${theme.colors.primaryWhite};         // ← color desde un objeto JS
  background-color: ${theme.colors.secondaryGreen};
`;

const Header = (props) => {
  return (
    <StyledHeader>                              // ← se usa como un componente
      ¡Hola {props.username}, ...!
    </StyledHeader>
  );
};
```

### Por qué se hace esto

- **`styled.header\`...\`** crea un **componente** que renderiza un `<header>` con esos estilos **horneados adentro**. Lo usás como `<StyledHeader>` en vez de `<header className="header">`.
- emotion genera **nombres de clase únicos automáticamente** → los estilos quedan **encapsulados**, no chocan con los de otro componente. (Resuelve el problema del CSS global.)
- El estilo **vive al lado del componente**: no saltás entre archivos.
- Como es JavaScript, los valores (los colores) salen de un objeto (`theme.colors.X`) en vez de variables CSS — y eso habilita la sección que sigue.

> Esto es **exactamente** el CSS-in-JS que en la clase 12 quedó solo en las slides (Parte 4 §4.1) y que viste conceptual en el **Módulo 10**. Acá está **aplicado de verdad** a tu repo.

---

## 3. El `theme.js`: un solo lugar para la identidad visual

El refactor agregó un archivo nuevo, `src/theme.js`, con **un objeto JavaScript** que centraliza los colores y la fuente de la marca:

```javascript
// src/theme.js
export const theme = {
  colors: {
    primaryGreen:   'rgb(30, 126, 52)',
    secondaryGreen: 'rgb(72, 168, 90)',
    primaryOrange:  'rgb(255, 140, 0)',
    primaryWhite:   'rgb(250, 250, 250)',
    primaryGray:    'rgb(36, 36, 36)',
  },
  fonts: { primary: "'Poppins', sans-serif" },
};
```

### Por qué

Antes, los colores vivían como **variables CSS** (`var(--secondary-green)`) en el `index.css`. Ahora viven como un **objeto JS** que cualquier styled-component importa (`theme.colors.secondaryGreen`).

```
   ANTES                          DESPUÉS
   index.css                      theme.js
   :root {                        export const theme = {
     --secondary-green: ...;        colors: { secondaryGreen: ... }
   }                              }
        │                              │
        ▼ (var(--secondary-green))     ▼ (theme.colors.secondaryGreen)
   los .css                        los styled-components (JS)
```

La ventaja: **una única fuente de verdad** para la paleta, accesible desde el JavaScript de los componentes. Cambiás un color en `theme.js` y se actualiza en toda la app. Es la misma idea del `ThemeProvider` de MUI (Parte 3 §1), pero hecha a mano para emotion.

---

## 4. Bootstrap afuera: el spinner pasa a MUI

El refactor **sacó las librerías `bootstrap` y `react-bootstrap`** de las dependencias. ¿Qué dependía de bootstrap? El spinner de carga del `Home`. Se reemplazó por el de MUI:

**ANTES:**
```javascript
import { Spinner } from 'react-bootstrap';
// ...
<div className="spinner"><Spinner /></div>
```

**DESPUÉS:**
```javascript
import { CircularProgress } from '@mui/material';
import styled from '@emotion/styled';

const SpinnerWrapper = styled.div`
  display: flex;
  justify-content: center;
  align-items: center;
`;
// ...
<SpinnerWrapper><CircularProgress /></SpinnerWrapper>
```

### Por qué

El proyecto **ya usa MUI** (Parte 3 §1). Tener **además** bootstrap solo para un spinner es cargar una librería entera al pedo. Sacarla = una dependencia menos, menos peso, más coherencia (todo el visual sale de MUI + emotion). El contenedor que centra el spinner ahora también es emotion (`SpinnerWrapper`), consistente con el resto.

---

## 5. El contexto del carrito: rename y una mejora

El refactor también tocó el archivo del contexto (de la branch anterior). Dos cambios:

**Cambio 1 — rename al español** (la lógica **no cambia**, solo los nombres):

| Antes (context branch) | Después (emotion branch) |
|---|---|
| `CartContext` | `CarritoContext` |
| `CartProvider` | `CarritoProvider` |
| `useCart` | `useCarrito` |

> ⚠️ **Ojo para tu material:** los apuntes (Parte 4) usan los nombres en **inglés** (`useCart`); el último estado del repo los tiene en **español** (`useCarrito`). Es el **mismo** concepto y la misma lógica — solo cambió cómo se llaman.

**Cambio 2 — una mejora chica pero linda:**

```javascript
// antes:    const CarritoContext = createContext();
// después:  const CarritoContext = createContext(null);
```

¿Te acordás que cuando revisamos la branch del Context te marqué que crear el contexto **sin valor por defecto** era un cabo suelto (si usabas `useCarrito()` fuera del Provider, daba `undefined` y rompía)? **Esta branch justo lo corrige** poniéndole un default explícito (`null`). Es un detalle, pero muestra que el refactor también limpió esa arista que habíamos señalado.

---

## 6. Mapa de qué tocó (el alcance completo)

Para que tengas la foto entera de qué se modificó, agregó y sacó:

```
🗑️  SE FUERON (~10 archivos .css)        ➕  SE AGREGARON
    Header.css                              theme.js              (paleta + fuente en JS)
    Navbar.css                              @emotion/styled       (dependencia)
    ProductCarousel.css
    CarouselItem.css                     ✏️  CAMBIARON
    ProductSearchBar.css                    todos los .jsx        (de className → styled)
    Checkout.css                            CartContext→CarritoContext (rename + null)
    Home.css                                index.css             (quedó solo el global)
    Layout.css                              package.json          (deps actualizadas)
    App.css
    ProductDetailPage.css                ➖  SE SACARON (dependencias)
    (queda solo index.css)                  bootstrap · react-bootstrap
```

**Nada de esto cambió la funcionalidad de la app.** Mismos componentes, mismo estado, mismo routing, mismo carrito. Cambió **cómo se escriben los estilos** (de `.css` a emotion), de dónde salen los colores (de variables CSS a `theme.js`), y se limpió una librería de más.

---

## 🧷 Cierre

Esta branch es la **materialización real del CSS-in-JS** que en la clase 12 quedó solo conceptual. El recorrido teórico fue: las slides explicaban "estilos con JS en vez de `.css`" (Módulo 10, Parte 4 §4.1), pero el repo seguía usando `.css`. **Acá por fin se hizo el cambio**, y podés ver el patrón aplicado a componentes que ya conocés.

En una frase: **mismo React, estilado más moderno y prolijo.** Si en algún momento querés practicar CSS-in-JS en tu TP, este refactor es tu ejemplo concreto de cómo se ve.

> 🔎 Profundización del concepto: **Módulo 10** del recorrido · **Parte 4 §4.1** del apunte maestro.

---

**FIN DEL ANEXO — REFACTOR DE CSS A CSS-IN-JS (NO EVALUABLE)**
