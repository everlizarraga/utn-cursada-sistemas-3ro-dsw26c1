# Complemento — Arquitectura por capas y objetos de transferencia (DTO, DAO, Mappers)

> **Tipo:** Complemento transversal (no pertenece a una semana específica)
> **Fuentes integradas:** DDS martes (clase 3 — Facu), DDS sábado (clase 4 práctica — Valentín), DSI miércoles (clase 4 — Ezequiel)
> **Aplicación:** Sweet Medical (TP1 sin BD, TP2 con MongoDB)
> **Función:** Reconciliar terminología entre las tres cátedras y aterrizar DTO/Domain/DAO con ejemplos concretos.

---

## Tabla de contenidos

0. Por qué este archivo existe
1. El anti-patrón que destraba todo (ejemplo del SIU)
2. Las tres miradas reconciliadas
3. Las capas, una por una
4. La pregunta clave: Service vs Domain
5. Los tres idiomas: DTO, Domain, DAO
6. Reservar un turno en Sweet Medical (caso completo)
7. Mappers — los traductores entre idiomas
8. Pero en TP1 esto se ve más simple
9. En TP2 con MongoDB se separan de verdad
10. Modelo anémico vs modelo enriquecido
11. Java/Spring vs JS/Express — qué cambia, qué no
12. Reglas de oro entre capas
13. Aplicación a Sweet Medical (TP1 / TP2 / TP3+)
14. Para el parcial

---

## 0. Por qué este archivo existe

Cursás tres materias que tocan el mismo modelo conceptual con tres nomenclaturas distintas:

- **DDS martes** te dice 3 capas: **Presentación / Dominio / Persistencia**, donde "Dominio" es un paraguas que contiene al **Service** y al **Model**.
- **DDS sábado** te dice 4 capas como carpetas físicas en el repo: **controllers / services / repositories / domain**.
- **DSI miércoles** te dice 3 capas mínimas: **Presentación / Dominio (con capa intermedia Services) / Datos**, todo formalizado en Java/Spring.

Y como si fuera poco, a la entidad pelada de Paradigmas (el `Producto`, el `Turno`) un profe le dice **Model**, otro le dice **Domain**, otro le dice **Entidad de Dominio**. Y aparecen palabras nuevas — DTO, DAO, Mapper, Value Object — que nadie te explica de una sola vez con calma.

Este archivo cierra esa coherencia. Al final vas a tener:

- Un solo modelo mental de capas que mapea limpio a las tres clases.
- Claridad sobre qué es un DTO, qué es un DAO, dónde viven, entre qué capas viajan.
- Un caso concreto (reservar un turno en Sweet Medical) que vas a poder reusar mentalmente como ancla.
- Distinción explícita entre cómo se ve en TP1 (sin base) y cómo se ve en TP2 (con MongoDB).

---

## 1. El anti-patrón que destraba todo (ejemplo del SIU)

Antes de explicar las capas, dejame mostrarte el error en el que cae el 90% de los estudiantes que vienen de Paradigmas. El ejemplo lo tomé de DSI porque es el más limpio.

Imaginate que vas a modelar el SIU. Dos requerimientos:

- Los **alumnos** deben poder ver sus calificaciones.
- Los **docentes** deben poder dar de alta, modificar y eliminar calificaciones.

Tu instinto de Paradigmas te dice:

```js
class Alumno {
  verCalificaciones() { /* ??? */ }
}

class Docente {
  administrarCalificaciones() { /* ??? */ }
}
```

Y acá se rompe todo silenciosamente. Hacete las preguntas:

- `alumno.verCalificaciones()` — ¿qué hace adentro? ¿Abre una pantalla? Imposible, las pantallas viven en otro lado. ¿Devuelve un array? Bueno, entonces `getCalificaciones()` quizás. ¿De dónde las saca? ¿De la base de datos? Entonces el `Alumno` sabe SQL, lo cual es absurdo.
- `docente.administrarCalificaciones()` — peor todavía: "administrar" no es una operación, son cuatro (alta, baja, modificación, listado). El método miente.

Y la trampa final: si mañana los **Bedeles** también pueden ver calificaciones, tu instinto te dice "creo una clase `Bedel` con el método `verCalificaciones`". Y si encima los **Administradores**. Y si los **Auditores**. Empezás a duplicar lógica idéntica en N clases o a sacar una superclase abstracta forzada que no representa ningún concepto del negocio.

**El problema no es la herencia. El problema es que estás mezclando dos cosas que pertenecen a planos distintos:**

1. **¿Qué es una calificación?** (un dato con reglas: nota entre 0 y 10, asociada a un alumno y una materia, en una fecha) — esto es **Dominio**.
2. **¿Quién tiene permiso para crearla, leerla, modificarla?** (un docente sí, un alumno solo lectura, un bedel quizás) — esto es **autorización**, vive en otro lado.
3. **¿En qué momento del flujo de un caso de uso se valida ese permiso, se instancia la calificación, se guarda?** — esto es **orquestación**, capa de Service.
4. **¿Cómo se persiste?** — capa de Repository.
5. **¿Cómo se expone al mundo HTTP?** — capa de Controller.

La arquitectura por capas es exactamente la solución a este enredo. Te separa cada plano y te da un lugar claro donde poner cada cosa.

> **Para el parcial:** si te ponen una clase `Alumno` con un método tipo `verCalificaciones()` o una clase `Docente` con `darDeAltaCalificacion()`, está mal. Las operaciones que orquestan un caso de uso completo viven en un **Service**, no en la entidad del actor. La entidad `Calificacion` sí es válida — esa es Domain.

---

## 2. Las tres miradas reconciliadas

Las tres clases dicen lo mismo. Las palabras cambian. Tabla de traducción:

| Plano conceptual                 | DDS martes (Facu)       | DDS sábado (Valentín)     | DSI miércoles (Ezequiel)             |
|----------------------------------|-------------------------|---------------------------|--------------------------------------|
| Recibir HTTP, exponer endpoints  | Presentación / Controller | `controllers/`           | Capa de Presentación / Controllers   |
| Orquestar casos de uso           | Dominio (Service)       | `services/`               | Capa de Dominio intermedia / Services |
| Entidades con reglas de negocio  | Dominio (Model)         | `domain/`                 | Capa de Dominio (Entidades)          |
| Acceso a la base de datos        | Persistencia / Repository | `repositories/`         | Capa de Datos / Repositories         |

Resumen para que lo internalices: **son las mismas cuatro responsabilidades**. Lo que cambia es la palabra y, en algunos casos, si se las dibuja como tres cajas o cuatro cajas. La carpeta del repo siempre va a ser una por cada responsabilidad.

```
                  ┌─────────────────────┐
                  │     CONTROLLER      │   "habla HTTP"
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │      SERVICE        │   "orquesta el caso de uso"
                  └──────┬──────────┬───┘
                         │          │
                         ▼          ▼
              ┌─────────────────┐ ┌──────────────────┐
              │   REPOSITORY    │ │     DOMAIN       │   "entidades con reglas"
              │ (acceso a BD)   │ │ (lo de Paradigmas)│
              └────────┬────────┘ └──────────────────┘
                       │                    ▲
                       │                    │
                       └────conoce a────────┘
                          (para hidratar)

               Base de datos
                    ▲
                    │
              [el Repo habla con la base]
```

**Notá una cosa importante:** el Service conoce al Repository **y** al Domain. El Repository conoce al Domain (porque tiene que devolver entidades hidratadas), pero el Domain **no conoce a nadie** — ni al Service, ni al Repository, ni al Controller. La entidad `Turno` no sabe que existe la base de datos, no sabe que existe HTTP. Solo sabe sus reglas propias.

