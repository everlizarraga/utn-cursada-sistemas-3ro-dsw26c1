# 📚 COMPLEMENTO — SEMANA 2 (PRÁCTICA — SÁBADO 04/04/2026)

**Materia:** Desarrollo de Software — UTN FRBA — 1C 2026  
**Cubre:** Aclaraciones destiladas del chat + respuestas de los checkpoints (Parte 1 y Parte 2)

---

## PARTE A: ACLARACIONES DESTILADAS

---

### 1. PR, ISSUES Y MERGE — QUÉ ES HERRAMIENTA Y QUÉ ES GIT

Issues y Pull Requests son **herramientas de GitHub**, no de Git. Git solo conoce ramas, commits y merges. Todo lo que hacés en GitHub (crear issues, abrir PRs, asociarlos, hacer code review) es una capa de coordinación humana por encima. Por debajo, el resultado final siempre es un merge entre ramas.

Esto significa que un PR **no es obligatorio** para hacer un merge. Cualquier persona con acceso de escritura puede hacer `git merge` y `git push` a main directamente desde la terminal. El PR existe para formalizar el proceso: que alguien revise el código antes de integrarlo, que quede documentado por qué se hizo el cambio, que se asocie a un issue.

Lo que **hace obligatorio** el PR es la configuración de protección de ramas en GitHub (Settings → Rules → "Require a pull request before merging"). Sin esa regla, nada impide pushear directo a main.

**Para el parcial, si te preguntan:**  
Un pull request es una herramienta de GitHub que formaliza el proceso de merge, permitiendo revisión de código y trazabilidad. No es un requisito de Git sino de GitHub. Se puede hacer obligatorio protegiendo la rama main con reglas de repositorio.

---

### 2. MERGE LOCAL vs MERGE VÍA PR — DOS CAMINOS AL MISMO RESULTADO

En la clase, Valentín mostró dos caminos para resolver un conflicto:

**Vía PR (web):** Creás el PR en GitHub → GitHub detecta el conflicto → lo resolvés desde el editor web o localmente → el PR se completa con el merge.

**Vía merge local (terminal/VS Code):** Hacés `git checkout main` → `git merge rama` → resolvés el conflicto en VS Code → commiteás → pusheás directo a main.

Ambos llegan al mismo resultado (los cambios quedan en main), pero por caminos diferentes. La diferencia importante es que el merge local **no pasa por el PR** — no queda la revisión formal, los comentarios ni la asociación con issues. En equipos reales se prefiere siempre el camino del PR.

Lo que hizo Valentín al resolver en local fue una decisión didáctica para mostrar la interfaz de VS Code para conflictos. En la práctica, si ya tenés un PR abierto, lo correcto es resolver el conflicto y completar el merge a través del PR.

---

### 3. QUÉ PASA CON UN PR ABIERTO QUE SE RESUELVE POR OTRO CAMINO

Si abrís un PR pero después mergeás los cambios directamente desde la terminal, el PR queda **abierto pero obsoleto** en GitHub. Al intentar crear un nuevo PR, GitHub te dice "nothing to compare" porque main ya tiene los cambios.

El PR viejo hay que **cerrarlo manualmente** sin merge ("Close pull request"). Si estaba asociado a un issue, el issue también queda abierto y hay que cerrarlo a mano, dejando un comentario que explique qué pasó (ej: "Resuelto en commit abc123, mergeado directamente a main").

---

### 4. BUENA PRÁCTICA: TRAER MAIN A TU RAMA ANTES DEL PR

Antes de abrir un PR, la buena práctica es:

```bash
# Estando en tu rama feature
git checkout mi-rama
git merge main          # traés los cambios recientes de main a tu rama
# Si hay conflictos → los resolvés ACÁ, en tu rama, no en main
# Verificás que todo funcione
git push                # pusheás tu rama actualizada
# Recién ahora abrís el PR → debería estar libre de conflictos
```

Esto garantiza que los conflictos se resuelven en tu rama (donde podés probar tranquilo) y no en main (donde un error afecta a todos). Es lo que se hace en el ámbito laboral.

