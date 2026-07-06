# 📘 05 — Collection Runner

> **Qué vas a aprender acá:** cómo ejecutar múltiples requests en secuencia automáticamente, cómo leer la pantalla de resultados, y por qué esto es clave para la defensa del TP.

> **Pre-requisito:** tener una colección con varios requests funcionando (capítulos 01–03) y preferentemente variables de entorno configuradas (capítulo 04).

---

## 5.1 Qué es el Collection Runner

Hasta ahora, cada request lo disparaste manualmente con el botón **Send**. El Collection Runner te permite **ejecutar varios requests en secuencia automáticamente**, leer los resultados agrupados, y ver qué tests pasaron y cuáles fallaron.

```
    SIN Runner:                    CON Runner:
    ───────────                    ───────────

    Request 1 → [Send] → Response  Seleccionás N requests.
    Request 2 → [Send] → Response  [Run].
    Request 3 → [Send] → Response  Todos corren en orden.
    ...                            Un solo reporte con todos
    (click por request)            los resultados.
```

---

## 5.2 Cuándo usarlo

**Casos principales:**

- **Smoke test antes de entregar:** un click y corre todos los requests para verificar que el servidor responde a todo.
- **Demo en la defensa del TP:** abrís el Runner, seleccionás los requests de la entrega, corren en cadena, los profes ven los status codes en verde. Mucho más profesional que clickear uno por uno mientras te miran.
- **Correr casos de prueba:** ejecutás la carpeta `🧪 Casos de prueba` completa y ves los tests pasando en serie.
- **Flujos encadenados con scripts:** un POST que guarda un ID, un GET que usa ese ID, un DELETE que lo elimina — el Runner los corre en orden y los scripts comparten variables entre requests.

---

## 5.3 Cómo abrirlo

Hay varias formas:

- **Click derecho sobre la colección** (o sobre una carpeta específica) → **Run**.
- **Botón "Run"** que aparece arriba a la derecha cuando tenés la colección seleccionada.

```
┌───────────────────────┐
│ Add request           │
│ Add folder            │
│ Run              ← acá│
│ Share                 │
│ ...                   │
└───────────────────────┘
```

**Tip:** si clickeás Run sobre un **folder específico** (ej: `Médicos`), el Runner se abre filtrado con solo los requests de ese folder. Útil para correr suites específicas.

---

## 5.4 La pantalla de configuración

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Runner                                              JSONPlaceholder ▼  │
├──────────────────────────────────┬──────────────────────────────────────┤
│                                  │                                      │
│  Run Sequence                    │  Functional  Performance             │
│                                  │  ──────────                          │
│  [Deselect All] [Select All]     │  Choose how to run your collection   │
│                                  │    ● Run manually                    │
│  1  ☑ GET  Listar posts          │    ○ Schedule runs                   │
│  2  ☑ GET  Obtener por ID        │    ○ Automate runs via CLI           │
│  3  ☑ GET  Filtrar por user      │                                      │
│  4  ☑ POST Crear                 │  Run configuration                   │
│  5  ☑ PUT  Reemplazar            │    Iterations: [ 1 ]                 │
│  6  ☑ PATCH Modificar            │    Delay:      [ 0 ] ms              │
│  7  ☑ DEL  Eliminar              │                                      │
│                                  │  Advanced Settings                   │
│  ↑↓ Arrastrá para reordenar      │    ☑ Persist responses for a session │
│                                  │    ☐ Turn off logs during run        │
│                                  │    ☑ Stop run if an error occurs     │
│                                  │    ☑ Keep variable values            │
│                                  │    ☐ Run without stored cookies      │
│                                  │    ☑ Save cookies after collection   │
│                                  │                                      │
│                                  │            [ Start run ]             │
└──────────────────────────────────┴──────────────────────────────────────┘
```

### Las tres zonas clave

**1. Run Sequence (izquierda):**
- Lista de requests con checkboxes.
- Destildás los que no querés correr.
- **Arrastrás las filas para reordenar.**

**2. Run configuration (arriba derecha):**
- **Iterations:** cuántas veces correr toda la secuencia. Default 1.
- **Delay:** milisegundos entre requests. Default 0. Útil si tu servidor no aguanta carga.

**3. Advanced Settings (abajo derecha):**
- **Stop run if an error occurs** ✅ — si un request falla, para ahí. Crucial para secuencias encadenadas.
- **Keep variable values** ✅ — si los scripts escriben variables durante la corrida, persisten. Indispensable para encadenar requests con IDs dinámicos.
- Los demás podés dejarlos en default.

### El tab "Performance"

Lo vas a ver al lado de "Functional". Es **testing de carga** — simula N usuarios pegándole a tu API en paralelo durante X minutos. Es una herramienta profesional pero **completamente fuera del alcance de la materia**.

🟢 **Para el TP: ignoralo.** Quedate en Functional.

---

## 5.5 El orden importa (y mucho)

Cuando corrés contra JSONPlaceholder (que no persiste), el orden es indistinto. **Pero cuando corrés contra tu Express del TP, el orden es crítico.**

Mal orden:

```
Run Sequence:
  1. DELETE /medicos/:id    ← falla: no existe nada para borrar aún
  2. POST /medicos
  3. GET /medicos/:id
