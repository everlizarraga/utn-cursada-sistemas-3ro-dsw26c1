# 📚 SEMANA 2 — PARTE 2: ASINCRONISMO EN JAVASCRIPT

**Materia:** Desarrollo de Software — UTN FRBA  
**Clase:** Sábado 04/04/2026 (Práctica — asíncrona por Semana Santa)  
**Profe:** Juanpi (Juan Pablo Castiglione)  
**Formato:** Clase grabada

---

> **Nota:** Async es un tema que ya dominás a nivel senior por tu entrenamiento previo (Promises, async/await, Event Loop, Fetch API, AbortController, retry, debouncing, etc.). El valor de este apunte es capturar **cómo lo enseña la cátedra**, qué terminología usan, y qué podrían preguntar en el parcial. Si algo te suena a repaso, es porque lo es — pero necesitás saber cómo lo explican ellos.

---

## 1. MODELO SÍNCRONO vs ASÍNCRONO

🔴 **Central para la materia**

La cátedra arranca comparando los dos modelos porque es el contexto de por qué JS usa asincronismo en el backend.

### Modelo síncrono (el que conocés de Sistemas Operativos)

En el modelo síncrono tradicional, cuando un hilo de ejecución hace una operación de entrada/salida (ir a la base de datos, leer un archivo, hacer un llamado de red), **el hilo se bloquea** hasta que la operación termina. Para atender a múltiples clientes al mismo tiempo, necesitás **múltiples hilos**.

El problema: cada hilo del sistema operativo consume memoria y CPU (cambio de contexto). Además, elegir cuántos hilos tener es complicado — depende de la demanda, que varía según el momento del día. Juanpi mencionó el ejemplo de **Tomcat en Java**, donde hay que configurar cuántos hilos atienden solicitudes.

### Modelo asíncrono (JavaScript)

JavaScript usa un modelo donde la entrada/salida es **no bloqueante**. Hay un solo hilo de ejecución principal que maneja múltiples operaciones a la vez. Esto elimina la complejidad de manejar hilos, pero tiene una contrapartida: los programas lineales (secuenciales) se vuelven más difíciles de representar.

⚠️ **Nota:** En la Semana 1 ya habíamos visto que JS es monohilo y usa asincronismo. Acá se profundiza el mecanismo.

**Para el parcial, si te preguntan:**  
En el modelo síncrono, las operaciones de E/S bloquean el hilo de ejecución y se necesitan múltiples hilos para lograr concurrencia. En el modelo asíncrono de JavaScript, la E/S es no bloqueante: un solo hilo maneja múltiples operaciones mediante el event loop. Esto simplifica la concurrencia pero puede complicar la representación de flujos secuenciales.

---

## 2. EVENT LOOP

🔴 **Central para la materia**

El event loop es el mecanismo con el que JavaScript resuelve la concurrencia con un solo hilo. La cátedra lo presentó con tres componentes principales (versión simplificada):

### Los tres componentes

**Call Stack** — La pila de ejecución. Las sentencias del programa se ejecutan una por una acá. Cada función que se llama entra al stack, y cuando termina sale.

**Task Queue (cola de tareas)** — Cuando una operación del call stack es asíncrona (fetch, setTimeout, readFile), se delega a Node.js por detrás. Node se encarga de ejecutarla. Para el programador esto es transparente.

**Callback Queue (cola de callbacks)** — Cuando una tarea asíncrona se resuelve, el código que debe ejecutarse como consecuencia (el callback) se pone en esta cola. Este código **solo se ejecuta cuando el call stack está vacío**.

### El flujo

```
1. El código entra al Call Stack y se ejecuta línea por línea
2. Si una operación es asíncrona (ej: fetch, setTimeout):
   → Se delega a la Task Queue (Node.js la resuelve por detrás)
   → El Call Stack NO se bloquea, sigue con la siguiente línea
3. Cuando la tarea asíncrona termina:
   → Su callback va a la Callback Queue
4. Cuando el Call Stack queda VACÍO:
   → Se toman callbacks de la Callback Queue y se ejecutan
5. El ciclo se repite continuamente (por eso se llama "loop")
```

### El detalle clave

Los callbacks se ejecutan **recién cuando el call stack está vacío**. Esto significa que aunque un setTimeout tenga delay 0, su callback se ejecuta después de todo el código síncrono:

```javascript
console.log("Antes");

setTimeout(() => {
    console.log("Timeout con delay 0");
}, 0);

console.log("Después");

// Resultado:
// "Antes"
// "Después"
// "Timeout con delay 0"   ← ÚLTIMO, aunque el delay es 0
```

Juanpi hizo énfasis en este ejemplo en clase. El setTimeout con 0 **no se ejecuta inmediatamente** — se manda a la cola y espera a que el call stack se vacíe.

