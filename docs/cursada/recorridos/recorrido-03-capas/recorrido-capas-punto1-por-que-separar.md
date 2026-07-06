# Recorrido Capas — Punto 1

## ¿Por qué separar en capas?

> **Sobre este documento:** Primer punto del recorrido de clase 4 (semana 4 práctica). Este archivo es puramente conceptual — todavía no vemos código de clase 4. El objetivo es entender **qué problema resuelve la arquitectura por capas**, porque si no entendés el problema, las capas se sienten como burocracia arbitraria. Cuando esté clara la motivación, los puntos 2 a 7 del recorrido van a caer solos.
>
> **De dónde venís:** Te dejamos en el Punto 10 del recorrido de clase 3 con un `index.js` monolítico corregido, con Zod, con todos los endpoints del CRUD. Funcionando. Ese es tu "nivel 0" para este recorrido.

---

## 1. El problema: el `index.js` que crece y duele 🔴

Mirá el `index.js` del final de clase 3. Unas 150 líneas, 5 rutas, está prolijo. Ahora imaginate este escenario:

- El MegaSuper crece. Ahora además de `Producto`, tiene `Usuario`, `Pedido`, `Carrito`, `Categoria`, `Sucursal`.
- Cada recurso tiene 5-6 endpoints (CRUD + algunos extras).
- Además de validar, hay lógica de negocio compleja: calcular precios finales con descuentos, validar stock antes de crear un pedido, verificar que el usuario tenga plata suficiente, mandar notificaciones.
- Además de memoria, hay una base de datos real con queries SQL o llamadas a Mongoose.
- Además de esto, hay otros módulos: autenticación, logs, manejo de archivos subidos.

Ese `index.js` ya no tiene 150 líneas. Tiene 3000. Y cuando tenés 3000 líneas en un archivo:

1. **No sabés dónde tocar.** Querés cambiar cómo se valida un precio — está mezclado con el parseo del body, con el armado de la respuesta, con el acceso a la lista de productos, con el manejo del status code. No hay un "lugar del precio". Está en todos lados a la vez.

2. **Cuando cambiás algo, rompés otra cosa.** Todo está acoplado a todo. El filtro de productos depende de cómo están guardados, que depende de cómo se crearon, que depende de cómo se validaron. Tocás una cosa y cae un dominó.

3. **No podés probar nada aisladamente.** ¿Querés probar que tu lógica de cálculo de descuentos funciona? Tenés que levantar un servidor Express entero, mandar un POST, y leer la respuesta. Para probar una función matemática.

4. **El equipo se pisa.** Si son varias personas, dos quieren tocar el mismo archivo al mismo tiempo. Conflictos de merge constantes.

5. **No podés reemplazar nada.** ¿Querés cambiar de "lista en memoria" a "base de datos"? Tenés que reescribir el archivo entero porque el acceso a datos está mezclado en cada endpoint.

**Esto es lo que se llama un "monolito mal modularizado"**, o más informalmente, **código espagueti**. No está mal por ser feo — está mal porque **no te deja trabajar**.

---

## 2. La idea general: capas como herramienta de diseño 🔴

La respuesta a ese problema es **separar responsabilidades**. No mezclar cosas que no tienen nada que ver.

En nuestro `index.js` de clase 3 conviven, en cada endpoint:

- **Parseo de la request** (leer `req.body`, `req.params`, `req.query`).
- **Validación** (Zod, comparar con productos existentes).
- **Lógica de negocio** (aplicar descuentos, chequear stock, calcular totales).
- **Acceso a datos** (leer del array `productos`, escribir en el array, borrar con `splice`).
- **Armado de la response** (elegir status code, `res.json()`).

Cinco cosas distintas en una misma función de 20 líneas. Cada una tiene su propia naturaleza y su propio ciclo de cambio. Mezclarlas es lo que genera el dolor.

La arquitectura por capas dice: **cada una de estas responsabilidades vive en su propio lugar del código**. Cuando las separás, cada una se vuelve más simple, más fácil de probar, más fácil de cambiar, y más fácil de entender.

### Una capa = una responsabilidad única

Esto es la **alta cohesión**: cada capa hace una sola cosa, y todo lo que está adentro de esa capa se trata de esa cosa. Si entrás a la "capa de acceso a datos", todo lo que ves ahí es acceso a datos. No hay lógica de negocio disfrazada. No hay validaciones de tipos. Solo guardar, buscar, borrar.

### Las capas se hablan en una sola dirección

