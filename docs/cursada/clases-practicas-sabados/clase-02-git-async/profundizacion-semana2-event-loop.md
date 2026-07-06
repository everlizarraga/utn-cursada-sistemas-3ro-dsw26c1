# 🔬 PROFUNDIZACIÓN — EVENT LOOP EN JAVASCRIPT

**Materia:** Desarrollo de Software — UTN FRBA — 1C 2026  
**Tema:** Semana 2 — Asincronismo — Event Loop  
**Propósito:** Explicación completa del mecanismo, desde la versión simplificada de la cátedra hasta el modelo real con microtasks y macrotasks.

---

> **Contexto:** La cátedra presentó el event loop con 3 componentes (call stack, task queue, callback queue). Esa versión es correcta y suficiente para el parcial. Esta profundización va más allá para entender el mecanismo real y completo, lo cual te permite responder cualquier pregunta con confianza y razonar sobre comportamiento asíncrono en código real.

---

## 1. EL PROBLEMA QUE RESUELVE EL EVENT LOOP

JavaScript tiene **un solo hilo de ejecución**. Esto significa que solo puede hacer una cosa a la vez. Pero un servidor web necesita atender a cientos de clientes al mismo tiempo, y un navegador necesita responder a clicks mientras carga datos de una API.

¿Cómo resolvés concurrencia con un solo hilo? Con el event loop: un mecanismo que permite **delegar trabajo pesado** (operaciones de E/S, timers, llamados de red) a otros componentes del sistema, y procesar los resultados cuando el hilo principal está libre.

La analogía más precisa: imaginá un mozo en un restaurante. Es un solo mozo (un solo hilo), pero no se queda parado al lado de la cocina esperando que salga cada plato. Toma el pedido, lo pasa a la cocina (delega la task), sigue atendiendo otras mesas (sigue ejecutando código), y cuando la cocina avisa que el plato está listo (callback), lo lleva a la mesa. Un solo mozo, muchas mesas atendidas.

---

## 2. LA VERSIÓN DE LA CÁTEDRA (3 COMPONENTES)

Esto es lo que enseñaron y lo que va para el parcial:

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│    CALL STACK    │     │   TASK QUEUE     │     │ CALLBACK QUEUE   │
│                  │     │                  │     │                  │
│  (código que se  │     │ (operaciones     │     │ (callbacks       │
│   ejecuta línea  │────→│  asíncronas que  │────→│  listos para     │
│   por línea)     │     │  Node resuelve)  │     │  ejecutarse)     │
│                  │     │                  │     │                  │
│                  │←────────────────────────────│                  │
│                  │  cuando el stack está vacío  │                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘
```

**Flujo:**
1. El código entra al call stack y se ejecuta línea por línea
2. Si algo es asíncrono → se delega a la task queue
3. Cuando la task se resuelve → su callback va a la callback queue
4. Cuando el call stack se vacía → se toman callbacks de la queue y se ejecutan

Esta versión es **correcta conceptualmente**. Lo que simplifica es que en realidad hay dos tipos de colas con diferente prioridad. Eso es lo que vamos a ver ahora.

---

## 3. EL MODELO REAL (5 COMPONENTES)

El event loop real tiene una distinción que la cátedra no mencionó: no todos los callbacks van a la misma cola. Hay **dos colas** con diferente prioridad.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         EVENT LOOP                                  │
│                                                                     │
│  ┌──────────────┐                                                   │
│  │  CALL STACK  │  ← Ejecuta código síncrono, una cosa a la vez    │
│  └──────┬───────┘                                                   │
│         │                                                           │
│         │  cuando se vacía, el event loop pregunta:                 │
│         │                                                           │
│         ▼                                                           │
│  ┌──────────────────┐     PRIORIDAD ALTA                            │
│  │ MICROTASK QUEUE  │  ← Promises (.then, .catch, .finally)        │
│  │                  │     queueMicrotask()                          │
│  │                  │     MutationObserver                          │
│  └──────┬───────────┘                                               │
│         │                                                           │
│         │  SOLO cuando la microtask queue está vacía:               │
│         ▼                                                           │
│  ┌──────────────────┐     PRIORIDAD NORMAL                          │
│  │ MACROTASK QUEUE  │  ← setTimeout, setInterval                   │
│  │                  │     I/O (fetch, readFile, consultas DB)       │
│  │                  │     eventos del DOM (click, scroll)           │
│  └──────────────────┘                                               │
│                                                                     │
│  ┌──────────────────┐                                               │
│  │   WEB APIs /     │  ← Donde se ejecutan las operaciones         │
│  │   NODE APIs      │     asíncronas por detrás (timers, red,      │
│  │                  │     filesystem). Transparente para el dev.    │
│  └──────────────────┘                                               │
└─────────────────────────────────────────────────────────────────────┘
```

