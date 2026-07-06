# Apunte Maestro — Semana 4 Práctica, Parte 1

## Arquitectura por capas: conceptos

> **Semana 4 — Sábado 19/04 — Profe: Valentín (lidera), Fede y Juani (soporte)**
>
> **Sobre esta parte:** Primera de dos partes del apunte de la semana. Acá cubrimos toda la parte conceptual: por qué separar en capas, las cuatro capas (Controller, Service, Repository, Domain), la analogía del café que las hace memorables, las cualidades de diseño que aporta este patrón, y la técnica de paginación. La Parte 2 baja todo eso a código sobre el MegaSuper.

---

## Info operativa

- **Horario sábados:** 9:00 a ~11:30 virtual, todas las comisiones juntas.
- **Profe del sábado:** Valentín. Fede y Juani apoyan en chat y cierre.
- **Comunicación:** Discord para consultas.
- **Material subido al Drive:** grabación + slides + repo del MegaSuper en capas.
- **TP1 — entrega lunes 28/04** (semana siguiente). Se enfoca en modelado de dominio del Sweet Medical + healthcheck. **No requiere arquitectura por capas implementada.** Lo de capas pesa fuerte en el TP2 (entrega 26/05, semana 9).
- **Próxima clase (clase 5):** Valentín anticipó que se ve **error handler como middleware de Express** (el `manejarError` se va a refactorizar) y posiblemente inicio de Mongoose.

---

## 0. Contexto y conexión con semanas previas

En la semana 3 práctica viste Express desde cero: armaste un servidor con todas las rutas del CRUD de productos en un solo `index.js`. Funcionaba, era prolijo, y a esa altura era suficiente. Pero ese estilo tiene un techo: cuando el sistema crece (más recursos, más reglas de negocio, más validaciones, base de datos), un `index.js` se vuelve ingobernable.

Esta semana introduce **el patrón que resuelve ese problema de fondo**: la arquitectura por capas. El cambio no es de tecnología — seguís usando Express, seguís manejando requests y responses igual. Lo que cambia es **dónde vive cada parte del código**: en lugar de un archivo único con todo, varios archivos especializados, cada uno con una responsabilidad clara.

La clase tiene dos mitades. La primera (que cubre esta Parte 1) es **conceptual**: por qué separar, qué significa cada capa, qué cualidades aporta el patrón, y la técnica de paginación que se ve en el medio. La segunda (Parte 2) es **práctica**: el repo del MegaSuper refactorizado en capas, código real, archivo por archivo.

Conexión con materias previas:

- De **Paradigmas de Programación** ya tenés clases, herencia, polimorfismo. La capa Domain es exactamente eso aplicado al backend.
- De **Análisis de Sistemas / Diseño de Sistemas** quizás escuchaste hablar de "modelo en capas" o "arquitectura cliente-servidor". Esta clase aterriza ese concepto en código real.
- De **clase 3 práctica de esta materia** ya manejás Express, middlewares, request/response, status codes. Todo eso sigue vigente; lo que sumamos es organización.

---

## 1. Orquestación de casos de uso 🔴

Antes de meternos con las capas, hay un concepto previo que Valentín abordó al principio porque condiciona toda la arquitectura: **dónde vive la lógica que coordina un caso de uso**.

### 1.1 La confusión típica de OOP

En el paradigma orientado a objetos es común caer en una confusión: **asignar responsabilidades de casos de uso directamente a las entidades del sistema**.

Ejemplo: en un sistema de reservas de alojamiento, alguien que diseña pensaría:

```js
// ❌ Confusión típica
class Huesped {
    nombre;
    email;

    crearReserva(alojamiento, fechas) { ... }      // ← lo coordina la entidad
    buscarAlojamientos(fechas) { ... }             // ← idem
}
```

A primera vista parece razonable: "el huésped reserva, entonces el método de reservar va en el huésped". Pero hay un problema conceptual.

### 1.2 Por qué está mal

Crear una reserva no es un acto **propio** del huésped. Involucra:

