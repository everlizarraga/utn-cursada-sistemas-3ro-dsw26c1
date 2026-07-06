# Persistencia y ODM (MongoDB · Mongoose)

> **Materia:** Desarrollo de Software (DdS) — UTN.BA · Cátedra Desarrollo de Software
> **Clase:** Práctica 07 — Persistencia y ODM (Semana 7 práctica)
> **Origen:** transcripción fiel de los slides del profe (`Clase Práctica - 07 - ODM.pdf`, 28 slides).
> **Temas:** persistencia · BDD NoSQL · MongoDB documental · CRUD · operadores · embebidos vs referencias · Mongoose (ODM)
>
> *Conversión 1:1 de los slides para transporte ligero. Reproduce lo que dicen las diapositivas sin reinterpretar. El código/queries se reproducen limpios (se corrigieron solo artefactos de OCR, sin tocar la lógica). Los diagramas visuales se representan como texto/tablas conservando la información.*

---

## Slide 1 · Portada

*Desarrollo de Software — Clase práctica: Persistencia y ODM. UTN.BA · Cátedra Desarrollo de Software.* (Portada, sin contenido.)

---

## Slide 2 · Agenda

- Persistencia de Datos
- Persistencia en Bases de Datos NoSQL
- Persistencia en MongoDB
- Mongoose como ODM

---

## Slide 3 · Persistencia de Datos

*(Slide divisor de sección.)*

---

## Slide 4 · Persistencia

- Estado del sistema que sobrevive.
- Diferentes tipos de almacenamientos.
- El sistema arranca con una base de info.

---

## Slide 5 · Estrategias de Persistencia

- Persistencia en Memoria
- Persistencia en Archivos
- Persistencia en Base de datos
  - Bases de datos de Objetos
  - Bases de datos No-SQL
  - Bases de datos Relacionales

---

## Slide 6 · Clasificación principal de BDD

- **Relacionales (SQL)**
  - Datos en tablas y esquemas rígidos.
  - MySQL, PostgreSQL.
- **No (solamente) Relacionales (NoSQL)**
  - Más flexibles, pensadas para grandes volúmenes o estructuras no tabulares.
  - MongoDB.
- **Orientadas a Objetos**
  - Objetos tal como están en el código (aun con herencia, encapsulamiento y otros).
  - Menos comunes, pero útiles en entornos muy acoplados a OOP.
  - Ej: db4o, ObjectDB.

---

## Slide 7 · Persistencia en Bases de Datos NoSQL

*(Slide divisor de sección.)*

---

## Slide 8 · Persistencia en Bases de Datos NoSQL

**¿Qué es NoSQL?**

- Conjunto de bases que no siguen estrictamente el modelo relacional.
- Priorizan escalabilidad, flexibilidad y velocidad frente a consistencia rígida.

---

## Slide 9 · Persistencia en Bases de Datos NoSQL

**Tipos**

- **Documentales**
  - Muy flexibles: los documentos pueden tener estructuras distintas.
  - MongoDB, CouchDB, etc.
- **Clave - Valor**
  - Muy rápidas y simples. Muy utilizado para cachés, sesiones.
  - Redis, DynamoDB, etc.
- **Columnar**
  - Optimizado para lecturas masivas y análisis de datos.
  - Cassandra, HBase, etc.
- **Orientadas a Grafos**
  - Muy potentes para buscar conexiones entre elementos.
  - Neo4j, ArangoDB, etc.

---

## Slide 10 · Persistencia en DBs Documentales - MongoDB

*(Slide divisor de sección.)*

---

## Slide 11 · Persistencia en DBs Documentales

**Terminología**

- Base de datos → Conjunto de colecciones.
- Colección → Similar a una tabla, pero sin esquema.
- Documento → Similar a una fila, pero con estructura JSON.

---

## Slide 12 · Persistencia en DBs Documentales

**¿Cómo se guardan los datos?**

- Los datos se guardan como Documentos (usualmente en formato JSON).
- Sin esquema fijo (schema-less).
- Ejemplo:

```json
{
  "nombre": "Juan",
  "edad": 25,
  "hobbies": ["fútbol", "lectura"]
}
```

---

## Slide 13 · Persistencia en DBs Documentales

**¿Cuándo se recomienda utilizarlas?**

- Cuando no hay relaciones complejas entre datos.
- Cuando se prioriza velocidad y escalabilidad.
- Cuando los datos tienen estructura semiestructurada o anidada.

---

## Slide 14 · Persistencia en MongoDB

**¿Qué es MongoDB?**

- Es la base de datos documental más popular.
- No requiere esquema fijo (esquema flexible).
- Escalable horizontalmente (sharding).
- Soporta consultas complejas, índices, agregaciones.
- Recomendado para proyectos con estructuras de datos dinámicas o grandes volúmenes.

---

## Slide 15 · Persistencia en MongoDB

**Ventajas**

- Adaptable a cambios rápidos en el modelo de datos.
- Buen rendimiento en lecturas/escrituras masivas.
- Integración natural con objetos en lenguajes como JavaScript.

---

## Slide 16 · Persistencia en MongoDB

**Documentos - Características**

- **Flexible:** No requiere un esquema fijo; los documentos dentro de una misma colección pueden tener diferentes estructuras.
- **Anidado:** Puede contener otros documentos (subdocumentos) y arrays como valores.
- **Autoidentificado:** Cada documento tiene un campo especial `_id` que actúa como su identificador único.
- **Autónomo:** Contiene toda la información necesaria para representar una entidad (por ejemplo, un usuario, una orden, un mensaje, etc.).

---

## Slide 17 · Persistencia en MongoDB

**Identificadores de Documentos**