Valentín no lo hizo en la demo porque **quería provocar el conflicto** en el PR a propósito, con fines didácticos.

---

### 5. PRs SIN ISSUES Y ISSUES SIN PRs

La asociación entre PR e issue es **completamente opcional**. Pueden existir PRs que no resuelven ningún issue (refactors, mejoras de documentación, limpieza de código) y issues que se cierran manualmente sin PR (si se resolvieron por otro camino o si se decidió que no se van a implementar).

---

### 6. CORRECCIONES EN CODE REVIEW — CÓMO FUNCIONA

Cuando un reviewer deja comentarios en un PR pidiendo cambios:

1. El autor del PR hace **commits adicionales en su misma rama** con las correcciones
2. El PR se **actualiza automáticamente** con los nuevos commits (no hay que crear otro PR)
3. El autor avisa en los comentarios del PR que ya corrigió
4. El reviewer revisa de nuevo y aprueba si está conforme

El PR mergea **todos los commits de la rama** (no solo el último). Si tu rama tiene 5 commits originales + 2 de correcciones, los 7 se integran con merge clásico. Con squash, los 7 se comprimen en 1 solo commit.

---

### 7. MÚLTIPLES PRs PARA EL MISMO ISSUE

Si por accidente dos personas trabajan en el mismo issue y envían PRs con soluciones alternativas, al mergear el primero los demás van a tener conflictos (si tocan los mismos archivos). El reviewer elige la mejor solución, mergea esa, y cierra los demás PRs sin merge.

En la práctica esto se previene con coordinación: se asigna un issue a una persona y no se duplica trabajo.

Lo que sí es **muy común** es tener PRs de issues diferentes que tocan los mismos archivos. Ahí, al mergearse el primero, los demás detectan conflictos. Cada autor actualiza su rama (trae main, resuelve conflictos, pushea) y el PR se actualiza automáticamente. Es el flujo normal del día a día.

---

### 8. TASK vs CALLBACK vs SENTENCIA — DISTINCIÓN PRECISA

Estas tres cosas participan en el event loop pero son conceptos diferentes:

**Sentencia:** Cualquier línea de código que se ejecuta. Es lo que entra al call stack. Ejemplo: `console.log("hola")`, `const x = 5`, `setTimeout(cb, 2000)`.

**Task (tarea):** La operación asíncrona en sí misma — el "trabajo pesado" que se delega fuera del hilo principal. Ejemplo: el temporizador de 2000ms de un setTimeout, el llamado de red de un fetch, la lectura de un archivo. Node.js lo resuelve por detrás, para el programador es transparente.

**Callback:** La función que **vos escribiste** y que se ejecuta cuando la task termina. Es tu código, tu lógica, lo que querés que pase como consecuencia del resultado. Se encola en la callback queue y entra al call stack cuando este se vacía.

Ejemplo con setTimeout:

```javascript
setTimeout(() => {
    console.log("Listo");
}, 2000);
console.log("Después");
```

```
ELEMENTO                  ¿QUÉ ES?                    ¿DÓNDE VA?
─────────────────────     ─────────────────            ──────────────
setTimeout(cb, 2000)      Sentencia                    Call Stack (entra y sale inmediato)
"esperar 2000ms"          Task                         Task Queue (Node la resuelve)
() => console.log(...)    Callback                     Callback Queue (cuando la task termina)
console.log("Después")    Sentencia                    Call Stack (se ejecuta normalmente)
```

Flujo temporal:

```
t=0ms     Call Stack ejecuta setTimeout → delega task "esperar 2000ms"
t=0ms     Call Stack ejecuta console.log("Después") → imprime "Después"
t=0ms     Call Stack vacío
t=2000ms  Task resuelta → callback va a la callback queue
t=2000ms  Call Stack vacío → callback entra al stack → imprime "Listo"
```

Ejemplo con fetch:

```
ELEMENTO                          ¿QUÉ ES?        ¿DÓNDE VA?
──────────────────────            ────────         ──────────
fetch("https://api.com/users")    Sentencia        Call Stack (sale inmediato)
"llamado HTTP a api.com"          Task             Task Queue (Node la resuelve)
.then(response => {...})          Callback         Callback Queue (cuando llega la response)
```

**Para el parcial, si te preguntan:**  
Las sentencias son el código que se ejecuta en el call stack. Las tasks son operaciones asíncronas que Node.js resuelve por detrás en la cola de tareas. Los callbacks son funciones escritas por el programador que se ejecutan como consecuencia de una task resuelta, y solo entran al call stack cuando este está vacío.

---

### 9. DEFINICIÓN REAL DE PROMISE

La frase del profe ("la promesa de que acá van a haber unos datos") es una explicación informal, no una definición.

La definición correcta: una Promise es un **objeto que representa el resultado eventual de una operación asíncrona**. Puede estar en uno de tres estados:

| Estado | Significado |
|---|---|
| **pending** | La operación todavía no se resolvió |
| **fulfilled** | Se resolvió exitosamente (tiene un valor) |
| **rejected** | Falló (tiene un error) |

Una vez que pasa de pending a fulfilled o rejected, **no cambia más** — es inmutable.

Las slides de la cátedra tienen una definición más precisa que la del profe: "Objetos que representan un resultado futuro. Se le pueden concatenar operaciones que sucederán cuando se resuelva." Usar esa para el parcial.

**Para el parcial, si te preguntan:**  
Una Promise es un objeto que representa el resultado eventual de una operación asíncrona. Tiene tres estados posibles: pending (pendiente), fulfilled (resuelta exitosamente) y rejected (rechazada por error). Una vez que cambia de estado, es inmutable. Se le pueden concatenar operaciones con .then(), .catch() y .finally() que se ejecutarán según el resultado.

---

---

## PARTE B: RESPUESTAS DEL CHECKPOINT — PARTE 1 (GIT)

---

**1. ¿Cuál es la diferencia entre Git y GitHub?**  
Git es un sistema de control de versiones distribuido que funciona localmente. GitHub es una plataforma web que aloja repositorios Git y agrega herramientas de colaboración como issues, pull requests y protección de ramas. Git es la herramienta, GitHub es un servicio que la usa.

**2. ¿Qué es una rama y para qué sirve?**  
Una rama es un espacio de trabajo paralelo cuyos commits están aislados de las demás ramas. Sirve para separar desarrollos en un mismo proyecto y permitir el trabajo en equipo sin conflictos.

**3. ¿Cuáles son las tres estrategias de merge y en qué se diferencia cada una?**  
Merge clásico: crea un commit de merge manteniendo todo el historial de ambas ramas. Merge squash: combina todos los commits de la rama en uno solo antes de fusionar, linealizando el historial. Rebase: reaplica los commits de la rama al final de la rama destino, también linealizando el historial.

**4. ¿Qué diferencia hay entre Git Flow y GitHub Flow? ¿Cuál recomienda la cátedra?**  
Git Flow usa cinco tipos de ramas (main, develop, feature, release, hotfix) con un proceso formal de integración. GitHub Flow es más simple: solo main y ramas de cambio, integradas mediante pull requests. La cátedra recomienda GitHub Flow para el TP.

**5. ¿Qué es un pull request y por qué es mejor que hacer merge directo?**  
Un pull request es una formalización del merge en GitHub que permite revisión de código, comentarios y trazabilidad antes de integrar cambios. Es mejor que un merge directo porque garantiza que alguien revise el código y queda documentado el por qué del cambio.

**6. ¿Cómo se resuelve un conflicto de merge? ¿Qué dos formas se mostraron?**  
Un conflicto se resuelve eligiendo qué versión del código conservar. Se mostraron dos formas: desde el editor web de GitHub (dentro del PR) y desde VS Code localmente (con `git merge` en la terminal). VS Code ofrece una interfaz más cómoda para cambios complejos.

**7. ¿Qué significan los tres números del versionado semántico?**  
MAJOR indica cambios incompatibles con versiones anteriores. MINOR indica nuevas funcionalidades retrocompatibles. PATCH indica fixes retrocompatibles.