- Al alojamiento (¿está disponible en esas fechas?).
- A las fechas (¿son válidas?, ¿están en el futuro?).
- A las políticas de negocio (¿el huésped tiene reservas pendientes?, ¿hay un límite?).
- Posiblemente a un sistema de pagos.
- Posiblemente a notificaciones.

Es un **flujo orquestado** que toca varios actores. Meter ese flujo dentro de `Huesped` carga a la entidad con responsabilidades que no son suyas y la acopla a todo el sistema.

### 1.3 El cambio de foco

> **El foco no debe estar en QUIÉN lo hace, sino en QUÉ se hace y CÓMO se orquesta.**

Esa es la frase clave. La pregunta correcta no es "¿qué clase tiene el método `crearReserva`?", sino "¿qué pasos componen el caso de uso 'crear reserva' y cómo se coordinan?".

### 1.4 La solución correcta

Las entidades exponen su **interfaz** (qué saben hacer ellas mismas) y un **orquestador externo** las coordina:

```js
// ✓ Bien
class Huesped {
    nombre;
    email;
}

class Alojamiento {
    estaDisponibleEntre(rangoFechas) { ... }
    agregarReserva(reserva) { ... }
}

// El orquestador del caso de uso vive afuera
class ReservaService {
    crearReserva(huesped, alojamiento, fechas) {
        if (!alojamiento.estaDisponibleEntre(fechas)) {
            throw new Error("No disponible");
        }
        const reserva = new Reserva(huesped, alojamiento, fechas);
        alojamiento.agregarReserva(reserva);
        return this.repo.guardar(reserva);
    }
}
```

`Huesped` solo sabe lo que es ser huésped. `Alojamiento` sabe sus reglas de disponibilidad. **`ReservaService` orquesta el caso de uso** llamando a las entidades en el orden correcto.

Este patrón se llama **Service** (o "Application Service" / "Use Case") y es el que vamos a usar en una de las capas. Por eso aparece esta discusión antes que la arquitectura por capas: las capas son la formalización física de esta separación de responsabilidades.

> **Para el parcial, si te preguntan:**
> *¿Por qué las entidades no deben orquestar casos de uso?*
> Porque los casos de uso involucran a múltiples entidades y reglas de coordinación que no son propias de ninguna en particular. Asignar la orquestación a una entidad la carga con responsabilidades que no le corresponden y la acopla al resto del sistema. La orquestación vive en una capa separada (Service); las entidades exponen su comportamiento propio.

---

## 2. Arquitectura por capas: concepto general 🔴

### 2.1 Qué es

**Una arquitectura por capas divide un sistema en capas, donde cada capa tiene una responsabilidad única y bien definida.** Las capas se comunican en una jerarquía estricta: las superiores usan servicios de las inferiores, pero **nunca al revés ni saltando niveles**.

### 2.2 La regla de oro

> **Las capas superiores usan servicios de las inferiores, pero NO al revés ni saltando niveles.**

Esto es lo único que tenés que retener para entender la arquitectura por capas. Todas las decisiones de diseño que vienen después son consecuencia de esta regla.

Visualmente:

```
 ┌─────────────┐
 │  Controller │  ← capa más alta
 └──────┬──────┘
        │ usa
        ↓
 ┌─────────────┐
 │   Service   │
 └──────┬──────┘
        │ usa
        ↓
 ┌─────────────┐
 │ Repository  │  ← capa más baja
 └─────────────┘
```

El Controller llama al Service. El Service llama al Repository. El Repository **nunca** llama al Service ni al Controller. Y el Controller **nunca** llama directo al Repository (saltaría al Service).

### 2.3 ¿Qué pasa si se violan estas reglas?

Se rompe el modelo. Si el Repository llama al Controller, hay acoplamiento circular. Si el Controller salta al Repository, asume responsabilidades del Service y se saltea las validaciones de negocio. La arquitectura deja de tener las propiedades que la hacen útil (mantenibilidad, testabilidad, reemplazabilidad).