Esto es el **bajo acoplamiento**: las capas de arriba usan las de abajo, pero **las de abajo no saben que las de arriba existen**. El repositorio no sabe que hay un controlador. El dominio no sabe que hay Express.

Este principio suena menor pero es crítico: te permite cambiar las capas de arriba sin tocar las de abajo. Si mañana reemplazás Express por otro framework, el dominio sigue igual. Si cambiás de memoria a base de datos, el controlador sigue igual. **Cambiás una cosa, no cambia el universo entero.**

---

## 3. La analogía del café 🟡

Imaginate un take-away de café. No un Starbucks gigante, uno chiquito con 4 personas trabajando. Hay:

- **Un mesero en el mostrador.** Toma pedidos, te muestra el menú, te cobra, te entrega el café al final. No prepara café. Si le pedís algo raro, te dice "eso no lo hacemos" antes de molestar a nadie.

- **Un barista detrás.** Prepara el café. Sabe hacer un latte, un capuccino, un macchiato. No sabe qué hay en el almacén — si le falta leche, le pide al mozo que le traiga. No habla con el cliente — habla con el mesero y con los mozos. Su trabajo es saber cómo se hace cada café y en qué orden van los ingredientes.

- **Los mozos.** Van y vuelven del almacén con lo que el barista les pida. No saben qué se hace con los ingredientes — ellos los traen y ya. No deciden qué ingrediente necesita el barista — solo ejecutan lo que les piden.

- **Los ingredientes** (granos, leche, azúcar, vainilla, jarabes). Están en el almacén. Cada uno tiene su naturaleza: los granos se muelen, la leche se calienta, el azúcar se disuelve. No se mezclan caprichosamente — hay reglas sobre qué se puede hacer con cada uno.

Esa es la arquitectura por capas. Y estas cuatro figuras mapean directamente a las cuatro capas del código:

| Personaje | Capa | Responsabilidad |
|---|---|---|
| Mesero en el mostrador | **Controller** | Hablar con el cliente (request/response), validaciones superficiales, delegar al barista |
| Barista | **Service** | Orquestar el armado de cada "pedido" (caso de uso), saber qué ingrediente va cuándo |
| Mozos | **Repository** | Traer y llevar del almacén (persistencia) |
| Ingredientes | **Domain** | Las entidades del negocio, con sus reglas propias |

### El detalle clave de la analogía

El mesero **no entra al almacén**. Si el cliente pregunta "¿tenés crema de almendras?", el mesero no va corriendo al almacén a mirar. Le pregunta al barista, el barista le dice al mozo, el mozo va, vuelve, y la respuesta sube. El mesero se comunica **solo con el barista**.

Análogamente: el Controller **no habla con el Repository**. Habla con el Service. El Service habla con el Repository. Esa es la cadena. Si el Controller se atajara y hablara directo con el Repository, se rompería el modelo — te estarías saltando al barista, y cuando el barista quiera coordinar algo (por ejemplo, "revisá stock antes de prometer el café al cliente"), el mesero ya le prometió al cliente sin consultar.

Las capas **son una jerarquía estricta**. Se saltan niveles solo en casos muy justificados, y casi siempre es una mala idea.

---

## 4. Las cuatro capas del MegaSuper de clase 4 🔴

Nombre técnico, qué hace, qué NO hace:

### 4.1 Controller (`server/controllers/`)

**Qué hace:**
- Expone los endpoints HTTP.
- Lee `req.body`, `req.params`, `req.query`.
- Hace validaciones **superficiales** (tipos de datos básicos, campos faltantes).
- Traduce los errores que vienen de abajo a códigos HTTP (400, 404, 409, 500).
- Arma la response con `res.status().json()`.

**Qué NO hace:**
- Lógica de negocio.
- Acceso a datos.
- Reglas del dominio.
- Decisiones sobre qué hacer con los productos.

**Analogía:** mesero.

### 4.2 Service (`server/services/`)

**Qué hace:**
- Orquesta los casos de uso: "crear producto", "actualizar producto", "listar con filtros".
- Valida reglas de negocio (nombre no duplicado, precios coherentes).
- Llama al Repository para guardar/traer datos.
- Llama al Domain para instanciar entidades.

**Qué NO hace:**
- No habla con Express (no sabe qué es `req`, `res`).
- No habla con el almacenamiento directamente (no hace SQL ni accede a archivos).
- No tiene reglas propias de las entidades — esas viven en el Domain.

**Analogía:** barista.

### 4.3 Repository (`server/repositories/`)

**Qué hace:**
- Guarda y busca productos en el medio persistente (memoria, o una DB en el futuro).
- Asigna IDs cuando se guardan nuevos productos.
- Implementa paginación y filtros a nivel de almacenamiento.