> **Para el parcial:** la regla de comunicación entre capas es **vertical hacia abajo o lateral entre pares**. El Service de A puede llamar al Service de B. Pero el Service de A **no puede** llamar al Repository de B — eso le corresponde al Service de B. Y nadie llama "para arriba": un Service no llama a un Controller, un Repository no llama a un Service.

---

## 3. Las capas, una por una

Para cada capa, te tiro: qué responsabilidad tiene, qué NO debe tener, y cómo se ve en el repo.

### 3.1 Controller (Capa de Presentación)

**Responsabilidad:** ser la puerta HTTP. Recibe el `request`, parsea el `body`, valida que vengan los campos mínimos (no los de negocio), llama al Service correspondiente, agarra el resultado, decide el status code y devuelve el `response`.

**NO debe tener:**

- Lógica de negocio (validar que el médico tenga disponibilidad horaria → eso es Service o Domain).
- Acceso directo a la base (llamar al Repository → eso es Service).
- Conocimiento de otra clase Controller (los Controllers no se llaman entre sí).

**Ubicación en el repo:** `server/controllers/` y `server/routes/` (las rutas son una sub-capa de presentación, son archivos que mapean el verbo HTTP + path al método del Controller).

**Ejemplo en Sweet Medical:**

```js
// server/controllers/TurnoController.js
class TurnoController {
  constructor(turnoService) {
    this.turnoService = turnoService;
  }

  async crear(req, res, next) {
    try {
      // 1. Extrae datos del request HTTP
      const dto = new CrearTurnoRequest(req.body);
      
      // 2. Validaciones mínimas de presentación (campos requeridos)
      if (!dto.medicoId || !dto.fechaHora) {
        return res.status(400).json({ error: "medicoId y fechaHora son obligatorios" });
      }
      
      // 3. Patea al Service
      const turnoResponse = await this.turnoService.crearTurno(dto);
      
      // 4. Devuelve con el status code correcto
      return res.status(201).json(turnoResponse);
    } catch (err) {
      next(err); // delegamos al middleware de errores
    }
  }
}
```

Notá que el Controller **no instancia un `Turno`** (eso es Domain), **no llama al `TurnoRepository`** (eso es Service), **no calcula el costo** (eso es Domain). Solo traduce HTTP a una llamada al Service y vuelve.

### 3.2 Service (Capa de Dominio intermedia / Aplicación)

**Responsabilidad:** orquestar el caso de uso completo. Es el "rey del circo" — sabe los pasos en orden, llama a quien corresponde, maneja las validaciones que requieren consultar varias entidades, decide qué excepciones lanzar.

Frase exacta de DSI que conviene memorizar: *"focaliza las reglas del flujo, no las reglas de negocio."*

**NO debe tener:**

- Lógica de negocio que sea **propia de una entidad** (calcular el precio final → eso es Domain).
- Conocimiento de HTTP (no toca `req` ni `res`, no decide status codes).
- Lógica de persistencia interna (no arma queries SQL ni docs de Mongo a mano).

**Ubicación en el repo:** `server/services/`.

**Ejemplo en Sweet Medical:**

```js
// server/services/TurnoService.js
class TurnoService {
  constructor(turnoRepo, medicoRepo, pacienteRepo) {
    this.turnoRepo = turnoRepo;
    this.medicoRepo = medicoRepo;
    this.pacienteRepo = pacienteRepo;
  }

  async crearTurno(dto) {
    // PASO 1: validar que el médico exista
    const medico = await this.medicoRepo.obtenerPorId(dto.medicoId);
    if (!medico) {
      throw new NotFoundError(`Médico ${dto.medicoId} no existe`);
    }

    // PASO 2: validar disponibilidad horaria del médico
    if (!medico.estaDisponible(dto.fechaHora)) {
      throw new ConflictError("El médico no tiene disponibilidad en ese horario");
    }

    // PASO 3: validar que el paciente exista
    const paciente = await this.pacienteRepo.obtenerPorId(dto.pacienteId);
    if (!paciente) {
      throw new NotFoundError(`Paciente ${dto.pacienteId} no existe`);
    }

    // PASO 4: instanciar la entidad de Domain (acá nace el Turno)
    const turno = new Turno({
      medico,
      paciente,
      fechaHora: dto.fechaHora,
      practica: medico.obtenerPractica(dto.practicaId),
      sede: medico.obtenerSede(dto.sedeId),
      plan: paciente.plan
    });

    // PASO 5: persistir
    const turnoGuardado = await this.turnoRepo.guardar(turno);

    // PASO 6: devolver el ResponseDTO
    return new TurnoResponse(turnoGuardado);
  }
}
```

Mirá lo que hace este Service:

- **Coordina** entidades de varios contextos (Médico, Paciente, Turno).
- **Llama** a varios Repositories.
- **Instancia** la entidad `Turno` (las entidades Domain SIEMPRE se instancian en el Service).
- **No tiene reglas propias**: el "el médico no tiene disponibilidad" se lo pregunta al Médico (`medico.estaDisponible(...)`). La validación de la fecha y los datos del Turno los hace el constructor del `Turno`. El Service solo coordina.

### 3.3 Domain (Capa de Dominio puro / Model / Entidad)

**Responsabilidad:** representar los conceptos del negocio con sus reglas propias. Es lo que vos venís haciendo en Paradigmas: clases con atributos, métodos que encapsulan reglas, polimorfismo, herencia cuando corresponde.

**Frase exacta de DSI:** *"contiene la parte estructural y de comportamiento que brinda sostén a todos los posibles casos de uso del Sistema."*

**NO debe tener:**

- Conocimiento de HTTP, JSON, base de datos, frameworks.
- Llamadas a Repositories.
- Validación de permisos de usuario (eso es Service o middleware).

**Ubicación en el repo:** `server/domain/`.

**Ejemplo en Sweet Medical:**

```js
// server/domain/Turno.js
class Turno {
  constructor({ id, medico, paciente, fechaHora, sede, practica, plan }) {
    // Validaciones propias en el constructor
    if (!medico) throw new Error("Turno requiere médico");
    if (!paciente) throw new Error("Turno requiere paciente");
    if (!(fechaHora instanceof Date)) throw new Error("fechaHora debe ser Date");
    if (fechaHora < new Date()) throw new Error("fechaHora no puede ser pasada");

    this.id = id;
    this.medico = medico;
    this.paciente = paciente;
    this.fechaHora = fechaHora;
    this.sede = sede;
    this.practica = practica;
    this.plan = plan;
    this.estado = "RESERVADO";
    this.historialEstados = [];
  }

  // Regla propia: cómo se calcula el costo
  calcularCosto() {
    const cobertura = this.plan.obtenerCobertura(this.practica);
    if (cobertura.nivel === "TOTAL") return 0;
    if (cobertura.nivel === "NO_CUBIERTA") return this.practica.costo;
    return this.practica.costo * (1 - cobertura.porcentaje);
  }

  // Regla propia: cuándo se puede cancelar
  cancelar(quien, motivo) {
    const horasRestantes = (this.fechaHora - new Date()) / (1000 * 60 * 60);
    if (horasRestantes < 1) {
      throw new Error("No se puede cancelar con menos de 1 hora de anticipación");
    }
    this._actualizarEstado("CANCELADO", quien, motivo);
  }

  _actualizarEstado(nuevoEstado, quien, motivo) {
    this.historialEstados.push({
      fechaHoraIngreso: new Date(),
      estadoAnterior: this.estado,
      usuario: quien,
      motivo
    });
    this.estado = nuevoEstado;
  }
}
```

Esto es **exactamente** lo que hacías en Paradigmas. Una clase con sus reglas, encapsulación, validaciones propias. La diferencia con Paradigmas es solo que ahora **no es la única capa que existe** — alrededor hay más cosas.

### 3.4 Repository (Capa de Datos / Persistencia)

**Responsabilidad:** comunicarse con el medio persistente (memoria en TP1, MongoDB en TP2+). Expone métodos como `guardar`, `obtenerPorId`, `obtenerTodos`, `eliminar`, `actualizar`. Convierte entre el formato de la base y las entidades de Domain.

