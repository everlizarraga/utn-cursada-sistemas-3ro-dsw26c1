# Apunte Maestro — Semana 3 Teoría (Martes 14/04) — Parte 2

## Desarrollo de Software — UTN FRBA — 1C 2026

## Asincronismo, Event Loop y Promesas

---

> 🔵 **Conexión con entrenamientos previos:** Todo el contenido de esta parte lo dominás del entrenamiento de Async JavaScript (Ene 2026). Event Loop, call stack, microtasks, macrotasks, promises (constructor, states, chaining), async/await, Promise.all — todo lo viste en profundidad. Este apunte se enfoca en la terminología y el nivel de detalle que usa la cátedra, y en lo que necesitás saber para el TP y el parcial. No re-explica desde cero.

---

## 1. Sincronismo vs Asincronismo 🟡

**Sincronismo:** la ejecución de una tarea depende de la anterior. No puedo avanzar hasta que termine. Analogía del profe: los pasos del lavarropas — no puedo centrifugar si no cargué el agua.

**Asincronismo:** la dependencia existe, pero en el medio se pueden hacer otras cosas. Analogía: WhatsApp — mando un mensaje y sigo hablando con otros sin esperar la respuesta.

En código: operaciones sincrónicas son declaraciones de variables, console.log, cálculos. Operaciones asincrónicas son llamadas a APIs externas, lectura de archivos, setTimeout, consultas a base de datos — cualquier operación de entrada/salida (I/O).

JavaScript es **monohilo** (single-threaded): solo puede ejecutar una pieza de código a la vez. Para manejar asincronismo sin bloquearse, usa el Event Loop.

---

## 2. Event Loop 🔴

Ya lo conocés del entrenamiento, pero acá va cómo lo presentó la cátedra (con el diagrama que dibujaron en el pizarrón):

**Call Stack:** la pila de ejecución principal. Las sentencias se encolan y ejecutan secuencialmente (LIFO). Cuando una función se ejecuta, entra al call stack. Cuando termina, sale.

**Task Queue (Microtask + Macrotask):** cuando el call stack encuentra una operación asincrónica (setTimeout, fetch, lectura de archivo), la manda a la Task Queue en vez de ejecutarla. La operación se ejecuta "en background".

**Message Queue:** cuando la operación asincrónica termina, su callback llega a la Message Queue esperando ser ejecutado.

**Event Loop:** monitorea continuamente el Call Stack. Cuando está vacío (no hay más código sincrónico por ejecutar), toma el primer callback de la Message Queue, lo mete en el Call Stack y lo ejecuta.

### Orden de ejecución

1. Todas las llamadas sincrónicas
2. Todas las funciones de callback de la Microtask Queue (promesas resueltas)
3. Primera función de callback de la Macrotask Queue (setTimeout, setInterval)
4. Re-render (solo en frontend — actualiza el DOM si hubo cambios)
5. Repite el event loop

**Microtask vs Macrotask:** la microtask (promesas) tiene prioridad sobre la macrotask (setTimeout). Si hay callbacks de ambas colas esperando, primero se ejecutan todas las microtasks, después la primera macrotask.

### El ejemplo clave de la clase: try/catch no atrapa errores asincrónicos

En clase mostraron una función `calcularCuadrado` que usa setTimeout internamente. Cuando la llaman dentro de un try/catch pasándole un string (que genera un error), el catch **no atrapa el error**. ¿Por qué? Porque el setTimeout encola la función en la Task Queue — cuando el call stack llega al catch, la función asincrónica todavía no se ejecutó. El try/catch ya terminó, el call stack se vació, y recién ahí el event loop ejecuta el callback con el error, pero ya no hay catch que lo atrape.

Este es exactamente el problema que las promesas y async/await vinieron a resolver.

---

## 3. Promesas 🔴

Una promesa es un **objeto** que representa la finalización (o falla) de una operación asincrónica y su valor resultante. Se le adjuntan funciones de callback que se ejecutan en caso de éxito o fracaso.

### Tres estados

