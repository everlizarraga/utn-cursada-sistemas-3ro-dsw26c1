# 📘 06 — Hacia el TP

> **Qué vas a aprender acá:** qué cambia al pasar del entrenamiento con API pública al TP real con tu Express, en qué orden conviene encarar las cosas, y qué herramientas adicionales de Postman pueden servirte más adelante.

> **Pre-requisito:** haber completado los capítulos 01–05 y tener la colección de práctica de JSONPlaceholder funcionando.

---

## 6.1 Qué sabés hacer y qué no

**Lo que ya dominás después del tutorial:**

```
✓ Manejar la UI de Postman (zonas, paneles, cerrar lo que molesta)
✓ Hacer requests de los 5 verbos HTTP (GET, POST, PUT, PATCH, DELETE)
✓ Usar path variables (:id) y query params (?filtro=)
✓ Armar body JSON con el Content-Type correcto
✓ Leer status codes y body de responses
✓ Organizar con folders por recurso (no por verbo, no por entrega)
✓ Usar variables de entorno ({{baseUrl}})
✓ Separar secrets de valores compartibles
✓ Correr múltiples requests con el Collection Runner
✓ Leer la pantalla de resultados
```

**Lo que todavía te falta (material aparte):**

- Scripts: validar responses automáticamente con tests.
- Encadenar requests: que el POST guarde un ID y los siguientes lo usen.
- Pre-request scripts: preparar datos dinámicos antes de mandar.

Ese material está en `postman-scripts-apunte-maestro.md`, un archivo separado. **Recomendación: leelo antes de arrancar el TP o en paralelo al primer endpoint.**

---

## 6.2 Lo que cambia al pasar al TP

### Lo que es igual

```
  Todo el flujo de trabajo.
  ─────────────────────────
  Mismo Postman. Misma organización. Misma lógica.
  Solo cambian la URL base y los recursos.
```

### Lo que cambia

**1. La URL base.**

```
  Durante el tutorial:            En el TP:
  ─────────────────                ─────────
  {{baseUrl}} =                    {{baseUrl}} =
    https://jsonplaceholder.          http://localhost:3000
    typicode.com
```

Cambio de una sola línea en el environment. Gracias al capítulo 04, todos tus requests se adaptan solos.

**2. Los recursos.**

```
  Durante el tutorial:            En el TP:
  ─────────────────                ─────────
  /posts                           /medicos
  /posts/:id                       /medicos/:id
  /posts?userId=1                  /medicos/:id/disponibilidad
                                   /turnos
                                   /turnos/:id
                                   /health
```

La estructura de URLs es similar — recursos en plural, path variables para identidad, query params para filtrado.

**3. Persistencia real.**

```
  JSONPlaceholder:                 Tu Express del TP:
  ──────────────                   ──────────────────
  Te mentía amablemente.           SÍ guarda (en memoria para E1,
  POST devolvía 201 pero           BD después).
  no guardaba nada.
                                   Los IDs son reales:
  POST /posts → id: 101            POST /medicos → id: "m_abc123"
  GET /posts/101 → 404             GET /medicos/m_abc123 → 200 OK
```

**Consecuencias prácticas:**

- El orden en el Runner pasa de ser irrelevante a **crítico**.
- Los scripts que capturan IDs del POST y los reusan en GET/PATCH/DELETE pasan de ser "nice to have" a **indispensables**.
- Vas a ver errores reales (400, 404, 409, 500) — no solo 200s y 201s.

**4. Errores reales.**

```
  Durante el tutorial:            En el TP:
  ─────────────────                ─────────
  Casi siempre 200 o 201.          400 — body inválido
  El único 404 era forzado          404 — médico no existe
  (id 99999).                       409 — turno sin disponibilidad
                                   500 — algo explotó en tu Express
```

Vas a poder ver esos errores en vivo, debuggear por qué ocurren y diseñar tus respuestas de error.

---

## 6.3 Orden sugerido para arrancar con el TP

Cuando tengas tu Express andando (aunque sea solo con `/health` respondiendo), este es el orden que te recomiendo:

### Paso 1 — Preparar Postman

- Creá una colección nueva: **`DSW - TP 2026 1C`** (o el cuatrimestre que corresponda).
- Armá la estructura de folders desde el día 1, aunque muchas carpetas queden vacías:

```
📁 DSW - TP 2026 1C
├── 📁 Salud del sistema
├── 📁 Médicos
│   └── 📁 Disponibilidad
├── 📁 Turnos
├── 📁 Pacientes            (vacía, para E2)
├── 📁 Notificaciones       (vacía, para E2)
└── 📁 🧪 Casos de prueba
    └── 📁 Entrega 1 - MVP
```

- Creá el environment **`DSW-26c1-TP-local`** con `baseUrl = http://localhost:3000`. Activalo.

### Paso 2 — Primer request: Health check

```
  Folder: Salud del sistema
  Request: GET - Health check
  URL:     {{baseUrl}}/health
```

Si devuelve 200, **Postman y Express se están hablando**. Celebralo, es un hito.

Agregale un script de test básico (leé el apunte de scripts si querés ir sobre seguro):

```javascript
pm.test("Status 200", function() {
    pm.response.to.have.status(200);
});
```

### Paso 3 — Un recurso a la vez

Empezá con **Médicos**. Implementá los 5 requests del CRUD en orden:

```
  Orden de creación en Postman:

  1. POST - Crear médico
     (script que guarda el id en {{medicoId}})

  2. GET - Listar médicos

  3. GET - Obtener médico por ID
     URL: {{baseUrl}}/medicos/{{medicoId}}

  4. PATCH - Actualizar médico
     URL: {{baseUrl}}/medicos/{{medicoId}}

  5. DELETE - Eliminar médico
     URL: {{baseUrl}}/medicos/{{medicoId}}
```

**Para cada uno, escribí al menos 2 tests básicos** (status code + estructura del response). No te lleva más de 30 segundos por request y te salva horas de debug más tarde.

### Paso 4 — Correr la suite completa

Cuando los 5 requests funcionan individualmente:

- Click derecho en `Médicos` → **Run**.
- Start run.
- Deberías ver 5 requests en verde, con todos los tests pasando.

Si fallan, **empezás a debuggear con información útil**: el test fallido te dice exactamente qué esperabas vs qué recibiste.

### Paso 5 — Repetir para Turnos

Mismo proceso. POST → guardar `{{turnoId}}` → usar en los demás requests.

### Paso 6 — Casos de prueba

Recién ahora, cuando el happy path funciona, armás la carpeta `🧪 Casos de prueba > Entrega 1`. Acá van los requests que validan las reglas de negocio:

```
  📁 Entrega 1 - MVP
  ├── POST - Crear turno sin disponibilidad (debe dar 400)
  ├── DELETE - Cancelar turno con <1h (debe dar 400)
  ├── GET - Médico inexistente (debe dar 404)
  └── POST - Crear médico sin matrícula (debe dar 400)
```

Cada uno con un test que valida que **efectivamente devolvió el error esperado**, no un 200 por accidente.

### Paso 7 — Ensayo de defensa

Antes de la fecha de entrega:

- Corré el Runner con los requests de la Entrega 1.
- Mirá que todo esté en verde.
- Si algo está rojo, arreglalo.
- El día de la defensa, hacés exactamente lo mismo delante de los profes.

---

## 6.4 Checklist para la Entrega 1 (martes 28/04)

Según el enunciado del TP, la Entrega 1 pide:

```
☐ 1. Endpoint Health Check implementado
☐ 2. CRUDs necesarios:
       ☐ Disponibilidad de médicos
       ☐ Turnos (con validación de disponibilidad al crear)
       ☐ Turnos (solo cancelable con >1h de anticipación)
☐ 3. No persistir en BD — mockear en memoria
☐ 4. Al menos 2 tests unitarios (Jest, NO Postman)
☐ 5. Explicación del Git flow usado
```

**En Postman deberías tener:**

```
☐ Colección DSW - TP 2026 1C
☐ Environment local configurado
☐ Health check con test de status 200
☐ CRUD de médicos (sin disponibilidad en E1, según enunciado)
☐ CRUD de disponibilidad dentro de Médicos
☐ CRUD de turnos con validaciones
☐ Casos de prueba de los errores (400, 404)
☐ Runner verde para todo lo anterior
☐ Colección y environment exportados al repo
```