```

Orden correcto (sigue el ciclo de vida del recurso):

```
Run Sequence:
  1. POST /medicos          ← crea, guarda ID en variable
  2. GET /medicos/:id       ← usa el ID guardado
  3. PATCH /medicos/:id     ← modifica
  4. DELETE /medicos/:id    ← elimina al final
```

🎯 **Regla mental:** **CRUD en el orden Create → Read → Update → Delete** (literalmente, las letras CRUD).

---

## 5.6 La pantalla de resultados

Al clickear **Start run**, Postman ejecuta todo y te muestra un reporte:

```
┌──────────────────────────────────────────────────────────────────────┐
│  JSONPlaceholder - Practica - Run results                            │
│  Ran today at 08:54:57 PM                          [View all runs]   │
│                                                                      │
│  Source: Runner  │ Environment: JSONPlaceholder                      │
│  Iterations: 1   │ Duration: 9s 954ms                                │
│  All tests: 0    │ Errors: 0     │ Avg. Resp. Time: 1732 ms          │
│                                                                      │
│  [All 0] [Passed 0] [Failed 0] [Skipped 0] [Errors 0] [Console log]  │
│                                                                      │
│  ────────────────────────────────────────────────────────────────    │
│  Iteration 1                                                         │
│                                                                      │
│  DEL  DELETE - Eliminar un post                      200  2212 ms    │
│       jsonplaceholder.typicode.com/posts/1           1.18KB          │
│       No tests found                                                 │
│                                                                      │
│  GET  GET - Obtener un post por ID                   200  518 ms     │
│       jsonplaceholder.typicode.com/posts/1           1.30KB          │
│       No tests found                                                 │
│                                                                      │
│  POST POST - Crear un post                           201  2712 ms    │
│       jsonplaceholder.typicode.com/posts             1.35KB          │
│       No tests found                                                 │
│                                                                      │
│  ...                                                                 │
└──────────────────────────────────────────────────────────────────────┘
```

### Qué mirar

**Panel superior — resumen:**

- **Duration:** cuánto tardó el total.
- **All tests / Passed / Failed:** cuántos tests corrieron, pasaron y fallaron. Si no tenés scripts con tests, todo es 0.
- **Errors:** errores de red/conexión (no requests con 4xx/5xx, sino "no pude ni conectar al servidor").
- **Avg. Resp. Time:** promedio por request. Útil para detectar endpoints lentos.

**Cada request te muestra:**
- Status code en verde (2xx) o rojo (4xx/5xx).
- Tiempo que tardó.
- Tamaño del response.
- Cuántos tests pasaron/fallaron (si tenés scripts).

### "No tests found" — qué significa

Si no escribiste scripts con `pm.test(...)` en tus requests, abajo de cada uno aparece `No tests found`. Eso es Postman diciendo:

> "No encontré ningún test en este request, así que no pude verificar si la respuesta es correcta. Solo te digo que hubo respuesta."

🔴 **Importante:** un 200 OK en verde **no significa que tu endpoint esté bien**. Significa que respondió algo. Podría responder 200 con un body basura y el Runner lo daría por exitoso porque no hay asserciones.

**Los tests (scripts) son los que validan el contenido del response.** Con un test básico como este:

```javascript
pm.test("Status code es 200", function() {
    pm.response.to.have.status(200);
});
```

El Runner ahora te muestra `All: 5, Passed: 5, Failed: 0` y tenés confirmación real.

El detalle de cómo escribir scripts está en el archivo aparte `postman-scripts-apunte-maestro.md`. No es necesario para arrancar pero es el siguiente paso.

---

## 5.7 Filtros en la pantalla de resultados

Arriba del listado de requests hay tabs de filtro:

```
[All 15]  [Passed 12]  [Failed 3]  [Skipped 0]  [Errors 0]  [Console log]
  ↑         ↑            ↑           ↑            ↑           ↑
  todo      tests OK     tests       requests     problemas   console.log
            (verde)      fallados    skippeados   de red      de scripts
                         (rojo)