- **pending:** todavía no se ejecutó / no se resolvió.
- **fulfilled:** se ejecutó exitosamente, tiene un resultado.
- **rejected:** terminó con error.

### Formas de escritura

```javascript
// Forma 1: .then con dos callbacks
miPromesa().then(exitoCallback, errorCallback);

// Forma 2: .then + .catch (la más común)
miPromesa()
  .then(exitoCallback)
  .catch(errorCallback);

// Forma 3: arrow functions
miPromesa()
  .then((resultado) => exitoCallback(resultado))
  .catch((error) => errorCallback(error));
```

### Ejemplo de la clase: fetch con promises

```javascript
const fetchPromise = fetch("https://mdn.github.io/...");
console.log(fetchPromise);           // 1: Promise {<pending>}
fetchPromise.then((response) => {
  console.log("Status:", response.status);  // 4: Status: 200
});
console.log("Comenzó ejecución");    // 2
console.log("Aún no finalizó");      // 3
```

El fetch se encola como microtask. Los console.log de abajo se ejecutan primero (sincronos). Recién cuando el call stack se vacía, el event loop toma el callback del .then y lo ejecuta.

### Promise.all

Ejecuta varias promesas independientes en paralelo. Se resuelve cuando todas terminan. Si una sola falla, rechaza inmediatamente.

```javascript
Promise.all([fetchUser(), fetchPosts(), fetchNotifs()])
  .then(([user, posts, notifications]) => {
    // Las tres se resolvieron exitosamente
  })
  .catch(error => {
    // Si CUALQUIERA falla, cae acá
  });
```

Requisito: las promesas deben ser **independientes entre sí**. Si una depende del resultado de otra, no se pueden paralelizar.

---

## 4. Async/Await 🟡

Syntactic sugar agregado en ES2017. Es la misma promesa por debajo, pero escrita de forma que parece código sincrónico. No dejan de ser promesas — es solo otra forma de escribirlas.

```javascript
async function miFuncionAsincrona() {
  try {
    let resultado = await miPromesa();
    let nuevoResultado = await exitoCallback(resultado);
    console.log(`Resultado final: ${nuevoResultado}`);
  } catch (error) {
    falloCallback(error);
  }
}
```

Con async/await no hay encadenamiento con .then/.catch — se usa try/catch como en código sincrónico. El `await` "pausa" la ejecución de esa función hasta que la promesa se resuelva (sin bloquear el hilo principal, porque internamente sigue siendo asincrónico).

Los profes dijeron: entiendan ambas formas de escritura, y después usen async/await para el TP si los hace más felices.

---

## 5. Herramientas Mencionadas 🟢

**Postman / Insomnia:** herramientas para hacer requests HTTP a APIs. Permiten elegir verbo, URL, headers, body, y ver la respuesta. También sirven para documentar APIs (crear collections con todos los endpoints). Los profes sugirieron crear una collection de Postman para el TP e incluirla en el repo.

**jsv9000.app (JavaScript Visualizer 9000):** herramienta web para visualizar el event loop en tiempo real — muestra el Call Stack, Task Queue, Microtask Queue y cómo se mueven los callbacks. Los profes la usaron en clase para los ejemplos. Buena para practicar.

---

## Checkpoint — Parte 2

1. ¿Qué diferencia hay entre sincronismo y asincronismo? Dá un ejemplo de cada uno en código.
2. ¿Qué es el Event Loop y qué problema resuelve?
3. ¿Por qué un try/catch no puede atrapar un error que ocurre dentro de un setTimeout?
4. ¿Cuáles son los tres estados de una promesa?
5. ¿Qué diferencia hay entre .then/.catch y async/await? ¿Son cosas distintas o la misma?
6. ¿Para qué sirve Promise.all? ¿Qué requisito tienen que cumplir las promesas que recibe?
7. Dado este código, ¿en qué orden aparecen los console.log?
```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

---

**FIN DEL APUNTE MAESTRO — SEMANA 3 TEORÍA — PARTE 2**