💡 **Nota sobre tests:** el TP pide "2 tests unitarios" — esos son con **Jest** en tu código de Express, **no** los tests de Postman. Los de Postman son un plus opcional pero muy recomendable para la defensa.

---

## 6.5 Herramientas de Postman que vas a querer más adelante

No las cubrimos porque al principio no las necesitás, pero tenelas en el radar:

### 🟢 API Documentation autogenerada

Postman puede generar **documentación HTML pública** de tu colección, con todos los endpoints, ejemplos de request/response, y descripciones. Un click y tenés un sitio web navegable.

**Cuándo usarla:** para la entrega final del TP, si querés impresionar con documentación profesional.

**Cómo:** click derecho en la colección → View Documentation → Publish.

### 🟢 Mock Servers

Postman puede simular tu API antes de que la implementes. Definís requests con responses de ejemplo, y Postman te genera una URL que responde como si fuera un backend real.

**Cuándo usarla:** en las entregas 3-4 del TP, cuando empieces a desarrollar el frontend. Podés avanzar el frontend sin depender de que el backend esté terminado.

**Cómo:** click derecho en la colección → Mock Collection.

### 🟢 Monitors

Son Runners programados. Ejecutan tu colección cada X tiempo (hora, día) y te notifican si algo falla.

**Cuándo usarla:** cuando el TP esté desplegado en la nube (última entrega), para verificar que sigue vivo y respondiendo.

**Cómo:** en la versión gratuita está limitado. Para el TP no es crítico.

---

## 6.6 Recapitulando el recorrido

Empezaste sin saber qué era Postman. Ahora tenés:

```
Capítulo 1: Entendés qué es, para qué sirve, cómo se usa la UI básica.
Capítulo 2: Hacés CRUDs completos con los 5 verbos HTTP.
Capítulo 3: Organizás colecciones que escalan sin volverse caóticas.
Capítulo 4: Parametrizás con variables, separás secrets, alternás entornos.
Capítulo 5: Corrés suites completas y leés resultados agrupados.
Capítulo 6: Tenés un plan concreto para aplicar todo al TP.
```

**Material complementario:** `postman-scripts-apunte-maestro.md` para el siguiente nivel (scripts, tests, encadenamiento).

---

## 6.7 Consejos finales

**1. Postman se mejora haciendo.** No intentes dominarlo leyendo — probá, rompé cosas, aprendé de los errores. El tutorial te dio el mapa; el terreno se recorre explorando.

**2. Hacé pequeño y frecuente.** Cada endpoint que escribas en Express, probalo en Postman **antes de commitear**. Es el ciclo: escribo endpoint → pruebo en Postman → ajusto → commit. Mucho mejor que codear 5 endpoints juntos y después debuggear todos a la vez.

**3. Los tests te salvan la vida.** Agregar un `pm.test("Status 200")` toma 10 segundos. Cuando tengas 20 requests y refactorices tu Express, el Runner te dice en 30 segundos si rompiste algo. Sin tests, rezás.

**4. Exportá temprano, exportá seguido.** El día que se rompa Postman, si no tenés exports, perdés todo. Cada vez que agregues requests importantes, exportá la colección al repo.

**5. Compartí con tu grupo.** El TP es grupal. Si vos tenés una colección armada y tus compañeros no, están duplicando trabajo. Pasala, que la importen, que la usen.

**6. La colección es documentación viva.** Cuando terminen el TP, la colección es evidencia de qué endpoints existen, qué esperan, qué devuelven. Para el informe final, para los profes, para el que venga el próximo cuatrimestre.

---

## 6.8 Cierre

Tenés todo lo que necesitás para encarar el TP con Postman a tu favor. El resto es práctica y aplicación.

El salto que te queda es **escribir tus primeros tests en scripts** — ese es el próximo archivo que te recomiendo leer. Una vez que automatizás validaciones, pasás de "mirar el status code con mis ojos" a "un contador me dice Passed: 15 / Failed: 0". Esa sensación es lo que buscás tener en la defensa.

Éxitos con las entregas. Si tu compañero llegó a este tutorial por vos, compartí también el apunte de scripts — es el siguiente paso natural.

---

**Material complementario:** `postman-scripts-apunte-maestro.md`

**Fin del tutorial base. Volvé al [README](./README.md) para navegar entre capítulos.**