**8. Si una biblioteca pasa de 1.4.2 a 2.0.0, ¿qué implica?**  
Es un cambio de versión MAJOR, lo que significa que hay cambios incompatibles con la API anterior. El código que usaba la versión 1.x puede romperse y requerir modificaciones para funcionar con la 2.0.0.

**9. ¿Qué es un issue y cómo se relaciona con un pull request?**  
Un issue es un recurso en GitHub que documenta una necesidad (bug, feature, tarea). Se puede asociar opcionalmente a un PR para que al completar el merge, el issue se cierre automáticamente, manteniendo trazabilidad.

**10. ¿Para qué sirve un changelog?**  
Es un archivo que documenta cronológicamente los cambios notables de cada versión del software, usando categorías como Added, Fixed, Changed, Deprecated, Removed y Security. Permite a usuarios y desarrolladores entender qué cambió en cada versión.

---

---

## PARTE C: RESPUESTAS DEL CHECKPOINT — PARTE 2 (ASYNC)

---

**1. ¿Qué diferencia hay entre el modelo síncrono y el asíncrono en relación al manejo de hilos?**  
En el modelo síncrono, las operaciones de E/S bloquean el hilo y se necesitan múltiples hilos para lograr concurrencia. En el modelo asíncrono de JS, la E/S es no bloqueante y un solo hilo maneja múltiples operaciones mediante el event loop.

**2. ¿Cuáles son los tres componentes principales del event loop?**  
El call stack (donde se ejecuta el código síncrono), la task queue o cola de tareas (donde Node.js resuelve las operaciones asíncronas por detrás) y la callback queue o cola de callbacks (donde se encolan los callbacks de las tareas resueltas).

**3. ¿Por qué un setTimeout con delay 0 se ejecuta después del código síncrono?**  
Porque el callback del setTimeout se manda a la callback queue y solo se ejecuta cuando el call stack está vacío. Aunque el delay sea 0, tiene que esperar a que termine todo el código síncrono que está en el stack.

**4. ¿Qué problema resuelven las Promises respecto a los callbacks?**  
Resuelven el problema del anidamiento excesivo (pyramid of doom). Las promesas se encadenan con .then() de forma plana en vez de anidar callbacks, lo que mejora la legibilidad y el mantenimiento del código.

**5. ¿Qué hacen resolve y reject dentro del constructor de una Promise?**  
Son funciones que determinan el resultado de la promesa. Resolve indica que la operación fue exitosa y pasa los datos al .then(). Reject indica que hubo un error y pasa el error al .catch().

**6. ¿Para qué sirven .then(), .catch() y .finally()?**  
.then() recibe los datos cuando la promesa se resuelve exitosamente. .catch() recibe el error cuando la promesa es rechazada. .finally() ejecuta código siempre, independientemente del resultado.

**7. ¿Qué hace la palabra clave async en una función? ¿Y await?**  
Async declara que una función es asíncrona y que siempre retorna una Promise. Await espera a que una Promise se resuelva y devuelve su valor, permitiendo escribir código asíncrono con apariencia de código síncrono.

**8. ¿Por qué se dice que async es "contagioso"?**  
Porque para usar await necesitás que la función sea async. Si otra función necesita el resultado de esa función async, también necesita usar await y por lo tanto también debe ser async. El asincronismo se propaga hacia arriba en la cadena de llamadas.

**9. ¿Por qué fetch necesita dos awaits?**  
Porque la respuesta HTTP llega en dos pasos. El primer await obtiene el objeto response (con headers). El segundo await parsea el body a JSON con response.json(), que también retorna una Promise.

**10. ¿Se puede usar await fuera de una función async?**  
No, por default no se puede usar await en el cuerpo principal de un archivo (top-level). Debe estar dentro de una función async. Existen excepciones con ciertas configuraciones de ESM, pero por default no está permitido.

---

**FIN DEL COMPLEMENTO — SEMANA 2 PRÁCTICA**
