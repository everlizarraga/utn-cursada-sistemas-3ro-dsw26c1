# Apunte Maestro — Semana 7 Práctica (Sábado 16/05/2026) — Parte 1

## Fundamentos: Persistencia, MongoDB, Mongoose y los Esquemas

---

### Sobre este documento

**Qué cubre esta Parte 1:**
- El problema de la persistencia y por qué necesitamos una base de datos.
- La transición mental de SQL a NoSQL (porque ya viste algo de SQL en Gestión de Datos).
- Qué es MongoDB y cómo se piensa el modelo documental.
- ObjectId, documentos embebidos vs referencias.
- Levantar Mongo localmente con Docker.
- Qué es un ODM (Mongoose) y por qué lo usamos.
- Conexión desde Node.js.
- El Schema de Mongoose: estructura y validaciones.
- La línea más importante del día: `loadClass`.
- El Modelo de Mongoose y cómo lo usa el Repository.

**Qué cubren las otras partes:**
- Parte 2 → CRUD completo desde el Repository, soft delete, paginación, errores tipados.
- Parte 3 → Referencias entre colecciones, populate, lógica de dominio sobre objetos cargados, agregaciones.

**De dónde venís:** Hasta acá la persistencia era un array en memoria adentro del Repository (lo que hiciste en el TP1 — POC del 28/04). Cada vez que reiniciabas Node, perdías todo. Hoy le sumamos al sistema una base de datos real para que los datos sobrevivan al reinicio.

---

### Info operativa de la clase

- **Profe del día:** Santiago Pérez. No fue Valentín — se intercambiaron porque Santi normalmente da los lunes. Es el mismo equipo de cátedra.
- **Duración:** ~2h 25min.
- **Cambio del calendario:** según la planificación original, esta clase iba en la semana 6. La corrieron: semana 6 quedó de Testing, semana 7 quedó de Persistencia/ODM. El resto del cronograma se mantiene.
- **Repo de la clase:** `practica-persistencia-odm` (lo trabaja con un caso de Alojamientos y Reservas — pensalo como un mini-Airbnb).
- **Para el TP2 (martes 26/05, en ~13 días):** todo lo de esta clase es lo que vas a necesitar para hacer la persistencia de Sweet Medical con MongoDB. Esto NO es teoría desconectada — es la base operativa del próximo entregable.

---

## Panorama general — el stack completo de hoy 🔴

Antes de meternos en detalles, este es el sistema completo al que vamos a llegar (desde el cliente HTTP hasta los bytes en disco):

```
        ┌─────────────────────────────┐
        │ Cliente HTTP (Postman)      │
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │ Controller (Express)         │   ← recibe req, devuelve res
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │ Service                      │   ← lógica de negocio, validaciones, DTOs
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │ Repository                   │   ← habla con la DB
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │ Modelo Mongoose              │   ← provee métodos de DB (find, save, etc.)
        │   ↑                          │
        │   │ vinculados por           │
        │   ▼                          │
        │ Schema Mongoose              │   ← define estructura, validaciones
        │   ↑                          │
        │   │ loadClass()              │
        │   ▼                          │
        │ Clase de Dominio (JS puro)   │   ← métodos de negocio
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │ MongoDB (corriendo en Docker)│
        └─────────────────────────────┘
```

Las capas Controller → Service → Repository ya las venís manejando desde semana 4. **Lo nuevo de hoy es todo lo que está abajo del Repository.** Eso es lo que vamos a desarmar pieza por pieza.

---

## 1. Persistencia — el problema concreto 🟡

**Persistencia** = los datos del sistema sobreviven a un reinicio. No es un concepto abstracto: es la diferencia entre "perdés todo si se cae el server" y "los datos siguen ahí".

Hasta ahora en la cursada los repositorios guardaban en arrays JS adentro de la clase. Eso es **persistencia en memoria** — útil para POCs, inservible para producción.

### Las estrategias posibles

| Dónde se guarda | Sobrevive a reinicio | Casos típicos |
|---|---|---|
| Memoria (arrays/objetos JS) | No | POC, tests, caché temporal |
| Archivos (JSON, CSV, logs) | Sí | Configs, logs, intercambio entre sistemas |
| Base de datos | Sí | La opción real para apps |

Las bases de datos se dividen en tres familias principales:

- **Relacionales (SQL):** datos en tablas con esquemas rígidos. Ejemplos: MySQL, PostgreSQL, SQL Server (el que viste en Gestión de Datos).
- **No relacionales (NoSQL):** flexibles, optimizadas para escala y/o estructuras no tabulares. Ejemplos: MongoDB, Redis, Cassandra, Neo4j.
- **Orientadas a objetos:** guardan objetos tal cual, con herencia y todo. Poco usadas. Ejemplos: db4o, ObjectDB.

Hoy nos metemos con la rama NoSQL, específicamente con la sub-familia **documental**.

---

## 2. SQL vs NoSQL — del modelo mental relacional al documental 🔴

Esta es la sección más importante de hoy si venís con cabeza de SQL (como vos, que viste SQL Server hace 2-3 años). El salto conceptual es grande. Vamos lado a lado.

### Comparación directa

| Concepto SQL (lo que ya viste) | Equivalente NoSQL Documental (Mongo) |
|---|---|
| **Tabla** (ej: `usuarios`) | **Colección** (ej: `usuarios`) |
| **Fila / registro** | **Documento** (un JSON) |
| **Columna tipada estricta** | **Campo** (puede variar entre documentos) |
| **Esquema rígido** (`CREATE TABLE ...`) | **Schema-less por default** (Mongoose le agrega estructura por arriba) |
| **Foreign Key + integridad referencial nativa** | **Referencia (`ref`)** — la integridad la hacés vos en código |
| **JOIN nativo** (`SELECT ... FROM a JOIN b`) | **`populate`** (para mostrar) / **`aggregate` con `$lookup`** (para consultas complejas) |
| **Transacciones ACID por default** | Existen, pero requieren *replica set* (no vienen activas) |
| **Escalamiento vertical** (más CPU/RAM al server) | **Escalamiento horizontal** (sharding: dividir en nodos) |
| Ideal para datos muy estructurados y relaciones complejas | Ideal para datos semi-estructurados, grandes volúmenes, evolución rápida del modelo |

### Cómo cambia tu manera de pensar el modelo

En SQL pensás "¿qué tablas necesito y cómo se relacionan con FK?". En Mongo pensás "¿qué documentos voy a consultar juntos? ¿conviene meterlos en uno solo o separados?".

Veamos un ejemplo concreto. Una persona con su dirección:

**SQL:** dos tablas — `personas` y `direcciones`, con una FK de `direccion_id` en `personas`. Para verlos juntos: `JOIN`.

**Mongo:** dos opciones — embeber la dirección adentro de la persona (un solo documento), o tenerlas separadas y referenciar por ObjectId. Decisión depende de cómo se usan (más en sección 4).

### Tipos de NoSQL — para saber dónde estamos parados

| Tipo | Característica | Ejemplos | Casos típicos |
|---|---|---|---|
| **Documental** | JSON anidable, schema-less | MongoDB, CouchDB | Lo más usado para apps web modernas |
| **Clave-valor** | Mapa simple, super rápido | Redis, DynamoDB | Cachés, sesiones |
| **Columnar** | Optimizado para lectura masiva | Cassandra, HBase | Análisis de datos, big data |
| **Grafos** | Nodos y conexiones | Neo4j, ArangoDB | Redes sociales, recomendaciones |

> **Para el parcial, si te preguntan:**
>
> *¿Qué es una base NoSQL y qué tipos hay?*
>
> Las bases NoSQL son bases que no siguen estrictamente el modelo relacional. Priorizan escalabilidad, flexibilidad y velocidad sobre la consistencia rígida. Los tipos principales son: documentales (almacenan documentos JSON, ej. MongoDB), clave-valor (mapas simples y rápidos, ej. Redis), columnares (optimizados para lecturas masivas, ej. Cassandra) y orientadas a grafos (modelan conexiones, ej. Neo4j).

---

## 3. MongoDB — terminología y estructura 🔴

MongoDB es la base documental más popular. Sus tres conceptos clave:

```
Base de datos
    └── Colección 1 (ej: "alojamientos")
    │      ├── Documento 1
    │      ├── Documento 2
    │      └── Documento 3
    │
    └── Colección 2 (ej: "reservas")
           ├── Documento 1
           └── Documento 2
```

- **Base de datos:** conjunto de colecciones.
- **Colección:** similar a una tabla, pero sin esquema fijo.
- **Documento:** similar a una fila, pero con estructura tipo JSON (técnicamente **BSON** — Binary JSON, una versión binaria del JSON con tipos más ricos).

### Cómo se ve un documento

```json
{
  "_id": "ObjectId('68fe...e514')",
  "nombre": "Juan",
  "edad": 25,
  "hobbies": ["fútbol", "lectura"],
  "direccion": {
    "calle": "Paunero",
    "numero": 123
  }
}
```