> **Para el parcial, si te preguntan:**
> *¿Por qué las capas superiores no deben saltar niveles?*
> Porque al saltar niveles se asumen responsabilidades de la capa intermedia (por ejemplo, el Controller que llama al Repository directamente se saltea las validaciones de negocio del Service), se generan acoplamientos cruzados, y se duplica responsabilidad en múltiples puntos del sistema. Eso convierte un diseño limpio en un nudo difícil de mantener.

---

## 3. La analogía del café 🟡

Valentín presentó la arquitectura por capas con una analogía visual: un take-away de café con 4 personajes. Es la mejor entrada al tema porque cada personaje mapea directamente a una capa.

```
                      ┌──────────────────────────┐
                      │  ☕  Take-away de café   │
                      ├──────────────────────────┤
                      │ Cliente ←→ MESERO        │
                      │             ↓ delega     │
                      │           BARISTA        │
                      │             ↓ pide       │
                      │           MOZOS          │
                      │             ↓ traen      │
                      │         INGREDIENTES     │
                      └──────────────────────────┘
```

### El mesero

- Está en el mostrador atendiendo al cliente.
- Toma pedidos, muestra el menú, cobra, entrega el café al final.
- **No prepara café.** Si no sabe hacer un capuccino, no improvisa: le avisa al barista.
- Si el cliente pide algo raro ("¿tenés crema de almendras?"), no va al almacén — le pregunta al barista.

### El barista

- Está detrás de la máquina.
- Sabe **cómo se hace** cada bebida: el orden, los tiempos, las cantidades.
- No habla con el cliente. Habla con el mesero (recibe pedidos) y con los mozos (pide ingredientes).
- Si le falta leche, **no va él al almacén** — manda a un mozo.

### Los mozos

- Van y vuelven al almacén.
- **No deciden qué traer.** Traen lo que el barista pide.
- No saben qué se hace con cada ingrediente — solo los traen.

### Los ingredientes

- Granos, leche, azúcar, jarabes.
- Cada uno tiene **su propia naturaleza y reglas**: los granos se muelen, la leche se calienta, el azúcar se disuelve.
- No se mezclan caprichosamente — hay reglas sobre qué se puede hacer con cada uno.

### El mapeo a las 4 capas

| Personaje | Capa | Una frase |
|---|---|---|
| Mesero | **Controller** | Habla con el cliente, traduce, delega. |
| Barista | **Service** | Coordina los pasos del pedido. |
| Mozos | **Repository** | Traen y llevan al almacén. |
| Ingredientes | **Domain** | Las entidades del negocio con sus reglas propias. |

### El detalle clave

**El mesero no entra al almacén.** Si el cliente pregunta "¿tenés esto?", el mesero le pregunta al barista, el barista al mozo, el mozo va, vuelve, y la respuesta sube por la cadena. **El mesero se comunica solo con el barista.**

Análogamente: el **Controller no habla con el Repository**. Habla con el Service. El Service habla con el Repository. Esa es la cadena. Si el Controller se atajara y hablara directo con el Repository, se rompería el modelo — estaría asumiendo responsabilidades del barista.

---

## 4. Las cuatro capas en detalle 🔴

Ahora con los nombres técnicos. Cada capa: nombre, responsabilidad, qué NO hace.

### 4.1 Controller (Capa de Controladores)

**Posición en el sistema:** la más alta. Es la frontera entre el mundo HTTP y el sistema. Es el único archivo que sabe que existe algo llamado "request" y "response".

**Qué hace:**

- Expone los endpoints HTTP.
- Lee `req.body`, `req.params`, `req.query`.
- Hace **validaciones superficiales** (tipos básicos, campos faltantes).
- Traduce los inputs al lenguaje del dominio (parsea ids a números, query params a objetos de configuración).
- Delega al Service llamando al método correspondiente.
- Arma la response con `res.status().json()`.
- **Maneja excepciones y códigos HTTP**: si una capa inferior tira un error, el Controller lo traduce a un código HTTP apropiado.

**Qué NO hace:**

- Lógica de negocio.
- Acceso a datos.
- Reglas propias de las entidades.
- Decisiones sobre qué hacer con los productos.