**NO debe tener:**

- Lógica de negocio (no decide si una operación es válida — eso es Service).
- Conocimiento de HTTP.
- Llamadas a Services o Controllers.

**Ubicación en el repo:** `server/repositories/`.

**Ejemplo en Sweet Medical (versión TP1, en memoria):**

```js
// server/repositories/TurnoRepository.js (versión TP1)
class TurnoRepository {
  constructor() {
    this.turnos = new Map(); // memoria
    this.proximoId = 1;
  }

  async guardar(turno) {
    if (!turno.id) {
      turno.id = String(this.proximoId++);
    }
    this.turnos.set(turno.id, turno);
    return turno;
  }

  async obtenerPorId(id) {
    return this.turnos.get(id) || null;
  }

  async obtenerPorMedico(medicoId) {
    return Array.from(this.turnos.values())
      .filter(t => t.medico.id === medicoId);
  }
}
```

En TP1 esto es trivial porque guardás la entidad tal cual en un `Map`. **En TP2 con MongoDB esto se complica** y ahí aparece el DAO. Lo vemos en la sección 9.

---

## 4. La pregunta clave: Service vs Domain

Esta es la duda número uno que tiene todo el mundo. Ya viste arriba que el Service coordina y el Domain tiene reglas propias. Pero ¿cómo decidís en concreto dónde poner una validación o un método? Te dejo la pregunta diagnóstica:

**"¿Esta regla la sé sin consultar a nadie, o necesito consultar otras entidades / la base?"**

- Si la sé **con los datos de la propia entidad** → va en el **Domain**.
- Si necesito **consultar el Repository o coordinar varias entidades** → va en el **Service**.

Tabla de ejemplos aplicada a Sweet Medical:

| Caso                                                                    | ¿Dónde va?      | Por qué                                                                                  |
|-------------------------------------------------------------------------|-----------------|------------------------------------------------------------------------------------------|
| Validar que `fechaHora` no sea pasada                                   | Domain (`Turno`)| El Turno tiene la fecha, no necesita consultar nada                                      |
| Validar que la nota esté entre 0 y 10                                   | Domain (`Calificacion`) | Atributo propio de la entidad                                                    |
| Calcular el costo final del turno con descuento por cobertura           | Domain (`Turno.calcularCosto()`) | Regla propia: el Turno conoce su práctica y su plan                       |
| Validar que el médico exista en el sistema                              | Service         | Necesita preguntarle al `MedicoRepository`                                               |
| Validar que el médico tenga disponibilidad en ese horario               | Limítrofe       | Si el `Medico` ya tiene cargada su disponibilidad, va en Domain (`medico.estaDisponible()`). Si requiere consultar otra colección, va en Service. |
| Validar que el paciente no tenga otro turno en la misma franja          | Service         | Requiere consultar el `TurnoRepository`                                                  |
| Mandar la notificación al paciente cuando se reserva                    | Service         | Coordina el Turno + el sistema de notificaciones (otro Service)                          |
| Cancelar un turno con menos de 1 hora de anticipación → tirar error     | Domain (`Turno.cancelar()`) | Regla propia del Turno: solo necesita su `fechaHora`                          |
| Verificar que el usuario que cancela tenga permiso                      | Service         | El Domain no debe saber de usuarios ni permisos                                          |

Notá la línea: **el Domain no sabe de usuarios, ni de permisos, ni de bases de datos, ni de HTTP.** Cuando una regla involucra alguno de esos cuatro, va al Service.

> **Para el parcial:** si te muestran un método y te preguntan en qué capa va, hacete la pregunta diagnóstica. Si la regla se resuelve con los atributos propios de la entidad → Domain. Si necesita coordinar con otras entidades, llamar al Repo, o decidir orden de pasos → Service.

---

## 5. Los tres idiomas: DTO, Domain, DAO

Acá viene la parte que más confusión genera. Vamos despacio.

### La idea pivote

**DTO y DAO no son capas. Son ROLES que cumple un objeto cuando viaja entre dos zonas con distinto idioma.**

Tu sistema tiene tres idiomas distintos, cada uno con su gramática:

1. **El idioma del mundo exterior:** JSON, HTTP, los nombres y formatos que tu cliente (browser, mobile, otra API) entiende. Acá hablamos en `camelCase` o `snake_case` según convención de la API, no exponemos campos internos, no devolvemos passwords.

2. **El idioma de tu lógica de negocio:** objetos OO con métodos, reglas propias, polimorfismo. Acá las cosas se llaman como las entendés vos como desarrollador (`fechaHora`, `medico.estaDisponible()`).

3. **El idioma de la base de datos:** filas, columnas, IDs autoincrementales en SQL, o documentos con `_id` y metadata como `__v`, `createdAt`, `updatedAt` en Mongo. Acá los nombres suelen ser `snake_case` y hay metadata propia del motor de la base.

Cada vez que un dato cruza una de estas fronteras, **necesita un traductor**. Y los objetos "traducidos" tienen nombre:

- **DTO** (Data Transfer Object) = el objeto vestido con el idioma del **mundo exterior**.
- **Domain Entity / Modelo** = el objeto vestido con el idioma de **tu lógica interna**.
- **DAO** (Data Access Object) = el objeto vestido con el idioma de **la base de datos**.

### La analogía del traductor

Imaginate que tu sistema es una embajada que recibe visitantes de afuera (clientes HTTP) y manda papeles para guardar a un archivo en otro país (la base de datos). En el medio están tus funcionarios internos (la lógica del negocio), que hablan un idioma propio.

- Cuando llega un **visitante** y trae un papel en su idioma (JSON), el **recepcionista** (Controller) lo recibe.
- Lo pasa al **traductor de entrada** (Mapper), que convierte el papel en algo que los **funcionarios internos** (Service y Domain) entienden. Ese papel traducido es el **RequestDTO**.
- Los funcionarios trabajan con su propia gente — la entidad **Turno**, **Medico**, etc. (Domain).
- Cuando el funcionario necesita guardar algo en el archivo del país vecino (la base de datos), llama al **archivero** (Repository), que pasa el dato al **traductor de salida hacia la base** (otro Mapper) y produce un papel en el idioma del archivo: el **DAO**.
- Cuando el archivero trae algo de vuelta, el traductor inverso convierte el DAO en una entidad de Domain otra vez.
- Y cuando el funcionario tiene que mandar la respuesta al visitante, llama al **traductor de salida hacia afuera** (otro Mapper más), que produce el papel en el idioma del visitante: el **ResponseDTO**.

Esa es toda la idea. Tres idiomas, traductores en las fronteras, y los nombres son solo etiquetas para los papeles según en qué idioma están.

### El diagrama del flujo

```
   CLIENTE (browser, mobile, otra API)
            │
            │   1. envía JSON crudo
            ▼
   ┌──────────────────┐
   │   CONTROLLER     │  ← deserializa JSON → RequestDTO (idioma exterior)
   └────────┬─────────┘
            │
            │   2. pasa el RequestDTO al Service
            ▼
   ┌──────────────────┐
   │     SERVICE      │  ← el Service mapea: RequestDTO → entidad Domain
   └────────┬─────────┘     (acá nace el Turno)
            │
            │   3. instancia / opera entidades Domain
            ▼
   ┌──────────────────┐
   │  DOMAIN ENTITY   │  ← acá vive la lógica OO de Paradigmas
   │  (idioma interno)│     calcularCosto(), cancelar(), validaciones
   └────────┬─────────┘
            │
            │   4. el Service le pide al Repo: "guardame esta entidad"
            ▼
   ┌──────────────────┐
   │   REPOSITORY     │  ← el Repo mapea: entidad Domain → DAO (idioma BD)
   └────────┬─────────┘
            │
            │   5. inserta el DAO en la base
            ▼
   ┌──────────────────┐
   │   BASE DE DATOS  │  (MongoDB en TP2)
   └──────────────────┘

   Y la vuelta es el camino inverso:
   BD → DAO → Mapper → Domain → Service → ResponseDTO → Controller → JSON → Cliente
```