### Los 5 componentes

**1. Call Stack** — La pila de ejecución. Cada función que se llama entra al stack (se "apila"), y cuando termina sale (se "desapila"). Solo se ejecuta lo que está en el tope del stack. Si el stack está ocupado, nada más se ejecuta — por eso decimos que JS es monohilo.

**2. Web APIs / Node APIs** — Son componentes **externos** al motor de JS (V8). Cuando el código delega una operación asíncrona, la maneja este componente por detrás. En el navegador son las Web APIs (setTimeout, fetch, DOM events). En Node.js son las APIs de Node (libuv para I/O, timers, etc.). Para el programador es totalmente transparente.

**3. Macrotask Queue** (también llamada Task Queue o Callback Queue) — Donde se encolan los callbacks de: setTimeout, setInterval, I/O (fetch completado, readFile completado), eventos del DOM. Es la cola de "prioridad normal".

**4. Microtask Queue** — Donde se encolan los callbacks de: Promises (.then, .catch, .finally), queueMicrotask(), MutationObserver. Es la cola de **prioridad alta**.

**5. Event Loop** — El mecanismo que orquesta todo. Es un ciclo infinito que hace esto:

```
WHILE (true) {
    1. Ejecutar todo lo que haya en el call stack

    2. ¿El call stack está vacío?
       → Vaciar TODA la microtask queue (ejecutar todos los microtasks pendientes)
       → Si durante la ejecución de microtasks se agregan MÁS microtasks,
         también se ejecutan antes de seguir

    3. ¿La microtask queue está vacía?
       → Tomar UN macrotask de la macrotask queue y ejecutarlo

    4. Volver al paso 1
}
```

---

## 4. LA REGLA DE ORO: MICROTASKS ANTES QUE MACROTASKS

Esta es la distinción clave que la versión simplificada no muestra. Después de que el call stack se vacía, el event loop **siempre procesa TODAS las microtasks antes de tomar la siguiente macrotask**.

Esto significa que los `.then()` de las Promises tienen prioridad sobre los `setTimeout`.

### Ejemplo que demuestra la diferencia

```javascript
console.log("1 - Síncrono");

setTimeout(() => {
    console.log("2 - setTimeout (macrotask)");
}, 0);

Promise.resolve().then(() => {
    console.log("3 - Promise.then (microtask)");
});

console.log("4 - Síncrono");
```

**Resultado:**
```
1 - Síncrono
4 - Síncrono
3 - Promise.then (microtask)    ← ANTES que setTimeout
2 - setTimeout (macrotask)      ← DESPUÉS de la microtask
```

### ¿Por qué?

```
PASO 1: Call stack ejecuta las sentencias síncronas
        → console.log("1") → imprime "1"
        → setTimeout(cb, 0) → delega timer a Web API → cb irá a MACROTASK queue
        → Promise.resolve().then(cb) → resolve inmediato → cb va a MICROTASK queue
        → console.log("4") → imprime "4"
        → Call stack VACÍO

PASO 2: Event loop → ¿Hay microtasks? SÍ
        → Ejecuta el .then() → imprime "3"
        → ¿Más microtasks? NO

PASO 3: Event loop → ¿Hay macrotasks? SÍ
        → Ejecuta el setTimeout callback → imprime "2"
```