**Frase del profe:** *"un buen controlador es delegador y explícito"*. Casi todo lo que hace es pasar la pelota al Service. Cada paso se ve, no hay magia escondida.

### 4.2 Service (Capa de Services)

**Posición en el sistema:** entre el Controller (arriba) y el Repository + Domain (abajo).

**Qué hace:**

- **Orquesta la ejecución de cada caso de uso** (crear producto, listar con filtros, actualizar, eliminar).
- Llama al Domain para instanciar entidades.
- Llama al Repository para persistir o leer datos.
- Valida **reglas de negocio** (nombre no duplicado, coherencia entre filtros, etc.).
- Lanza errores semánticos cuando algo no cumple las reglas.

**Qué NO hace:**

- No habla con Express (no sabe qué es `req`, `res`).
- No accede a los datos directamente (no hace SQL, no toca arrays).
- No tiene reglas propias de cada entidad — esas viven en el Domain.

**Frase del profe:** *"el Service separa el cómo se hace algo (dominio) del cuándo y en qué orden se hace (servicio)"*. Las reglas del flujo viven en el Service; las reglas de cada entidad viven en el Domain.

### 4.3 Repository (Capa de Repositorios)

**Posición en el sistema:** la más baja en la cadena de operación. Es la única capa que sabe cómo están almacenados los datos.

**Qué hace:**

- Encapsula el acceso al **medio persistente**: memoria, archivos, bases de datos relacionales, NoSQL — lo que sea.
- Provee operaciones tipo CRUD sobre el almacenamiento: agregar, modificar, eliminar, buscar, buscar por id, listar todos.
- Asigna identificadores a los nuevos registros.
- Implementa paginación y filtros a nivel de almacenamiento.
- Traduce las entidades del dominio a un formato persistible y viceversa (en una DB real, esto es serializar/deserializar).

**Qué NO hace:**

- No valida reglas de negocio (eso es del Service y del Domain).
- No transforma los datos para la response.
- No sabe quién lo llama ni por qué.

**Beneficio clave:** si mañana migrás de "lista en memoria" a MongoDB con Mongoose, **solo cambia este archivo**. Los demás siguen igual.

### 4.4 Domain (Capa de Dominio)

**Posición en el sistema:** el corazón. Independiente de toda la infraestructura.

**Qué hace:**

- Define las **entidades del negocio** como clases con propiedades y métodos.
- Cada entidad **se auto-valida** en el constructor: si los datos no cumplen las reglas, el objeto no se crea (se tira error).
- Contiene la **lógica pura** de cada entidad: por ejemplo, `producto.precioFinal()` calcula el total aplicando descuentos.

**Qué NO hace:**

- No sabe de HTTP, Express, JSON, bases de datos.
- No sabe cómo se guarda ni cómo se busca.
- No conoce a las otras capas (es totalmente reutilizable).

**Frase del profe:** *"esta es la capa que vienen trabajando desde Paradigmas"*. Es el modelo orientado a objetos puro, sin contaminar con infraestructura.

**Tres principios que cumplen las entidades del Domain:**

1. **Separación clara de responsabilidades** entre clases.
2. **Autocontenidas y validadas** — toda la información necesaria adentro, sin depender de nada externo.
3. **Sin actores externos mezclados** — no se mezclan permisos, interfaces o quién llama desde afuera.

---

## 5. ¿Hay un solo Controller, un solo Service, un solo Repository? 🟡

**No.** Esa fue una pregunta explícita en clase y la respuesta es directa.

Cada **caso de uso** del sistema da lugar a las entidades que necesite, y cada entidad relevante (cada "recurso" en términos REST) tiene su propio:

- Router de recurso
- Controller
- Service
- Repository
- Entidades del Domain

En un sistema con productos, usuarios y pedidos, tenés:

```
ProductoController → ProductoService → ProductoRepository → Producto
UsuarioController  → UsuarioService  → UsuarioRepository  → Usuario
PedidoController   → PedidoService   → PedidoRepository   → Pedido
```

Cada una de esas tres "columnas" es independiente, con sus propias reglas, su propio archivo. Comparten la **estructura** del patrón, pero tienen lógica distinta.