### Resumiendo en una tabla

| Objeto    | Idioma         | Vive entre           | Tiene métodos? | Ejemplo                                 |
|-----------|----------------|----------------------|----------------|-----------------------------------------|
| RequestDTO  | Exterior (JSON entrante) | Cliente ↔ Controller ↔ Service | No (solo datos)  | `CrearTurnoRequest`                      |
| Domain Entity | Interno (lógica) | Service ↔ Domain ↔ Repository (al hidratar) | Sí (con reglas) | `Turno` con `calcularCosto()`           |
| DAO       | Base de datos  | Repository ↔ BD      | No (estructura plana) | `{ _id, medico_id, fecha_hora, __v }`    |
| ResponseDTO | Exterior (JSON saliente) | Service ↔ Controller ↔ Cliente | No (solo datos) | `TurnoResponse`                          |

> **Para el parcial:** si te preguntan "qué es un DTO", la respuesta es: un objeto plano (sin lógica de negocio) que transporta datos entre la capa de Presentación y el mundo exterior. Existe **request-DTO** (lo que entra) y **response-DTO** (lo que sale). Su utilidad principal es **desacoplar la API pública de las entidades internas**, lo que te permite, por ejemplo, no exponer la contraseña de un usuario o no exponer atributos internos como historial completo.
>
> Si te preguntan "qué es un DAO", la respuesta es: un objeto que representa la estructura del dato como vive en la base de datos. Su utilidad es **desacoplar la lógica de negocio del motor de persistencia** — si mañana cambiás MongoDB por PostgreSQL, solo cambian los DAOs y los Mappers, no las entidades de Domain.

---

## 6. Reservar un turno en Sweet Medical (caso completo)

Veamos cómo se ven los cuatro objetos en código, en el contexto concreto del flujo "un paciente reserva un turno".

### Paso 1 — El cliente manda JSON

```http
POST /api/turnos
Content-Type: application/json

{
  "medicoId": "med_42",
  "pacienteId": "pac_88",
  "fechaHora": "2026-05-20T10:00:00Z",
  "practicaId": "consulta_general",
  "sedeId": "sede_palermo"
}
```

Esto es **JSON crudo**. Idioma del mundo exterior. Texto plano.

### Paso 2 — El RequestDTO (idioma exterior, ya parseado)

El Controller deserializa ese JSON a un objeto JavaScript. Ese objeto es el RequestDTO.

```js
// server/dtos/turnos/CrearTurnoRequest.js
class CrearTurnoRequest {
  constructor({ medicoId, pacienteId, fechaHora, practicaId, sedeId }) {
    this.medicoId = medicoId;
    this.pacienteId = pacienteId;
    this.fechaHora = new Date(fechaHora); // parsea el string ISO
    this.practicaId = practicaId;
    this.sedeId = sedeId;
  }
}
```

Notá:

- **No tiene métodos de negocio.** Es solo datos.
- **Tiene los IDs**, no las entidades completas. El Service después se encargará de "hidratarlos" (traer las entidades de los Repos).
- **Vive entre Controller y Service.** El Service va a recibir esto.

### Paso 3 — La entidad Domain (idioma interno, con reglas)

Una vez que el Service tiene el RequestDTO, busca las entidades relacionadas en los Repos y construye el `Turno`. La entidad `Turno` ya la viste arriba, la repito completa para que la tengas a mano:

```js
// server/domain/Turno.js
class Turno {
  constructor({ id, medico, paciente, fechaHora, sede, practica, plan }) {
    if (!medico) throw new Error("Turno requiere médico");
    if (!paciente) throw new Error("Turno requiere paciente");
    if (!(fechaHora instanceof Date)) throw new Error("fechaHora debe ser Date");
    if (fechaHora < new Date()) throw new Error("fechaHora no puede ser pasada");

    this.id = id;
    this.medico = medico;
    this.paciente = paciente;
    this.fechaHora = fechaHora;
    this.sede = sede;
    this.practica = practica;
    this.plan = plan;
    this.estado = "RESERVADO";
    this.historialEstados = [];
  }

  calcularCosto() {
    const cobertura = this.plan.obtenerCobertura(this.practica);
    if (cobertura.nivel === "TOTAL") return 0;
    if (cobertura.nivel === "NO_CUBIERTA") return this.practica.costo;
    return this.practica.costo * (1 - cobertura.porcentaje);
  }

  cancelar(quien, motivo) {
    const horasRestantes = (this.fechaHora - new Date()) / (1000 * 60 * 60);
    if (horasRestantes < 1) {
      throw new Error("No se puede cancelar con menos de 1 hora de anticipación");
    }
    this._actualizarEstado("CANCELADO", quien, motivo);
  }

  _actualizarEstado(nuevoEstado, quien, motivo) {
    this.historialEstados.push({
      fechaHoraIngreso: new Date(),
      estadoAnterior: this.estado,
      usuario: quien,
      motivo
    });
    this.estado = nuevoEstado;
  }
}
```

Notá:

- **Tiene métodos con reglas reales.**
- **Sus atributos son referencias a otras entidades Domain** (`medico` es un objeto `Medico`, no un `medicoId`).
- **No sabe nada de Mongo, de HTTP, de DTOs.** Es la entidad pura de Paradigmas.
- **Vive entre Service y Domain (y aparece en el Repository cuando éste tiene que hidratar desde la base).**

### Paso 4 — El DAO (idioma de la base, MongoDB)

Cuando el Service le dice al `TurnoRepository` "guardame este turno", el Repository tiene que **traducir** el objeto `Turno` a un documento de Mongo. Ese documento es el DAO.

```js
// Estructura del DAO de Turno (cómo se ve en la colección de Mongo)
{
  _id: ObjectId("66f3a8b9c2e4f5d12a34b567"),     // metadata propia de Mongo
  medico_id: "med_42",                            // referencia por ID, no objeto entero
  paciente_id: "pac_88",
  fecha_hora: ISODate("2026-05-20T10:00:00Z"),
  sede_id: "sede_palermo",
  practica_id: "consulta_general",
  plan_id: "osde_210_basico",
  estado: "RESERVADO",
  historial_estados: [
    {
      fecha_hora_ingreso: ISODate("..."),
      estado_anterior: "PENDIENTE",
      usuario_id: "user_99",
      motivo: "..."
    }
  ],
  costo_calculado: 1500,                          // a veces se denormaliza
  created_at: ISODate("..."),                     // metadata propia de Mongo
  updated_at: ISODate("..."),
  __v: 0                                          // metadata propia de Mongo (Mongoose)
}
```

Notá las diferencias con la entidad Domain:

- **Snake_case** en lugar de camelCase (convención de Mongo).
- **IDs sueltos** (`medico_id`) en lugar de referencias a objetos enteros (`medico: Medico`).
- **Metadata extra** (`_id`, `__v`, `created_at`, `updated_at`) que tu Domain no debe tener.
- **No hay métodos.** Es estructura plana.
- A veces hay **denormalización** (`costo_calculado` puede guardarse para consultas rápidas, aunque la lógica para calcularlo viva en el Domain).

**Vive solo entre Repository y BD.** El Service nunca debería ver un DAO. Si vos en tu Service estás haciendo algo como `if (turno._id) {...}`, ahí hay una fuga del idioma de la base hacia arriba — es una mala señal.

### Paso 5 — El ResponseDTO (idioma exterior, salida)

Cuando el Service termina de operar y devuelve el resultado, no devuelve el `Turno` crudo (porque tiene métodos, referencias circulares posibles, y campos que no querés exponer). Devuelve un **ResponseDTO**: una versión "para el público".