---

## 5. EJEMPLO COMPLETO PASO A PASO

Vamos con un ejemplo más complejo para ver todo el mecanismo en acción:

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
    Promise.resolve().then(() => {
        console.log("C");
    });
}, 0);

Promise.resolve().then(() => {
    console.log("D");
    setTimeout(() => {
        console.log("E");
    }, 0);
});

console.log("F");
```

Antes de ver la respuesta, intentá razonarlo con las reglas:
1. Síncrono primero (call stack)
2. Microtasks después (todas)
3. Una macrotask
4. Microtasks que se generaron durante la macrotask
5. Siguiente macrotask
6. Repetir

**Respuesta:**
```
A
F
D
B
C
E
```

### Paso a paso detallado

```
═══ FASE 1: CALL STACK (código síncrono) ═══

→ console.log("A")                    → imprime "A"
→ setTimeout(cbB, 0)                  → cbB va a MACROTASK queue
→ Promise.resolve().then(cbD)         → cbD va a MICROTASK queue
→ console.log("F")                    → imprime "F"
→ Call stack VACÍO

Estado de las colas:
  Microtask queue:  [cbD]
  Macrotask queue:  [cbB]

═══ FASE 2: MICROTASKS (todas las pendientes) ═══

→ cbD se ejecuta:
  → console.log("D")                  → imprime "D"
  → setTimeout(cbE, 0)                → cbE va a MACROTASK queue

→ ¿Más microtasks? NO → seguimos

Estado de las colas:
  Microtask queue:  [] (vacía)
  Macrotask queue:  [cbB, cbE]

═══ FASE 3: UNA MACROTASK ═══

→ cbB se ejecuta:
  → console.log("B")                  → imprime "B"
  → Promise.resolve().then(cbC)       → cbC va a MICROTASK queue

→ Antes de tomar la siguiente macrotask → revisar microtasks

Estado de las colas:
  Microtask queue:  [cbC]
  Macrotask queue:  [cbE]

═══ FASE 4: MICROTASKS (generadas durante la macrotask) ═══

→ cbC se ejecuta:
  → console.log("C")                  → imprime "C"

→ ¿Más microtasks? NO → seguimos

═══ FASE 5: SIGUIENTE MACROTASK ═══

→ cbE se ejecuta:
  → console.log("E")                  → imprime "E"

→ Todo vacío. Fin.
```

---

## 6. CASO ESPECIAL: MICROTASKS QUE GENERAN MICROTASKS

Las microtasks que se agregan durante la ejecución de microtasks **también se procesan antes de pasar a macrotasks**. Esto puede causar un bucle infinito si no se tiene cuidado:

```javascript
// ⚠️ CUIDADO — Esto genera un loop infinito de microtasks
function loopInfinito() {
    Promise.resolve().then(() => loopInfinito());
}
loopInfinito();
// El event loop nunca llega a procesar macrotasks
// La aplicación se cuelga
```

En la práctica esto no pasa porque los .then() no se llaman recursivamente de forma infinita. Pero es bueno saber que la microtask queue se vacía completamente (incluyendo las nuevas que se agreguen) antes de pasar a macrotasks.

---

## 7. ASYNC/AWAIT Y EL EVENT LOOP

Async/await es azúcar sintáctica sobre Promises, así que sigue las mismas reglas del event loop. Cuando hacés `await`, lo que pasa por detrás es:

```javascript
async function ejemplo() {
    console.log("Antes del await");
    const data = await fetch("https://api.com/data");
    console.log("Después del await");
}
```

Es equivalente a:

```javascript
function ejemplo() {
    console.log("Antes del await");
    return fetch("https://api.com/data").then(data => {
        console.log("Después del await");
    });
}
```

Todo lo que está **después del await** es conceptualmente un `.then()` — por lo tanto va a la **microtask queue**. Esto significa:

```javascript
async function test() {
    console.log("1");
    await Promise.resolve();
    console.log("2");  // esto es un microtask (equivale a un .then)
}