Tres cosas para notar:
1. Cada documento tiene un campo `_id` con un valor `ObjectId` (ya lo explicamos abajo).
2. Los campos pueden ser strings, números, arrays, e incluso **otros documentos anidados** (`direccion` es un sub-documento).
3. No hay un esquema obligatorio: otro documento de la misma colección podría tener campos distintos sin que la base se queje. Mongoose es quien le agrega disciplina a esto.

### Características clave de los documentos

- **Flexibles** — sin esquema rígido. Dos documentos de la misma colección pueden tener campos distintos.
- **Anidados** — pueden contener sub-documentos y arrays como valores.
- **Autoidentificados** — siempre tienen `_id` único.
- **Autónomos** — contienen toda la información de una entidad. No requieren JOINs para "completarse" (a diferencia de SQL).

### El ObjectId 🔴

Es el identificador único de cada documento.

```
ObjectId("68fe3239f82a81ec1592581b")
```

- **Mongo lo crea automáticamente** si no se lo das.
- Tipo de dato: `ObjectId` (es un tipo especial de BSON, no un string).
- **12 bytes** distribuidos así:
  - 4 bytes: timestamp (fecha de creación)
  - 5 bytes: identificador del host (servidor)
  - 3 bytes: contador aleatorio

¿Por qué importa la estructura? Porque el timestamp adentro del `_id` significa que los IDs son **aproximadamente cronológicos** — si ordenás por `_id`, salen casi en orden de creación. Cumple una función similar a un UUID, pero no es lo mismo.

**Para nosotros, en la mayoría de los casos, el ObjectId lo vamos a tratar como un string** (ej: `"68fe3239f82a81ec1592581b"`). Mongoose se encarga de las conversiones internas.

> **Para el parcial, si te preguntan:**
>
> *¿Qué es un ObjectId en MongoDB?*
>
> Es el identificador único que MongoDB le asigna automáticamente a cada documento en el campo `_id`. Es un valor de 12 bytes de tipo BSON compuesto por: 4 bytes de timestamp (fecha de creación), 5 bytes que identifican el host, y 3 bytes de contador. Cumple una función similar a un UUID, pero su estructura permite ordenar documentos cronológicamente por su `_id`.

---

## 4. Embebidos vs Referencias — la decisión central del modelado 🔴

Cuando dos entidades se relacionan en Mongo, hay **dos formas de modelarlo**. Esta es la decisión más importante al diseñar una base documental.

### Opción 1: Documentos embebidos

Meter un documento adentro de otro como un campo.

```json
// La persona "contiene" su dirección
{
  "_id": 1,
  "nombre": "Lucía",
  "direccion": {
    "calle": "Paunero",
    "numero": 123
  }
}
```

**Cuándo conviene:**
- Relación **uno-a-pocos** (one-to-few).
- Los datos **se consultan siempre juntos**.
- La entidad contenida **no tiene sentido propio** — su ciclo de vida está atado al contenedor. (¿Tiene sentido una dirección sin persona dueña? Probablemente no.)
- El tamaño no crece mucho con el tiempo.
- Las consultas son **más simples** (todo lo necesario está en un solo documento).

### Opción 2: Referencias

Guardar solo el `ObjectId` del otro documento, que vive en su propia colección.

```json
// La persona "apunta" a su dirección
{
  "_id": 1,
  "nombre": "Lucía",
  "direccion_id": "ObjectId('X')"
}

// La dirección vive separada en su propia colección
{
  "_id": "ObjectId('X')",
  "calle": "Paunero",
  "numero": 123
}
```

**Cuándo conviene:**
- Relación **muchos-a-muchos** o **uno-a-muchos grandes**.
- Las entidades tienen **sentido propio** y ciclos de vida independientes.
- Las consultas se hacen **por separado** habitualmente.
- Querés mantener **independencia** entre las colecciones.
- Necesitás más **flexibilidad** (cambiar una sin tocar la otra).

### Comparación directa

| Embebido | Referencia |
|---|---|
| Datos juntos en un mismo documento | Datos separados en colecciones distintas |
| Relación "cercana" (ciclo de vida atado) | Entidades con vida propia |
| Consultas simples | Consultas más flexibles, posible necesidad de "popular" para juntar |
| Riesgo: documentos enormes con datos repetidos | Riesgo: integridad referencial es tu problema |

### En nuestro ejemplo del repo