```js
// server/dtos/turnos/TurnoResponse.js
class TurnoResponse {
  constructor(turno) {
    this.id = turno.id;
    this.medico = {
      nombre: turno.medico.nombre,
      especialidad: turno.medico.especialidades[0]?.nombre,
      matricula: turno.medico.matricula
    };
    this.paciente = {
      nombre: turno.paciente.nombre  // OJO: NO exponemos DNI ni datos sensibles
    };
    this.fechaHora = turno.fechaHora.toISOString();
    this.sede = turno.sede.nombre;
    this.practica = turno.practica.nombre;
    this.estado = turno.estado;
    this.costoFinal = turno.calcularCosto();
    // OJO: NO exponemos historialEstados ni IDs internos
  }
}
```

Notá:

- **Selecciona qué campos exponer.** El historial de estados queda adentro, no se lo damos al cliente final.
- **Aplana referencias.** `medico` es un objeto plano con tres campos, no la entidad `Medico` entera.
- **Sin métodos.** Cuando esto se serialice a JSON, va a salir limpio.
- **Llama a métodos del Domain para calcular campos derivados** (`turno.calcularCosto()`). El cálculo lo hace el Domain, el ResponseDTO solo lo expone.

### Paso 6 — El JSON de respuesta

Cuando el Controller devuelve el `TurnoResponse`, Express lo serializa automáticamente a JSON:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "turno_77",
  "medico": {
    "nombre": "Dr. Pérez",
    "especialidad": "Cardiología",
    "matricula": "MN-12345"
  },
  "paciente": {
    "nombre": "Juan García"
  },
  "fechaHora": "2026-05-20T10:00:00Z",
  "sede": "Sede Palermo",
  "practica": "Consulta General",
  "estado": "RESERVADO",
  "costoFinal": 1500
}
```

Y se cierra el círculo. Idioma exterior de vuelta.

---

## 7. Mappers — los traductores entre idiomas

Los **Mappers** son las funciones (o clases con métodos) que traducen entre los tres idiomas. Hay cuatro traducciones posibles en el flujo:

```
                    ┌──────────────────────────────┐
                    │  RequestDTO  →  Domain       │  (en el Service, al crear)
                    │  Domain      →  ResponseDTO  │  (en el Service o Controller, al devolver)
                    │  Domain      →  DAO          │  (en el Repository, al guardar)
                    │  DAO         →  Domain       │  (en el Repository, al traer)
                    └──────────────────────────────┘
```

### Dónde viven los Mappers

Tres opciones, en orden de complejidad creciente:

**Opción A: métodos privados dentro del Service o del Repository.**

Es lo más simple y lo que probablemente vas a hacer en TP1/TP2. El método `crearTurno` del `TurnoService` arma el `Turno` directamente desde el RequestDTO. El `TurnoRepository` tiene métodos privados `_aDocumento(turno)` y `_aDomain(doc)` que mapean.

```js
class TurnoRepository {
  async guardar(turno) {
    const doc = this._aDocumento(turno);
    const result = await this.collection.insertOne(doc);
    turno.id = result.insertedId.toString();
    return turno;
  }

  _aDocumento(turno) {
    return {
      _id: turno.id ? new ObjectId(turno.id) : new ObjectId(),
      medico_id: turno.medico.id,
      paciente_id: turno.paciente.id,
      fecha_hora: turno.fechaHora,
      // ... resto de campos
    };
  }

  async _aDomain(doc, contexto) {
    const medico = await contexto.medicoRepo.obtenerPorId(doc.medico_id);
    const paciente = await contexto.pacienteRepo.obtenerPorId(doc.paciente_id);
    // ... hidratar el resto
    const turno = new Turno({ /* ... */ });
    turno.id = doc._id.toString();
    turno.estado = doc.estado;
    return turno;
  }
}
```

**Opción B: clase Mapper aparte.**

Si la lógica de mapeo crece y se complica, conviene sacarla a una clase propia. Te queda más limpio el Service/Repo.

```js
// server/mappers/TurnoMapper.js
class TurnoMapper {
  static aDocumento(turno) { /* ... */ }
  static aDomain(doc, contexto) { /* ... */ }
  static aResponse(turno) { /* ... */ }
}
```

Esta es la opción que mostró Valentín al pasar en la clase del sábado, cuando le preguntaron si el mapeo se podía sacar afuera del Service. Respuesta: sí, y es más prolijo.

**Opción C: librerías de mapeo automático.**

En Java existe MapStruct, en Mongoose hay esquemas que mapean parcialmente. **No te recomiendo usar esto en el TP** — es magia adicional sobre magia que ya tenés. Empezá a mano, entendé bien los Mappers, y recién cuando lo tengas claro, valuá si una librería ayuda.

> **Para el parcial:** un Mapper es una función o clase que traduce entre dos formatos. Las cuatro traducciones típicas son: RequestDTO → Domain (al crear), Domain → ResponseDTO (al devolver), Domain → DAO (al guardar), DAO → Domain (al traer). Pueden vivir como métodos del Service/Repo o como clase aparte.

---

## 8. Pero en TP1 esto se ve más simple

Honestidad total: en el TP1 de Sweet Medical, donde no hay base de datos, **muchos de estos roles se colapsan en un único objeto**. La cátedra del martes lo dijo textualmente: *"muchas veces en el ámbito de la facultad, el DTO, el Dominio y el DAO son el mismo objeto."*

¿Por qué se colapsan?

- **No hay DAO** porque no hay base de datos. Guardás en un `Map` en memoria. La entidad `Turno` la metés tal cual al Map.
- **El RequestDTO es opcional.** Podés recibir el `req.body` y pasárselo al Service como un objeto plano, sin instanciar una clase aparte. No es lo más prolijo pero funciona.
- **El ResponseDTO también es opcional.** Podés devolver el `Turno` directamente y que Express lo serialice. Funciona, aunque puede exponer cosas que no querés.

¿Entonces para qué te explico todo esto si en TP1 se colapsa?

**Por dos razones, en este orden:**

1. **Para el parcial.** Te van a preguntar qué es un DTO, qué es un DAO, dónde viven. Necesitás el modelo mental claro aunque no lo uses al 100% en TP1.
2. **Para TP2 con MongoDB.** Ahí los roles se separan inevitablemente y vas a necesitar el modelo mental ya formado. Si llegás a TP2 sin entender DAO, vas a estar haciendo `if (turno._id)` adentro del Service y vas a sufrir mucho.

### Versión simplificada para TP1

Si querés ir lo más mínimo posible en TP1 y sin embargo dejar el camino preparado para TP2, te sugiero:

- **Entidades Domain bien modeladas** (con sus métodos, reglas, validaciones). Esto es lo más importante de TP1 y es lo que la cátedra te va a evaluar.
- **Service con la orquestación** (validar existencia, instanciar, "guardar" en memoria, devolver).
- **Repository en memoria** que solo expone `guardar`, `obtenerPorId`, etc., y guarda la entidad Domain tal cual en un Map.
- **Sin RequestDTO ni ResponseDTO formales.** Pasás `req.body` al Service y devolvés la entidad. (Si querés, podés hacer ResponseDTO básico en los endpoints más sensibles, tipo el de Paciente, para no exponer DNI y datos personales.)

En la entrega 2, agregás Mongo y ahí aparecen DAO y Mappers de verdad.

---

## 9. En TP2 con MongoDB se separan de verdad

Cuando llega Mongo, los tres roles (DTO, Domain, DAO) **no pueden seguir colapsados**. Te explico por qué con un ejemplo de tres problemas concretos que te vas a chocar.

### Problema 1: Mongo agrega su metadata

Mongo te inyecta automáticamente:

- `_id` (ObjectId, formato propio).
- `__v` (versión, si usás Mongoose).
- `createdAt`, `updatedAt` (timestamps automáticos si los configurás).

Si guardás tu `Turno` directamente como documento, tu entidad de Domain termina contaminada con `_id`, `__v` y demás. Cuando el cliente HTTP recibe el JSON, ve esos campos. Cuando el frontend los lee, los puede romper. Y peor: tu entidad Domain ya no es pura, sabe del motor de la base.

**Solución:** el Repository hace el mapeo. Tu `Turno` tiene un campo `id` (string limpio). El DAO tiene `_id` (ObjectId). El Mapper convierte entre ambos.

### Problema 2: las referencias

Tu `Turno` (Domain) tiene `medico: Medico` (referencia a un objeto entero).
Tu DAO tiene `medico_id: "med_42"` (solo el ID).

Cuando guardás, no podés meter el objeto `Medico` entero adentro del documento de Turno (Mongo lo guardaría embebido y no es lo que querés). Cuando traés un Turno, el DAO te trae solo `medico_id` y vos necesitás "hidratarlo" — ir al `MedicoRepository`, traer el objeto `Medico` completo, y armar el `Turno` con la referencia.

Esa hidratación es responsabilidad del Repository (o de un Mapper que llame al Repository).

```js
async _aDomain(doc) {
  // Hidratar referencias
  const medico = await this.medicoRepo.obtenerPorId(doc.medico_id);
  const paciente = await this.pacienteRepo.obtenerPorId(doc.paciente_id);
  // ... etc

  const turno = new Turno({
    medico,
    paciente,
    fechaHora: doc.fecha_hora,
    // ...
  });
  turno.id = doc._id.toString();
  turno.estado = doc.estado;
  return turno;
}
```

### Problema 3: nombres de campos

Convención de Mongo: `snake_case` (`fecha_hora`, `medico_id`).
Convención de tu Domain en JS: `camelCase` (`fechaHora`, `medicoId`).

Si guardás el Domain tal cual, vas a tener `fechaHora` en la base, lo que rompe la convención de Mongo (no es problema técnico pero es mala costumbre). Si tu Domain tiene `fecha_hora`, es feo en JS.

**Solución:** Mapper. Adentro de la base, snake_case. Adentro de tu código, camelCase. El traductor convierte.

### Cómo se ve el TurnoRepository en TP2

```js
// server/repositories/TurnoRepository.js (versión TP2 con Mongo)
class TurnoRepository {
  constructor(db, medicoRepo, pacienteRepo, sedeRepo, practicaRepo, planRepo) {
    this.collection = db.collection("turnos");
    this.medicoRepo = medicoRepo;
    this.pacienteRepo = pacienteRepo;
    this.sedeRepo = sedeRepo;
    this.practicaRepo = practicaRepo;
    this.planRepo = planRepo;
  }