test();
console.log("3");
```

**Resultado:**
```
1
3
2
```

El `console.log("2")` no se ejecuta inmediatamente después del await. Se encola como microtask y se ejecuta después de que el call stack se vacía (después de imprimir "3").

---

## 8. TABLA RESUMEN — ¿QUÉ VA A CADA COLA?

### Microtask Queue (prioridad alta — se vacía completamente primero)

| Operación | Ejemplo |
|---|---|
| Promise.then / .catch / .finally | `fetch().then(cb)` |
| await (lo que viene después) | `const x = await promesa; /* esto */` |
| Promise.resolve().then() | `Promise.resolve().then(cb)` |
| queueMicrotask() | `queueMicrotask(cb)` |
| MutationObserver | Observadores de cambios en el DOM |

### Macrotask Queue (prioridad normal — se toma de a una)

| Operación | Ejemplo |
|---|---|
| setTimeout | `setTimeout(cb, 1000)` |
| setInterval | `setInterval(cb, 1000)` |
| I/O callbacks | Resultado de `fetch`, `readFile`, consultas a DB |
| Eventos del DOM | click, scroll, keypress |
| setImmediate (Node.js) | `setImmediate(cb)` |

### Síncrono (Call Stack — se ejecuta inmediatamente)

| Operación | Ejemplo |
|---|---|
| Declaraciones | `const x = 5` |
| Llamadas a función | `miFuncion()` |
| console.log | `console.log("hola")` |
| Operaciones matemáticas | `2 + 2` |
| new Promise(executor) | El executor se ejecuta síncrono, no el .then |

**Atención con este último:** El constructor de Promise ejecuta su función **sincrónicamente**. Lo que es asíncrono es el `.then()`:

```javascript
console.log("1");

new Promise((resolve) => {
    console.log("2");  // ← SÍNCRONO (dentro del constructor)
    resolve();
}).then(() => {
    console.log("3");  // ← MICROTASK (el .then)
});

console.log("4");

// Resultado: 1, 2, 4, 3
```

---

## 9. EL DIAGRAMA COMPLETO — FLUJO DE UNA OPERACIÓN ASÍNCRONA

```
Tu código JS
     │
     ▼
┌──────────┐    ¿Es síncrono?
│CALL STACK│───── SÍ ──→ Se ejecuta inmediatamente
└────┬─────┘
     │ NO (es asíncrono)
     ▼
┌──────────────┐
│ WEB APIs /   │    Node.js / el navegador se encarga
│ NODE APIs    │    (timer, red, filesystem, etc.)
└────┬─────────┘
     │ Cuando termina...
     │
     ├── ¿Es Promise (.then/.catch/.finally) o await?
     │        │
     │        ▼
     │   ┌────────────────┐
     │   │MICROTASK QUEUE │ ← Prioridad ALTA
     │   └────────────────┘
     │
     └── ¿Es setTimeout, I/O, evento DOM?
              │
              ▼
         ┌────────────────┐
         │MACROTASK QUEUE │ ← Prioridad NORMAL
         └────────────────┘

                    │
                    ▼
            ┌───────────────┐
            │  EVENT LOOP   │
            │               │
            │  1. Stack vacío?
            │  2. → Vaciar TODA la microtask queue
            │  3. → Tomar UNA macrotask
            │  4. → Volver a 1
            └───────────────┘