**Qué NO hace:**
- No valida reglas de negocio (el nombre duplicado lo cachea el Service).
- No transforma los datos para la response.
- No sabe quién lo llama ni por qué.

**Analogía:** mozos.

### 4.4 Domain (`server/domain/`)

**Qué hace:**
- Define las clases del negocio: `Producto`, `Descuento`.
- Cada entidad se auto-valida cuando se instancia.
- Contiene la lógica de negocio pura: calcular `precioFinal()`, aplicar descuentos.

**Qué NO hace:**
- No sabe nada de Express, HTTP, bases de datos, JSON.
- No sabe cómo se guarda, cómo se busca, cómo se paginan.
- Independiente de toda la infraestructura. Podés levantar un `new Producto()` en un test sin tocar nada del servidor.

**Analogía:** ingredientes.

---

## 5. Principios subyacentes 🔴

### 5.1 Bajo acoplamiento

**Acoplamiento** es cuánto depende una parte del código de otra. Si tocás el módulo A y se rompe B, están acoplados. Cuanto más acoplamiento, más frágil el sistema.

En capas bien separadas, cada capa **solo depende de la que tiene justo abajo**. El Controller depende del Service; el Service depende del Repository y del Domain; el Repository depende solo del Domain.

No hay dependencias cruzadas raras. No hay un módulo en el medio que sepa de todo. Eso es **bajo acoplamiento**.

### 5.2 Alta cohesión

**Cohesión** es qué tan relacionadas están las cosas que viven juntas en un mismo archivo o módulo. Si abrís el Service de productos y ves código que valida productos, orquesta creaciones de productos, lista productos — todo eso "pertenece junto". Eso es **alta cohesión**.

Si abrieras el Service y vieras código que valida productos, manda emails, parsea XML y calcula impuestos al IVA — eso sería **baja cohesión**. Un archivo Frankenstein.

### 5.3 Las capas se comunican en una sola dirección

> **Las capas superiores usan servicios de las inferiores, pero NUNCA al revés ni saltando niveles.**

Esto es el principio canónico de la arquitectura por capas. Si lo violás, se rompe todo el modelo. Un Repository que llama a un Controller genera un acoplamiento circular que convierte el sistema en un nudo.

**Saltar niveles** (por ejemplo, un Controller que llama directo al Repository sin pasar por el Service) también es mal visto. Hay excepciones puntuales, pero por regla general: respetá la cadena.

### 5.4 Inversión de control (repaso de clase 3)

En clase 3 ya viste que **Express es un framework de inversión de control**: vos registrás rutas y handlers, y Express decide cuándo ejecutarlos. Vos no llamás a Express — Express te llama a vos.

La arquitectura por capas lleva ese mismo principio más adentro: **cuando una capa necesita a otra, no la crea ella misma, la recibe desde afuera**. Eso se llama **inyección de dependencias** y lo vas a ver en detalle en el Punto 3. Por ahora alcanza con saber que el principio es "no me creo mis dependencias, me las pasan", y que te permite reemplazarlas fácilmente (por ejemplo, en un test).

---

## 6. ¿Y qué pasa con los casos de uso? 🟡

Valentín empezó la clase hablando de una confusión conceptual común en OOP: **asignar responsabilidades de casos de uso directamente a las entidades**. Ejemplo:

```js
// ❌ Mal
class Huesped {
  crearReserva(alojamiento, fechas) { ... }
  buscarAlojamientos(fechas) { ... }
}
```

El problema es que el huésped, como **entidad**, no tiene la responsabilidad de orquestar casos de uso. El huésped tiene propiedades y reglas propias de qué significa ser huésped. Pero "crear una reserva" involucra a muchos otros actores (el alojamiento, las fechas, el pago, las validaciones). No le corresponde al huésped decidir cómo se orquesta eso.

La solución: **los casos de uso viven en la capa Service, no en las entidades**. Las entidades exponen una interfaz (métodos que las describen), y el Service las coordina.

```js
// ✓ Bien
class Huesped { ... }  // datos y reglas del huésped
class Alojamiento {
  estaDisponibleEntre(rangoFechas) { ... }
  agregarReserva(reserva) { ... }
}

// Capa Service
class ReservaService {
  crearReserva(huesped, alojamiento, fechas) {
    if (!alojamiento.estaDisponibleEntre(fechas)) { ... }
    const reserva = new Reserva(huesped, alojamiento, fechas);
    alojamiento.agregarReserva(reserva);
    return this.repo.guardar(reserva);
  }
}
```