  async guardar(turno) {
    const doc = this._aDocumento(turno);
    if (turno.id) {
      await this.collection.replaceOne({ _id: doc._id }, doc);
    } else {
      const result = await this.collection.insertOne(doc);
      turno.id = result.insertedId.toString();
    }
    return turno;
  }

  async obtenerPorId(id) {
    const doc = await this.collection.findOne({ _id: new ObjectId(id) });
    if (!doc) return null;
    return this._aDomain(doc);
  }

  async obtenerPorMedico(medicoId) {
    const docs = await this.collection.find({ medico_id: medicoId }).toArray();
    return Promise.all(docs.map(doc => this._aDomain(doc)));
  }

  // ─── Mappers privados ───

  _aDocumento(turno) {
    return {
      _id: turno.id ? new ObjectId(turno.id) : new ObjectId(),
      medico_id: turno.medico.id,
      paciente_id: turno.paciente.id,
      fecha_hora: turno.fechaHora,
      sede_id: turno.sede.id,
      practica_id: turno.practica.id,
      plan_id: turno.plan.id,
      estado: turno.estado,
      historial_estados: turno.historialEstados.map(h => ({
        fecha_hora_ingreso: h.fechaHoraIngreso,
        estado_anterior: h.estadoAnterior,
        usuario_id: h.usuario.id,
        motivo: h.motivo
      }))
    };
  }

  async _aDomain(doc) {
    const [medico, paciente, sede, practica, plan] = await Promise.all([
      this.medicoRepo.obtenerPorId(doc.medico_id),
      this.pacienteRepo.obtenerPorId(doc.paciente_id),
      this.sedeRepo.obtenerPorId(doc.sede_id),
      this.practicaRepo.obtenerPorId(doc.practica_id),
      this.planRepo.obtenerPorId(doc.plan_id)
    ]);

    const turno = new Turno({
      medico, paciente, sede, practica, plan,
      fechaHora: doc.fecha_hora
    });
    turno.id = doc._id.toString();
    turno.estado = doc.estado;
    turno.historialEstados = doc.historial_estados.map(h => ({
      fechaHoraIngreso: h.fecha_hora_ingreso,
      estadoAnterior: h.estado_anterior,
      usuario: { id: h.usuario_id },
      motivo: h.motivo
    }));
    return turno;
  }
}
```

Mirá el patrón: el Service no cambia. La entidad `Turno` no cambia. Solo cambia el Repository, que ahora habla con Mongo y tiene Mappers explícitos. Esto es la promesa de la arquitectura por capas: cuando cambia el motor de persistencia, **solo cambia una capa**.

> **Para el parcial:** la separación entre Domain y DAO te da independencia del motor de persistencia. Si mañana cambiás de Mongo a PostgreSQL, tu entidad `Turno` no cambia ni una línea, tu Service tampoco, tu Controller tampoco. Solo reescribís el Repository y los Mappers. Esto se llama **bajo acoplamiento entre capas**.

---

## 10. Modelo anémico vs modelo enriquecido

Concepto que tira DSI al pasar y que vale la pena formalizar porque te da nombre técnico a algo que ya hacés bien.

### Modelo enriquecido (lo que vos hacés en Paradigmas)

Una entidad de Domain con **datos y comportamiento**:

```js
class Turno {
  constructor(...) { /* validaciones */ }
  calcularCosto() { /* regla propia */ }
  cancelar(quien, motivo) { /* regla propia con validación */ }
}
```

La entidad es responsable de sus propias reglas. La idea de "objeto que conoce su trabajo" de Paradigmas.

### Modelo anémico

Una entidad que es **solo datos sin comportamiento**:

```js
class Turno {
  constructor(...) {
    this.id = ...;
    this.medico = ...;
    // solo asignaciones
  }
  // sin métodos
}
```

Y toda la lógica vive en el Service:

```js
class TurnoService {
  calcularCosto(turno, plan) { /* regla acá */ }
  cancelar(turno, quien, motivo) { /* regla acá */ }
}
```

### Cuál es mejor

**Para esta cursada y para el parcial: enriquecido.** Es lo que las tres cátedras te están enseñando, lo que pide la consigna del TP, y lo que vos venís haciendo bien desde Paradigmas. La cátedra de DSI lo dice explícitamente: *"nosotros trabajamos con modelos enriquecidos."*

**En el mercado laboral te vas a chocar con anémicos**, sobre todo en proyectos viejos de Java con frameworks que tradicionalmente generaban "POJOs" anémicos, y en algunos proyectos de Node con ORMs como TypeORM o Sequelize donde es tentador dejar las entidades planas. Cada enfoque tiene defensores. Hay debates eternos sobre cuál es mejor.

**Lo importante para vos ahora:** sabés que existen los dos. Estás aprendiendo enriquecido. Cuando te chocas con anémico en el laburo, vas a saber que es otro enfoque, no algo "mal hecho".

> **Para el parcial:** "modelo enriquecido" es la entidad con datos y comportamiento. "Modelo anémico" es la entidad con solo datos, donde la lógica vive en los Services. La cátedra trabaja con modelo enriquecido.

---

## 11. Java/Spring vs JS/Express — qué cambia, qué no

Te vas a chocar con esto: DSI te muestra todo en Java/Spring (con `@Service`, `@RestController`, `@Repository`, interfaces para todo), mientras que DDS te lo muestra en JS/Express (sin anotaciones, sin interfaces). **Es la misma arquitectura, dos sintaxis distintas.** Te dejo las diferencias prácticas:

### Interfaces explícitas (Java) vs duck typing (JS)

**En Java/Spring (DSI):**

```java
// La interfaz declara el contrato
public interface ProductoService {
  List<ProductoResponse> findAll();
  ProductoResponse findById(Long id);
}