⚠️ **Nota:** La cátedra mostró una versión simplificada del event loop con 3 componentes. En tu entrenamiento de Async JS viste la versión más detallada con microtasks vs macrotasks. Para esta materia, la versión simplificada es suficiente. Si en el parcial preguntan, respondé con la versión de la cátedra (call stack, task queue, callback queue).

**Para el parcial, si te preguntan:**  
El event loop tiene tres componentes principales: el call stack (donde se ejecuta el código síncrono), la cola de tareas (donde Node.js resuelve las operaciones asíncronas), y la cola de callbacks (donde se encolan los callbacks de las tareas resueltas). Los callbacks solo se ejecutan cuando el call stack está vacío. Esto permite que un solo hilo maneje múltiples operaciones asíncronas sin bloquearse.

---

## 3. CALLBACKS

🟡 **Importante pero secundario** (la cátedra avanzó rápido porque no es la forma preferida)

Un callback es una función que se pasa como argumento a una operación asíncrona para ejecutarse cuando esa operación termine.

### Ejemplo con setTimeout

```javascript
console.log("Esto está antes del llamado asíncrono.");

setTimeout(function() {
    console.log("Tarea asíncrona resuelta.");
}, 3000);

console.log("Esto está después del llamado asíncrono.");

// Resultado:
// "Esto está antes del llamado asíncrono."
// "Esto está después del llamado asíncrono."
// (3 segundos después) "Tarea asíncrona resuelta."
```

`setTimeout` no bloquea la ejecución. Envía la tarea a la cola y el código sigue.

### El problema: Pyramid of Doom

Cuando tenés varias tareas asíncronas que dependen una de la otra, los callbacks se anidan y el código toma forma de triángulo:

```javascript
setTimeout(() => {
    console.log("Tarea 1");
    setTimeout(() => {
        console.log("Tarea 2");
        setTimeout(() => {
            console.log("Tarea 3");
        }, 1000);
    }, 1000);
}, 1000);
```

Juanpi lo llamó "el triángulo de la muerte" — es difícil de leer, mantener y depurar. Este problema es lo que motivó la creación de Promises.

---

## 4. PROMISES

🔴 **Central para la materia**

Una Promise es un objeto que representa un **resultado futuro**. La cátedra la definió como "la promesa de que acá van a haber unos datos".

### Crear una Promise

```javascript
function tareaAsincrona() {
    return new Promise((resolve, reject) => {
        const random = Math.random();
        if (random <= 0.5) {
            resolve("Datos obtenidos.");   // éxito
        } else {
            reject("Consulta fallida.");   // error
        }
    });
}
```

El constructor de Promise recibe una función con dos parámetros:
- **resolve** — se llama cuando la operación fue exitosa (primer parámetro)
- **reject** — se llama cuando hubo un error (segundo parámetro)

Los nombres pueden ser cualquiera, pero por convención siempre son resolve y reject.

### Consumir una Promise: then / catch / finally

```javascript
tareaAsincrona()
    .then(d => {
        console.log(d);            // se ejecuta si resolve
    })
    .catch(e => {
        console.log("Error:", e);  // se ejecuta si reject
    })
    .finally(() => {
        console.log("Esto se ejecuta siempre.");  // siempre
    });
```

- **then** — recibe los datos del resolve
- **catch** — recibe el error del reject
- **finally** — se ejecuta siempre, haya éxito o error

### Chaining (encadenamiento)

La ventaja sobre callbacks: se pueden encadenar promesas **sin anidar**:

```javascript
tareaAsincrona()
    .then(d => {
        console.log(d);
        return tareaAsincrona();      // retorna otra promesa
    })
    .then(d => {
        console.log(d);
        return tareaAsincrona();      // y otra
    })
    .then(d => {
        console.log(d);
    })
    .catch(e => {
        console.log("Error:", e);     // un solo catch para toda la cadena
    })
    .finally(() => {
        console.log("Fin.");
    });
```

El código queda plano en vez de anidado. Si alguna promesa de la cadena falla, salta directo al catch.

**Para el parcial, si te preguntan:**  
Una Promise es un objeto que representa un resultado futuro. Se construye con `new Promise((resolve, reject) => {...})` donde resolve indica éxito y reject indica error. Se consume con `.then()` para el resultado exitoso, `.catch()` para errores, y `.finally()` para código que se ejecuta siempre. Las promesas se pueden encadenar, lo que resuelve el problema de anidamiento de callbacks.

---

## 5. ASYNC/AWAIT

🔴 **Central para la materia** (la forma que más van a usar en la cursada)

