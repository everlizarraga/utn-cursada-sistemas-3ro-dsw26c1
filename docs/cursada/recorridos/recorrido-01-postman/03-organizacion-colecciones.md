# 📘 03 — Organización de colecciones

> **Qué vas a aprender acá:** cómo estructurar una colección que crece con el TP, cuándo usar folders, cómo nombrar los requests, y por qué organizar "por recurso" es mejor que "por entrega".

> **Pre-requisito:** tener los 7 requests del CRUD de JSONPlaceholder creados (capítulos 01 y 02).

---

## 3.1 Por qué esto importa

Una colección con 7 requests se lee fácil. Una colección del TP con **40 requests repartidos entre médicos, turnos, disponibilidades, pacientes, notificaciones y casos de prueba** se vuelve caótica si no la organizás.

El problema no es estético — es funcional:

- **Durante el desarrollo:** no encontrás rápido el request que querés probar.
- **Durante la defensa:** los profes te piden "mostrame el CRUD de médicos" y tenés que scrollear una lista plana de 40 items buscando los correctos.
- **En equipo:** cada integrante del grupo guarda sus requests donde le parece y termina siendo un collage.

**Solución:** carpetas (folders) organizadas con un criterio claro.

---

## 3.2 Folders — el filesystem de Postman

Postman permite agrupar requests en **folders**, y anidar folders dentro de folders. Funciona como un sistema de archivos.

```
📁 Colección
    │
    ├── 📁 Carpeta 1
    │   ├── Request A
    │   ├── Request B
    │   └── 📁 Sub-carpeta
    │       └── Request C
    │
    └── 📁 Carpeta 2
        ├── Request D
        └── Request E
```

### Cómo crear un folder

Click derecho sobre la colección (o sobre otra carpeta) → **Add folder**.

```
┌──────────────────────────┐
│  Add request             │
│  Add folder       ← este │
│  Run                     │
│  Share                   │
│  ...                     │
│  Rename          Ctrl+E  │
│  Duplicate       Ctrl+D  │
│  Delete          Del     │
└──────────────────────────┘
```

Los requests se arrastran entre folders (click sostenido, drag & drop).

---

## 3.3 La regla de oro: agrupar por recurso, no por verbo

**Tentación común (y errónea):** agrupar por verbo HTTP.

```
❌ NO hagas esto:
│
├── 📁 GETs
│   ├── Listar médicos
│   ├── Obtener médico
│   ├── Listar turnos
│   └── Obtener turno
│
├── 📁 POSTs
│   ├── Crear médico
│   └── Crear turno
│
└── 📁 DELETEs
    └── ...
```

**Por qué es malo:** rompe la cohesión. Cuando querés probar el flujo completo de un médico (crearlo, verificar que existe, modificarlo, eliminarlo), tenés que saltar entre tres carpetas. Los verbos son implementación, no dominio.

**La forma correcta:** agrupar por **recurso** (el sustantivo que aparece en la URL).

```
✅ SÍ hacé esto:
│
├── 📁 Médicos
│   ├── GET - Listar médicos
│   ├── GET - Obtener médico por ID
│   ├── POST - Crear médico
│   ├── PATCH - Actualizar médico
│   └── DELETE - Eliminar médico
│
└── 📁 Turnos
    ├── GET - Listar turnos
    ├── POST - Crear turno
    └── ...
```

**Por qué es mejor:** todos los requests relacionados al mismo recurso viven juntos. Cuando trabajás en la feature de médicos, abrís esa carpeta y ahí tenés todo. Es cohesión alta, acoplamiento bajo — lo mismo que buscás en tu código.

Esto es consistente con cómo está organizado tu Express: los controllers están por recurso (`medicosController.js`, `turnosController.js`), no por verbo.

---

## 3.4 Anidar folders cuando tiene sentido semántico

Algunas APIs tienen recursos anidados. Por ejemplo, la disponibilidad **pertenece a** un médico:

```
URLs reales:
  GET  /medicos/:id/disponibilidad
  POST /medicos/:id/disponibilidad
  ...
```

Esto se refleja en la estructura de folders:

```
📁 Médicos
│
├── GET - Listar médicos
├── GET - Obtener médico por ID
├── POST - Crear médico
├── PATCH - Actualizar médico
├── DELETE - Eliminar médico
│
└── 📁 Disponibilidad       ← sub-folder anidado
    ├── GET - Ver disponibilidad
    ├── POST - Agregar disponibilidad
    └── DELETE - Quitar disponibilidad
```

Si la URL fuera `/disponibilidades` (a nivel root), el folder sería hermano de `Médicos`, no hijo. **El anidamiento de folders refleja la jerarquía de URLs.**

---

## 3.5 Convención de nombres para requests

Ya vimos en el capítulo 02 que el nombre debería ser descriptivo. Acá la convención completa:

```
VERBO - Acción en lenguaje natural
```

**Ejemplos buenos:**

- `GET - Listar médicos`
- `GET - Obtener médico por ID`
- `POST - Crear médico`
- `PATCH - Cambiar estado de turno`
- `DELETE - Cancelar turno`
- `GET - Health check`

**Ejemplos malos:**

- `GET /medicos` ← la URL no dice qué hace, solo dónde pega
- `Medicos` ← falta el verbo
- `test1` ← sin comentarios
- `Obtener` ← ¿obtener qué?

**¿Por qué poner el verbo al inicio del nombre Y como verbo HTTP separado?**

Porque en la lista de la sidebar vas a ver algo así:

```
📁 Médicos
├── GET  GET - Listar médicos
├── GET  GET - Obtener médico por ID
├── POST POST - Crear médico
├── PATCH PATCH - Actualizar médico
└── DEL  DELETE - Eliminar médico
```

El badge de verbo a la izquierda (que pone Postman automáticamente) es un label de color. El verbo en el nombre te permite **leer el propósito** aunque el badge quede cortado por falta de espacio en la sidebar.

---

## 3.6 La sección de casos de prueba

Además del happy path del CRUD, te conviene tener una carpeta aparte para **casos que deberían fallar**. Estos son requests diseñados para probar validaciones, reglas de negocio y manejo de errores.

```
📁 🧪 Casos de prueba
├── POST - Crear turno sin disponibilidad (debe dar 400)
├── DELETE - Cancelar turno con <1h (debe dar 400)
├── GET - Médico inexistente (debe dar 404)
└── POST - Crear médico sin matrícula (debe dar 400)
```

**Por qué separado:** son requests que no se corren "normalmente" — son pruebas deliberadas. Mezclarlos con el happy path confunde.

**Por qué es oro para la defensa del TP:** demuestra pensamiento de testing sistemático. Los profes notan cuando alguien probó explícitamente los caminos de error, no solo el camino feliz.

---

## 3.7 "¿No debería organizar por entrega?" — respuesta larga

Pregunta natural que surge al pensar en un proyecto iterativo-incremental como el TP: el proyecto crece en entregas. ¿Por qué no organizar las pruebas por entrega?

**Respuesta corta:** no. **Organizá por recurso, no por entrega.**

**Razonamiento:**

El **recurso es estable**, la **entrega es temporal**. Los médicos, turnos y disponibilidades van a existir en las 4 entregas del TP. Lo que cambia entre entregas es qué **features** existen sobre esos recursos: al principio un CRUD simple en memoria, después con persistencia, después con notificaciones, después con autenticación.

Si organizás por entrega:

```
❌ Problema:
│
├── 📁 Entrega 1
│   ├── POST - Crear médico
│   └── ...
│
└── 📁 Entrega 2
    ├── POST - Crear médico (?)    ← ¿duplicado o no?
    └── ...
```

Te fuerza a decisiones feas:
- Si duplicás: mantenés dos versiones sincronizadas → error humano garantizado.
- Si no duplicás: cuando defendés Entrega 2, no tenés el CRUD de médicos a mano.
- Si tenés un bug en `POST /medicos`, ¿dónde lo probás?

**La solución correcta:** eje "recurso" para la estructura principal + eje "entrega" en dos lugares específicos.

### Dónde sí aparece el eje "entrega"

**1. En la carpeta de casos de prueba** (ahí sí tiene sentido sub-agrupar, porque los casos responden a reglas de negocio específicas de cada entrega):