// La implementación cumple el contrato
@Service
public class ProductoServiceImpl implements ProductoService {
  @Override
  public List<ProductoResponse> findAll() { /* ... */ }
}

// El controller depende de la interfaz, no de la implementación
public class ProductoController {
  private final ProductoService service; // ← interfaz, no impl
}
```

**En JS/Express (DDS):**

```js
// No hay interfaces. La clase es la implementación.
class ProductoService {
  obtenerTodos() { /* ... */ }
  obtenerPorId(id) { /* ... */ }
}

// El controller recibe la implementación directamente
class ProductoController {
  constructor(productoService) {
    this.service = productoService;
  }
}
```

**¿Es lo mismo?** Sí, conceptualmente. Las dos opciones logran el mismo objetivo: el Controller no sabe los detalles internos del Service. La diferencia es que Java necesita declarar el contrato explícitamente porque es tipado fuerte; JS puede confiar en duck typing ("si camina como pato y grazna como pato, es un pato"). Mientras el `productoService` que reciba el Controller tenga los métodos esperados, JS no chequea su tipo.

### Inyección de dependencias

**En Java/Spring:** automática por anotaciones. Spring ve `@Service` y crea la instancia. Cuando otro componente declara que necesita esa instancia, Spring se la inyecta sin que escribas código de cableado.

**En JS/Express:** manual por constructor. Vos escribís el cableado en el `app.js` o `server.js`:

```js
// server/app.js
const turnoRepo = new TurnoRepository(db, /* ... */);
const medicoRepo = new MedicoRepository(db);
const turnoService = new TurnoService(turnoRepo, medicoRepo);
const turnoController = new TurnoController(turnoService);
```

Es **el mismo patrón** (Dependency Injection — DI), solo que en Java te lo hace el framework y en Node lo hacés a mano. En proyectos grandes de Node se usan librerías como Awilix o InversifyJS para automatizarlo, pero para tu TP no las necesitás.

### Manejo de errores centralizado

**En Java/Spring:** `@RestControllerAdvice` con `@ExceptionHandler` por tipo de excepción. Spring captura las excepciones que tiren los Services y las convierte en respuestas HTTP con el código de estado correspondiente.

**En JS/Express:** middleware de errores. Una función con firma `(err, req, res, next)` que Express invoca cuando alguien hace `next(err)`. Misma idea: capturás las excepciones y las traducís a HTTP.

```js
// server/middleware/errorHandler.js
function errorHandler(err, req, res, next) {
  if (err instanceof NotFoundError) {
    return res.status(404).json({ error: err.message });
  }
  if (err instanceof ConflictError) {
    return res.status(409).json({ error: err.message });
  }
  if (err instanceof ValidationError) {
    return res.status(400).json({ error: err.message });
  }
  // Default: error 500
  console.error(err);
  return res.status(500).json({ error: "Error interno" });
}
```

En el repo del MegaSuper que viste el sábado, esto está parcialmente armado en `errors/AppError.js` y va a aparecer más completo en clases siguientes. Es exactamente lo mismo que te enseñó Ezequiel en DSI con `@RestControllerAdvice`, en otra sintaxis.

> **Para el parcial:** las anotaciones de Spring (`@Service`, `@RestController`, `@Repository`, `@RestControllerAdvice`) son **azúcar sintáctico** para inyección de dependencias y manejo de errores. La arquitectura subyacente es la misma que en Express. Si te preguntan en un parcial de DSI, hablás en términos de Spring; si te preguntan en DDS, hablás en términos de Express. **El modelo conceptual es el mismo.**

---

## 12. Reglas de oro entre capas

Te resumo las reglas de comunicación entre capas. Estas son las que te van a tomar en el parcial y las que te van a salvar de diseños malos en el TP.

### Regla 1: las capas se comunican hacia abajo

```
Controller  →  Service  →  Repository  →  BD
   │            │
   ▼            ▼
Service       Domain
```

Una capa superior conoce a la capa inmediatamente inferior. Nunca al revés. Un Repository **no llama** a un Service. Un Domain **no llama** a un Repository ni a un Controller.

### Regla 2: Service-to-Service horizontal sí, Service-to-Repository ajeno no

Si el `TurnoService` necesita información de un usuario, le pide al `UsuarioService` (otro Service del mismo nivel). **Nunca** llama directamente al `UsuarioRepository`.

```
✓ CORRECTO:
TurnoService  →  UsuarioService  →  UsuarioRepository