Async/await es azúcar sintáctica sobre Promises que permite escribir código asíncrono con **aspecto de código síncrono**. Juanpi dijo que es la forma "más natural" y la que más van a usar.

### Sintaxis

```javascript
async function obtenerUsuarios(pagina) {
    let data;
    try {
        const response = await fetch(`https://reqres.in/api/users?page=${pagina}`);
        data = await response.json();
    } catch {
        data = { error: "Error al obtener los datos." };
    }
    return data;
}
```

**`async`** antes de la función: declara que la función es asíncrona. Implica que **siempre retorna una Promise**, aunque no lo hagas explícitamente.

**`await`** antes de una expresión que retorna Promise: "espera" a que se resuelva y devuelve el valor. Es como "desenvolver" la promesa. Sin await, tendrías que usar .then().

**`try/catch`** en vez de .then/.catch: el manejo de errores se hace con el try/catch clásico, no con .catch(). Siempre que uses await, necesitás un try/catch para manejar el caso de error.

### El contagio del async

Juanpi hizo énfasis en esto: **async es contagioso**. Si una función usa await, esa función tiene que ser async. Si otra función llama a esa función y necesita su resultado, también tiene que usar await, y por lo tanto también tiene que ser async.

```javascript
// obtenerUsuarios es async → retorna Promise
// para usar su resultado, necesitamos await
// para usar await, la función contenedora debe ser async

async function imprimirUsuarios() {
    const data = await obtenerUsuarios(2);  // await → función debe ser async
    console.log(data);
}

// En el archivo principal, simplemente llamamos la función
imprimirUsuarios();
```

**Restricción importante:** No se puede usar `await` directamente en el cuerpo principal de un archivo (top-level). Tiene que estar dentro de una función async. Excepción: con ciertas configuraciones de ESM se puede, pero por default no.

**Para el parcial, si te preguntan:**  
Async/await es una forma sintácticamente más natural de trabajar con Promises. La palabra clave `async` declara una función asíncrona que siempre retorna una Promise. La palabra clave `await` espera a que una Promise se resuelva y devuelve su valor. El manejo de errores se hace con try/catch. Una limitación es que await solo puede usarse dentro de funciones async, lo que genera un efecto de "contagio" donde las funciones que consumen código asíncrono también deben ser async.

---

## 6. FETCH — LLAMADOS HTTP

🟡 **Importante pero secundario** (se va a profundizar en próximas clases)

Juanpi usó `fetch` como ejemplo real de función asíncrona. Fetch es una función nativa de JavaScript que permite hacer llamados HTTP.

```javascript
// fetch retorna una Promise
const response = await fetch('https://reqres.in/api/users?page=2');

// response.json() también retorna una Promise
const data = await response.json();
```

Notar que se necesitan **dos awaits**: uno para obtener la response y otro para parsear el body a JSON. Esto se debe a que la respuesta HTTP llega en dos pasos: primero los headers, después el body.

Fetch se va a usar extensivamente cuando empiecen con el backend (API REST), así que por ahora es solo una introducción.

---

## 7. RESUMEN COMPARATIVO — LAS TRES FORMAS

| Aspecto | Callbacks | Promises (.then) | Async/Await |
|---|---|---|---|
| **Legibilidad** | Baja (anidamiento) | Media (chaining plano) | Alta (parece código síncrono) |
| **Manejo de errores** | Manual en cada callback | `.catch()` centralizado | `try/catch` familiar |
| **Encadenamiento** | Pyramid of doom | `.then().then().then()` | Línea por línea con `await` |
| **Uso en la materia** | Solo para entender el concepto | Se va a ver en algunos casos | La forma principal de trabajo |

Las tres formas coexisten. La evolución fue: callbacks → promises → async/await. Cada una resolvió los problemas de la anterior.

---

## CHECKPOINT — SEMANA 2 PARTE 2

Respondé sin mirar el material. Si no podés responder alguna con confianza, volvé a esa sección.

1. ¿Qué diferencia hay entre el modelo síncrono y el asíncrono en relación al manejo de hilos?
2. ¿Cuáles son los tres componentes principales del event loop?
3. ¿Por qué un setTimeout con delay 0 se ejecuta después del código síncrono?
4. ¿Qué problema resuelven las Promises respecto a los callbacks?
5. ¿Qué hacen resolve y reject dentro del constructor de una Promise?
6. ¿Para qué sirven .then(), .catch() y .finally()?
7. ¿Qué hace la palabra clave `async` en una función? ¿Y `await`?
8. ¿Por qué se dice que async es "contagioso"?
9. ¿Por qué fetch necesita dos awaits (uno para la response y otro para .json())?
10. ¿Se puede usar await fuera de una función async? ¿Por qué?

---

**FIN DE PARTE 2**