```

---

## 10. PARA EL PARCIAL — LAS DOS VERSIONES

**Si te piden la versión simplificada (la de la cátedra):**  
El event loop tiene tres componentes: call stack (ejecuta código síncrono), cola de tareas (donde Node resuelve operaciones asíncronas por detrás) y cola de callbacks (donde se encolan los callbacks listos para ejecutarse). Los callbacks se ejecutan recién cuando el call stack está vacío.

**Si te piden más detalle o si querés lucirte:**  
El event loop tiene dos colas de callbacks con diferente prioridad. La microtask queue (Promises, await) se vacía completamente antes de pasar a la macrotask queue (setTimeout, I/O, eventos DOM). Después de ejecutar cada macrotask, se revisan y ejecutan todas las microtasks pendientes antes de tomar la siguiente macrotask. Esto explica por qué un .then() de una Promise se ejecuta antes que un setTimeout con delay 0.

---

## EJERCICIOS DE PRÁCTICA

### Ejercicio 1 — Predecí el output

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

setTimeout(() => console.log("4"), 0);

Promise.resolve().then(() => console.log("5"));

console.log("6");
```

<details>
<summary>Respuesta</summary>

```
1, 6, 3, 5, 2, 4
```
Síncrono: 1, 6. Microtasks: 3, 5. Macrotasks: 2, 4.
</details>

---

### Ejercicio 2 — Predecí el output

```javascript
setTimeout(() => console.log("A"), 0);

Promise.resolve()
    .then(() => {
        console.log("B");
        return Promise.resolve();
    })
    .then(() => console.log("C"));

Promise.resolve().then(() => console.log("D"));

console.log("E");
```

<details>
<summary>Respuesta</summary>

```
E, B, D, C, A
```
- Síncrono: E
- Microtasks ronda 1: B (primer .then de la cadena) y D (otro .then independiente)
- B retorna Promise.resolve(), que encola otro microtask para resolver el siguiente .then
- Microtasks ronda 2: C (segundo .then de la cadena, que estaba esperando al resolve)
- Macrotask: A
</details>

---

### Ejercicio 3 — Predecí el output

```javascript
async function foo() {
    console.log("foo inicio");
    await bar();
    console.log("foo fin");
}

async function bar() {
    console.log("bar inicio");
    await Promise.resolve();
    console.log("bar fin");
}

console.log("script inicio");
foo();
console.log("script fin");
```

<details>
<summary>Respuesta</summary>

```
script inicio
foo inicio
bar inicio
script fin
bar fin
foo fin
```
- Síncrono: "script inicio", entra a foo → "foo inicio", entra a bar → "bar inicio", await → bar se suspende → foo se suspende → "script fin"
- Microtask 1: bar retoma después del await → "bar fin" → bar termina → el await de foo se resuelve
- Microtask 2: foo retoma después del await → "foo fin"
</details>

---

### Ejercicio 4 — El más difícil

```javascript
console.log("1");

setTimeout(() => {
    console.log("2");
    Promise.resolve().then(() => console.log("3"));
}, 0);

new Promise((resolve) => {
    console.log("4");
    resolve();
}).then(() => {
    console.log("5");
    setTimeout(() => console.log("6"), 0);
}).then(() => {
    console.log("7");
});

console.log("8");
```

<details>
<summary>Respuesta</summary>

```
1, 4, 8, 5, 7, 2, 3, 6
```
- Síncrono: 1, 4 (constructor de Promise es síncrono), 8
- Microtask 1: 5 (primer .then). Encola setTimeout(cb6). El .then retorna undefined, así que el segundo .then se encola como microtask.
- Microtask 2: 7 (segundo .then encadenado)
- Macrotask 1: 2 (setTimeout cb). Encola Promise.then(cb3) como microtask.
- Microtask 3: 3 (microtask generada durante la macrotask)
- Macrotask 2: 6 (el setTimeout que se encoló durante el .then)
</details>

---

**FIN DE LA PROFUNDIZACIÓN — EVENT LOOP**