✗ INCORRECTO:
TurnoService  →  UsuarioRepository
```

**Por qué:** si rompés esta regla, el día que `UsuarioService` agregue lógica nueva al obtener un usuario (logging, cache, validaciones extra), tu `TurnoService` se la pierde porque está yendo directo al Repo.

### Regla 3: el Domain no conoce a nadie hacia "afuera"

La entidad `Turno` no sabe que existe HTTP, no sabe que existe MongoDB, no sabe que existe el `TurnoRepository`. Solo sabe sus reglas propias y conoce a otras entidades de Domain (`Medico`, `Paciente`, `Plan`).

### Regla 4: los Controllers no se llaman entre sí

Un `TurnoController` no llama a un `PacienteController`. Si necesita información de paciente, llama al `PacienteService` (o, mejor todavía, todo eso lo orquesta su `TurnoService` y el Controller solo pide al Service que resuelva el caso de uso).

### Regla 5: solo el Service instancia entidades de Domain

`new Turno({...})` aparece **únicamente** dentro del `TurnoService.crearTurno()`. No en el Controller, no en el Repository. La instanciación es parte de la orquestación del caso de uso.

> **Para el parcial:** estas cinco reglas son lo que diferencia un diseño correcto de uno mezclado. Si te muestran un código y tenés que decidir si está bien diseñado, recorré las cinco reglas mentalmente.

---

## 13. Aplicación a Sweet Medical (TP1 / TP2 / TP3+)

Cierre concreto con qué tenés que hacer en cada entrega.

### TP1 — MVP Backend + Configuración del Proyecto

Lo que pide la consigna del TP1:

- Health Check endpoint.
- CRUD de disponibilidad de Médicos.
- CRUD de Turnos (con validación de disponibilidad al crear, baja con anticipación de 1h).
- Sin BD: persistencia mockeada en memoria.
- Al menos 2 tests unitarios.
- Git flow definido.

Lo que aplicás de este archivo:

- **Domain bien modelado.** `Turno`, `Medico`, `DisponibilidadHoraria`, `Sede`, `Practica` con sus reglas (validar fecha, calcular costo si querés adelantarte, validar disponibilidad).
- **Service que orquesta.** `TurnoService.crearTurno()`, `TurnoService.cancelarTurno()`. Llama a los Repos, instancia `Turno`, valida y persiste.
- **Repository en memoria.** Un `Map` y métodos `guardar`, `obtenerPorId`, `obtenerPorMedico`, etc. Guarda la entidad Domain tal cual.
- **Controller que delega al Service.** Recibe `req.body`, llama al Service, devuelve `res.status(N).json(...)`.

Lo que no necesitás todavía:

- DTOs formales (RequestDTO/ResponseDTO como clases). Podés pasar `req.body` como objeto plano y devolver la entidad directamente. Si querés ser más prolijo, hacé los DTOs, pero no es bloqueante.
- DAOs (no hay base).
- Mappers (no hay traducción al motor).
- Manejo formal de roles/permisos (no está en la consigna).

### TP2 — Persistencia con MongoDB

Acá es donde se separa todo. Tu profe ya te avisó que repases DTO/DAO porque lo vas a necesitar. Acá está el plan:

- **Entidades Domain del TP1 quedan igual.** Esto es lo bueno: si las hiciste bien, no las tocás.
- **Repositories cambian completamente.** En vez de `Map`, ahora hablan con Mongo. Aparecen los Mappers `_aDocumento` y `_aDomain`.
- **Aparece el DAO** como estructura del documento de Mongo (snake_case, `_id`, metadata).
- **Conviene formalizar los DTOs.** Como ahora la diferencia entre el JSON del cliente y la estructura interna se hace mayor, vale la pena hacer `CrearTurnoRequest`, `TurnoResponse` como clases.

Te dejo un checklist mental para cuando llegues a TP2:

```
□ ¿Cambié las entidades Domain? → Si tocaste algo, hay algo mal.
□ ¿El Service sabe que existe Mongo? → No debería. Si ve _id o ObjectId, hay fuga.
□ ¿El Repository tiene Mappers? → Sí, _aDocumento y _aDomain.
□ ¿La entidad Turno tiene id (string limpio) o _id? → Tiene id. Solo el DAO tiene _id.
□ ¿El historial_estados del DAO está en snake_case? → Sí.
□ ¿La entidad Domain tiene historialEstados en camelCase? → Sí.
```

### TP3+ — Notificaciones, cobertura, autenticación

Cuando llegues a TP3 y siguientes, vas a sumar:

- **Modelo de Usuarios/Roles/Permisos** (lo que viste en DSI con Ezequiel).
- **Notificaciones** (sistema separado, probablemente otro Service).
- **Coberturas y planes** (lógica de negocio adicional en `Plan`, `Cobertura`, `ObraSocial`).
- **Autenticación** (middleware de Express que valida el token, agrega `req.user`).

Acá es donde los Services empiezan a llamarse entre sí:

- `TurnoService` llama a `UsuarioService` para validar permisos.
- `TurnoService` llama a `NotificacionService` para mandar el aviso al paciente.
- `NotificacionService` puede llamar a `EmailService` o `SmsService` según el medio.

La arquitectura de capas se mantiene: cada cosa nueva entra en su capa correspondiente. No hay que reinventar nada.

---

## 14. Para el parcial

Resumen final con lo más probable de que te tomen. Bloque destacado de cada concepto.

### 14.1 Por qué arquitectura por capas

> Separar responsabilidades en capas (Presentación / Service / Domain / Persistencia) permite: aislar la lógica de negocio del HTTP y de la base de datos, intercambiar implementaciones de una capa sin afectar a las demás (cambiar Mongo por SQL solo afecta al Repository), facilitar el testing (cada capa se testea por separado), y reutilizar código.

### 14.2 Anti-patrón a evitar

> Una clase de Domain (entidad de un actor) no debe tener métodos que representen casos de uso completos (por ejemplo, `Alumno.verCalificaciones()` o `Docente.administrarCalificaciones()`). Esos métodos mezclan permisos de actor con orquestación de caso de uso, y rompen la separación de capas. La entidad correcta es la del **objeto del negocio** (`Calificacion`), y la orquestación va en un Service.

### 14.3 Service vs Domain

> El **Domain** contiene reglas propias de la entidad, resolubles solo con sus atributos. Tiene métodos como `calcularCosto`, `validarFecha`, `cancelar`. El **Service** orquesta el caso de uso completo: valida existencia (consultando Repos), coordina varias entidades, instancia entidades Domain, decide el orden de pasos, persiste. **El Service no tiene reglas propias; las reglas viven en el Domain.**

### 14.4 DTO

> Un **DTO** (Data Transfer Object) es un objeto plano (sin métodos de negocio) que transporta datos entre la capa de Presentación y el mundo exterior. Hay **request-DTOs** (entrantes) y **response-DTOs** (salientes). Su utilidad es desacoplar la API pública de las entidades internas, permitiendo no exponer datos sensibles (por ejemplo, contraseñas o IDs internos) y mantener la estabilidad del contrato externo aunque cambien las entidades internas.

### 14.5 DAO

> Un **DAO** (Data Access Object) representa la estructura del dato en el medio persistente. En MongoDB, es el documento con su `_id`, metadata (`__v`, `created_at`) y campos en `snake_case`. Su utilidad es desacoplar la lógica de negocio del motor de base de datos: el Domain no sabe que existe Mongo, solo el Repository conoce el DAO. Si se cambia de motor, solo cambian Repository y Mappers.

### 14.6 Mappers

> Los **Mappers** son funciones o clases que traducen entre los tres formatos (DTO, Domain, DAO). Las cuatro traducciones típicas: `RequestDTO → Domain` (en el Service al crear), `Domain → ResponseDTO` (al devolver), `Domain → DAO` (en el Repository al guardar), `DAO → Domain` (en el Repository al traer, incluyendo hidratación de referencias). Pueden vivir como métodos privados del Service/Repository o como clases separadas (`TurnoMapper`).

### 14.7 Modelo enriquecido vs anémico

> **Modelo enriquecido:** entidades con datos y comportamiento (la entidad sabe sus reglas). Es lo que trabaja la cátedra. **Modelo anémico:** entidades con solo datos, lógica delegada a Services. Es otro enfoque, común en algunos proyectos de Java o en ORMs de Node.

### 14.8 Reglas de comunicación entre capas

> 1. La comunicación va **hacia abajo** (Controller → Service → Repository) o **lateral** entre Services. 
> 2. **Service-to-Service horizontal sí**; Service llamando a un Repository de otra entidad **no**. 
> 3. El Domain no conoce hacia afuera (no sabe HTTP ni BD). 
> 4. Los Controllers no se llaman entre sí. 
> 5. Las entidades Domain se instancian **solo en Services**.

### 14.9 Comparación con MVC

> No confundir Layered Architecture (capas) con MVC (patrón de interacción). MVC es un patrón de **presentación** (Model-View-Controller), pensado típicamente para UI. Layered Architecture es un modelo de **organización del backend** en capas. Algunos frameworks (Spring MVC) combinan ambas ideas, pero conceptualmente son distintas.

---

## Cierre

Si llegaste hasta acá, tenés ahora un modelo mental único que mapea limpio a las tres cátedras:

- Cuando Facu el martes diga "Capa de Dominio", pensá: "ahí adentro hay Service y Domain, son dos cosas distintas".
- Cuando Valentín el sábado diga "carpeta `domain/`", pensá: "ahí van las entidades de Paradigmas con sus reglas".
- Cuando Ezequiel el miércoles te muestre Spring con `@Service`, pensá: "es la misma capa Service que en Express, con anotaciones en lugar de cableado manual".

Y los tres objetos de transferencia:

- **DTO** → habla con el mundo exterior. Vive entre Controller y Cliente, y entre Controller y Service.
- **Domain** → vive en el corazón del sistema. Tiene métodos. Es lo que diseñaste en Paradigmas.
- **DAO** → habla con la base de datos. Vive entre Repository y BD.

Y los **Mappers** son los traductores entre los tres.

Cuando llegues a TP2 con MongoDB y te encuentres con `_id`, `__v`, `snake_case` y referencias por ID, vas a saber exactamente qué hacer y por qué: no contaminar el Domain, hacer Mappers en el Repository, separar formalmente DTO de Domain.

Y cuando te tomen el parcial, vas a poder responder con seguridad qué es cada cosa y dónde vive.

Cualquier duda que aparezca al releer esto, andá al chat con la pregunta puntual. Este archivo es la base, las dudas finas las pulimos charlando.