```
📁 🧪 Casos de prueba
│
├── 📁 Entrega 1 - MVP
│   ├── POST turno sin disponibilidad (400)
│   ├── DELETE turno con <1h (400)
│   └── GET médico inexistente (404)
│
├── 📁 Entrega 2 - Persistencia + Notificaciones
│   └── POST turno dispara notificación al médico
│
└── 📁 Entrega 3+ - ...
```

**2. En el Collection Runner** (capítulo 05): cuando defendés una entrega, seleccionás **qué requests correr**. No necesitás una carpeta física — usás el Runner como filtro dinámico.

---

## 3.8 La estructura recomendada para el TP

```
COLLECTIONS
│
└── 📁 DSW - TP 2026 1C
    │
    ├── 📁 Salud del sistema
    │   └── GET - Health check
    │
    ├── 📁 Médicos
    │   ├── GET - Listar médicos
    │   ├── GET - Obtener médico por ID
    │   ├── POST - Crear médico
    │   ├── PATCH - Actualizar médico
    │   ├── DELETE - Eliminar médico
    │   │
    │   └── 📁 Disponibilidad
    │       ├── GET - Ver disponibilidad
    │       ├── POST - Agregar disponibilidad
    │       └── DELETE - Quitar disponibilidad
    │
    ├── 📁 Turnos
    │   ├── GET - Listar turnos
    │   ├── GET - Obtener turno por ID
    │   ├── POST - Crear turno
    │   ├── PATCH - Cambiar estado del turno
    │   └── DELETE - Cancelar turno
    │
    ├── 📁 Pacientes           (Entrega 2+, todavía vacía)
    │
    ├── 📁 Notificaciones      (Entrega 2+, todavía vacía)
    │
    └── 📁 🧪 Casos de prueba
        ├── 📁 Entrega 1 - MVP
        ├── 📁 Entrega 2 - Notificaciones
        └── 📁 Entrega 3+ - ...
```

**Notas:**

- Las carpetas de recursos que todavía no implementaste (Pacientes, Notificaciones) pueden estar vacías o no existir aún. Las creás cuando las necesites.
- El emoji 🧪 en "Casos de prueba" es opcional — ayuda visualmente a distinguir esa carpeta del resto.
- Podés usar emojis en cualquier folder (👨‍⚕️ Médicos, 📆 Turnos), es decisión estética.

---

## 3.9 La regla mental que te llevás

Cuando tengas dudas sobre cómo organizar algo que crece en el tiempo, preguntate:

> **¿Esto cambia de naturaleza entre versiones, o solo se expande?**

- **Si cambia de naturaleza** (ej: casos de prueba específicos de una regla de negocio) → organizá por **versión/entrega**.
- **Si solo se expande** (ej: recursos del dominio que ganan features pero siguen siendo el mismo concepto) → organizá por **concepto estable**.

Esta misma lógica aplica después a Git (branching), módulos del proyecto, packages. **Lo que varía con el tiempo va en un eje; lo que es estable va en el otro.**

---

## 3.10 Tu colección de práctica vs la del TP

🎯 **Para tu colección actual de JSONPlaceholder (7 requests de práctica):**
- **No te molestes en reorganizar.** Una lista plana de 7 items se lee bien.
- No inviertas tiempo en estructurar lo que no va a crecer.

🎯 **Para la colección del TP (desde el día 1):**
- Creá la estructura de folders **antes** de empezar a agregar requests.
- Aunque al principio tengas solo `/health`, poné la carpeta "Salud del sistema". Anticipar la estructura evita reorganizar después.
- La carpeta de casos de prueba puede estar vacía hasta la Entrega 1, pero reservá el espacio.

---

## 3.11 Qué te llevás de este capítulo

- Folders en Postman funcionan como un filesystem: podés anidarlos.
- **Agrupá por recurso, no por verbo.** La carpeta `Médicos` contiene los 5 verbos de su CRUD.
- Anidá sub-folders cuando la URL refleja jerarquía (ej: `Médicos > Disponibilidad`).
- Nombres descriptivos: `VERBO - Acción en lenguaje natural`.
- Tené una carpeta **🧪 Casos de prueba** aparte para requests que deberían fallar.
- Organizá por concepto estable (recurso) como eje principal. El eje "entrega" solo en casos de prueba y en el Collection Runner.

---

**Siguiente:** [04 — Variables y entornos](./04-variables-y-entornos.md)
