# 📚 SEMANA 1 — PARTE 1: INTRODUCCIÓN A JAVASCRIPT (TEORÍA)

**Materia:** Desarrollo de Software — UTN FRBA  
**Clase:** Sábado 28/03/2026 (Práctica)  
**Profes:** Juani (principal), Valentín (ayudante), Ezequiel (coordinador)

---

## 1. ¿QUÉ ES JAVASCRIPT?

JavaScript es un **lenguaje de programación** creado en **1995** para el navegador **Netscape**. Su propósito original era **agregar interacción y dinamismo a las páginas web** — no fue pensado para construir sistemas completos.

Con el tiempo evolucionó y hoy se usa para **mucho más** que páginas web: frontend, backend, aplicaciones móviles y de escritorio.

**Dato clave para examen:** JavaScript **NO tiene relación con Java**. El nombre fue una estrategia de marketing. Son dos lenguajes completamente diferentes.

---

## 2. CONTEXTO Y RELEVANCIA

Según el ranking de GitHub Octoverse 2024, JavaScript está en el **top 2** de los lenguajes más usados del mundo (superado recientemente por Python). Si sumamos **TypeScript** (que es una extensión de JavaScript con tipado más estricto, top 3), juntos son lo más utilizado para desarrollo de software.

### ¿Por qué la cátedra eligió JavaScript?

Porque con **un solo lenguaje** se puede desarrollar:

```
JavaScript
├── Frontend → React, Angular, Vue.js
├── Mobile → React Native, Ionic
├── Desktop → Electron
└── Backend → Node.js, Deno, Bun
```

Esto permite cubrir **toda la cursada** (backend + frontend + integración) sin cambiar de tecnología.

**Aplicaciones reales hechas con JS:** VS Code, Discord, Microsoft Teams, Instagram, Airbnb.

---

## 3. HISTORIA Y NOMBRES

- **1995:** Creado por Brendan Eich para el navegador Netscape.
- La marca **"JavaScript"** actualmente pertenece a **Oracle**.
- La especificación abierta (no atada a Oracle) se llama **ECMAScript**.
- **ECMA** = European Computer Manufacturers Association — es la asociación que mantiene y evoluciona la especificación del lenguaje.
- Las versiones del lenguaje van asociadas a ECMAScript (ES6, ES2020, etc.).

**Para el examen:** Si ves "ECMAScript" en algún lugar, es lo mismo que JavaScript. La diferencia es que ECMAScript es la **especificación abierta** y JavaScript es la **marca comercial** de Oracle.

---

## 4. CLASIFICACIÓN DEL LENGUAJE

Esto es **fundamental** para examen. JavaScript se clasifica en varias dimensiones:

### 4.1 Lenguaje de scripting → Propósito general

- Nació como scripting (scripts pequeños para páginas web).
- Hoy es de **propósito general** (se usa para todo).

### 4.2 Débilmente tipado

Una variable puede cambiar de tipo sin restricción:

```javascript
let x = 42;       // x es un número
x = "hola";       // ahora x es un string
x = true;         // ahora x es un booleano
// JavaScript no se queja en ningún momento
```

**Contraste con Java:** En Java, si declarás `int x = 42`, no podés después hacer `x = "hola"`. No compila.

### 4.3 Dinámicamente tipado

Los tipos se resuelven **en tiempo de ejecución**, no en compilación.

```javascript
function sumar(a, b) {
    return a + b;
}

sumar(2, 3);       // → 5 (número + número)
sumar("2", 3);     // → "23" (string + número = concatenación)
// No hay error en ningún caso. JS lo resuelve en ejecución.
```

**Contraste con Java:** En Java, si definís el parámetro como `int a` y le pasás un string, **no compila**. El error se detecta antes de ejecutar.

**Implicación práctica:** En JS los errores aparecen **cuando ejecutás**, no antes. Esto acelera el desarrollo (no tenés que tipar todo) pero es un arma de doble filo (podés tener bugs escondidos que no ves hasta que el programa corre).

### 4.4 Multiparadigma

JavaScript soporta tres paradigmas:

| Paradigma | Qué significa | Ejemplo |
|---|---|---|
| **Objetos** | Programamos con objetos que se envían mensajes entre sí | Clases, `this`, métodos |
| **Funcional** | Las funciones son ciudadanos de primera clase (se pueden pasar como valores) | `map`, `filter`, `reduce`, callbacks |
| **Estructurado** | Tiene las estructuras clásicas de control | `for`, `if`, `while` |

**"Funciones de primera clase"** significa que podés tratar funciones como cualquier otro valor: asignarlas a variables, pasarlas como argumento a otras funciones, retornarlas desde funciones.

### 4.5 Modelo de objetos basado en prototipos

- JavaScript **NO tiene clases reales** por detrás. Lo que escribimos como `class` es azúcar sintáctica.
- Por debajo usa un **modelo de prototipos** (cada objeto tiene un prototipo del cual hereda propiedades).
- En la materia usamos clases (la sintaxis moderna), pero hay que saber que el modelo subyacente es prototipos.