Tenemos `Alojamiento` y `Reserva`:
- Un alojamiento existe por su cuenta (un hotel, un departamento). No "es de" una reserva.
- Una reserva existe por su cuenta y se refiere a un alojamiento.
- Las consultas las hacemos generalmente por separado (lista de alojamientos, reservas de un huésped).

**Decisión: referencia.** La reserva guarda solo el `ObjectId` del alojamiento al que apunta. Esto lo vamos a implementar en la Parte 3.

> **Para el parcial, si te preguntan:**
>
> *¿Cuándo conviene embeber un documento dentro de otro y cuándo conviene usar referencia?*
>
> Conviene embeber cuando la relación es uno-a-pocos, los datos se consultan siempre juntos, la entidad contenida no tiene sentido de existencia propio y el tamaño no crece mucho. Conviene usar referencia cuando la relación es muchos-a-muchos o uno-a-muchos grandes, las entidades tienen sentido propio con ciclos de vida independientes, las consultas se hacen por separado, o se busca flexibilidad para modificar las entidades de forma autónoma.

---

## 5. Levantando MongoDB localmente — Docker 🟡

Para trabajar con Mongo necesitás que esté corriendo en algún lado. La forma más cómoda es con Docker (te evita instalar Mongo nativo en tu máquina).

### Comando para arrancar Mongo en Docker

```bash
docker run -d \
  --name practica-persistencia-dds \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=root \
  -e MONGO_INITDB_ROOT_PASSWORD=secret \
  mongo:6
```

Qué hace cada flag:

| Flag | Qué hace |
|---|---|
| `-d` | Detached: corre en background, no te bloquea la terminal |
| `--name practica-persistencia-dds` | Nombre del contenedor (útil para detenerlo o reiniciarlo después) |
| `-p 27017:27017` | Mapea puerto del host (izq) al puerto del contenedor (der). 27017 es el puerto por default de MongoDB |
| `-e MONGO_INITDB_ROOT_USERNAME=root` | Variable de entorno: usuario admin inicial |
| `-e MONGO_INITDB_ROOT_PASSWORD=secret` | Variable de entorno: password del admin |
| `mongo:6` | Imagen oficial de MongoDB, versión 6 |

Después de correr ese comando, Mongo está escuchando en `localhost:27017` con usuario `root` / password `secret`. Listo para conectarte desde Node.

### Compass — la interfaz gráfica oficial