**Regla mental:** el foco no debe estar en **quién lo hace**, sino en **qué se hace y cómo se orquesta**.

Esto conecta directo con la arquitectura por capas. El Service es el lugar donde se orquestan los casos de uso. Las entidades del Domain son piezas que usa el Service, no orquestadores.

---

## 7. Estructura de archivos que te espera

Para que tengas una foto mental antes de entrar al Punto 2, así va a quedar el proyecto después de refactorizar:

```
megasuper/
├── package.json
├── index.js                     ← legacy de clases 1-2, lo ignoramos
├── funciones.js                 ← legacy de clases 1-2, lo ignoramos
└── server/
    ├── server.js                ← arranca el servidor (app.listen)
    ├── app.js                   ← configura Express (middleware + router)
    ├── routes/
    │   ├── router.js            ← router maestro (monta los recursos)
    │   └── productoRoutes.js    ← rutas específicas de /productos
    ├── controllers/
    │   └── ProductoController.js
    ├── services/
    │   └── ProductoService.js
    ├── repositories/
    │   └── ProductoRepository.js
    ├── domain/
    │   ├── Producto.js
    │   └── Descuento.js
    └── errors/
        └── AppError.js
```

Nueve archivos donde antes había uno. Parece mucho, pero cada uno es más chico y más fácil de entender que la sumatoria. Y cuando entendés el rol de cada carpeta, encontrás las cosas sin pensar.

---

## 8. Para el parcial, si te preguntan 🔴

**¿Qué es la arquitectura por capas?**

Es un patrón de diseño que divide un sistema en capas, donde cada capa tiene una responsabilidad única. Las capas superiores usan servicios de las inferiores, pero no al revés ni saltando niveles. Las capas típicas en una API REST son: Controller (manejo HTTP), Service (lógica de negocio), Repository (persistencia) y Domain (entidades y reglas del negocio).

**¿Qué cualidades de diseño aporta separar en capas?**

Reduce acoplamiento (cada capa depende solo de la inferior inmediata), aumenta cohesión (cada capa tiene un propósito claro), permite reemplazar infraestructura sin tocar el núcleo de negocio (flexibilidad), protege a las entidades del mal uso (robustez), y evita duplicación y sobre-ingeniería (simplicidad/KISS/DRY).

**¿Por qué las capas no pueden saltarse niveles?**

Porque se rompe el modelo: se genera acoplamiento cruzado, se pierde la posibilidad de cambiar una capa sin afectar a las otras, y se duplica responsabilidad. Si un Controller llama directamente al Repository, está asumiendo funciones que son del Service (orquestar el caso de uso), y además se está saltando las validaciones de negocio que el Service haría.

**¿Cuál es la diferencia entre una entidad de dominio y un caso de uso?**

Una entidad de dominio representa un objeto del negocio con sus datos y reglas propias (por ejemplo, `Producto` sabe cuál es su precio final). Un caso de uso es una operación que involucra una o más entidades orquestadas en un flujo (por ejemplo, "crear un producto" valida, instancia, y persiste). Las entidades viven en la capa Domain; los casos de uso viven en la capa Service.

---

## 9. Checkpoint

Antes de pasar al Punto 2, respondete mentalmente:

1. ¿Por qué un `index.js` de 3000 líneas es difícil de mantener? Nombrá al menos tres razones.
2. ¿Qué significa "alta cohesión" y "bajo acoplamiento"? ¿Cómo los logra la arquitectura por capas?
3. ¿Cuáles son las cuatro capas que vamos a ver en el MegaSuper de clase 4?
4. ¿Qué personaje de la analogía del café corresponde a cada capa?
5. ¿Por qué el Controller no puede hablar directo con el Repository?
6. ¿Qué quiere decir "las entidades no deben orquestar casos de uso"? Ejemplificá con Huésped.
7. Si cambio la base de datos de memoria a Mongo, ¿qué capa cambia? ¿Las demás se enteran?
8. Si cambio el framework de Express a Fastify, ¿qué capa cambia? ¿El Domain se entera?

---

## 10. Qué viene en el Punto 2

**Punto 2: De monolítico a estructura de archivos.** Agarramos el `index.js` de clase 3 y lo partimos en `server.js`, `app.js`, `routes/router.js` y `routes/productoRoutes.js`. Todavía no tocamos las capas de Controller/Service/Repository/Domain — solo ordenamos la parte de Express. Es la primera cirugía, la más chica, y te da la foto de cómo arranca el servidor en la nueva estructura.

---

**FIN DEL PUNTO 1**