### 4.6 Monohilo (single-threaded)

JavaScript tiene **un solo hilo de ejecución**. Esto genera una pregunta natural: si un backend tiene que atender a muchos usuarios al mismo tiempo, ¿cómo lo hace con un solo hilo?

**Respuesta:** Usa **asincronismo** — en vez de crear un hilo por usuario, usa un mecanismo de eventos que permite atender múltiples peticiones sin bloquear. Esto se va a ver en detalle en la próxima clase (Semana 2).

**Contraste con Java:** Java usa un enfoque **multi-hilo** (un hilo por cada usuario/petición). Son dos estrategias diferentes para resolver el mismo problema.

---

## 5. JAVASCRIPT EN EL NAVEGADOR

En el navegador, JS interactúa con el HTML a través del **DOM** (Document Object Model), que es una abstracción que representa los elementos HTML como objetos manipulables.

Para incluir JS en una página, se usa la etiqueta `<script>`:

```html
<!-- Opción 1: código inline -->
<body>
    <script>
        // Código JavaScript aquí
    </script>
</body>

<!-- Opción 2: archivo externo (más común) -->
<script src="index.js"></script>
```

**Nota:** En esta materia, el foco de las primeras semanas es **backend** (servidor). Frontend con HTML/CSS/JS viene a partir de la semana 7.

---

## 6. JAVASCRIPT EN EL SERVIDOR

Para ejecutar JS fuera del navegador necesitamos un **runtime** (entorno de ejecución):

| Runtime | Descripción |
|---|---|
| **Node.js** | El más clásico y extendido. Es el que vamos a usar en la materia. |
| **Deno** | Alternativa moderna, creada por el mismo creador de Node. |
| **Bun** | Alternativa nueva, enfocada en TypeScript y en performance. |

**Node.js** es básicamente un programa que instalás en tu computadora y que ejecuta archivos JavaScript. Es el equivalente a tener el compilador de C instalado, pero para JS (que es interpretado, no compilado).

```bash
# Para ejecutar un archivo JS con Node:
node index.js
```

**Para el examen:** Si te preguntan qué es Node.js, es un **runtime** (entorno de ejecución) que permite correr JavaScript en el servidor, fuera del navegador. Usa el motor **V8** (el mismo que usa Chrome).

---

## 7. TYPESCRIPT (MENCIÓN)

El profe mencionó TypeScript varias veces como solución a los problemas del tipado dinámico de JS:

- TypeScript es un **superset** de JavaScript: todo código JS válido es TS válido, pero TS agrega tipado estricto.
- Obliga a definir tipos de parámetros, retornos, variables.
- Detecta errores **antes** de ejecutar (en compilación/desarrollo).
- Es el top 3 en GitHub y cada vez se usa más.
- **Bun** (el runtime alternativo) es "TypeScript-first".

**En la materia:** Van a ver una herramienta que detecta errores antes de tiempo (el profe lo mencionó). Probablemente sea TypeScript o un linter.

---

## 8. INFORMACIÓN OPERATIVA DE LA CURSADA

Esto no es teoría pero es información que dieron en clase y que conviene tener registrada:

- **Sábados:** Clase virtual, todas las comisiones juntas, de 9:00 a ~11:00/11:30.
- **Profes del sábado:** Juani y Valentín (práctica/código). Ezequiel (coordinador).
- **Herramienta:** Node.js + VS Code.
- **Comunicación:** Discord para dudas de práctica. Escribir por chat primero, micrófono solo si no responden.
- **TPs:** Se hablan con el profe del **martes** (cada comisión por separado), no con los del sábado.
- **Todos trabajan el mismo TP**, pero cada comisión lo hace con su profe del día de semana.
- **No hay guía de ejercicios separada.** La práctica es el TP + evolutivos opcionales.
- **Formulario de asistencia** al final de cada clase — no olvidar completarlo.

---

## RESUMEN PARA REPASO RÁPIDO

| Concepto | Dato clave |
|---|---|
| ¿JS es Java? | **NO.** Solo comparten nombre por marketing. |
| Año de creación | **1995**, para el navegador Netscape |
| Marca "JavaScript" | Pertenece a **Oracle** |
| Especificación abierta | **ECMAScript** (mantenida por ECMA) |
| Tipado | **Débil** (no restringe cambio de tipo) + **Dinámico** (tipos se resuelven en ejecución) |
| Paradigmas | **Objetos** + **Funcional** + **Estructurado** |
| Modelo de objetos | Basado en **prototipos** (las clases son azúcar sintáctica) |
| Hilos | **Monohilo** — resuelve concurrencia con **asincronismo** |
| En el navegador | Interactúa con HTML via **DOM** |
| En el servidor | Se ejecuta con **Node.js** (o Deno, Bun) |
| TypeScript | Superset de JS con **tipado estricto** |
| Node.js es... | Un **runtime** para ejecutar JS fuera del navegador |

---

**FIN DE PARTE 1**