[MongoDB Compass](https://www.mongodb.com/products/tools/compass) es la herramienta visual para ver/explorar las bases y colecciones. Funciona como el SQL Server Management Studio de Mongo. Te permite ver documentos, hacer queries, crear índices, etc.

**Dato bonus:** Compass tiene **IA integrada para generar agregaciones** (las vemos en Parte 3). El profe la recomendó explícitamente — escribís lo que querés en lenguaje natural y te genera el pipeline.

---

## 6. Mongoose — el ODM 🔴

Mongoose es el ODM que vamos a usar. Antes de explicar qué hace, definamos qué es un ODM.

### ¿Qué es un ODM?

**ODM** = Object Document Mapper. Es a las bases documentales lo que un **ORM** (Object Relational Mapper) es a las bases relacionales.

Idea: en vez de escribir queries crudas como `db.usuarios.find({ edad: { $gte: 18 } })` cada vez, trabajás con objetos y métodos de JS, y la herramienta traduce a queries por vos.

**Qué hace un ODM concretamente:**

| Capacidad | Qué significa |
|---|---|
| Mapeo objetos ↔ documentos | Pasás un objeto JS y queda guardado como JSON en Mongo; al traerlo lo recibís como objeto JS |
| Define esquemas | Le agregás estructura y validaciones por arriba del schema-less de Mongo |
| Métodos de alto nivel | `find()`, `findById()`, `save()`, `findByIdAndUpdate()`, etc. — no escribís queries crudas |
| Validaciones automáticas | Si un campo está mal, ni siquiera se intenta guardar |
| Middleware (hooks) | Ejecutar código antes/después de operaciones (ej: hashear password antes de guardar) |
| Poblado de relaciones | `populate` — el equivalente a un JOIN cuando se necesita |
| Métodos personalizados | Podés agregar lógica de negocio sobre los documentos |

### Por qué Mongoose y no Mongo "crudo"

Sin Mongoose:
- Escribís queries directamente al driver de Mongo, cada operación es código verboso.
- Los documentos vuelven como JSON pelado, sin métodos.
- Validaciones a mano en cada parte del código.
- Sin estructura por convención.

Con Mongoose:
- API limpia, métodos cortos.
- Los documentos vuelven con métodos de dominio (gracias a `loadClass`).
- Validaciones declarativas en el schema.
- Hay un "contrato" claro sobre la forma de los datos.

### Instalación

```bash
npm install mongoose --save
```

El `--save` técnicamente es redundante con npm moderno (lo guarda en `dependencies` igual), pero lo dejamos por consistencia con la documentación.

---

## 7. Conexión desde Node — Variables de entorno y MongoDBClient 🟡

Tres archivos colaboran para conectar el sistema con Mongo: `.env`, `config/database.js` y `index.js`.

### Variables de entorno — `.env`

```
MONGODB_URI=mongodb://root:secret@localhost:27017
MONGODB_DB_NAME=practica-odm
PORT=3000
```

Recordá que el `.env` **nunca se sube al repo** (va en `.gitignore`). Las credenciales son sensibles.

Desglosando la URI:
- `mongodb://` — protocolo de conexión.
- `root:secret` — usuario y password (los que pusiste en el docker run).
- `@localhost:27017` — host y puerto donde corre Mongo.

### Cliente de conexión — `config/database.js`

```js
import mongoose from 'mongoose';

// CONEXION A LA BASE DE DATOS
export class MongoDBClient {
    static async connect() {
        try {
            // Construimos la URI completa: protocolo + credenciales + host + DB + opciones
            const conn = await mongoose.connect(
                `${process.env.MONGODB_URI}/${process.env.MONGODB_DB_NAME}?authSource=admin`
            );

            console.log(`MongoDB is connected: ${conn.connection.host}`);
        } catch (error) {
            console.error(`Error: ${error.message}`);
            // Si Mongo no levanta, matamos el proceso. No tiene sentido seguir.
            process.exit(1);
        }
    }
}
```

Comentarios sobre las decisiones:

- **`mongoose.connect(uri)`** — abre la conexión. Es asincrónico, devuelve una Promise. Internamente Mongoose mantiene un pool de conexiones (no abre una por cada query).
- **Concatenación de la URI** — armamos la URI completa usando `process.env`. La forma final queda como `mongodb://root:secret@localhost:27017/practica-odm?authSource=admin`.
- **`?authSource=admin`** 🔴 — esto es importante. Cuando Mongo corre con autenticación (como en nuestro Docker con root/secret), los usuarios viven en la base `admin`. Con `authSource=admin` le decimos: "validá las credenciales contra esa base". Si lo omitís, Mongoose intenta validar contra `practica-odm` (que no tiene usuarios) y la conexión falla aunque las credenciales sean correctas.
- **`process.exit(1)`** — si la conexión a Mongo falla, terminamos el proceso. Un server Express sin DB es inservible en este contexto.

### Orquestador del arranque — `index.js`

```js
import dotenv from "dotenv"
dotenv.config()                                    // 1. Carga las variables del .env a process.env

import server from "./app.js"                      // 2. Trae el server (Express ya configurado)
import { MongoDBClient } from "./config/database.js"

const PORT = process.env.PORT || 3000

const start = async () => {
    try {
        // PRIMERO: conectar Mongo
        await MongoDBClient.connect()

        // DESPUÉS: levantar el server Express
        server.port = PORT
        server.launch()
    } catch (error) {
        console.error(error)
    }
}

start()
```

**El orden importa:** primero la conexión a Mongo, después arranca Express. Si Mongo no responde, `process.exit(1)` aborta antes de que el server empiece a aceptar requests. Esto es lo que se llama un **arranque controlado** — el sistema no se anuncia como "listo" hasta que todas sus dependencias estén OK.

> **Para el parcial, si te preguntan:**
>
> *¿Por qué la URI de conexión a MongoDB incluye `?authSource=admin`?*
>
> Cuando MongoDB corre con autenticación habilitada, los usuarios se almacenan en la base `admin` por defecto. Con `authSource=admin` se le indica al cliente que valide las credenciales contra esa base, no contra la base de la aplicación. Sin este parámetro, la autenticación falla aunque las credenciales sean correctas, porque la base de la app no contiene usuarios.

---

## 8. El Schema de Mongoose 🔴

Un **schema** define la estructura de un documento para Mongoose. Si Mongo es schema-less por default, Mongoose te deja agregarle estructura por arriba. Es opcional para Mongo pero **obligatorio para Mongoose**.

Pensalo como el `CREATE TABLE` de SQL, pero más expresivo: además de tipos, podés definir validaciones, defaults, transformaciones, etc.

### Ejemplo: el schema de Alojamiento

Archivo `schemas/alojamientoSchema.js`:

```js
import mongoose from 'mongoose';
import { Alojamiento } from '../models/entities/alojamiento.js';

const alojamientoSchema = new mongoose.Schema({
    nombre: {
        type: String,         // Tipo de dato
        required: true,       // Obligatorio
        trim: true            // Saca espacios al principio y al final
    },
    precioPorNoche: {
        type: Number,
        required: true,
        min: 0                // Mínimo valor permitido (no negativos)
    },
    eliminado: {              // Para soft delete (lo vemos en parte 2)
        type: Boolean,
        default: false        // Si no se manda, queda en false
    }
}, {
    timestamps: true,          // Agrega createdAt y updatedAt automáticamente
    collection: 'alojamientos' // Nombre exacto de la colección en Mongo
});

// Conectamos el schema con la clase de dominio (lo explicamos en la sección 9)
alojamientoSchema.loadClass(Alojamiento);

// Exportamos el modelo (lo explicamos en la sección 10)
export const AlojamientoModel = mongoose.model('Alojamiento', alojamientoSchema);
```

### Opciones de campo más usadas

| Opción | Qué hace |
|---|---|
| `type` | Tipo de dato. Acepta `String`, `Number`, `Boolean`, `Date`, `Array`, `mongoose.Schema.Types.ObjectId`, etc. |
| `required` | Si es `true`, el campo es obligatorio. Si falta, falla al guardar. |
| `default` | Valor por defecto si no se manda |
| `min` / `max` | Rango permitido (para `Number`) |
| `trim` | Saca espacios al principio y al final (para `String`) |
| `validate` | Validación custom (función + mensaje de error) |

### Validaciones custom — ejemplo con Reserva

```js
nombreHuesped: {
    type: String,
    required: true,
    trim: true,
    validate: {
        validator: function(v) {
            return v && v.length >= 3;
        },
        message: 'El nombre del huésped debe tener al menos 3 caracteres.'
    }
}
```

`validate` permite definir cualquier lógica de validación con una función. Si retorna `false`, Mongoose lanza un error con el `message`. Útil para reglas que no encajan en las opciones predefinidas (longitud mínima de un string, fechas en el futuro, formato custom, etc.).

### Opciones del schema (segundo argumento de `new mongoose.Schema(...)`)

| Opción | Qué hace |
|---|---|
| `timestamps: true` | Agrega los campos `createdAt` y `updatedAt` automáticamente, gestionados por Mongoose |
| `collection: 'nombre'` | Fuerza el nombre exacto de la colección en Mongo. Si lo omitís, Mongoose pluraliza el nombre del modelo (`Alojamiento` → `alojamientos`) |
| `versionKey: false` | Desactiva el campo `__v` (versionado interno de Mongoose). Sin esto, cada documento tiene un campo `__v` que el versioning de Mongoose maneja. Si no querés mostrarlo, se desactiva acá o en un `toJSON`. |

> **Para el parcial, si te preguntan:**
>
> *¿Qué hace `timestamps: true` en un schema de Mongoose?*
>
> Le indica a Mongoose que mantenga automáticamente dos campos en cada documento: `createdAt` (fecha de creación) y `updatedAt` (fecha de última modificación). Mongoose los completa solo, sin que el código del repository tenga que asignarlos.

---

## 9. La línea más importante del día — `loadClass` 🔴🔴🔴

Si te queda una sola cosa clara de toda la clase, que sea esta. Sin entender `loadClass` no entendés cómo funciona el bridge entre tu código JS y la base de datos.

### El problema que resuelve

En nuestro sistema **conviven dos cosas que parecen lo mismo pero no lo son**:

#### Pieza 1 — La clase de dominio

Vive en `models/entities/alojamiento.js`. Es JavaScript puro, sin idea de Mongo:

```js
export class Alojamiento {
    id
    nombre
    precioPorNoche
    reservas = []   // bidireccionalidad solo en memoria (no se persiste)

    constructor(nombre, precioPorNoche) {
        this.nombre = nombre;
        this.precioPorNoche = precioPorNoche;
    }

    tieneConflictoConFechas(fechaInicio, fechaFin) {
        return this.reservas.some(
            (reserva) => fechaInicio < reserva.diaFin && fechaFin > reserva.diaInicio
        );
    }

    agregarReserva(reserva) {
        this.reservas.push(reserva);
    }
}
```

Esta clase contiene los **métodos de negocio** del dominio. Es tu lógica de aplicación.

#### Pieza 2 — El schema de Mongoose

Lo que vimos en la sección 8. Define **cómo se guarda en Mongo** — tipos, validaciones, defaults. **No tiene métodos de negocio.**

### El puente: `schema.loadClass(MiClase)`

```js
alojamientoSchema.loadClass(Alojamiento);
```

Esta línea funde las dos piezas. Le dice a Mongoose:

> "Cuando traigas un documento de la base usando este schema, dame un objeto que **también tenga los métodos definidos en la clase Alojamiento**."

### Cómo se ve el resultado en la práctica

Sin `loadClass`:

```js
const alojamiento = await this.alojamientoRepository.findById(id);
console.log(alojamiento.nombre);                          // ✓ funciona
console.log(alojamiento.precioPorNoche);                  // ✓ funciona
alojamiento.tieneConflictoConFechas(fIni, fFin);          // ✗ ERROR: no es una función
```

Con `loadClass`:

```js
const alojamiento = await this.alojamientoRepository.findById(id);
console.log(alojamiento.nombre);                          // ✓
console.log(alojamiento.precioPorNoche);                  // ✓
alojamiento.tieneConflictoConFechas(fIni, fFin);          // ✓ funciona, devuelve true/false
alojamiento.agregarReserva(reserva);                      // ✓ funciona
```

El documento que volvió de la DB **es** un Alojamiento con todos sus métodos. No tuviste que hacer `new Alojamiento(...)` ni mapear nada.

### Regla de oro: NUNCA `new Alojamiento(...)` con lo que viene del repo 🔴

Esto generó confusión en clase. La regla simple:

- **Si creás algo nuevo** que todavía no está en la base → SÍ podés hacer `new Alojamiento(...)`.
- **Si ya viene del repository** (find, findById, save) → NO hagas `new`. Ya viene como modelo Mongoose vivo, con los métodos de la clase. Tratalo directo.

Ejemplo correcto:

```js
async create(data) {
    // Validaciones de negocio (omitidas por brevedad)

    // Creo el objeto en memoria (todavía no está en la DB)
    const nuevo = new Alojamiento(data.nombre, data.precioPorNoche);

    // Lo paso al repo para que lo guarde
    const guardado = await this.alojamientoRepository.save(nuevo);

    // `guardado` ya es un modelo Mongoose vivo, no necesito hacer `new` ni mapearlo
    return this.toDTO(guardado);
}
```

### Cuidado: es dependencia, no igualdad

Hubo confusión en clase con esto y el profe lo aclaró explícitamente.

`loadClass` **no significa** que la clase JS y el schema sean "lo mismo". Significa que el schema **depende** de la clase para enriquecer sus documentos con métodos.

Diferencias que pueden coexistir:
- La clase puede tener **atributos que no se persisten** (en nuestro ejemplo, `reservas = []` está en la clase pero no en el schema, porque la bidireccionalidad solo vive en memoria).
- La clase puede tener **métodos que no afectan la persistencia** (`tieneConflictoConFechas` es un método que opera sobre `reservas` en memoria, no necesita ir al schema).
- El schema puede tener **campos que la clase no usa explícitamente** (ej: `eliminado` para soft delete — la clase ni siquiera lo declara).

La igualdad la definís vos en el diseño. `loadClass` solo conecta.

> **Para el parcial, si te preguntan:**
>
> *¿Qué hace `schema.loadClass(MiClase)` en Mongoose y por qué es importante?*
>
> Conecta el schema de Mongoose con una clase JavaScript de dominio. Hace que los documentos que Mongoose retorna al consultar la base sean objetos vivos que tienen los métodos definidos en la clase, además de los datos persistidos. Permite trabajar con esos documentos como si fueran instancias de la clase, sin necesidad de hacer `new` ni mapear los datos manualmente. Sin esta línea, los documentos volverían como objetos planos sin los métodos de dominio disponibles.

---

## 10. El Modelo de Mongoose 🔴

Última pieza del rompecabezas. Después del schema y de `loadClass`, viene el modelo:

```js
export const AlojamientoModel = mongoose.model('Alojamiento', alojamientoSchema);
```

### ¿Qué hace `mongoose.model(nombre, schema)`?

- **Registra el modelo** internamente en Mongoose bajo el nombre `'Alojamiento'`.
- **Vincula el schema** al modelo.
- **Asocia automáticamente con una colección de Mongo**. Por convención, Mongoose pluraliza y pone en minúsculas: `Alojamiento` → `alojamientos`. (Por eso le pusimos `collection: 'alojamientos'` explícito en el schema — para no depender de la pluralización mágica.)

El modelo es **el objeto que vas a usar en el Repository** para hablar con la base.

### Cómo se usa en el Repository

```js
import { AlojamientoModel } from "../../schemas/alojamientoSchema.js";

export class AlojamientoRepository {
    constructor() {
        this.model = AlojamientoModel;  // Guardo el modelo en una propiedad
    }

    async findAll() {
        return await this.model.find({});  // Métodos de Mongoose: find, findOne, save, etc.
    }
}
```

El Repository se reduce a ser un orquestador delgado sobre el modelo. Esto lo desarrollamos a fondo en la Parte 2.

### Por qué el nombre del modelo importa

Cuando definas referencias entre colecciones (Parte 3), el nombre que pasaste a `mongoose.model('Alojamiento', ...)` es el que vas a usar como referencia. Por ejemplo:

```js
// En el schema de Reserva (lo vemos en Parte 3)
alojamiento: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Alojamiento'   // ← Tiene que coincidir EXACTAMENTE con mongoose.model('Alojamiento', ...)
}
```

Hubo una pregunta en clase sobre esto: `ref` apunta al **nombre del modelo registrado en Mongoose**, NO al nombre de la colección. Si pusieras `ref: 'alojamientos'` (el nombre de la colección), no funciona.

---

## Resumen visual — las piezas que conviven

```
┌─────────────────────────────────────────────────────────────────┐
│  CLASE DE DOMINIO (JS puro)                                     │
│  - models/entities/alojamiento.js                               │
│  - Atributos persistibles (nombre, precioPorNoche)              │
│  - Atributos NO persistibles (reservas = [], solo en memoria)   │
│  - Métodos de negocio (tieneConflictoConFechas, ...)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ schema.loadClass(Alojamiento)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  SCHEMA DE MONGOOSE                                             │
│  - schemas/alojamientoSchema.js                                 │
│  - Define cómo se guarda en Mongo                               │
│  - Tipos, validaciones, defaults, timestamps                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ mongoose.model('Alojamiento', schema)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  MODELO DE MONGOOSE                                             │
│  - Lo importás en el Repository                                 │
│  - Provee los métodos para hablar con la DB:                    │
│    find, findById, findOne, save, findByIdAndUpdate, etc.       │
│  - Vinculado automáticamente con la colección                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │  this.model = AlojamientoModel
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  REPOSITORY                                                     │
│  - Esto lo desarrollamos en la Parte 2 🎯                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Checkpoint

Antes de pasar a la Parte 2, chequeá que podés responder esto sin volver a leer:

1. ¿Cuál es la diferencia entre una tabla SQL y una colección Mongo? ¿Y entre una fila y un documento?
2. ¿Qué es un `ObjectId`? ¿De qué partes está compuesto y por qué importa esa estructura?
3. ¿Cuándo conviene embeber un documento adentro de otro y cuándo conviene usar referencia? Dame un ejemplo de cada caso.
4. ¿Qué problema resuelve un ODM como Mongoose frente a usar el driver crudo de Mongo?
5. ¿Por qué la URI de conexión incluye `?authSource=admin`? ¿Qué pasaría si lo omitiéramos?
6. ¿En qué orden arranca el sistema (qué archivo orquesta y qué pasa primero)?
7. ¿Para qué sirve `timestamps: true` en el schema?
8. ¿Qué hace exactamente `schema.loadClass(MiClase)`? ¿Qué cambia en lo que retorna el repo si esa línea no está?
9. ¿Cuándo SÍ podés hacer `new Alojamiento(...)` y cuándo NO?
10. Cuando en un schema ponés `ref: 'Alojamiento'`, ¿ese string apunta al nombre de la colección, del schema o del modelo?

---

## Qué viene en la Parte 2

- Métodos CRUD de Mongoose desde el Repository: `find`, `findOne`, `findById`, `save`, `findByIdAndUpdate`, `findByIdAndDelete`.
- El truco del `new: true` para que el update devuelva el documento actualizado y no el viejo.
- Filtros con operadores de Mongo: `$gt`, `$lt`, `$in`, `$exists`, etc.
- **Soft delete** con campo `eliminado` y por qué casi siempre se prefiere al borrado físico.
- **Paginación** con `skip` + `limit` — por qué va en el repo y no en el service.
- Manejo de errores tipados (`NotFoundError`, `ValidationError`, `ConflictError`) y middleware global de errores.
- DTOs en el service y por qué importan.

---

**FIN DEL APUNTE MAESTRO — SEMANA 7 PRÁCTICA — PARTE 1**