- Mongo crea automáticamente un campo `_id` en cada documento si no se lo indicamos.
- El tipo de dato por defecto es `ObjectId` (un tipo especial de BSON).
- No es UUID, pero cumple una función similar.
- Un `ObjectId` es un identificador de 12 bytes:
  - 4 bytes: timestamp (fecha de creación)
  - 5 bytes: identificador único del host
  - 3 bytes: contador aleatorio

---

## Slide 18 · Persistencia en MongoDB

**Operaciones básicas CRUD**

```js
db.usuarios.insertOne({ nombre: "Carlos", edad: 28 });
db.usuarios.findOne({ _id: new ObjectId("507f1f77bcf86cd799439011") });
db.usuarios.find();
db.usuarios.find({ edad: { $gte: 25 } });
db.usuarios.find({ edad: { $gte: 18 }, pais: "AR" });
db.usuarios.find({ $and: [ { edad: { $gte: 18 } }, { pais: "AR" } ] });
db.usuarios.find({ $or: [ { edad: { $lt: 18 } }, { pais: "AR" } ] });
db.usuarios.find().sort({ edad: -1 }).limit(5);
db.usuarios.updateOne({ nombre: "Carlos" }, { $set: { edad: 29 } });
db.usuarios.deleteOne({ nombre: "Carlos" });
```

---

## Slide 19 · Persistencia en MongoDB *(Extra Bonus)*

**Find - Operadores Comparadores**

```js
$eq:     Igual a un valor.                    { edad: { $eq: 25 } }
$ne:     Distinto de un valor.                { edad: { $ne: 18 } }
$gt:     Mayor que.                           { edad: { $gt: 18 } }
$gte:    Mayor o igual que.                    { edad: { $gte: 18 } }
$lt:     Menor que.                           { edad: { $lt: 65 } }
$lte:    Menor o igual que.                    { edad: { $lte: 30 } }
$in:     Está en una lista de valores.        { pais: { $in: ["AR", "BR", "UY"] } }
$nin:    No está en una lista de valores.     { pais: { $nin: ["US", "UK"] } }
$exists: Verifica si el campo existe o no.    { email: { $exists: true } }
$type:   Filtra por tipo de dato BSON.        { edad: { $type: "int" } }
$regex:  Coincidencia con expresión regular.  { nombre: { $regex: "^Lu", $options: "i" } }
```

---

## Slide 20 · Persistencia en MongoDB

**Embebidos vs Referencias**

Cuando tenemos relaciones entre entidades persistentes tenemos dos opciones:

- Documentos Embebidos
- Referencias

---

## Slide 21 · Persistencia en MongoDB

**Embebidos vs Referencias — Documentos Embebidos**

- **¿Qué implica?** Incluir un documento dentro de otro como un campo.
- **¿Cuándo conviene?**
  - Hay una relación "uno a pocos" (oneToAFew).
  - Los datos siempre se consultan juntos.
  - El tamaño no crece mucho.

---

## Slide 22 · Persistencia en MongoDB

**Embebidos vs Referencias — Referencias**

- **¿Qué implica?** Guardar solo el `ObjectId` del otro documento relacionado.
- **¿Cuándo conviene?**
  - Hay una relación "muchos a muchos" (manyToMany) o "uno a muchos grandes" (oneToManyMany).
  - Queremos mantener independencia entre colecciones.
  - Consultamos los datos por separado.

---

## Slide 23 · Persistencia en MongoDB — Embebido vs Referencia (ejemplo)

**Embebido** — colección `personas` (la dirección vive dentro del documento):

```json
// personas
{
  "_id": 1,
  "nombre": "Lucía",
  "direccion": {
    "calle": "Calle Paunero",
    "numero": 123
  }
}
```

**Referencia** — la persona guarda solo el id; la dirección vive en su propia colección:

```json
// personas
{
  "_id": 1,
  "nombre": "Lucía",
  "direccion_id": ObjectId("X")
}

// direcciones
{
  "_id": ObjectId("X"),
  "calle": "Calle Paunero",
  "numero": 123
}
```

---

## Slide 24 · Persistencia en MongoDB — Embebidos vs Referencias (comparación)

| Embebido | Referencia |
|---|---|
| **Datos juntos** — las consultas -casi- siempre pretenden traer los datos de la entidad contenedora y la entidad contenida. | **Datos separados** — las consultas pretenden traer los datos de las entidades por separado. |
| **Relación cercana** — la entidad "Contenida" puede que no tenga sentido de existencia propia y que su ciclo de vida esté atado al de la entidad contenedora. | **Independencia** — las entidades puede que tengan sentido de existencia propia y ciclos de vida independientes. |
| **Consultas simples** | **Mayor flexibilidad** |

---

## Slide 25 · ODM - Mongoose

*(Slide divisor de sección.)*

---

## Slide 26 · ODM

**Un ODM (Object Document Mapper) es una herramienta que permite:**

- Mapear objetos de JavaScript a documentos MongoDB.
- Usar una interfaz orientada a objetos para interactuar con la base.
- Validar, estructurar y manipular los datos más fácilmente.

**¿Por qué usar un ODM?**

- Define esquemas de datos.
- Maneja relaciones y validaciones.
- Evita escribir queries Mongo "a mano" todo el tiempo.
- Permite usar métodos personalizados, middleware, etc.

---

## Slide 27 · Mongoose

- `mongoose` es un ODM para nodeJs.
- Permite definir modelos y esquemas.
- Valida y transforma datos automáticamente.
- Agrega funcionalidad como middleware, poblado de relaciones, etc.

```bash
npm install mongoose --save
```

---

## Slide 28 · ¡Gracias!

*(Slide de cierre, sin contenido.)*

---

**FIN — Transcripción fiel de los slides de la Clase Práctica 07 (Persistencia y ODM).**