```

**Console log** es útil si pusiste `console.log` en tus scripts — los compila todos acá, ordenados por request.

---

## 5.8 ¿Se guarda la configuración del Runner?

**Respuesta corta: NO.** La config del Runner es efímera.

### Qué se guarda vs qué no

**Se guarda:**
- Los requests y su orden en folders → en la colección.
- Los scripts de cada request → en la colección.
- Las variables del environment → en el environment.
- La colección y el environment → exportables a JSON.

**No se guarda:**
- Qué checkboxes destildaste en el Runner.
- El orden específico que armaste arrastrando filas.
- Iterations, Delay, Advanced Settings.
- Los resultados de una corrida (salvo que hagas Export Results al final — hay un botón cuando termina).

### Por qué es así

El Runner es una **herramienta de ejecución**, no de configuración persistente. Como el botón "Play" de una suite de tests: el código de los tests está guardado en archivos, lo que configurás al apretar Play es momentáneo.

### La configuración persistente es tu estructura de folders

Si tu colección está bien organizada:

```
📁 Médicos
├── POST - Crear médico
├── GET - Listar médicos
├── GET - Obtener por ID
├── PATCH - Actualizar
└── DELETE - Eliminar
```

Cuando hacés click derecho en `Médicos` → Run, **el Runner te los presenta en el orden en que están en el folder**. Por eso vale la pena ordenarlos bien en la colección: ese orden se refleja automáticamente en el Runner.

🎯 **Consejo:** dentro de cada folder de recurso, ordená los requests en el ciclo de vida: POST primero, GET después, PATCH/PUT, DELETE al final. Así cuando corrés esa carpeta, todo fluye naturalmente.

---

## 5.9 El Runner y la defensa del TP

Acá está el valor real del Runner para la cursada. Imaginate esta escena en la defensa de la Entrega 1:

**Profesor:** "Mostrame que el CRUD de médicos funciona."

**Opción A (sin Runner):**
- Clickeás Send en cada request uno por uno.
- El profesor ve 5 responses individuales.
- Tardás 3 minutos. Se distrae.

**Opción B (con Runner):**
- Click derecho en `Médicos` → Run.
- Click en Start run.
- **10 segundos después**, la pantalla de resultados muestra los 5 requests en verde, cada uno con `Passed: 3, Failed: 0` (3 tests básicos por request).

La opción B transmite que **sabés lo que hacés** y que **probaste tu API de forma sistemática**. Los profes lo notan.

---

## 5.10 El eje "entrega" se resuelve con el Runner

Recordá la discusión del capítulo 03: **no organices los folders por entrega**. Pero el Runner te permite **filtrar por entrega al momento de correr**.

Para la defensa de Entrega 1, seleccionás en el Runner los requests que corresponden a esa entrega:

```
Run Sequence (manualmente seleccionado para Entrega 1):
  ☑ Health check
  ☑ POST - Crear médico
  ☑ GET - Listar médicos
  ☑ POST - Crear disponibilidad
  ☑ POST - Crear turno
  ☑ PATCH - Cambiar estado de turno
  ☑ DELETE - Cancelar turno
  ☐ POST - Enviar notificación       ← (queda para E2, destildado)
  ☐ POST - Login                      ← (queda para E3, destildado)
  ☐ ...
```

Para la Entrega 2, tildás también los de notificaciones. Para la Entrega 3, los de auth. **El eje "entrega" es dinámico, en tiempo de ejecución.** La colección no cambia; solo cambia qué corrés.

---

## 5.11 Export Results — llevarte el reporte

Después de una corrida, si querés guardar el reporte (para adjuntar a una entrega, a un PR, a documentación), hay un botón **Export Results** que te baja un `.json` con todo el detalle:

- Cada request con request body, response body, headers, tiempo.
- Todos los tests pasados/fallados con sus nombres.
- Metadata de la corrida.

Útil como **evidencia de testing** cuando entregás el TP. Podés commitearlo en el repo junto con la colección.

---

## 5.12 Qué te llevás de este capítulo

- El Collection Runner ejecuta múltiples requests en secuencia.
- Se abre con click derecho sobre colección o folder → **Run**.
- El **orden importa** cuando corrés contra un backend real con persistencia (CRUD: Create → Read → Update → Delete).
- La pantalla de resultados te da status codes, tiempos, y si tenés scripts, el detalle de tests pasados/fallados.
- **"No tests found"** significa que no hay asserciones — un 200 OK sin tests no garantiza que el endpoint esté bien.
- La configuración del Runner **no se guarda**, pero **el orden de tus folders sí**. Ordená bien y el Runner te facilita el trabajo.
- Para la defensa del TP: usar el Runner demuestra profesionalismo y ahorra tiempo. Seleccionás los requests de la entrega actual, corrés, los profes ven todo en verde.

---

**Siguiente:** [06 — Hacia el TP](./06-hacia-el-tp.md)