Cuando un caso de uso involucra a varias entidades (por ejemplo, crear un pedido implica chequear stock de productos), un Service puede usar a otro Service. Pero cada entidad de negocio tiene su propio "set de capas".

---

## 6. Cualidades del diseño que aporta esta arquitectura 🔴

Esta sección es de las más importantes para el parcial. Valentín la dejó para el cierre y la enmarcó como "qué cualidades de diseño nos da separar en capas".

### 6.1 Bajo acoplamiento

**Acoplamiento** es cuánto depende una parte del código de otra. Si tocás A y se rompe B, están acoplados. Cuanto más acoplamiento, más frágil el sistema.

En capas bien separadas, **cada capa depende solo de la que tiene justo abajo**. El Controller depende del Service; el Service del Repository y del Domain; el Repository solo del Domain. No hay dependencias cruzadas raras. Eso es **bajo acoplamiento**.

### 6.2 Alta cohesión

**Cohesión** es qué tan relacionadas están las cosas que viven juntas en un mismo módulo. Si abrís el Service de productos y todo lo que ves se trata de productos, eso es **alta cohesión**.

Si abrieras el Service y vieras código que valida productos, manda emails, parsea XML y calcula impuestos — eso sería baja cohesión. Un Frankenstein.

### 6.3 Simplicidad (KISS / YAGNI / DRY)

Tres principios que la arquitectura por capas favorece naturalmente:

- **KISS (Keep It Simple, Stupid):** mantenelo simple. Cada capa hace una cosa. No hay clases con 30 métodos que hacen de todo.
- **YAGNI (You Aren't Gonna Need It):** no agregues funcionalidad por las dudas. Si no lo necesitás ahora, no lo escribas.
- **DRY (Don't Repeat Yourself):** no repitas. Si una validación ya está en el Domain, no la dupliques en el Controller.

Las capas con responsabilidades claras evitan la duplicación porque cada cosa tiene su lugar único.

### 6.4 Robustez

**Robustez** es la capacidad del sistema de comportarse bien ante condiciones adversas o uso incorrecto.

Las entidades del Domain se auto-validan en el constructor → no pueden existir en estado inválido. El Service valida reglas de negocio antes de instanciar → fail-fast. El Repository protege la integridad del almacenamiento. Cada capa tiene su línea de defensa, y juntas forman **defensa en profundidad**.

### 6.5 Flexibilidad

Esta es la cualidad más vendida en sistemas reales. Tres facetas:

- **Cambiar la base de datos sin tocar el negocio.** ¿Pasás de memoria a Mongo? Cambia solo el Repository.
- **Cambiar el framework sin tocar el negocio.** ¿Reemplazás Express por Fastify? Cambian Controller y configuración. Service, Repository y Domain quedan iguales.
- **Modificar y agregar características con poco impacto.** Una nueva validación va al Service; un nuevo descuento va al Domain; un nuevo endpoint va al Controller. Sin tocar lo demás.

> **Para el parcial, si te preguntan:**
> *¿Qué cualidades aporta la arquitectura por capas?*
> Bajo acoplamiento (cada capa depende solo de la inferior inmediata), alta cohesión (cada capa tiene un propósito único), simplicidad (responsabilidades claras evitan duplicación y sobre-ingeniería siguiendo KISS/YAGNI/DRY), robustez (las entidades se auto-validan, las capas tienen defensa en profundidad), y flexibilidad (se puede cambiar la base de datos, el framework o agregar características con impacto local).

---

## 7. Paginación 🟡

Tema que Valentín introdujo en la segunda mitad de la clase. No tiene relación directa con la arquitectura por capas, pero se vio el mismo día porque es una técnica que se aplica al implementar la capa Repository.

### 7.1 El problema

Imaginate una API con miles o millones de registros. Si el endpoint `GET /productos` devuelve **todos**, hay varios problemas:

- **Lentitud:** la consulta a la base de datos tarda mucho.
- **Ancho de banda:** mover megabytes de datos por request es caro.
- **Renderizado:** el cliente no puede mostrar miles de elementos a la vez.
- **Mala experiencia:** nadie quiere esperar 10 segundos para ver una lista.

### 7.2 La solución: paginación

**La paginación divide una gran cantidad de datos en porciones limitadas (páginas), que se piden de a una.** El cliente le dice al servidor qué página quiere y cuántos elementos por página, y el servidor responde con esa porción más metadata.

Beneficios:

- Mejor rendimiento (menos datos por request).
- Menor consumo de red.
- Navegación más cómoda para el usuario (botones "anterior/siguiente").
- Carga progresiva.

### 7.3 Estructura del request

El cliente pasa dos query params:

```
GET /productos?page=2&limit=10
```

- `page`: qué página quiere (la 1, la 2, etc.). **Las páginas arrancan en 1**, no en 0 — es una decisión de UX, más natural para humanos.
- `limit`: cuántos elementos por página.

### 7.4 Cálculo en el servidor

La fórmula canónica:

```js
const offset = (page - 1) * limit;
const paginados = lista.slice(offset, offset + limit);
```

**El offset** es cuántos elementos se "saltan" antes de empezar a tomar la página actual. Para página 1 con limit 10: offset 0, tomás los primeros 10. Para página 2: offset 10, tomás del 11 al 20. Para página 3: offset 20, etc.

```
Página 2, limit 10:
  
  [Producto 0]  ┐
  [Producto 1]  │
  [Producto 2]  │  offset = 10 (los saltamos)
  [Producto 3]  │
  ...           │
  [Producto 9]  ┘
  ─────────────────
  [Producto 10] ┐
  [Producto 11] │
  [Producto 12] │  limit = 10 (los devolvemos)
  ...           │
  [Producto 19] ┘
  ─────────────────
  [Producto 20]    (no llegan a esta página)
  ...
```

### 7.5 Estructura de la response

La response no es solo la lista paginada. Incluye **metadata** para que el cliente sepa cómo navegar:

```json
{
  "page": 2,
  "per_page": 10,
  "total": 50,
  "total_pages": 5,
  "data": [
    { "id": 11, "nombre": "El Duende cabaña" }
  ]
}
```

- `page`: la página actual.
- `per_page` (o `limit`): cuántos elementos hay por página.
- `total`: cuántos elementos hay en total (si hubiera filtros, después de filtrar).
- `total_pages`: cuántas páginas hay en total. Se calcula como `Math.ceil(total / per_page)`.
- `data`: la porción correspondiente a esta página.

Con esos campos el cliente puede armar botones de paginación, mostrar "página 2 de 5", saber si hay más páginas, etc.

### 7.6 ¿En qué capa se implementa?

En el **Repository**. Esto puede sorprender — uno pensaría que es un detalle del Service — pero hay una razón importante: **en bases de datos reales, la paginación se delega al motor de la DB**.

Con Mongoose: `.skip(offset).limit(n)`.
Con SQL: `LIMIT n OFFSET m`.

El motor de la DB hace la paginación de forma eficiente con índices, sin traer todos los datos a memoria. Si pusieras la paginación en el Service, no podrías aprovechar eso: el Service tendría que pedir todo al Repository y después paginar en memoria, lo que con un millón de registros sería desastroso.

Implementándola en el Repository, la **interfaz pública del Service queda estable**. Cuando migres de memoria a Mongoose, solo cambia la implementación interna del Repository; el Service llama igual.

> **Para el parcial, si te preguntan:**
> *¿Por qué la paginación se implementa en el Repository y no en el Service?*
> Porque la paginación es una operación de acceso a datos. En bases de datos reales (Mongoose, SQL) se delega al motor para evitar traer todos los registros a memoria. Implementándola en el Repository, la interfaz del Service queda estable: al migrar de memoria a una DB, solo cambia la implementación interna del Repository sin afectar al Service ni a las capas superiores.

---

## 8. Resumen visual: la arquitectura completa

Imagen mental de toda la clase condensada en un diagrama:

```
                    ┌─────────────────────────────┐
                    │          CLIENTE            │
                    └──────────────┬──────────────┘
                                   │ HTTP
                                   ↓
        ┌──────────────────────────────────────────────────┐
        │       EXPRESS (server.js + app.js + routers)     │
        │   - Recibe la request                            │
        │   - Aplica middleware (json, cors)               │
        │   - Enruta al controller correspondiente         │
        └──────────────────────┬───────────────────────────┘
                               ↓
        ┌──────────────────────────────────────────────────┐
        │                  CONTROLLER                      │
        │   - Parsea req.body, req.params, req.query       │
        │   - Validaciones superficiales (forma, tipos)    │
        │   - Llama al Service                             │
        │   - Mapea errores a códigos HTTP                 │
        └──────────────────────┬───────────────────────────┘
                               ↓
        ┌──────────────────────────────────────────────────┐
        │                   SERVICE                        │
        │   - Orquesta el caso de uso                      │
        │   - Valida reglas de negocio                     │
        │   - Llama al Repository y al Domain              │
        │   - Tira errores semánticos si algo falla        │
        └────────┬───────────────────────┬─────────────────┘
                 ↓                       ↓
    ┌───────────────────────┐   ┌──────────────────────────┐
    │     REPOSITORY        │   │         DOMAIN           │
    │   - Encapsula el      │   │   - Entidades con sus    │
    │     almacenamiento    │   │     reglas propias       │
    │   - Asigna ids        │   │   - Auto-validación      │
    │   - Pagina y filtra   │   │   - Lógica pura          │
    └───────────────────────┘   └──────────────────────────┘
```

**Direcciones de dependencia (todas hacia abajo):**

- Controller depende del Service.
- Service depende del Repository y del Domain.
- Repository depende del Domain (para validar instancias).
- Domain no depende de nadie (excepto del sistema de errores, que es transversal).

**Ninguna flecha va hacia arriba.** Esa es la arquitectura por capas.

---

## 9. Conexión con el TP

- **TP1 (entrega lunes 28/04):** modelado del dominio del Sweet Medical + endpoint healthcheck. **No requiere arquitectura por capas implementada.** Con lo que ya sabés de Express (clase 3) alcanza para el healthcheck. La parte fuerte es el modelado de las entidades.
- **TP2 (entrega 26/05, semana 9):** acá entra **toda la arquitectura por capas**. Vas a tener que implementar Sweet Medical con Controller, Service, Repository y Domain de cada entidad. Tenés ~5 semanas de margen desde esta clase.

Mi recomendación: **dominá los conceptos ahora**, mientras están frescos. La implementación efectiva la vas a hacer cuando llegue el TP2, pero el criterio para no improvisar tenés que tenerlo listo antes.

---

## Checkpoint Parte 1

Antes de pasar a la Parte 2, verificá que podés responder estas preguntas:

1. ¿Qué significa que las entidades no deben orquestar casos de uso? Dá un ejemplo donde se viole esa regla y cómo se corrige.
2. ¿Cuál es la regla de oro de la arquitectura por capas?
3. Mencioná las 4 capas y la responsabilidad de cada una en una frase.
4. ¿Qué personaje de la analogía del café corresponde a cada capa? ¿Por qué el mesero no entra al almacén?
5. ¿Por qué hay un Controller, un Service y un Repository por cada recurso, en lugar de uno solo?
6. ¿Qué es el bajo acoplamiento y la alta cohesión? ¿Cómo los logra esta arquitectura?
7. ¿Qué cualidades de diseño aporta separar en capas? Mencioná al menos cuatro.
8. ¿Qué problema resuelve la paginación? ¿Cuál es la fórmula del offset?
9. ¿En qué capa se implementa la paginación y por qué?
10. Si migrás de memoria a MongoDB, ¿qué capas cambian y cuáles no?

> Las respuestas en formato examen están en `complemento-recorrido-capas-semana4-practica.md` (Parte B). Las aclaraciones extendidas sobre temas que pueden generar duda están en la Parte A del mismo complemento.

---

**FIN DEL APUNTE MAESTRO — SEMANA 4 PRÁCTICA, PARTE 1**
